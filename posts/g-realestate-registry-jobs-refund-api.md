---
id: apick-20261130-g-realestate-registry-jobs-refund-api
title: 부동산 등기 열람 발급 API, 접수 후 결과조회와 환급 규칙 #에이픽 #등기열람발급API #등기부등본PDF
labels: [부동산 등기 열람 발급 API, 등기부등본 PDF 발급, 부동산 API, 에이픽, 등기사항증명서 PDF 발급, 등기부등본 열람 API, 등기 발급 환급, idempotency_key 중복 결제 방지, registry_realestate_jobs, 등기 PDF 자동 저장]
status: ready
---
재개발 구역 소유자 확인, 공동주택 세대별 점검, 담보 물건의 권리 확인처럼 등기부등본을 수십 건씩 받아야 하는 업무에서는 한 건씩 열람하고 내려받는 과정이 병목이 됩니다. 에이픽의 부동산 등기 열람 발급 API는 검색 결과에서 고른 부동산의 등기사항증명서를 접수하고, 결과조회로 PDF를 내려받는 두 단계 구조입니다. 이 글은 접수 직후 차감되는 포인트, 실패했을 때의 환급 조건, 같은 키로 다시 보냈을 때의 동작을 중심으로 개발가이드를 정리합니다.

![부동산 등기 열람 발급 API 개발가이드 화면, 열람 1,300P 발급 1,700P](images/g-realestate-registry-jobs-refund-api/01.png)

*개발가이드 맨 위에 POST 주소와 열람·발급·재다운로드 요금이 보입니다.*

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출해 확인한 결과가 아니라 개발가이드에 적힌 내용과 문서 예시를 옮긴 것입니다. 부동산·등기 정보는 거래·투자 판단을 대신하지 않으며, 등기부 확인은 계약과 담보 판단에 필요한 자료 가운데 하나일 뿐입니다. 판단은 전문가와 함께 하세요.

## 부동산 등기 열람 발급 API 두 경로

| 순서 | 메서드·주소 | 역할 | 응답 |
|---|---|---|---|
| 1 | POST https://apick.app/rest/registry_realestate_jobs | 열람·발급 접수 | job_id와 status "waiting" (JSON) |
| 2 | POST https://apick.app/rest/registry_jobs/:job_id/download | 결과조회와 PDF 내려받기 | 완료되면 application/pdf, 대기 중이면 JSON |

인증은 Authorization: Bearer 키, 요청 형식은 multipart/form-data입니다. 앞 단계에는 부동산 등기 검색 API가 있습니다. 검색 API 문서는 등기부 발급이 세 단계라고 설명하는데, ① 주소나 14자리 고유번호로 대상 목록 검색, ② 고른 대상의 pin으로 접수, ③ 작업이 끝나면 PDF 내려받기입니다. 주소만으로 접수하면 입력 주소와 맞는 등기부 중 맨 위 대상이 발급되므로, 특정 건물·호실을 정확히 받으려면 pin 접수를 권한다고 합니다.

## 접수 요청 파라미터 8개

| 이름 | 필수 | 설명 |
|---|---|---|
| query | 조건부 | 검색에 쓴 주소 또는 고유번호. 최대 120자 |
| pin | 조건부 | 부동산고유번호 14자리(숫자). 특정 대상을 정확히 받을 때 권장 |
| index | 선택 | 주소(query) 접수 때 일치 결과 중 순번. 1~20, 기본 1 |
| usage | 선택 | view(열람), issue(발급), transfer-gov24, transfer-court. 기본 view |
| record_scope | 선택 | all(전부) 또는 part(일부). 기본 all |
| include_cancelled | 선택 | 말소사항 포함 여부. 기본 true |
| publish_resident_no | 선택 | 주민등록번호 공개 여부. 기본 false |
| idempotency_key | 선택 | 중복 결제 방지 키. 최대 128자 |

