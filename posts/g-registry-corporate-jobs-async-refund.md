---
id: apick-20261130-g-registry-corporate-jobs-async-refund
title: 법인 등기 열람·발급 API, 접수 후 결과조회와 환급 규칙 #에이픽 #법인등기열람발급API #idempotency_key
labels: [법인 등기 열람 발급 API, 법인 등기사항증명서 API, 법인 등기 PDF, 에이픽, 법인 등기 열람·발급 API, 법인 등기 PDF 발급, job_id 결과조회, idempotency_key 중복 결제 방지, 법인등기 열람 1300P, 법인 등기 자동화]
status: ready
---
법인 등기 열람·발급 API는 한 번 호출로 PDF가 오는 구조가 아니라 접수와 결과조회 두 단계로 나뉘고, 접수하는 순간 포인트가 차감됩니다. 그래서 job_id 를 어떻게 보관하고, 처리 중일 때 어떻게 다시 조회하며, 실패하면 환급은 언제 어떻게 되는지를 먼저 이해해야 중복 결제와 누락을 막을 수 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 것으로, 에이픽 법인 등기 열람·발급 API의 비동기 흐름, idempotency_key, 환급 규칙, 요금 계산을 중심으로 설명합니다.

![법인 등기 열람·발급 API 개발가이드 첫 화면, 에이픽 apick](images/g-registry-corporate-jobs-async-refund/01.png)

*개발가이드 첫 화면에 법인 등기 열람·발급 API 소개와 경로 2개, 열람 1,300P·발급 1,700P 요금이 보입니다.*

## 법인 등기 열람·발급 API 개요

문서의 소개는 "법인등록번호로 법인 등기사항증명서를 열람하고 PDF로 발급합니다. 접수 후 결과조회로 PDF를 받습니다"입니다. 법인등록번호 또는 사업자등록번호로 열람·발급을 접수하면 job_id 와 status(waiting)가 돌아오고, 완료되면 결과 조회 API 가 PDF 를 응답합니다.

| 번호 | 메서드·경로 | 기능 | 성공 결과 |
|---|---|---|---|
| 1 | POST /rest/registry_corporate_jobs | 열람·발급 접수 (열람 1,300P · 발급 1,700P 즉시 차감) | job_id, status waiting |
| 2 | POST /rest/registry_jobs/:job_id/download | 결과 조회 (최초 1회 0P, 2회부터 30P) | application/pdf 또는 application/json(format: json) |

