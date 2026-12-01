---
id: apick-20261130-g-corp-finance-api-type-scope
title: 기업 재무정보 API, 부채비율·ROE까지 type·scope로 받기 #에이픽 #기업재무정보API #재무제표API
labels: [기업 재무정보 API, 재무제표 API, 부채비율 조회, 법인 재무 조회, 에이픽, 부채비율 API, ROE ROA 조회 API, 법인등록번호 재무제표 조회, 연결 별도 재무제표, 요약재무제표 API]
status: ready
---
거래처의 재무제표를 찾아 엑셀에 옮기고 부채비율과 영업이익률을 손으로 계산하는 일은 거래처가 늘수록 부담이 됩니다. 에이픽의 기업 재무정보 API는 법인등록번호 13자리와 사업연도를 보내면 요약재무제표·재무상태표·손익계산서를 한 번에 받고, 부채비율·영업이익률·순이익률·ROA·ROE와 전년 대비 성장률까지 함께 계산해 돌려줍니다. 이 글은 요청의 type·scope 선택, 응답의 metrics 읽는 법, 사업연도 규칙과 오류 처리를 정리한 설명서입니다. 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리했고, 값은 문서에 적힌 그대로입니다.

![기업 재무정보 API 개발가이드 첫 화면, 법인등록번호와 요금 50P](images/g-corp-finance-api-type-scope/01.png)

*개발가이드 첫 화면에는 POST 주소, Bearer 인증, form-data 요청, 기본 단가 50P가 보입니다.*

## 기업 재무정보 API가 돌려주는 것

개발가이드의 설명은 "법인등록번호와 사업연도로 요약재무제표·재무상태표·손익계산서를 한 번에 받는다"입니다. 도입 효과로는 재무 분석 준비 시간 단축, 재무비율 계산 실수 제거, 거래처 부실 신호를 일찍 포착하는 것이 적혀 있습니다. 문서가 드는 사용처는 B2B 플랫폼의 거래처 신용 사전 점검, 투자사의 투자 후보 재무 스크리닝, 핀테크의 대출 심사 보조 데이터, 영업팀의 고객사 성장성 분석입니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 호출 | POST https://apick.app/rest/corp_finance |
| 인증·형식 | Bearer 키, form-data 요청, JSON 응답 |
| 기본 요금 | 50P, 성공한 조회 한 건당(type과 관계없이 동일) |
| 대상 | 법인등록번호가 있는 법인(개인사업자 제외) |
| 응답 시간 | 보통 10초 이내, 최대 30초(시간 제한 35초 이상 권장) |
| 갱신 | 재무정보는 하루 한 번 갱신 |

가장 먼저 짚을 점은 번호의 종류입니다. 법인등록번호는 사업자등록번호(10자리)와 다릅니다. 13자리 숫자이며 법인 등기사항증명서에서 확인할 수 있다고 문서가 설명합니다. 사업자등록번호를 넣으면 "법인등록번호(13자리)가 필요합니다"라는 400 오류가 납니다.

## 요청 파라미터 4개와 type·scope 선택

요청 파라미터는 4개이고 필수는 crno 하나입니다.

| 파라미터 | 필수 | 설명 | 예시 |
|---|---|---|---|
| crno | 필수 | 법인등록번호 13자리, 하이픈 없이 | 1100000000001 |
| bizYear | 선택 | 사업연도 YYYY, 생략하면 가장 최근 연도 | 2024 |
| type | 선택 | 조회 항목, 기본 all | all, summary, balance, income |
| scope | 선택 | 연결·별도 구분, 기본 all | all, consolidated, separate |

type과 scope는 영문 값 외에 한글·별칭도 허용값 표에 나옵니다. type은 전체·통합, 요약·요약재무제표, 재무상태표·대차대조표, 손익계산서·손익이 있고, scope는 전체, 연결·cfs, 별도·ofs가 있습니다. 두 값이 응답에 채워지는 목록을 이렇게 바꿉니다.

| type 값 | 채워지는 목록 |
|---|---|
| all(기본) | summary[]·balance[]·income[] 모두와 metrics |
| summary | summary[]와 metrics만 |
| balance | balance[]만(metrics는 null) |
| income | income[]만(metrics는 null) |

| scope 값 | 의미 |
|---|---|
| all(기본) | 연결·별도를 모두 돌려주며 행마다 scope로 구분 |
| consolidated | 종속회사를 합친 연결 재무제표만 |
| separate | 회사 단독의 별도(개별) 재무제표만 |

