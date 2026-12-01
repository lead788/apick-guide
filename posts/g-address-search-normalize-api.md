---
id: apick-20261130-g-address-search-normalize-api
title: 주소 정규화 API, 도로명·지번을 필지번호·좌표로 표준화하기 #에이픽 #주소정규화API #주소표준화
labels: [주소 정규화 API, 주소 표준화, 에이픽 개발가이드, 주소 검색 API, 도로명 지번 변환, 필지번호 조회, 주소 좌표 지역코드, geo_address_search, 주소 API, 에이픽]
status: ready
---
주소 정규화 API가 필요한 장면은 고객은 도로명으로, 직원은 지번으로 적어서 같은 주소가 서로 다른 데이터가 되어 버리는 경우입니다. 에이픽의 주소 검색·정규화 API(geo_address_search)는 도로명·지번 주소를 검색해 표준 주소, 필지번호, 지역코드, 좌표로 정리해 줍니다. 이 글은 개발가이드를 따라 요청 파라미터 4개, 페이지 넘기기, 응답의 codes 필드, 자동완성 API와의 차이, 20P 단가가 쌓이는 방식을 설명합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 문서에 적힌 값과 예시만 옮겼습니다.

![주소 정규화 API 개발가이드 화면, 20P 단가와 POST 주소](images/g-address-search-normalize-api/01.png)

*개발가이드 위쪽에 POST 주소, 인증 방식, 기본 단가 20P가 보입니다.*

## 주소 정규화 API가 하는 일

문서의 소개는 "도로명·지번 주소를 검색해 표준 주소, 필지번호, 지역코드, 좌표로 정리한다. 주소 입력 화면의 검색 결과를 표준화할 때 쓴다"입니다. 도입 효과로 적힌 것은 도로명·지번이 섞인 데이터를 단일 기준으로 맞추는 것, 필지번호로 부동산 데이터와 바로 연결하는 것, 좌표를 함께 받아 지도 표시를 곧바로 하는 것입니다. 사용처는 부동산 앱의 매물 주소 검색과 등록, 보험사 계약 주소 표준화 검증, 시설 관리 현장의 주소 일괄 정리입니다.

여기서 "정규화"는 문서가 쓰는 말 그대로 표준 주소 형태로 정리한다는 뜻입니다. 오탈자를 교정하거나 존재하지 않는 주소를 만들어 주는 기능이 아니라, 검색에 걸린 후보를 표준 필드로 돌려주는 기능입니다.

## 호출 개요

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_address_search |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 20P · 건당 |
| 응답 시간 | 보통 2초 이내, 최대 18초. 시간 제한은 23초 이상 권장 |

## 요청 파라미터 4개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| query | string | 필수 | 검색어(예: 테헤란로 152). 최대 100자 |
| category | string | 선택 | 검색 범위. 기본 auto, 허용값 auto·road·parcel |
| page | integer | 선택 | 페이지 번호. 기본 1, 범위 1~100 |
| size | integer | 선택 | 페이지당 결과 수. 기본 10, 범위 1~20 |

category=auto(기본)는 도로명·지번 결과를 합치고 같은 필지는 한 번만 담습니다. 합친 뒤에도 한 페이지에는 size개까지만 담깁니다. road는 도로명 결과만, parcel은 지번 결과만 받습니다. 예시로 든 "강남대로 396"처럼 도로명 번호까지 정확히 아는 입력이면 road, "역삼동 858"처럼 동과 번지라면 parcel을 지정해 후보를 줄일 수 있습니다.

## 응답 필드

응답 필드는 문서 표 기준 29개입니다. 자주 읽는 곳은 다음과 같습니다.

| 위치 | 필드와 설명 |
|---|---|
| data.query, data.category | 검색에 쓴 키워드와 적용된 검색 범위 |
| data.page | current(현재 페이지), size, total(전체 결과 수) |
| data.count | 이번 응답의 결과 수 |
| data.items[] | index, pnu, roadAddress, parcelAddress, jibun, buildingName, zipcode, category, point, codes |
| data.items[].codes | pnu, bjdongCode, lawdCd |
| data.items[].point | x(경도), y(위도), crs(EPSG:4326) |

문서의 응답 예시는 "강남대로 396"을 road로 검색한 결과 1건입니다. roadAddress가 "서울특별시 강남구 강남대로 396", parcelAddress가 "서울특별시 강남구 역삼동 858", jibun 858, buildingName 강남역, zipcode 06232로 돌아옵니다. 도로명을 넣어도 응답에 지번 주소와 필지번호가 같이 담기므로, 두 가지 표기를 한 행에 저장하는 마스터 테이블을 만들 수 있는 구조입니다. 예시의 주소와 코드는 설명용 값이라고 문서가 밝힙니다.

