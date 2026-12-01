---
id: apick-20261130-g-rtms-trade-summary-anomalies-api
title: 매매 시장 분석 API, 중위가·시세 이탈 거래 집계 읽는 법 #에이픽 #매매시장분석API #중위가
labels: [매매 시장 분석 API, 아파트 매매 실거래 분석, 부동산 API, 에이픽, ㎡당 중위가 계산, 시세 이탈 거래 탐지, 직거래 해제 비중, rtms_trade, 단지별 시세 비교 API, apick]
status: ready
---
실거래 자료를 내려받아 엑셀로 단지와 면적별로 나누던 시세 분석을 서비스 안에 넣고 싶은 프롭테크 기획자, 고객용 시세 리포트를 만드는 중개사무소 담당자, 지역 비교 화면을 설계하는 투자 분석 서비스 개발자는 거래 원문 목록보다 집계된 값이 먼저 필요합니다. 에이픽의 매매 시장 분석 API는 지역코드와 계약년월로 한 달 치 매매 실거래를 모아 ㎡당 중위가와 평균가, 분포, 단지별 시세, 직거래·해제 비중, 시세에서 크게 벗어난 거래를 돌려줍니다. 이 글은 응답의 다섯 묶음을 어떻게 읽고, 페이지 범위와 과금을 어떻게 계산하는지를 개발가이드 기준으로 정리합니다.

![매매 시장 분석 API 개발가이드 화면, POST 주소와 단가 50P](images/g-rtms-trade-summary-anomalies-api/01.png)

*개발가이드 맨 위에 POST 주소와 인증·요청 형식·요금 칸이 보입니다.*

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 개발가이드의 설명과 가상 예시값만 옮겼습니다. 부동산·등기 정보는 거래·투자 판단을 대신하지 않으며, 중위가와 이탈 거래 표시는 참고 지표일 뿐 적정 가격을 단정하지 않습니다. 판단은 전문가와 함께 하세요.

## 매매 시장 분석 API 호출 규격

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/rtms_trade |
| 인증 | Authorization: Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON |
| 기본 단가 | 50P, 성공한 조회 한 건당 (신고가 없는 달이라 0건이어도 동일) |
| 권장 요청 시간 제한 | 30초 이상 (응답은 보통 수 초) |

호출 한 번이 한 지역, 한 달, 한 부동산 유형의 분석입니다. 문서는 거래 원문 목록 대신 시세 판단에 바로 쓸 수 있는 집계를 돌려준다고 설명합니다.

## 요청 파라미터

| 이름 | 필수 | 형식·허용값 | 설명 |
|---|---|---|---|
| lawdCd | 필수 | 숫자 5자리 | 지역코드. 10자리 법정동코드의 앞 5자리. 예: 서울 종로구 11110 |
| dealYmd | 필수 | 숫자 6자리 YYYYMM | 계약년월 |
| propertyType | 선택 | apt, rh, sh, offi | 부동산 유형. 기본 apt |
| pageNo | 선택 | 정수 | 페이지 번호. 기본 1 |
| numOfRows | 선택 | 정수 | 페이지당 결과 수. 기본 10, 최대 1000 |

| propertyType | 의미 | 묶는 기준 |
|---|---|---|
| apt (아파트, apartment) | 아파트(기본) | 단지명 |
| rh (연립다세대, 연립, 다세대, rowhouse) | 연립·다세대 | 단지명 |
| sh (단독다가구, 단독, 다가구) | 단독·다가구 | 법정동(읍·면·동) 이름 |
| offi (오피스텔, officetel) | 오피스텔 | 단지명 |

![매매 시장 분석 API propertyType 값, apt rh sh offi 비교](images/g-rtms-trade-summary-anomalies-api/02.png)

*propertyType 허용값과 거래를 묶는 기준을 표로 비교했습니다.*

lawdCd는 주소 검색 결과의 법정동코드에서 앞 5자리를 잘라 쓰라고 문서가 안내하며, 10자리를 그대로 넣으면 오류가 납니다. 단독·다가구는 단지명이 없어 법정동 이름으로 묶는다고 합니다.

## 페이지 범위와 과금 계산

가장 중요한 주의점은 분석이 요청한 페이지의 거래만 대상으로 한다는 것입니다. 기본 numOfRows가 10이므로 아무 값도 넣지 않으면 열 건으로 분석합니다. 한 달 전체 시세를 보려면 numOfRows를 1000까지 올리고, data.summary.total이 numOfRows와 같으면 다음 pageNo도 조회하라고 문서가 안내합니다. 페이지마다 따로 과금됩니다.

| 상황 | 호출 수 | 차감(문서 단가 50P 기준 가정) |
|---|---|---|
| 한 달 거래 1,000건 이하 | 1 | 50P |
| 한 달 거래 2,300건 | 3 (1,000 + 1,000 + 300) | 150P |
| 같은 지역·유형 6개월 추세 | 6 | 300P |
| 신고 없는 달(0건) | 1 | 50P |