문서는 요금이 type과 관계없이 같고 응답 구조는 항상 같다고 적었습니다. 요청하지 않은 목록은 빈 배열로 옵니다. 이 설명에서 실무 판단이 나옵니다. 같은 사업연도에 요약과 계정과목을 모두 보고 싶다면 type=balance와 type=income을 따로 호출하는 것보다 type=all로 한 번만 호출하는 쪽이 호출 수 기준으로 유리합니다. 반대로 비율만 필요하면 type=summary로 받아 응답 크기를 줄일 수 있습니다.

![기업 재무정보 API type all summary balance income 비교](images/g-corp-finance-api-type-scope/02.png)

*type 값별로 채워지는 목록과 metrics 유무를 표로 비교했습니다.*

## 응답 구조: summary·balance·income·metrics

응답 필드는 55개로 표시되어 있고, 예시 응답 기준 data 아래 구성은 다음과 같습니다.

| 필드 | 담기는 내용 |
|---|---|
| data.company | crno, 실제 조회된 사업연도(bizYear), 통화(currency) |
| data.summary[] | scope, scopeName, baseDate, revenue, operatingProfit, profitBeforeTax, netIncome, totalAssets, totalLiabilities, totalEquity, capitalStock |
| data.balance[] | 재무상태표 계정과목. accountId, accountName, current, previous, previous2, quarter, quarterEnd |
| data.income[] | 손익계산서 계정과목. 필드 구성은 balance[]와 같음 |
| data.metrics | debtRatio, operatingMargin, netMargin, roa, roe, revenueGrowth, operatingProfitGrowth, netIncomeGrowth |
| data.count | summary[]·balance[]·income[] 행 수의 합 |

계정과목 행의 current·previous·previous2는 당기·전기·전전기 금액(원)입니다. 그래서 한 번의 호출로 3개년 비교가 가능합니다. 같은 계정은 accountId로 찾으라고 문서가 안내하지만, 예시의 accountId는 설명을 위한 가상 값이고 실제 응답에는 계정과목 표준 식별자가 온다고 밝혀 두었습니다.

![기업 재무정보 API 이용 전 확인과 요청 예제 화면](images/g-corp-finance-api-type-scope/03.png)

*스크롤한 화면에는 이용 전 확인 안내와 요청 경로, 요청 예제 영역이 보입니다.*

## 재무비율 metrics를 읽는 법

metrics는 요약재무제표를 바탕으로 계산된 비율과 성장률입니다. 문서가 정리한 규칙은 다음과 같습니다.

- 비율·성장률은 소수 둘째 자리까지 반올림한 백분율 숫자입니다. 55.56은 55.56%입니다.
- 계산할 수 없으면 null이므로 0으로 해석하지 말고 "값 없음"으로 보세요.
- debtRatio·operatingMargin·roe가 null이면 분모가 0 이하라 계산할 수 없다는 뜻입니다.
- revenueGrowth가 null이면 전년 자료가 없거나 전년 매출이 0 이하인 경우입니다.
- metrics.scope가 consolidated이면 연결, separate이면 별도 재무제표 기준 비율입니다.
- summary[]가 비어 있으면(type=balance·income) metrics는 null입니다.

문서에 계산식은 적혀 있지 않지만, 예시 응답의 숫자를 대입해 보면 어떤 값끼리 나누었는지 짐작할 수 있습니다. 아래 표는 예시 값(가상)으로 역산한 대응이며 공식 계산식이 아니라는 점을 감안해 읽으세요.

| metrics 값 | 예시 값 | 예시 숫자로 맞춰 본 비율 |
|---|---|---|
| debtRatio | 55.56 | 부채총계 150 ÷ 자본총계 270 |
| operatingMargin | 8.33 | 영업이익 25 ÷ 매출 300 |
| netMargin | 5.33 | 당기순이익 16 ÷ 매출 300 |
| roa | 3.81 | 당기순이익 16 ÷ 자산총계 420 |
| roe | 5.93 | 당기순이익 16 ÷ 자본총계 270 |
| operatingProfitGrowth | 13.64 | 영업이익 당기 25 ÷ 전기 22 − 1 |

(금액은 예시의 원 단위 값을 10억 원 단위로 줄여 쓴 비교용 숫자입니다.) 이렇게 대응이 맞아떨어지지만, 보고서에 인용할 때는 "에이픽 응답의 metrics 값"이라고 출처를 밝히고 필요하면 원 금액으로 직접 재계산해 확인하세요.

![기업 재무정보 API 재무비율 metrics 읽는 규칙 도해](images/g-corp-finance-api-type-scope/04.png)

*백분율 단위, null 해석, 연결·별도 기준, type 에 따른 null을 네 칸으로 정리했습니다.*

## 사업연도 규칙과 연결·별도 선택

사업연도(bizYear)에 대해 문서가 알려 주는 규칙은 다음과 같습니다.

