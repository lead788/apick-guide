---
id: apick-20261130-g-address-standardize-confidence-api
title: 주소 표준화 API, confidence 5단계와 pnu 코드 분해 읽는 법 #에이픽 #주소표준화 #pnu코드변환
labels: [주소 표준화 API, 주소 코드 변환 API, 에이픽 개발가이드, 공간정보 API, 필지번호 PNU 조회, 법정동코드 행정동코드, 주소 정제 API, confidence exact refined, CRM 주소 정제, geo_standardize]
status: ready
---
같은 건물의 주소가 지번, 도로명, 띄어쓰기마다 다르게 쌓이면 지역 통계도 배송 권역도 어긋납니다. 주소 표준화 API는 주소 하나, 또는 19자리 필지번호(pnu) 하나를 보내면 표준 표기와 법정동·행정동·지역 코드, 필지번호, 좌표, 우편번호로 나눠 돌려준다고 에이픽 개발가이드(geo_standardize)가 설명합니다. 이 글은 입력 두 가지(address와 pnu), 결과의 확실성을 나타내는 confidence 다섯 값, warnings 읽는 법, 30P 단가 계산을 문서 기준으로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 문서의 예시와 설명을 옮겼고, 코드 블록은 문서의 파라미터로 이 글에서 만든 예시이며 에이픽 제공 코드가 아닙니다.

![주소 표준화 API 코드 변환 개발가이드 화면, POST 주소와 30P 단가](images/g-address-standardize-confidence-api/01.png)

*개발가이드 위쪽에 POST 주소, Bearer 인증, 기본 단가 30P가 보입니다.*

## 주소 표준화 API가 하는 일

문서의 소개 문구는 "지번·도로명 주소를 표준 표기, 법정동·행정동·지역 코드, 필지번호, 좌표, 우편번호로 분해합니다. 주소 하나로 지역코드·필지번호·좌표 같은 식별자를 한 번에 얻을 때 씁니다"입니다. 도입 효과는 제각각인 주소 표기를 하나로 통일하는 것, 행정코드 기준 지역 통계를 바로 낼 수 있는 것, 좌표·우편번호 보강 작업을 자동화하는 것입니다. 사용처는 CRM의 고객 주소 정제와 지역 분류, 부동산 플랫폼의 매물 주소 코드 매핑, 물류사의 배송 권역 자동 배정입니다.

이름이 비슷한 주소 검색·정규화 API(geo_address_search)는 별도 개발가이드가 있고, 이 글은 geo_standardize 문서만 다룹니다. 이미 가진 주소 한 건을 식별자 한 벌로 풀어내는 호출이며, 이 API만의 특징인 pnu 입력과 confidence 값을 중심으로 봅니다.

## 호출 개요

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_standardize |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 30P · 건당 |
| 응답 시간 | 보통 2초 이내, 최대 20초. 시간 제한은 25초 이상 권장 |

## 요청 파라미터 4개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| address | string | 조건부 | 지번 또는 도로명 주소. pnu와 둘 중 하나는 필요 |
| pnu | string | 조건부 | 필지번호 19자리. 주면 좌표 조회 없이 코드와 지번만 만듦. 형식 ^[0-9]{19}$ |
| addrType | string | 선택 | 주소 유형(기본 auto). auto·parcel·road |
| includeZipcode | boolean | 선택 | 우편번호 포함 여부(기본 true) |

addrType 값의 의미는 입력 조건 표에 있습니다. auto는 지번·도로명을 알아서 판단하고(기본값), parcel(또는 jibun·지번)은 지번 주소로만, road(또는 도로명)는 도로명 주소로만 찾습니다. 주소 길이는 200자 이내여야 한다고 오류 표가 안내합니다.

## pnu를 보내면 달라지는 점

문서의 알아둘 점은 pnu 입력 규칙을 이렇게 정리합니다.