### 페이지를 넘기는 법

data.page.total은 전체 결과 수이고, 알 수 없으면 null입니다. category=auto일 때는 한 유형의 결과 수이므로 대략적인 값으로만 쓰라고 합니다. 문서가 알려 주는 마지막 페이지 판단법은 data.count가 size보다 적으면 마지막 페이지라는 것입니다. 다음 결과가 필요하면 page를 올려 다시 요청합니다.

![주소 정규화 API와 주소 자동완성 API 한도 비교 도해](images/g-address-search-normalize-api/02.png)

*단가 10P와 20P, 검색어 50자와 100자 같은 차이를 표로 모았어요.*

## 자동완성 API와 무엇이 다른가

같은 공간정보 묶음에 입력 중 후보를 제안하는 주소 자동완성 API(geo_address_autocomplete)가 있습니다. 두 문서를 나란히 읽으면 목적과 한도가 다릅니다.

| 비교 항목 | 주소 자동완성 | 주소 검색·정규화 |
|---|---|---|
| 기본 단가 | 10P | 20P |
| query 최대 길이 | 50자 | 100자 |
| 후보 수 | size 1~10 (기본 5) | size 1~20 (기본 10) |
| 페이지 넘기기 | 없음 | page 1~100 |
| 응답의 특징 | suggestions 문자열 배열, rank | codes(pnu·bjdongCode·lawdCd), jibun, category |
| 문서가 말하는 용도 | 입력창 후보 제안 | 입력 화면의 검색 결과 표준화 |

입력창에서 글자가 바뀔 때마다 부를 용도라면 자동완성이, 사용자가 확정한 주소를 표준 필드로 저장할 때는 검색·정규화가 맞는 구조로 읽힙니다. 두 API를 이어 붙이는 방식은 문서에 따로 적혀 있지 않으니 설계는 서비스별로 판단하세요.

## 호출 예시

도로명 주소 검색의 최소 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_address_search' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'query=강남대로 396' \
  --form-string 'category=road' \
  --form-string 'size=5'
```

후보가 많을 때 다음 페이지를 받는 문서의 두 번째 예시입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_address_search' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'query=테헤란로' \
  --form-string 'category=auto' \
  --form-string 'page=2' \
  --form-string 'size=20'
```

아래는 문서의 파라미터로 이 글에서 구성한 파이썬 예시입니다. 공식 코드가 아니며, 인증키는 환경변수에서만 읽습니다.

```python
import os, requests

def search_address(query, page=1, size=20):
    res = requests.post(
        "https://apick.app/rest/geo_address_search",
        headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
        files={"query": (None, query[:100]), "category": (None, "auto"),
               "page": (None, str(page)), "size": (None, str(size))},
        timeout=25,   # 문서 권장: 23초 이상
    )
    body = res.json()
    if body.get("data", {}).get("error"):
        raise RuntimeError(body["data"]["error"])
    return body["data"]["items"]
```

![주소 정규화 API page size 페이지 넘기기 흐름 도해](images/g-address-search-normalize-api/03.png)

*count가 size보다 적으면 마지막 페이지라는 문서 안내를 순서로 옮겼어요.*

## 페이지를 넘길 때의 요금 계산 (기획 예시)

문서는 성공한 요청 한 건당 20P가 차감된다고 적습니다. 페이지를 넘기는 호출도 각각 하나의 요청이므로, "테헤란로"를 size 20으로 1·2·3페이지까지 읽으면 3번 요청, 3 × 20P = 60P가 됩니다. 이 곱셈은 문서의 단가를 제가 요청 수에 곱한 계산이며, 실제 차감액은 응답의 api.cost로 확인해야 합니다. 후보가 비어 있어도 count 0, 빈 items의 정상 응답이면 과금되므로, 모호한 검색어를 반복해서 보내는 구조라면 요청 수를 먼저 줄이는 쪽이 비용에 직접 영향을 줍니다.

## 오류와 과금

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 검색어 누락 | 400 | 검색어가 필요합니다. | query를 보냄 |
| 검색어 길이 초과 | 400 | 검색어가 너무 깁니다. | 100자 이내로 줄임 |
| category 값 오류 | 400 | category는 auto·road·parcel 중 하나입니다. | 허용값으로 보내거나 생략 |
| 처리 시간 초과 | 408 | 처리 시간이 초과됐습니다. | 범위를 줄여 다시 시도 |
| 일시적 조회 실패 | 424 | 공간정보를 일시적으로 가져오지 못했습니다. | 잠시 후 같은 요청 |