1. 생략하면 조회 가능한 가장 최근 연도를 자동으로 고릅니다. 실제로 조회된 연도는 data.company.bizYear에서 확인합니다. 화면에는 "2024 사업연도 기준"처럼 함께 보여 주라고 권합니다.
2. 4자리(YYYY)여야 하며 1900년부터 내년 사이의 값이어야 합니다.
3. 사업연도 종료 직후에는 아직 값이 없을 수 있으니, 그해가 비면 직전 연도로 다시 조회합니다.
4. 해당 연도 자료가 없으면 424와 함께 "다른 사업연도로 요청해 주세요"가 옵니다. 재무정보를 공개하지 않는 소규모 법인도 이 응답이 옵니다.

연결과 별도의 선택에서는 한 가지 함정이 있습니다. 연결 재무제표가 없는 회사에 scope=consolidated로 조회하면 결과가 없어 실패합니다. 연결 여부를 모를 때는 scope=all로 조회하고, 행의 scope로 나누라고 문서가 안내합니다.

![기업 재무정보 API 법인등록번호로 재무제표 조회하는 순서](images/g-corp-finance-api-type-scope/05.png)

*법인등록번호 확인부터 응답 해석까지 다섯 단계로 나눈 도해입니다.*

## 호출 예시: curl과 Python

문서의 사용 예시 3은 별도 재무제표의 손익계산서를 계정과목 단위로 3개년 비교하는 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/corp_finance' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'crno=1100000000001' \
  --form-string 'bizYear=2024' \
  --form-string 'type=income' \
  --form-string 'scope=separate'
```

아래 Python 코드는 문서의 파라미터로 만든 기획 예시입니다. 연도를 비우고 type=summary로 요청해, 실제 조회된 사업연도와 비율을 출력하되 null을 0으로 바꾸지 않습니다.

```python
import os
import requests

url = "https://apick.app/rest/corp_finance"
headers = {"Authorization": "Bearer " + os.environ["APICK_API_KEY"]}
fields = {"crno": "1100000000001", "type": "summary"}
files = {k: (None, v) for k, v in fields.items()}

res = requests.post(url, headers=headers, files=files, timeout=40)
body = res.json()
data = body.get("data", {})
if data.get("error"):
    print("실패:", data["error"], "과금", body["api"]["cost"])
else:
    year = data["company"]["bizYear"]
    m = data["metrics"] or {}
    for key in ("debtRatio", "operatingMargin", "roe"):
        v = m.get(key)
        print(year, key, "값 없음" if v is None else f"{v}%")