- address와 pnu 중 하나를 보냅니다.
- 숫자 19자리 pnu를 보내면 address보다 우선합니다.
- 이때 좌표·주소 표기·우편번호 없이 코드와 지번만 만들고, confidence는 code입니다.
- pnu의 숫자가 19자리가 아니면 무시하고 address로 찾습니다.

그래서 pnu로 요청한 응답에서 data.point는 null입니다. 좌표가 필요하면 주소로 다시 요청하라고 문서가 안내합니다. 한 가지 주의할 점은, 19자리가 아닌 pnu를 보내도 오류가 나지 않고 조용히 무시된다는 것입니다. address도 함께 보냈다면 주소 기준 결과가 오고, address 없이 보냈다면 "주소 또는 필지번호(19자리)가 필요합니다" 오류가 날 것으로 읽히지만 이 조합의 결과는 문서에 적혀 있지 않습니다.

예시 응답의 숫자를 살펴보면 흥미로운 점이 있습니다. 문서 예시의 pnu는 1168010100108080000이고 bjdongCode는 1168010100, jibun은 808입니다. pnu의 앞 10자리가 bjdongCode와 같고, 뒤쪽에 0808이라는 숫자가 보입니다. 문서가 pnu 자리 구성을 설명하지는 않으므로 이는 예시 숫자만 놓고 한 관찰이며, 필지번호를 직접 가공하는 코드를 짜기 전에는 공식 규격을 따로 확인하세요.

## confidence 다섯 값

응답의 data.confidence는 결과의 확실성입니다. 문서의 표를 그대로 정리하면 다음과 같습니다.

| 값 | 의미(문서) | 다음에 할 일 |
|---|---|---|
| exact | 입력과 같은 유형으로 필지번호까지 정확히 찾음 | 그대로 사용 |
| refined | 다른 유형으로 보정해 찾음(예: 도로명 입력을 지번 기준으로 확인) | 보정된 결과인지 표시 |
| partial | 좌표는 찾았지만 필지번호를 확인하지 못함 | data.warnings 확인 |
| code | pnu만으로 코드와 지번을 만듦. 좌표·주소 표기 없음 | 좌표는 주소로 재요청 |
| none | 정상 조회했지만 주소를 찾지 못함. matched는 false, 나머지 항목은 빈 값 | 입력 주소 점검 |

문서의 사용 예시는 이렇게 연결합니다. 지번 주소(addrType=parcel)를 보내 confidence가 exact이면 그대로 쓰고, partial이면 warnings를 확인합니다. 입력이 지번인지 도로명인지 모를 때는 addrType을 생략하고, 도로명으로 찾은 뒤 지번으로 보정했으면 refined가 옵니다. 다른 시스템의 지역·필지 키로는 data.codes.lawdCd(5자리)와 data.codes.pnu(19자리)를 저장하라고 안내합니다.

확인하지 못한 항목(필지번호·우편번호)은 warnings 배열에 안내 문구로 담깁니다. 배열 원소의 구체적인 문구 목록은 문서에 없습니다.

## 응답 필드 읽기

응답 필드는 문서 표 기준 37개이고 화면에는 상위 필드가 펼쳐져 있습니다("하위 필드 24개 더 보기").

| 위치 | 예시에 보이는 필드 |
|---|---|
| data.matched | 주소를 찾았으면 true. 찾지 못하면 false이고 나머지 항목은 빈 값 |
| data.input | address, addrType(입력 그대로) |
| data.normalized | full, jibunAddress, roadAddress, sido, sigungu, eupmyeondong, ri, adminDong, jibun, detail |
| data.codes | pnu, bjdongCode, lawdCd, adminDongCode, sidoCode, sigunguCode |
| data.point | x, y, crs. pnu로 요청했으면 null |
| data.zipcode | 우편번호 5자리. 확인하지 못했거나 includeZipcode=false면 빈 문자열 |
| data.confidence, data.warnings | 확실성 값, 확인하지 못한 항목 안내 |