위 실패 응답은 api.cost가 0입니다. 숫자 항목에 형식이 맞지 않는 값을 보내면 처리 전에 HTTP 400으로 거절되고 요금 차감이 없습니다. 인증 오류는 401(유효하지 않은 키, 허용되지 않은 IP, 비활성화된 계정)이며, 포인트 부족은 HTTP 200이어도 result.error가 있으면 실패로 보라고 문서가 안내합니다.

## 한계와 문서에서 확인되지 않은 부분

- page·size 범위를 벗어났을 때의 동작이 문서 안에서 두 가지로 읽힙니다. 알아둘 점에는 "가장 가까운 허용값(1~100, 1~20)으로 맞춰 처리"한다고 있고, 파라미터 표에는 "허용 범위를 벗어나면 요청이 거부됩니다"라고 있습니다. 코드는 범위 안의 값만 보내도록 짜는 것이 안전합니다.
- 오탈자가 있는 검색어를 어디까지 교정하는지는 적혀 있지 않습니다. 후보가 없을 때는 count 0으로 올 뿐입니다.
- 여러 주소를 한 번에 표준화하는 기능은 이 API에 없습니다. 목록을 한 번에 좌표와 행정코드로 바꾸려면 대량 주소 좌표 변환 API(geo_batch_geocode)를 확인해야 합니다.
- 응답 필드 표 일부의 설명(예: page를 "리뷰 페이지 번호"로 적은 줄)은 이 API와 맞지 않아 보이니, 필드 의미는 응답 예시로 판단하세요.

## 이런 곳에 어울립니다 (기획 예시)

기획 예시 1. 부동산 앱의 매물 등록 화면입니다. 중개사가 도로명으로 검색해 후보를 고르면, 저장 시 parcelAddress와 pnu를 함께 보관해 필지 기준 자료와 이어 붙일 수 있습니다.

기획 예시 2. 보험 계약 주소 검증입니다. 접수 화면에 입력된 주소를 검색해 후보가 1건으로 확정되는지, 표준 필드가 계약서의 표기와 같은지 대조하는 단계로 씁니다.

기획 예시 3. 시설 관리 현장 주소 정리입니다. 현장 담당자가 제각각 적은 주소를 검색해 표준 주소 한 열로 통일하고, 좌표 열을 지도 표시 용도로 같이 저장합니다.

![주소 정규화 API 요청 파라미터 표와 응답 필드 화면](images/g-address-search-normalize-api/04.png)

*스크롤한 화면에서 요청 예제와 파라미터 표가 이어집니다.*

## 자주 묻는 질문

**Q. 한 번에 몇 개의 결과를 받나요?**
size로 정하며 기본 10, 최대 20입니다.

**Q. 다음 페이지는 어떻게 받나요?**
page를 올려 다시 요청합니다. data.count가 size보다 적으면 마지막 페이지입니다.

**Q. 결과가 없으면 요금이 나가나요?**
count 0, 빈 items의 정상 응답이면 과금됩니다.

**Q. 도로명과 지번을 둘 다 받을 수 있나요?**
category=auto가 기본이며 두 결과를 합치고 같은 필지는 한 번만 담습니다.

**Q. 좌표 순서를 알려 주세요.**
WGS84(EPSG:4326)이며 x가 경도, y가 위도입니다.

![주소 정규화 API 단가 20P와 page size 범위 도해](images/g-address-search-normalize-api/05.png)

*단가 20P와 검색어 100자, size·page 범위를 한 장에 모았어요.*

## 마무리

주소 정규화 API는 검색 결과를 표준 주소·필지번호·지역코드·좌표 한 묶음으로 돌려주는 20P짜리 호출입니다. 먼저 문서의 "강남대로 396" 예시와 같은 형태로 소량 호출해 items와 codes가 어떻게 채워지는지 확인하고, page·size는 허용 범위 안에서만 보내세요. 상세 명세는 [주소 검색·정규화 개발가이드](https://apick.app/dev_guide/geo_address_search)에, 인증키 발급은 [시작하기 문서](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽](https://apick.app)에서 볼 수 있고, 단가는 이용 직전 다시 확인하세요.

#에이픽 #apick #주소정규화API #주소표준화 #도로명지번변환 #필지번호 #geo_address_search #주소검색API