```

crno 값은 문서 예시의 가상 번호이며, 실제 호출에서는 확인된 법인등록번호를 씁니다. 시간 제한은 문서 권고(35초 이상)에 맞춰 40초로 잡았습니다.

## 요금·오류·주의사항

성공한 조회 한 건당 50P가 차감됩니다. 조회 결과가 없거나 입력이 잘못되면 data.error가 오고 api.cost는 0입니다. 오류 표는 다음과 같습니다.

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 법인등록번호 형식 오류 | 400 | 법인등록번호(13자리)가 필요합니다. | 숫자 13자리, 사업자번호 10자리를 넣지 않았는지 확인 |
| 사업연도 형식 오류 | 400 | 사업연도는 4자리(YYYY)입니다. | 4자리 연도로 보내거나 생략 |
| type 값 오류 | 400 | 조회 항목(type)이 잘못됐습니다. | all·summary·balance·income 중 하나 |
| scope 값 오류 | 400 | 연결·별도 구분(scope)이 잘못됐습니다. | all·consolidated·separate 중 하나 |
| 입력값이 문자열이 아님 | 400 | 조회 조건이 올바르지 않습니다. | 같은 이름 반복·배열·객체 금지 |
| 해당 연도 자료 없음 | 424 | 다른 사업연도로 요청해 주세요. | 직전 사업연도로 재조회 |
| 일시적 조회 실패 | 424 | 기업 재무정보를 가져오지 못했습니다. | 잠시 후 같은 요청 재전송 |

인증·포인트 오류는 다른 에이픽 API와 같은 표를 씁니다. 유효하지 않은 API키·허용되지 않은 IP주소·비활성화된 계정은 401이고, 포인트 부족은 HTTP 200으로 오면서 result.error가 있을 수 있으니 HTTP 200이어도 result.error가 있으면 실패로 봅니다. 최소 1회 결제 후 충전 포인트로 이용할 수 있고 무료 포인트는 제외됩니다. 408·424는 잠시 후 한 번만 다시 시도하고 짧은 간격의 자동 반복은 하지 마세요.

문서에서 확인되지 않아 단정하지 않는 부분도 있습니다.

- 재무 데이터의 원천 기관과 공시 시점의 정확한 지연은 적혀 있지 않습니다. "하루 한 번 갱신"만 확인됩니다.
- 계정과목의 전체 목록과 accountId 값 체계는 문서에 없습니다.
- 어떤 유형의 법인까지 조회되는지는 "재무정보를 공개하지 않는 소규모 법인은 자료 없음 응답이 온다"는 설명 이상으로 적혀 있지 않습니다.

## 활용 장면(기획 예시)

아래는 문서의 사용처와 예시를 바탕으로 한 기획 예시이며, 실제 고객 사례가 아닙니다.

**장면 1. 신규 거래처 점검표.** 거래 시작 전 법인등록번호 하나로 type=summary를 호출해 부채비율, 영업이익률, ROE를 점검표 한 줄로 기록합니다. 값이 null인 항목은 "계산 불가"로 남겨 담당자가 원본을 확인하게 합니다.

**장면 2. 3개년 추세 표.** type=income, scope=separate로 호출하면 계정과목마다 당기·전기·전전기 금액이 한 번에 오므로, 호출 한 번으로 3개년 추세 표가 만들어집니다.

**장면 3. 최근 연도 자동 화면.** 결산 시점을 모르는 사용자 화면에서는 bizYear를 비워 호출하고, 화면 상단에 응답의 data.company.bizYear를 "OOOO 사업연도 기준"으로 표시합니다.

**장면 4. 연결 여부를 모를 때.** scope=all로 호출한 뒤 행의 scope별로 표를 나눕니다. 연결 여부를 모를 때는 scope=all로 조회하고 행의 scope로 나누라는 것이 문서의 안내입니다.

## 연동 시 확인할 점

- 인증키는 서버 환경변수에 두고 브라우저·앱에는 넣지 않습니다.
- 응답 시간 제한은 35초 이상으로 설정합니다.
- null 값은 0으로 바꾸지 않고 "값 없음"으로 표시합니다.
- 화면에는 실제 조회된 사업연도(data.company.bizYear)를 함께 보여 줍니다.
- 소규모 법인의 "자료 없음"은 오류가 아니라 정상 가능한 응답으로 처리합니다.
- 같은 법인·연도를 반복 조회하면 매번 비용이 드니 결과를 저장해 재사용합니다.

## 자주 묻는 질문

**Q. 기업 재무정보 API는 얼마인가요?**
A. 2026-11-30 공개 개발가이드 기준 기본 단가는 성공한 조회 한 건당 50P이며, type과 관계없이 같습니다. 입력 오류나 자료 없음 응답은 api.cost 0입니다.

**Q. 사업자등록번호로도 조회할 수 있나요?**
A. 아닙니다. 법인등록번호 13자리가 필요하고, 개인사업자는 조회 대상이 아닙니다. 사업자등록번호 10자리를 넣으면 400 오류가 납니다.

**Q. 연결과 별도 재무제표를 한 번에 받을 수 있나요?**
A. scope를 생략하거나 all로 보내면 둘 다 오고, 행마다 scope로 구분합니다. 연결 재무제표가 없는 회사는 consolidated로만 요청하면 실패하니 all을 쓰세요.

**Q. 최근 연도 자료가 비어 있으면 어떻게 하나요?**
A. 사업연도 종료 직후에는 값이 없을 수 있습니다. bizYear를 한 해 낮춰 다시 요청하세요. 해당 연도 자료가 없으면 424와 함께 다른 사업연도로 요청하라는 문구가 옵니다.

**Q. metrics의 비율로 거래처의 신용이나 투자 가치를 판단해도 되나요?**
A. 이 API는 재무 수치와 비율을 정리해 돌려줄 뿐 신용·투자 판단을 하지 않습니다. 이 글은 금융·법률·투자 판단을 대신하지 않으며, 심사와 투자 결정은 원본 공시와 전문가 검토를 거쳐야 합니다.

## 마무리와 공식 문서

기업 재무정보 API는 법인등록번호와 사업연도로 재무제표 세 종류와 재무비율을 한 번에 받는 구조입니다. type으로 필요한 목록만, scope로 연결·별도를 고르고, null은 0이 아니라 값 없음으로 다루는 것이 이 API를 쓸 때의 핵심입니다.

- 공식 개발가이드: [기업 재무정보 API](https://apick.app/dev_guide/corp_finance)
- 에이픽 서비스: [에이픽 바로가기](https://apick.app)
- 같이 보면 좋은 문서: [재무 건전성 분석 API](https://apick.app/dev_guide/dart_financials)

가격과 조건은 바뀔 수 있으니 이용 직전에 개발가이드의 요금 항목과 응답의 api.cost를 다시 확인하세요.

#에이픽 #기업재무정보API #재무제표API #부채비율조회 #법인등록번호조회 #연결별도재무제표 #요약재무제표 #apick