위 호출 수와 차감은 문서의 단가와 규칙을 가정 거래량에 적용한 계산입니다. 실제 차감은 응답의 api.cost로 확인하세요. 페이지를 나눠 받을 때 각 페이지가 따로 분석되므로 페이지별 중위값을 평균하면 전체 중위값과 달라질 수 있습니다. 이 점은 문서의 설명에서 이끌어 낸 주의이며 문서가 직접 쓴 문장은 아닙니다.

## 응답의 다섯 묶음 읽는 법

| 묶음 | 내용 |
|---|---|
| data.summary | total, complex_count, median_amount, median_price_per_sqm, avg_price_per_sqm, direct_deal_share_pct, canceled_count, median_area, median_build_year |
| data.distribution | by_complex, by_area_band, by_amount_band, by_floor 각각 count와 share_pct |
| data.complexes | 거래 수가 많은 순서로 최대 20개 단지의 시세 요약 |
| data.anomalies | 확인이 필요한 거래 최대 20건 (해제, 직거래, 같은 단지 ㎡당 중앙값에서 40% 이상 벗어난 거래) |
| data.insights | 집계에서 뽑은 한국어 요약 문장 |

금액은 모두 원 단위, 면적은 전용면적 ㎡입니다. 숫자 필드의 null은 계산할 값이 없다는 뜻이므로 0으로 해석하지 말라고 문서가 안내합니다.

문서의 가상 예시값으로 읽는 연습을 해 보겠습니다. summary의 median_price_per_sqm이 13,160,249원이면 insights의 문장처럼 ㎡당 중위가 1316만원이 됩니다. complexes의 가나아파트 median_price_per_sqm 13,887,254원에 전용면적 84㎡를 곱하면 1,166,529,336원으로, 문서가 안내하는 방식대로 단지 시세를 어림한 값입니다. 지역 중위가와 비교하면 가나아파트는 약 5.5% 높습니다(가상 값 계산).

anomalies의 가상 행은 금액 650,000,000원, 전용 84.97㎡, price_per_sqm 7,649,759원, reasons가 "직거래"와 "단지 중위가 대비 -45%"입니다. 650,000,000을 84.97로 나누면 7,649,759 정도로 일치하고, 단지 중위가 13,887,254에 비해 약 45% 낮아 이탈 사유와 맞습니다. 이런 행은 오류가 아니라 추가 확인 대상으로 표시된 거래입니다.

![매매 시장 분석 API 응답 묶음, summary distribution anomalies](images/g-rtms-trade-summary-anomalies-api/03.png)

*응답에서 읽는 네 묶음을 카드로 정리했습니다.*

## 해제 거래와 직거래 해석

문서는 해제된 거래도 통계에 포함된다고 설명합니다. 해제 건을 뺀 시세가 필요하면 canceled_count와 anomalies를 함께 확인하라고 합니다. 다만 anomalies는 최대 20건이므로 해제 건이 많은 달에는 목록만으로 모두 빼기 어려울 수 있습니다. 이 한계에 대한 별도 안내는 문서에 없습니다. 직거래 비중은 direct_deal_share_pct(예시 25), 해제 건수는 canceled_count(예시 1)로 지역 전체의 비중을 같이 봅니다.

실거래는 계약 후 신고 기한 안에 차례로 반영되고 해제·정정 신고도 뒤늦게 들어오므로 최근 한두 달은 건수가 적거나 값이 바뀔 수 있다고 합니다. 기획 예시로 중개사무소 시세 리포트를 만든다면 지난달 값에는 잠정치 표시를 붙이는 편이 안전합니다.

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/rtms_trade' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'lawdCd=11110' \
  --form-string 'dealYmd=202607' \
  --form-string 'propertyType=apt' \
  --form-string 'numOfRows=1000'
```

```python
import os, requests

API = "https://apick.app/rest/rtms_trade"
H = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}  # 예: YOUR_API_KEY

def month_report(lawd: str, ym: str, ptype: str = "apt") -> dict:
    form = {"lawdCd": (None, lawd), "dealYmd": (None, ym),
            "propertyType": (None, ptype), "numOfRows": (None, "1000")}
    body = requests.post(API, headers=H, files=form, timeout=35).json()
    data = body.get("data", {})
    if data.get("error"):
        raise ValueError(data["error"])        # 400·424 등, 과금 없음
    s = data.get("summary", {})
    full = s.get("total") == 1000              # 가득 찼으면 다음 pageNo 도 조회 필요
    return {"median_sqm": s.get("median_price_per_sqm"), "total": s.get("total"),
            "need_next_page": full, "insights": data.get("insights", [])}