![부동산 등기 열람 발급 API 접수 결과조회 순서, 등기부등본 PDF](images/g-realestate-registry-jobs-refund-api/02.png)

*검색에서 PDF 수신까지 단계를 순서대로 정리했습니다.*

문서에는 공동담보(전세) 목록과 매매 목록이 모든 열람·발급에 항상 포함되므로 extras 항목을 따로 보내지 않아도 된다고 적혀 있습니다. usage 값 가운데 transfer-gov24와 transfer-court가 어떤 용도인지는 문서가 값 이름만 나열할 뿐 설명하지 않습니다.

## 접수 직후 차감과 환급 규칙

이 API에서 가장 먼저 이해할 점은 과금 시점입니다. 문서에 따르면 접수(대기열 등록) 직후 열람 1,300P 또는 발급 1,700P가 즉시 차감되고, 접수하면 취소 없이 바로 처리됩니다.

| 상황 | 포인트 |
|---|---|
| 열람 접수 | 1,300P 즉시 차감 |
| 발급 접수 | 1,700P 즉시 차감 |
| 결과조회(최초 PDF 수신) | 0P |
| 결과조회, 아직 처리 중(waiting) | 과금 없음 |
| 발급 실패 후 같은 job_id 결과조회 | 접수 때 차감한 금액 환급(접수 후 24시간 이내, 한 작업 한 번) |
| 재다운로드 | 30P |
| 잔액 부족(요청이 겹친 경우) | 접수 단계에서 차감하지 않고 실패 |

환급은 자동으로 일어나는 것이 아니라 실패한 작업의 job_id로 결과조회를 호출할 때 처리된다고 설명되어 있습니다. 그러므로 접수만 하고 결과조회를 호출하지 않는 코드는 환급 기회를 놓칠 수 있습니다. 24시간 이내라는 조건도 함께 기억해 두세요.

가정 계산을 해 보겠습니다. 문서 단가만 곱한 예시이며 실제 차감액은 응답의 api.cost로 확인하라는 안내가 있습니다. 검색 40P 뒤 열람 1,300P를 쓰면 한 물건에 1,340P이고, 발급은 40 + 1,700으로 1,740P입니다. 물건 50건을 열람으로 접수하면 접수 비용만 50 × 1,300 = 65,000P입니다.

## 접수 흐름과 job 상태

접수가 성공하면 job_id와 status "waiting"이 담긴 JSON이 오고, 이후 결과조회로 상태를 확인합니다. 문서는 상태가 waiting에서 completed(성공) 또는 failed(실패)로 가는 두 경로뿐이며 진행률은 없다고 설명합니다.

| 결과조회 응답 | 의미 |
|---|---|
| Content-Type: application/pdf (200) | 완료, 본문이 PDF |
| data.status "waiting"과 예상 대기 시간(초) | 처리 중, 과금 없음 |
| data.error·data.error_code | 실패, 접수 때 차감한 금액 환급 |

![부동산 등기 열람 발급 API 요청과 응답 두 경로 화면](images/g-realestate-registry-jobs-refund-api/03.png)

*스크롤한 화면에는 두 개의 POST 경로 목록과 curl 요청 예제가 보입니다.*

등기소 서버가 느려 요청이 30초를 넘기면 PDF 응답에는 X-Apick-Delay-Notice: 1과 X-Apick-Notice(URL 인코딩된 안내 문구) 헤더가, JSON 응답에는 api.delayed가 true와 api.notice가 함께 온다고 합니다. 에이픽 시스템이 아니라 등기소 자체의 지연이라는 안내이며 정상 응답입니다. 그러므로 지연 안내가 붙었다고 실패로 처리하지 마세요.

## idempotency_key로 중복 결제 막기