공통 조건은 Authorization 헤더의 Bearer 키, multipart/form-data 요청이며, 최소 1회 결제 후 충전 포인트로 이용할 수 있고 무료 포인트로는 쓸 수 없습니다. 문서는 대상을 먼저 [법인 등기 검색](https://apick.app/dev_guide/registry_corporate_search)으로 확인하라고 안내하고, 검색 문서는 대상 확인, 열람·발급 접수, PDF 내려받기의 세 단계로 등기사항증명서를 받는다고 설명합니다.

## 접수 요청 파라미터

| 이름 | 형식 | 필수 | 설명 |
|---|---|---|---|
| corp_reg_no | 숫자 13자리 | 조건부 | 법인등록번호, 하이픈 없이 |
| biz_no | 숫자 10자리 | 조건부 | 사업자등록번호. 법인등록번호를 모를 때 사용 |
| index | 정수 1~20 | 선택 | 검색 결과 행 번호(1부터), 기본 1 |
| usage | view 또는 issue | 선택 | 열람(view)·발급(issue), 기본 view |
| idempotency_key | 문자열 최대 128자 | 선택 | 중복 결제 방지 키. 같은 키로 다시 호출하면 기존 작업의 PDF 를 받음 |

index 는 법인 등기 검색 결과의 행 번호를 접수에 넘기는 값입니다. 개인사업자 번호면 접수 단계에서 실패하며 과금되지 않는다고 문서가 설명합니다.

![법인 등기 열람·발급 API 접수와 결과조회 비교](images/g-registry-corporate-jobs-async-refund/02.png)

*문서의 두 경로를 비용·응답·실패 처리 기준으로 비교했습니다.*

## 접수 후 결과조회 흐름

문서가 설명하는 상태는 waiting 에서 completed(성공) 또는 failed(실패)로 가는 두 갈래뿐이고 진행률은 없습니다. 흐름은 다음과 같습니다.

1. 접수 요청을 보내면 열람 1,300P 또는 발급 1,700P 가 즉시 차감되고, data.job_id 와 data.status "waiting" 이 옵니다. 접수하면 취소 없이 바로 처리됩니다.
2. job_id 로 결과 조회를 호출합니다. 아직 처리 중이면 status "waiting" 과 예상 대기 시간(초)이 오고 과금하지 않습니다.
3. 완료되면 PDF 가 application/pdf 로 응답합니다. 최초 1회는 0P 이고 2회부터 30P 입니다.
4. format 을 json 으로 보내면 data.structured 에 등기 항목(등기번호·등록번호·상호·본점·공고방법·발행주식·자본금·목적·임원 등)이 구조화되어 옵니다. 항목을 읽지 못하면 data.structured 가 null 이고 data.structured_reason 으로 이유를 알려 줍니다. 과금은 형식과 무관하게 같습니다.

format 을 생략하면 pdf(application/pdf 원본)입니다. 예상 대기 시간 필드의 정확한 이름과 권장 조회 간격은 문서에 적혀 있지 않습니다.

## 호출 예시와 폴링 코드

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY 자리표시이고 법인등록번호는 문서 예시의 가상 값입니다. 먼저 접수 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/registry_corporate_jobs' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'corp_reg_no=1100000000001' \
  --form-string 'usage=view' \
  --form-string 'idempotency_key=corp-20261130-0001' \
  --dump-header response.headers --output result.bin
```

응답 본문은 헤더의 Content-Type 을 확인한 뒤 사용하라고 문서가 안내합니다. 다음은 job_id 로 결과를 받는 Python 예시이며, 대기 간격 30초와 최대 횟수는 이 글이 임의로 정한 값입니다.

```python
import os, time
import requests

KEY = os.environ["APICK_API_KEY"]
HEAD = {"Authorization": "Bearer " + KEY}

def submit(corp_reg_no, key):
    res = requests.post(
        "https://apick.app/rest/registry_corporate_jobs",
        headers=HEAD,
        files={"corp_reg_no": (None, corp_reg_no), "usage": (None, "view"),
               "idempotency_key": (None, key)},
        timeout=60,
    )
    return res.json()["data"]["job_id"]      # 접수 직후 1,300P 차감

def fetch(job_id, path):
    for _ in range(20):                      # 횟수는 이 글의 가정
        res = requests.post(
            "https://apick.app/rest/registry_jobs/%s/download" % job_id,
            headers=HEAD, timeout=60)
        if res.headers.get("Content-Type", "").startswith("application/pdf"):
            open(path, "wb").write(res.content)   # 최초 1회 0P
            return True
        status = res.json().get("data", {}).get("status")
        if status == "failed":
            return False                          # 이 호출에서 환급 처리(24시간 이내)
        time.sleep(30)                            # waiting, 과금 없음
    return False

job = submit("1100000000001", "corp-20261130-0001")
print(fetch(job, "registry.pdf"))
```

## 실패와 환급, 중복 방지

접수 때 차감한 금액은 발급이 실패하면 같은 job_id 로 결과 조회를 호출할 때 환급됩니다. 문서가 밝힌 조건은 접수 후 24시간 이내입니다. 따라서 failed 를 의심한 job 은 방치하지 말고 24시간 안에 결과 조회를 한 번 호출해 환급 처리가 일어나게 해야 합니다. 문서는 실패한 건만 모아 다시 보내면 된다고 안내합니다.

같은 요청을 다시 보내도 idempotency_key 가 같으면 한 번만 발급·과금합니다. 응답을 못 받았을 때 새 키로 다시 접수하면 이중 결제가 될 수 있으므로, 논리 작업 하나에 키 하나를 정해 두세요. 예를 들면 법인등록번호와 날짜, 목적을 조합한 문자열을 키로 쓰는 방식이 있고, 이는 이 글의 제안입니다. 한 계정이 동시에 처리하는 요청 수에는 상한이 있어서 429 를 받으면 잠시 쉬었다가 다시 보내라고 문서가 안내하며, 상한 숫자는 적혀 있지 않습니다.

![법인 등기 열람·발급 API 지원 API 요약, 법인 등기사항증명서 API](images/g-registry-corporate-jobs-async-refund/03.png)

*스크롤한 화면에 지원 API 요약 표와 대량 발급, 환급, 429 안내 문장이 보입니다.*

## 요금 계산

접수 시 열람 1,300P 또는 발급 1,700P 가 즉시 차감되고, 결과 조회는 최초 1회 0P, 2회부터 30P 입니다. 대상 확인용 법인 등기 검색은 건당 40P 로 문서에 별도 표시되어 있습니다. 아래는 가정을 둔 계산입니다.

| 상황(기획 예시) | 구성 | 문서 단가 기준 포인트 |
|---|---|---|
| 거래처 20곳 열람 | 검색 20 × 40P + 열람 20 × 1,300P | 26,800P |
| 거래처 20곳 발급 | 검색 20 × 40P + 발급 20 × 1,700P | 34,800P |
| 받은 PDF 20건을 한 번씩 다시 내려받기 | 재다운로드 20 × 30P | 600P |
| 실패한 1건 | 접수 차감 후 결과 조회 시 환급 | 환급 후 차감 없음 |

열람과 발급이 어떻게 다른 문서인지(열람용 PDF 와 발급용 PDF 의 법적 용도 차이)는 문서에 적혀 있지 않습니다. 용도가 중요한 업무라면 제출처의 요건을 먼저 확인하세요.

![법인 등기 열람·발급 API 접수 결과조회 처리 순서](images/g-registry-corporate-jobs-async-refund/04.png)

*검색부터 PDF 저장, 실패 환급까지의 순서를 정리한 도해입니다.*

## 오류와 주의사항

입력 오류나 대상 자료 없음은 data.error 와 data.success 0 으로 오고 api.cost 가 0 입니다. 400 은 값을 고쳐 다시 보내고, 408·424 는 잠시 후 한 번 다시 시도하되 같은 입력으로 짧은 간격의 자동 반복은 하지 말라는 것이 문서의 공통 안내입니다. 인증키 오류(401), 허용되지 않은 IP(401), 포인트 부족(HTTP 200 이지만 result.error 가 있으면 실패), 무료 포인트 사용 불가 문구는 공통 오류로 적혀 있습니다.

법인 등기사항증명서에는 임원의 성명 같은 개인과 연결되는 정보가 들어 있을 수 있습니다. 받은 PDF 의 보관 위치와 열람 권한, 보관 기간을 정하고, 목적 범위를 넘는 공유는 피하세요. 관련 법령 확인이 필요하면 전문가에게 문의하세요. 인증키는 서버 환경변수에 두고 브라우저·앱에 넣지 말라고 문서가 안내합니다.

## 문서에서 확인되지 않는 부분과 어긋나는 값

- 첫 번째 경로의 응답 영역에는 "파일 직접 응답 application/octet-stream" 이라고 표시되고, 본문 설명은 접수 응답이 job_id 와 status 를 담은 JSON 이라고 합니다. 접수 응답은 Content-Type 을 먼저 확인하는 코드가 안전합니다.
- 두 번째 경로의 파라미터 표에는 corp_reg_no, biz_no, index, usage, include_cancelled, idempotency_key 가 적혀 있고, 설명 본문은 format 을 본문에 보내라고 합니다. 결과 조회에 실제로 필요한 입력은 job_id 경로 값과 format 뿐인지, 표의 항목이 어떤 의미인지 문서만으로 확정하기 어렵습니다. include_cancelled 는 말소사항 포함 여부(기본 true)로 적혀 있습니다.
- 결과 조회 응답 예시는 오류 JSON 한 가지만 실려 있어 waiting 응답의 정확한 필드 이름은 확인할 수 없습니다.
- 처리 소요 시간, 동시 처리 상한, PDF 보관 기간, 재다운로드 가능 기한은 문서에 적혀 있지 않습니다.

![법인 등기 열람·발급 API 열람 1,300P 발급 1,700P 정리](images/g-registry-corporate-jobs-async-refund/05.png)

*접수 시 차감되는 포인트와 재다운로드 요금을 숫자 카드로 정리했습니다.*

## 법인 등기 열람·발급 활용 장면(기획 예시)

실제 고객 사례가 아니라 문서의 사용처를 바탕으로 한 기획 예시입니다.

- 거래처 심사: 법인 등기 검색으로 대상을 확인한 뒤 열람을 접수하고, 완료되면 PDF 를 심사 서류함에 저장합니다.
- 금융 서류 확보: format 을 json 으로 받아 상호·본점·자본금을 구조화 필드로 심사 화면에 채웁니다. 읽지 못하면 PDF 로 수기 확인합니다.
- 일괄 처리: 대상 목록을 돌며 접수하고, 실패한 job 만 모아 24시간 안에 결과 조회로 환급 처리한 뒤 다시 접수합니다.

## 자주 묻는 질문

**Q. 접수하자마자 포인트가 나가나요?**
A. 그렇습니다. 열람 1,300P 또는 발급 1,700P 가 접수 직후 즉시 차감됩니다. 실패하면 같은 job_id 의 결과 조회 때 환급되고 조건은 접수 후 24시간 이내입니다.

**Q. 같은 요청을 두 번 보내면 두 번 결제되나요?**
A. idempotency_key 가 같으면 한 번만 발급·과금하고 기존 작업을 돌려줍니다.

**Q. PDF 를 다시 내려받으면 요금이 나가나요?**
A. 결과 조회는 최초 1회 0P 이고 2회부터 30P 입니다. 처리 중 waiting 응답은 과금하지 않습니다.

**Q. 개인사업자도 되나요?**
A. 개인사업자 번호는 접수 단계에서 실패하며 과금되지 않는다고 문서가 설명합니다. 개인사업자는 법인 등기 대상이 아닙니다.

## 마무리와 공식 문서 링크

법인 등기 열람·발급 API는 접수 직후 차감, job_id 보관, 결과조회, 24시간 환급 조건, idempotency_key 를 한 묶음으로 설계해야 안전합니다. 위 내용은 2026-11-30 공개 화면 기준이므로 연동 전에 [법인 등기 열람·발급 개발가이드](https://apick.app/dev_guide/registry_corporate_jobs)에서 단가와 파라미터를 다시 확인하세요. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

#에이픽 #apick #법인등기열람발급API #법인등기사항증명서 #결과조회 #중복결제방지 #등기PDF #개발가이드