```

여러 달의 추세는 같은 lawdCd·propertyType로 dealYmd만 바꿔 달마다 조회하고 summary.median_price_per_sqm을 이어 붙이라고 문서가 안내합니다. 위 코드의 시간 제한과 판단 로직은 이 글의 예시입니다.

## 오류와 복구

| 상황 | HTTP | data.error | 과금 |
|---|---|---|---|
| propertyType 값 오류 | 400 | 부동산 유형이 잘못됐습니다. | 없음 |
| lawdCd 누락·형식 오류 | 400 | 지역코드(법정동코드 앞 5자리)가 필요합니다. | 없음 |
| dealYmd 누락·자릿수 오류 | 400 | 계약년월(YYYYMM)이 필요합니다. | 없음 |
| dealYmd 범위 오류 | 400 | 계약년월(YYYYMM)이 잘못됐습니다. 200601부터 이번 달까지 | 없음 |
| 일시적 조회 실패 | 424 | 실거래가 정보를 가져오지 못했습니다. | 없음 |
| 포인트 부족 | 402 | 결제 금액보다 보유 포인트이 부족합니다. | 없음 |

결과가 0건이면 오류가 아니라 HTTP 200으로 오며 같은 요금이 차감됩니다. 지역코드와 유형이 맞는지, 그달에 신고된 거래가 있을 만한지 먼저 확인하라고 안내합니다.

## 개인정보와 노출 범위

집계 응답은 개인을 특정하는 정보를 담지 않지만, anomalies 행에는 단지, 법정동, 면적, 층, 금액, 거래 일자가 함께 들어 있어 거래가 적은 단지에서는 특정 거래를 알아볼 수 있습니다. 서비스 화면에 이 행을 노출할 때는 노출 단위와 개인정보 처리방침을 정하고, 관련 법령 확인이 필요합니다. 인증키는 공개 저장소나 웹페이지가 아닌 서버 환경변수에만 보관하라는 문서 안내를 지키세요.

![매매 시장 분석 API 이용 전 확인 안내 화면](images/g-rtms-trade-summary-anomalies-api/04.png)

*스크롤한 화면에는 이용 전 확인 안내와 요청 예제가 이어집니다.*

## 문서에서 어긋나거나 적혀 있지 않은 부분

- 응답 필드 표에서 data.summary의 설명이 공고의 짧은 요약이라고 되어 있어, 다른 서비스 문서의 문구가 섞인 것으로 보입니다. 이 글은 예시 응답의 구조(total, 중위가 등)를 기준으로 해석했습니다.
- 포인트 부족이 오류 표에서는 HTTP 402와 data.error로, 인증·포인트 오류 표에서는 HTTP 200과 result.error로 각각 적혀 있습니다. 두 형태를 모두 처리하세요.
- 응답 필드가 51개라고 표시되지만 수집본에는 10개만 보이고 41개는 더 보기에 접혀 있습니다. summary와 distribution 하위 필드는 예시 응답으로 확인했습니다.
- anomalies가 최대 20건인 점, 해제 거래가 통계에 포함되는 점이 함께 있어 해제를 완전히 제외한 시세를 구하는 방법은 문서에 적혀 있지 않습니다.
- 응답 예시의 total은 4인데 요청 예시는 numOfRows 500입니다. 예시들이 서로 다른 가상 값이라 일관된 한 건의 호출이 아닙니다.

## 자주 묻는 질문

**Q. 거래 원문 목록도 받을 수 있나요?**
A. 이 API는 원문 대신 집계를 돌려준다고 문서가 설명합니다. 원문 목록은 연도 단위의 부동산 실거래가 조회 API가 맡습니다.

**Q. 거래가 없는 달에도 요금이 나가나요?**
A. 신고가 아직 없는 달이면 0건이어도 조회가 성공하면 같은 요금이 적용됩니다.

**Q. 한 달 거래가 1,000건보다 많으면 어떻게 하나요?**
A. data.summary.total이 numOfRows와 같으면 다음 pageNo도 조회하라고 합니다. 페이지마다 따로 과금됩니다.

**Q. 이탈 거래 기준은 무엇인가요?**
A. 해제 거래, 직거래, 같은 단지 ㎡당 중앙값에서 40% 이상 벗어난 거래를 최대 20건 담는다고 문서가 설명합니다.

**Q. 전월세도 분석할 수 있나요?**
A. 이 API는 매매입니다. 전월세는 별도의 전월세 시장 분석 API가 있습니다.

## 정리와 공식 문서

매매 시장 분석 API는 한 호출이 한 달의 집계라는 점, 분석이 요청 페이지에만 적용된다는 점, 해제 거래가 통계에 포함된다는 점만 챙기면 시세 리포트에 바로 연결할 수 있습니다. 원문은 [매매 시장 분석 개발가이드](https://apick.app/dev_guide/rtms_trade)에서 확인하고, 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 조건은 2026-11-30 공개 문서 기준입니다.

![매매 시장 분석 API 50P와 numOfRows 최대 1000건](images/g-rtms-trade-summary-anomalies-api/05.png)

*단가와 응답 한도를 큰 숫자 네 칸으로 요약했습니다.*

#에이픽 #apick #매매시장분석API #아파트매매실거래 #중위가 #시세이탈거래 #직거래비중 #개발가이드