문서의 예시 2는 발급 접수에 idempotency_key를 넣습니다. 같은 키로 다시 보내면 다시 차감하지 않고 기존 작업을 돌려주며, 기존 작업의 PDF를 받는다고 설명합니다. 네트워크 오류로 응답을 받지 못했을 때 새 키로 다시 접수하면 이중 차감이 될 수 있으므로, 논리적으로 같은 주문에는 같은 키를 쓰는 편이 안전합니다. 문서의 예시 키는 order-20261021-0001 형태입니다. 주문 번호와 물건 pin을 묶어 키를 만드는 방식은 이 글의 제안이며 문서가 정한 규칙이 아닙니다.

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.

```bash
# 1) 접수: 고유번호로 발급 대상을 지정하고 키를 붙임
curl --fail-with-body --request POST 'https://apick.app/rest/registry_realestate_jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'pin=11010123001001' \
  --form-string 'usage=issue' \
  --form-string 'idempotency_key=order-20261021-0001' \
  --dump-header response.headers --output result.bin

# 2) 결과조회: 접수 응답의 job_id 사용
curl --fail-with-body --request POST "https://apick.app/rest/registry_jobs/${APICK_JOB_ID}/download" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'format=json'
```

```python
import os, time, requests

BASE = "https://apick.app/rest"
H = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}  # 예: YOUR_API_KEY

def submit(pin: str, key: str) -> str:
    form = {"pin": (None, pin), "usage": (None, "view"), "idempotency_key": (None, key)}
    r = requests.post(f"{BASE}/registry_realestate_jobs", headers=H, files=form, timeout=60)
    return r.json()["data"]["job_id"]

def fetch(job_id: str, tries: int = 10, wait: int = 10):
    for _ in range(tries):
        r = requests.post(f"{BASE}/registry_jobs/{job_id}/download", headers=H, timeout=60)
        if r.headers.get("Content-Type", "").startswith("application/pdf"):
            return r.content            # 완료
        data = r.json().get("data", {})
        if data.get("error_code"):       # 실패: 환급은 이 호출에서 처리된다고 문서에 설명됨
            raise RuntimeError(data["error_code"])
        time.sleep(wait)                 # waiting: 과금 없음
    return None
```

예제에서 대기 간격과 횟수는 임의로 정한 값입니다. 문서는 예상 대기 시간(초)을 알려 준다고만 하고 필드 이름은 수집본에 적혀 있지 않으니, 실제 응답을 확인해 간격을 정하세요. 접수 응답이 JSON인지 파일인지는 Content-Type으로 먼저 판별하라는 안내가 있습니다.

![부동산 등기 열람 발급 API 열람 1,300P 발급 1,700P 요금](images/g-realestate-registry-jobs-refund-api/04.png)

*요금과 환급 시간 조건을 큰 숫자 네 칸으로 정리했습니다.*

## 개인정보와 이용 조건

등기사항증명서에는 소유자와 권리관계가 담길 수 있어 개인정보에 해당하는 내용이 포함될 수 있습니다. 이 API는 목적에 맞는 범위에서, 해당 부동산 확인에 정당한 이용 목적이 있는 이용자의 요청에 한해 쓰는 것이 전제이며, 서비스 약관과 개인정보 처리방침, 관련 법령 확인이 필요합니다. 문서에서 눈여겨볼 항목은 publish_resident_no(주민등록번호 공개 여부)의 기본값이 false라는 점이고, 이 값을 true로 바꿀 이유가 없다면 기본값을 유지하는 편이 안전합니다. 받은 PDF를 오래 보관하거나 외부로 전달하는 기준은 서비스별 정책으로 정해야 하며, 이 글의 예시에는 가상의 고유번호 형식만 사용했습니다. 인증키는 서버 환경변수에만 두고 브라우저나 앱에 넣지 말라고 문서가 안내합니다.

## 오류와 주의 사항