예시 응답은 "서울특별시 강남구 역삼동 808"(addrType=parcel)을 보냈고, normalized의 roadAddress는 빈 문자열, adminDong은 역삼1동, confidence는 exact, warnings는 빈 배열입니다. 실패하면 data.matched 대신 data.error가 온다고 필드 설명이 적었습니다.

## 호출 예시

지번 주소를 정제하는 예시입니다(문서의 사용 예시 1과 같은 형태).

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_standardize' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'address=서울특별시 강남구 역삼동 808' \
  --form-string 'addrType=parcel'
```

입력이 지번인지 도로명인지 모를 때는 addrType을 생략합니다(사용 예시 2). 필지번호만 있을 때는 pnu로 보냅니다(사용 예시 3).

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_standardize' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'pnu=1168010100108080000'
```

아래는 confidence에 따라 결과를 분류하는 예시 코드이며, 문서의 응답 구조로 이 글에서 만든 것이지 공식 코드가 아닙니다.

```python
def classify(data):
    if "error" in data:
        return "retry_or_fix"          # 입력 오류·일시 실패: 과금 없음
    conf = data.get("confidence")
    if conf in ("exact", "refined"):
        return "use"                    # refined 는 보정 결과임을 기록
    if conf == "partial":
        return "check_warnings"         # 좌표는 있으나 필지번호 없음
    if conf == "code":
        return "need_coordinates"       # pnu 입력: 좌표는 주소로 재요청
    return "not_found"                  # none: matched false, 과금됨
```

## 요금과 오류 처리

성공한 요청 한 건당 30P가 차감됩니다. 입력이 잘못됐거나 조회 자체가 실패하면(시간 초과·일시적 오류) data.error로 응답하고 api.cost는 0입니다. 반면 정상 조회에서 결과가 0건(confidence none)이면 오류가 아니며 과금됩니다.

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 주소·필지번호 누락 | 400 | 주소 또는 필지번호(19자리)가 필요합니다. | address 또는 숫자 19자리 pnu를 보냄 |
| 주소 길이 초과 | 400 | 주소가 너무 깁니다. | 200자 이내로 줄임 |
| addrType 값 오류 | 400 | 주소 유형이 잘못됐습니다. | auto·parcel·road 중 하나로 보내거나 생략 |
| 처리 시간 초과 | 408 | 처리 시간이 초과됐습니다. | 범위를 줄여 다시 시도 |
| 일시적 조회 실패 | 424 | 공간정보를 일시적으로 가져오지 못했습니다. | 잠시 후 같은 요청 |

즉 주소를 못 찾은 경우(none)는 30P가 나가고 입력이 형식에 어긋난 경우는 나가지 않습니다. 인증 오류(401)와 포인트 부족(HTTP 200이어도 result.error가 있으면 실패, 과금 없음)은 별도 표에 있습니다.

![주소 표준화 API confidence exact refined partial code none 도해](images/g-address-standardize-confidence-api/02.png)

*confidence 다섯 값의 뜻을 문서 표대로 짧게 모았어요.*

## 비용 계산과 고르는 기준 (기획 예시)

아래 숫자는 모두 가정입니다. CRM의 고객 주소 2,000건을 한 건씩 이 API로 정제하면 2,000 × 30P = 60,000P입니다. 같은 목적에 목록을 한 번에 보내는 대량 주소 좌표 변환 API(geo_batch_geocode)는 문서상 최대 50건에 40P이므로, 2,000건이면 요청 40번, 1,600P입니다. 다만 두 API의 결과 항목이 같은 품질인지, confidence 같은 값이 같은 방식으로 오는지는 문서만으로 비교할 수 없습니다. 건수가 많은 일괄 정제는 대량 쪽을, 신규 입력 한 건을 즉시 검증하는 화면은 이 API를 쓰는 식으로 나누는 안이 있고, 이는 이 글의 제안입니다.

기획 예시 1. CRM 팀이 고객 주소를 정제해 lawdCd를 열로 붙이고 시군구별 고객 수를 집계합니다. refined나 partial은 담당자 검토 열을 따로 둡니다.

