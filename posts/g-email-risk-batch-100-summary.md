---
id: apick-20261130-g-email-risk-batch-100-summary
title: 이메일 위험도 일괄 검사 API, 100건 목록을 한 번에 분류 #에이픽 #이메일위험도일괄검사API #이메일대량검증
labels: [이메일 위험도 일괄 검사 API, 이메일 대량 검증, 이메일 목록 정리, 에이픽, 이메일 목록 정리 API, 일회용 이메일 걸러내기, 이메일 risk 등급, 구독자 목록 정리, 이메일 100건 일괄 검사, apick]
status: ready
---
이벤트 신청이나 구독자 정리로 이메일 주소가 수백 건 쌓였을 때 한 건씩 검사하면 호출 수도, 대기 시간도 늘어납니다. 이메일 위험도 일괄 검사 API는 주소 목록을 한 번에 100건까지 받아 건별로 형식, 일회용 메일, 무료 메일, 공용 주소 여부와 위험 등급을 돌려주고, 전체 집계(summary)까지 함께 줍니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 것으로, 100건 입력 규칙, risk 등급과 summary 읽기, 100건을 넘는 목록의 분할 방법, 과금 단위가 모호한 부분을 중심으로 설명합니다.

![이메일 위험도 일괄 검사 API 개발가이드 첫 화면, 에이픽 apick](images/g-email-risk-batch-100-summary/01.png)

*개발가이드 첫 화면에 이메일 위험도 일괄 검사 API 소개와 POST 주소, 기본 단가 20P가 보입니다.*

## 이메일 위험도 일괄 검사 API 개요

문서의 소개는 "이메일 주소를 한 번에 100건까지 받아 형식·일회용 메일·무료 메일·공용 주소 여부와 위험 등급을 돌려줍니다"입니다. 문서가 꼽는 쓰임새는 회원 가입 주소 검증, 메일 발송 전 목록 정비, 리드 품질 점검이고, 효과로 대량 검사를 한 번에, 가짜·오타 주소의 조기 차단, 가입 처리 지연 감소를 듭니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/email_risk_batch |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 20P, 건당 표기(과금 단위는 아래에서 따로 설명) |
| 실패한 요청 | 요금 차감 없음 |

## emails 파라미터 입력 규칙

요청 파라미터는 emails 하나이고 필수입니다. 이메일 주소를 줄바꿈 또는 쉼표로 구분해 최대 100건까지 한 필드에 담아 보냅니다. 문서의 예시는 쉼표로 이은 형태입니다.

| 항목 | 문서의 설명 |
|---|---|
| 필드 이름 | emails (string, 필수) |
| 구분자 | 줄바꿈 또는 쉼표 |
| 최대 건수 | 한 번에 100건 |
| 비었을 때 | 400, 이메일 목록이 필요합니다. |
| 100건 초과 | 400, 이메일은 한 번에 100건까지 검사할 수 있습니다. 나눠서 호출 |

배열이나 여러 필드가 아니라 문자열 하나라는 점에 주의하세요. 중복 주소를 문서가 자동으로 합쳐 주는지는 적혀 있지 않으므로, 보내기 전에 소문자로 맞추고 중복을 제거하는 처리는 호출하는 쪽에서 하는 편이 호출 낭비를 막습니다. 이 처리는 이 글의 제안입니다.

## 응답 구조 data.items 와 data.summary

문서의 예시는 주소 세 건(user@gmail.com, temp@mailinator.com, admin@example.com)을 보낸 결과입니다.

| 주소 | valid_syntax | disposable | free | role_account | risk |
|---|---|---|---|---|---|
| user@gmail.com | true | false | true | false | medium |
| temp@mailinator.com | true | true | false | false | high |
| admin@example.com | true | false | false | true | medium |

항목 필드는 email, valid_syntax(형식 통과), domain, disposable(일회용 도메인), free(무료 메일 도메인), role_account(공용 주소), risk(위험 등급)입니다. 집계 data.summary 는 total, invalid, disposable, free, role_account 와 등급별 개수 high, medium, low 를 담습니다. 위 예시의 summary 는 total 3, invalid 0, disposable 1, free 1, role_account 1, high 1, medium 2, low 0 이고, 항목을 직접 세어도 같은 값입니다. 단건 검사가 주는 도메인상태나 MX-IP 같은 필드는 이 API 응답 예시에 없습니다.

![이메일 위험도 일괄 검사 API와 단건 검사 비교](images/g-email-risk-batch-100-summary/02.png)

*문서에 적힌 두 이메일 검사 API 의 입력 규모와 응답 값을 비교했습니다.*

## risk 등급을 읽는 방법