| 항목 | 문서 내용 |
|---|---|
| 입력 오류 | data.error와 success 0, HTTP 400·404·408·424 중 하나. 과금 없음 |
| 400 | 값을 고친 뒤 다시 요청 |
| 408·424 | 잠시 후 한 번만 재시도, 짧은 간격의 자동 반복 금지 |
| REGISTRY_TOO_MANY_ACTIVE | 진행 중인 요청이 끝난 뒤 다시 요청 |
| 잔액 부족 | HTTP 200이어도 result.error가 있으면 실패, 충전 후 재요청 |
| 폼 오류 | FORM_DATA_INVALID, FORM_DATA_FIELD_CONFLICT, MULTIPART_LIMIT_OR_PARSE_ERROR |

기획 예시로 재개발 구역 소유자 확인 업무를 가정하면, 대상 목록을 검색 API로 먼저 만들고, 동시에 접수하는 건수를 제한한 뒤, 완료된 job부터 PDF를 저장하는 큐 구조가 자연스럽습니다. 동시 접수 한도는 문서에 숫자가 없지만 REGISTRY_TOO_MANY_ACTIVE가 존재하므로 한도가 있다고 이해하고 재시도 간격을 두는 편이 좋습니다.

## 문서에서 어긋나거나 적혀 있지 않은 부분

- 첫 경로의 응답 형식이 파일 직접 응답(application/octet-stream)으로 표시되는데, 사용 예시는 접수 응답을 JSON(job_id, waiting)으로 설명합니다. 문서가 시키는 대로 HTTP 상태와 Content-Type을 먼저 확인하세요.
- 결과조회 경로의 파라미터 표는 접수 경로와 같은 항목이 열 가지 반복되고, 예제에 나오는 format=json은 표에 없습니다.
- 결과조회의 응답 예시는 오류 예시뿐이고 성공은 PDF라는 설명만 있습니다. 재다운로드 30P가 정확히 어느 호출부터 적용되는지는 문서에 명시되어 있지 않습니다.
- 과금·환급을 참고하라는 문구가 있지만 해당 표는 수집본에서 확인되지 않아 환급 규칙은 본문 설명을 기준으로 정리했습니다.
- 접수 후 24시간이 지난 실패 작업의 처리 방법은 문서에 적혀 있지 않습니다.

## 자주 묻는 질문

**Q. 열람과 발급은 무엇이 다른가요?**
A. 문서는 usage가 view면 열람, issue면 발급이며 단가가 열람 1,300P, 발급 1,700P라고 설명합니다. 제출용 문서가 필요하면 issue로 요청한다는 예시가 있습니다.

**Q. 주소만으로 접수해도 되나요?**
A. 가능하지만 입력 주소와 맞는 등기부 중 맨 위 대상이 발급되므로, 특정 건물·호실은 검색 후 pin으로 접수하라고 안내합니다.

**Q. 접수한 뒤 취소할 수 있나요?**
A. 문서는 접수하면 취소 없이 바로 처리된다고 설명합니다. 발급이 실패한 경우에만 환급 규칙이 있습니다.

**Q. waiting 상태를 계속 조회하면 요금이 나가나요?**
A. 결과조회가 처리 중이면 waiting과 예상 대기 시간을 알려 주며 과금하지 않는다고 합니다.

**Q. 무료 포인트로 쓸 수 있나요?**
A. 최소 1회 결제 후 충전 포인트로 이용하며 무료 포인트는 제외된다고 문서에 적혀 있습니다.

## 정리와 공식 문서

접수 직후 차감, 결과조회에서의 환급, 같은 키의 재전송이라는 세 가지만 구현하면 등기 접수 흐름의 비용 사고를 줄일 수 있습니다. 원문은 [부동산 등기 열람·발급 개발가이드](https://apick.app/dev_guide/registry_realestate_jobs)에서 확인하고, 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 조건은 2026-11-30 공개 문서 기준입니다.

![부동산 등기 열람 발급 API usage 값 비교, view issue 단가](images/g-realestate-registry-jobs-refund-api/05.png)

*usage 허용값 네 가지와 문서에 적힌 금액을 표로 비교했습니다.*

#에이픽 #apick #부동산등기열람발급API #등기사항증명서 #등기부등본PDF #중복결제방지 #환급규칙 #개발가이드