기획 예시 2. 부동산 플랫폼이 매물 등록 화면에서 주소를 입력받자마자 한 건씩 호출해 pnu와 법정동코드를 매물 키로 저장합니다. confidence가 none이면 등록 단계에서 주소 재입력을 요청합니다.

기획 예시 3. 물류사가 배송지 주소를 정제한 뒤 adminDongCode로 배송 권역 표와 연결합니다. 권역 표가 행정동 기준인지 법정동 기준인지 먼저 정해 두어야 합니다.

## 한계와 문서에서 확인되지 않은 부분

- 하위 필드 24개는 이 화면에 펼쳐져 있지 않아, 위 응답 표는 보이는 필드와 예시 중심입니다.
- warnings의 구체적인 문구 목록, refined로 보정하는 기준(유사도 등)은 문서에 없습니다.
- 19자리가 아닌 pnu를 address 없이 보냈을 때의 정확한 응답은 문서에 적혀 있지 않습니다.
- 철자가 틀린 주소나 약칭("서울 강남구")을 얼마나 보정해 주는지는 문서에 없습니다. 입력 주소 길이 200자 한도만 확인됩니다.
- 한 요청에 여러 주소를 보내는 기능은 이 API에 없습니다. 목록 처리는 대량 변환 API가 따로 맡습니다.

![주소 표준화 API pnu address 입력 우선순위 흐름 도해](images/g-address-standardize-confidence-api/03.png)

*pnu 와 address 를 함께 보냈을 때 어느 쪽이 쓰이는지 순서로 정리했어요.*

## 자주 묻는 질문

**Q. address와 pnu를 같이 보내면 어느 쪽을 쓰나요?**
숫자 19자리 pnu가 address보다 우선합니다. pnu가 19자리가 아니면 무시하고 address로 찾습니다.

**Q. pnu로 요청하면 좌표도 오나요?**
오지 않습니다. 코드와 지번만 만들고 data.point는 null이며 confidence는 code입니다. 좌표가 필요하면 주소로 다시 요청합니다.

**Q. confidence가 partial이면 쓸 수 없나요?**
좌표는 찾았지만 필지번호를 확인하지 못한 상태입니다. data.warnings를 확인해 어떤 항목이 비었는지 보고 용도에 맞게 판단하세요.

**Q. 주소를 못 찾아도 요금이 나가나요?**
정상 조회에서 못 찾은 경우(confidence none, matched false)는 오류가 아니며 과금됩니다. data.error 응답은 과금되지 않습니다.

**Q. 좌표 체계는 무엇인가요?**
WGS84 경위도(EPSG:4326)이며 x가 경도, y가 위도입니다.

![주소 표준화 API 알아둘 점 pnu confidence 설명 화면](images/g-address-standardize-confidence-api/04.png)

*스크롤한 화면에 pnu 입력 규칙과 confidence 안내가 이어집니다.*

## 마무리

주소 표준화 API는 address 또는 pnu 하나를 보내고, confidence 다섯 값으로 결과를 분류하며, 일괄 정제는 대량 API와 나눠 쓰는 식으로 설계하면 비용과 품질을 함께 관리하기 쉽습니다. 먼저 문서의 예시 주소와 예시 pnu를 한 번씩 보내 exact와 code 응답이 어떻게 다른지 확인하세요. 상세 명세는 [주소 표준화·코드 변환 개발가이드](https://apick.app/dev_guide/geo_standardize)에, 인증키 발급은 [시작하기 문서](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽](https://apick.app)에서 볼 수 있고, 단가는 이용 직전에 다시 확인하세요.

![주소 표준화 API 30P 단가 pnu 19자리 도해](images/g-address-standardize-confidence-api/05.png)

*단가 30P와 pnu 19자리, 주소 200자 한도를 한 장으로 모았어요.*

#에이픽 #apick #주소표준화API #주소코드변환 #필지번호 #confidence #geo_standardize #공간정보API