문서가 알려 주는 쓰임은 두 가지입니다. 가입을 막을지 판단할 때는 risk 가 high 인 항목만 보면 되고, 무료 메일을 허용하는 서비스라면 medium 은 통과시키라고 합니다. 예시를 보면 일회용 도메인이 high, 무료 메일 한 건과 공용 주소 한 건이 medium 입니다. 다만 등급을 어떤 규칙으로 매기는지, low 는 어떤 조건인지는 문서에 적혀 있지 않습니다. 예시에는 low 가 0건입니다. 그러므로 등급을 맹신하지 말고, 정책이 분명한 부분(일회용 차단, 기업 전용이면 무료 메일 구분)은 disposable, free, role_account 필드를 직접 쓰는 편이 설명하기 쉽습니다.

| 서비스 성격(문서 예시) | 볼 필드 | 처리 |
|---|---|---|
| 이벤트 신청 목록에서 일회용·형식 오류 걸러내기 | risk, summary.disposable, summary.invalid | high 만 가입 차단, 걸러진 건수 기록 |
| 기업 고객만 받는 서비스 | items[].free | true 이면 기업 확인 절차 별도 안내 |
| 실제 수신 가능 여부까지 필요 | 이메일 유효성 검사(단건) | 한 건씩 호출 |

문서는 마지막 줄을 직접 안내합니다. 실제 수신 가능 여부까지 봐야 하면 [이메일 유효성 검사](https://apick.app/dev_guide/check_email_valid)로 한 건씩 확인하라는 것입니다. 일괄 검사는 분류용, 단건 검사는 도메인 수신 상태 확인용으로 역할이 나뉩니다.

![이메일 위험도 일괄 검사 API 제공 정보, 이메일 대량 검증 요청 예제](images/g-email-risk-batch-100-summary/03.png)

*스크롤한 화면에 제공 정보 안내와 요청과 응답 영역의 cURL 요청 예제가 보입니다.*

## 호출 예시와 100건 분할 코드

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY 자리표시이고 주소는 문서 예시 값입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/email_risk_batch' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'emails=user@gmail.com, temp@mailinator.com, admin@example.com'
```

목록이 100건을 넘을 때는 나눠서 호출해야 합니다. 아래 Python 예시는 정리, 중복 제거, 100건 분할, 결과 합치기를 보여 줍니다.

```python
import os
import requests

def check_batch(chunk):
    res = requests.post(
        "https://apick.app/rest/email_risk_batch",
        headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
        files={"emails": (None, ",".join(chunk))},
        timeout=30,
    )
    return res.json()

def run(addresses):
    cleaned = sorted({a.strip().lower() for a in addresses if a.strip()})
    results, spent = [], 0
    for i in range(0, len(cleaned), 100):      # 문서: 한 번에 100건까지
        body = check_batch(cleaned[i:i + 100])
        data = body.get("data", {})
        if data.get("error"):
            print("실패, 과금 없음:", data["error"])
            continue
        results += data["items"]
        spent += body["api"]["cost"]            # 정산은 api.cost 기준
    high = [r["email"] for r in results if r["risk"] == "high"]
    return high, spent
```

## 요금 20P 와 건당의 의미

문서는 기본 단가를 "20P · 건당"으로 표시하고, 예시 응답은 주소 세 건을 보냈는데 api.cost 가 20 입니다. 문서 어디에도 "주소 한 건당 20P"인지 "호출 한 번당 20P"인지 풀어 쓴 문장은 없습니다. 그래서 아래 표는 두 가지 해석을 나란히 둡니다. 확정이 아니라 비교용 계산입니다.

| 목록 크기 | 호출 횟수 | 호출당 20P 로 읽을 때 | 주소당 20P 로 읽을 때 |
|---|---|---|---|
| 100건 | 1회 | 20P | 2,000P |
| 1,000건 | 10회 | 200P | 20,000P |
| 5,000건 | 50회 | 1,000P | 100,000P |

두 해석의 차이가 100배라서, 대량 목록을 처리하기 전에 소량(예: 3건)으로 한 번 호출해 api.cost 를 확인하는 것이 좋습니다. 문서의 예시 응답에서는 3건에 20 이었다는 점이 참고가 됩니다. 입력 오류와 조회 실패는 data.error 로 오고 요금이 차감되지 않으며, 인증키 오류(401), 허용되지 않은 IP(401), 포인트 부족(HTTP 200 이지만 result.error 가 있으면 실패)는 문서의 공통 오류입니다.

![이메일 위험도 일괄 검사 API 100건 분할 처리 순서](images/g-email-risk-batch-100-summary/04.png)

*대량 목록을 100건씩 나눠 검사하고 결과를 모으는 순서입니다.*

## 주소 목록을 보낼 때의 주의

이메일 주소는 개인을 식별할 수 있는 정보일 수 있고, 구독자나 신청자 목록 전체를 외부 API 로 보내는 일이 됩니다. 목록을 모은 경로와 이용자 동의 범위, 개인정보 처리방침에 외부 처리가 반영되어 있는지 관련 법령과 내부 기준을 확인하세요. 메일 발송 전 목록 정비에 쓴다면 수신 동의와 수신거부 처리는 이 API 와 별개로 지켜야 하는 부분입니다. 이 글은 법률 자문이 아니며 판단이 필요하면 전문가에게 확인하세요. 문서도 인증키를 서버 환경변수에 두고 브라우저·앱에 넣지 말라고 안내합니다.

## 문서에서 확인되지 않는 부분과 어긋나는 값

- 과금 단위가 "건당"이라고만 적혀 있어 주소당인지 호출당인지 알 수 없고, 예시(3건, 20P)는 호출당에 가까워 보이지만 확정할 수 없습니다.
- 응답 필드 표에서 data.summary 설명이 "공고의 짧은 요약입니다. 본문 전체는 description_html 에서 확인하세요"로 적혀 있습니다. 다른 API 의 문구가 섞인 것으로 보이며, 이 글은 응답 예시의 구조를 따랐습니다.
- risk 등급 산정 규칙, low 의 조건, 처리 시간 제한은 문서에 적혀 있지 않습니다.
- 응답 필드 25개 중 15개와 안내 2개는 접힌 채 수집되어 이 글에 반영하지 못했습니다.
- 한 호출에서 일부 주소만 형식이 틀렸을 때 전체가 실패하는지, 해당 항목만 invalid 로 표시되는지는 오류표에 적혀 있지 않습니다. summary 에 invalid 항목이 있으므로 후자일 가능성이 있으나, 소량으로 확인하세요.

![이메일 위험도 일괄 검사 API 100건 한도와 단가 정리](images/g-email-risk-batch-100-summary/05.png)

*입력 한도와 위험 등급 수, 단가 표기를 숫자 카드로 정리했습니다.*

## 이메일 위험도 일괄 검사 활용 장면(기획 예시)

실제 고객 사례가 아니라 문서의 사용처를 바탕으로 한 기획 예시입니다.

- 이벤트 신청 정리: 응모 주소 목록을 100건씩 나눠 보내고, high 로 분류된 주소는 당첨 후보에서 빼며 summary 의 disposable·invalid 건수를 운영 기록에 남깁니다.
- 기업 고객 명단: free 가 true 인 주소를 따로 표시해 담당자가 회사 메일을 다시 요청하도록 안내합니다.
- 리드 품질 점검: role_account 가 true 인 info·admin 계열 주소를 별도 대기열로 보내 담당자 개인 주소를 보완합니다.

## 자주 묻는 질문

**Q. 한 번에 몇 건까지 보낼 수 있나요?**
A. 최대 100건입니다. 넘기면 400 오류(이메일은 한 번에 100건까지 검사할 수 있습니다.)이고 나눠서 호출하라고 안내합니다.

**Q. 주소는 어떻게 구분해서 보내나요?**
A. 줄바꿈 또는 쉼표로 구분해 emails 문자열 하나에 담습니다.

**Q. risk 가 medium 이면 막아야 하나요?**
A. 문서는 high 인 항목만 가입을 막으면 되고, 무료 메일을 허용하는 서비스라면 medium 은 통과시키라고 안내합니다.

**Q. 실제로 메일을 받을 수 있는 주소인지도 알 수 있나요?**
A. 이 API 는 형식·일회용·무료·공용 여부와 위험 등급을 줍니다. 문서는 실제 수신 가능 여부는 이메일 유효성 검사로 한 건씩 확인하라고 안내합니다.

## 마무리와 공식 문서 링크

이메일 위험도 일괄 검사 API는 100건 단위로 목록을 분류하고 summary 로 건수를 바로 얻는 데 강점이 있고, 과금 단위와 risk 산정 규칙은 소량 호출로 직접 확인해야 하는 부분입니다. 위 내용은 2026-11-30 공개 화면 기준이므로 연동 전에 [이메일 위험도 일괄 검사 개발가이드](https://apick.app/dev_guide/email_risk_batch)에서 단가와 필드를 다시 확인하세요. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

#에이픽 #apick #이메일위험도일괄검사API #이메일대량검증 #이메일목록정리 #일회용이메일 #risk등급 #개발가이드
