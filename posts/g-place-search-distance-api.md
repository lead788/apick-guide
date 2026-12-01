---
id: apick-20261130-g-place-search-distance-api
title: 장소 검색 거리 정렬 API, 기준점·반경이 거르는 범위와 20P #에이픽 #장소검색API #거리정렬
labels: [장소 검색 거리 정렬 API, 장소명 검색 API, 에이픽 개발가이드, 공간정보 API, 주변 장소 가까운 순, 기준점 거리 방위 계산, 반경 radius 장소 검색, 방문처 거리순 정렬, 장소 분류 category, geo_place_search]
status: ready
---
여행 앱에서 목적지를 장소 이름으로 찾게 하거나, 모임 앱에서 중간 지점 근처의 후보를 가까운 순으로 보여 주고 싶을 때, 사용자에게 주소부터 입력하라고 하면 화면을 떠나기 쉽습니다. 장소 검색 거리 정렬 API는 장소명으로 검색해 분류·주소·좌표를 정리하고, 기준점을 함께 보내면 각 결과에 거리(distanceM)와 방위(bearing)를 붙여 가까운 순으로 정렬해 준다고 에이픽 개발가이드(geo_place_search)가 설명합니다. 이 글은 기준점 유무에 따른 응답 차이, radius가 거르는 범위, 페이지 넘기는 법, 20P 단가 계산을 문서 기준으로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 문서의 예시와 설명을 옮겼고, 코드 블록은 문서의 파라미터로 이 글에서 만든 예시이며 에이픽 제공 코드가 아닙니다.

![장소 검색 거리 정렬 API 개발가이드 화면, POST 주소와 20P 단가](images/g-place-search-distance-api/01.png)

*개발가이드 위쪽에 POST 주소, Bearer 인증, 기본 단가 20P가 보입니다.*

## 장소 검색 거리 정렬 API가 하는 일

문서의 소개 문구는 "장소명으로 검색해 분류·주소·좌표를 정리하고, 기준점이 있으면 각 결과의 거리·방위를 계산해 가까운 순으로 정렬합니다. 주변 후보를 가까운 순서로 보여줄 때 씁니다"입니다. 도입 효과는 장소명 검색으로 입력 이탈을 줄이는 것, 기준점에서 가까운 순 정렬을 바로 얻는 것, 분류와 좌표가 정리돼 지도 연동이 쉬워지는 것으로 적혀 있습니다. 사용처는 여행 앱의 목적지 장소 검색, 모임 앱의 중간 지점 근처 장소 추천, 영업 관리 앱의 방문처 거리순 정렬입니다.

주소 문자열을 검색하는 도로명주소 조회 API(search_juso)나 주소 자동완성 API와 달리, 이 API의 입력은 "강남역", "약국"처럼 장소명·업종 검색어입니다. 결과마다 분류(category)가 붙는 점도 다릅니다.

## 호출 개요

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_place_search |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 20P · 건당 |
| 응답 시간 | 보통 2초 이내, 최대 15초. 시간 제한은 20초 이상 권장 |

## 요청 파라미터 8개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| query | string | 필수 | 장소 검색어. 최대 100자 |
| origin | string | 선택 | 기준점 "경도,위도" (예: 127.025,37.504) |
| x | number | 선택 | 기준점 경도. origin 대신 사용 |
| y | number | 선택 | 기준점 위도. origin 대신 사용 |
| radius | number | 선택 | 반경(m), 1~5000. 주면 반경 밖 결과를 제외 |
| sort | string | 선택 | 정렬. 기본 distance(기준점이 있을 때만 적용), relevance도 허용 |
| page | integer | 선택 | 페이지 번호(기본 1). 범위 1~100 |
| size | integer | 선택 | 페이지당 결과 수(기본 10, 최대 20). 범위 1~20 |

기준점은 origin 하나 또는 x·y 둘로 보냅니다. 기준점을 보내지 않으면 결과는 검색 관련도 순이고 distanceM·bearing도 붙지 않는다고 문서가 안내합니다.

## 응답 필드 읽기

응답 필드는 문서 표 기준 34개이고, 화면에는 상위 필드가 펼쳐져 있습니다("하위 필드 23개 더 보기"). 응답 예시에서 읽히는 구조입니다.

| 위치 | 예시에 보이는 값 |
|---|---|
| data.query | 검색에 사용한 키워드(예: 강남역) |
| data.origin | 적용한 기준점. 없으면 null |
| data.radius | 받은 거리 제한(m). 보내지 않았으면 null |
| data.page | current, size, total (예시: 1, 5, 196) |
| data.count | 반환한 결과 수. 반경으로 걸러졌으면 size보다 적음 |
| data.items[] | index, id, name, category, address, point, distanceM, bearing |
| items[].category | full, large, middle, small (예: 교통시설 > 지하철 > 지하철역) |
| items[].address | road, parcel (예시에서 road는 빈 문자열) |
| items[].point | x(경도), y(위도), crs(EPSG:4326) |

예시 응답은 "강남역"을 size 5, 반경 1000으로 검색한 결과입니다. page.total은 196이지만 count는 1입니다. 반경으로 걸러 1건만 남았다는 뜻으로 읽힙니다. 첫 항목은 id PLACE_0001, 분류 "교통시설 > 지하철 > 지하철역", 지번 주소 "서울특별시 강남구 역삼동 858", distanceM 786.9, bearing 161.4입니다. 예시의 주소·좌표·장소 이름은 설명용이라 실제 응답과 다를 수 있다고 문서가 적었습니다.

## radius는 검색 범위를 넓히지 않는다

이 API에서 가장 오해하기 쉬운 규칙입니다. 문서의 문장은 이렇습니다. "radius는 이번 페이지 결과 중 기준점에서 그 거리 안에 있는 것만 남깁니다. 검색 범위 자체를 넓히지는 않으므로, 결과가 적으면 검색어에 지역명을 넣거나 page를 넘겨 더 찾으세요."

풀어 쓰면 다음과 같습니다.

1. query로 검색한 한 페이지(size건) 결과가 먼저 정해집니다.
2. 그 안에서 기준점으로부터 radius 안에 있는 것만 남습니다. 그래서 count가 size보다 적을 수 있습니다.
3. 반경 안 후보를 더 모으려면 page를 올려 다음 페이지를 다시 호출합니다. 호출마다 20P가 차감됩니다.

"반경 5km 안의 약국 20곳"을 한 번에 받는 호출은 이 문서에는 없습니다. 이 점이 거리 정렬 후보 목록을 설계할 때 비용에 직접 영향을 줍니다.

## 호출 예시

현재 위치 주변 1km 안의 장소를 가까운 순으로 받는 예시입니다(문서의 사용 예시 1과 같은 형태).

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_place_search' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'query=약국' \
  --form-string 'origin=127.0249287,37.5044445' \
  --form-string 'radius=1000' \
  --form-string 'size=20'
```

기준점 없이 장소명만으로 위치와 분류를 찾는 예시입니다. 기준점이 없으면 distanceM이 없다고 문서가 안내합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_place_search' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'query=서울역'
```

기준점 없는 호출에서는 data.items[].category의 large·middle·small로 분류를 확인합니다. 다음 코드는 반경 안 결과가 목표 개수에 찰 때까지 페이지를 넘기는 예시이며, 문서의 파라미터로 이 글에서 만든 것입니다.

```python
import os, requests

URL = "https://apick.app/rest/geo_place_search"
HEAD = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}

def nearby(query, origin, radius=1000, want=20, max_pages=3):
    found = []
    for page in range(1, max_pages + 1):         # 호출마다 20P 차감
        res = requests.post(URL, headers=HEAD, timeout=25, files={
            "query": (None, query), "origin": (None, origin),
            "radius": (None, str(radius)), "size": (None, "20"), "page": (None, str(page))})
        data = res.json()["data"]
        if "error" in data:
            break                                # 오류 문구를 기록하고 멈춤
        found += data["items"]
        if len(found) >= want:
            break
    return found[:want]
```

max_pages로 상한을 둔 것은 비용이 무한정 늘지 않게 하려는 이 글의 제안입니다.

## 요금과 오류 처리

성공한 요청 한 건당 20P가 차감됩니다. 입력이 잘못됐거나 조회가 실패하면 data.error로 응답하고 api.cost는 0입니다.

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 검색어 누락 | 400 | 검색어가 필요합니다. | query를 보냄 |
| 검색어 길이 초과 | 400 | 검색어가 너무 깁니다. | 100자 안으로 줄임 |
| 반경 범위 오류 | 400 | 반경은 1~5000m 입니다. | radius를 1~5000 사이로 보내거나 생략 |
| 처리 시간 초과 | 408 | 처리 시간이 초과됐습니다. | 건수·반경을 줄여 다시 시도 |
| 일시적 조회 실패 | 424 | 공간정보를 일시적으로 가져오지 못했습니다. | 잠시 후 같은 요청 |

검색 결과가 없거나 반경 안에 남는 장소가 없을 때의 처리에 문서 안의 설명이 서로 다릅니다. 알아둘 점은 "count가 0이고 items가 빈 배열인 정상 응답이며 과금됩니다"라고 적었고, 사용 예시 1의 설명은 "반경 안에 장소가 없으면 data.error로 실패하며 과금되지 않습니다"라고 적었습니다. 어느 쪽이 실제 동작인지 문서만으로는 판단할 수 없으니, 해석하지 말고 호출 때마다 api.cost와 data를 직접 기록해 확인하세요.

![장소 검색 거리 정렬 API radius 반경 페이지 후보 모으는 순서 도해](images/g-place-search-distance-api/02.png)

*radius 가 페이지 결과만 거른다는 문서 설명을 순서로 풀었어요.*

## 비용 계산과 활용 장면 (기획 예시)

아래 숫자는 모두 가정입니다. 영업 담당자 한 명이 하루에 "병원", "약국" 두 업종을 각각 3페이지씩 훑는다면 2 × 3 × 20P = 120P입니다. 담당자 10명이면 하루 1,200P가 됩니다. 후보를 매번 새로 검색하기보다 한 번 받은 결과를 담당자 지도에 저장해 재사용하는 설계를 검토할 수 있으나, 저장 허용 범위는 문서에 적혀 있지 않으니 정책을 확인하세요.

기획 예시 1. 영업 관리 앱이 담당자 현재 위치를 기준점으로 "약국"을 반경 1000m, size 20으로 검색해 가까운 순 방문 후보를 보여 줍니다. 목록 화면에는 name, category.small, distanceM을 쓰고, 지도 화면에는 point를 씁니다.

기획 예시 2. 모임 앱이 참가자 위치의 중간 지점 좌표를 앱에서 계산해 기준점으로 넣고 "카페"를 검색합니다. 중간 지점 계산은 이 API가 하지 않으며, 좌표 목록의 중심점이 필요하면 좌표 측량 API(geo_measure)의 polygon 모드가 centroid를 돌려줍니다. 이 연결은 이 글의 아이디어입니다.

기획 예시 3. 여행 앱이 "서울역"처럼 기준점 없이 검색해 category와 address로 목적지를 확정합니다. 이름이 겹치는 장소는 분류와 주소로 사용자에게 고르게 합니다.

## 한계와 문서에서 확인되지 않은 부분

- 하위 필드 23개는 이 화면에 펼쳐져 있지 않아, 위 응답 표는 보이는 필드와 예시 중심입니다.
- 정렬이 한 페이지 안에서만 이뤄지는지 전체 검색 결과에 걸쳐 이뤄지는지는 문서에 적혀 있지 않습니다. radius가 "이번 페이지 결과"만 거른다는 설명을 보면 페이지 단위일 가능성이 있으나, 문서가 확정해 주지는 않습니다.
- sort 설명이 서로 다릅니다. 파라미터 표는 "기준점이 있을 때만 적용"이라 하고, 입력 조건 표는 distance가 기본이며 "다른 값을 보내도 이 순서로 정렬합니다"라고 적으면서 relevance는 "관련도 순을 유지하고 거리·방위만 붙입니다"라고 적었습니다. 두 값을 모두 시험해 보고 쓰세요.
- 응답 필드 표의 data.page 설명이 "조회한 리뷰 페이지 번호"로 적혀 있어 이 API와 맞지 않습니다. 필드 의미는 응답 예시(current·size·total)를 기준으로 읽으세요.
- 검색 데이터의 출처, 갱신 주기, 영업 중 여부·전화번호 같은 정보 포함 여부는 문서에 없습니다.

![장소 검색 거리 정렬 API 기준점 있음 없음 응답 비교 도해](images/g-place-search-distance-api/03.png)

*기준점 유무에 따른 정렬과 거리 필드 차이를 표로 모았어요.*

## 자주 묻는 질문

**Q. 기준점을 꼭 보내야 하나요?**
아니요. 기준점이 없으면 검색 관련도 순이고 distanceM·bearing은 붙지 않습니다.

**Q. radius를 크게 주면 먼 곳까지 검색되나요?**
radius는 이번 페이지 결과를 거를 뿐 검색 범위를 넓히지 않습니다. 결과가 적으면 검색어에 지역명을 넣거나 page를 넘기라고 문서가 안내합니다.

**Q. 한 페이지에 몇 건까지 받나요?**
기본 10건, 최대 20건입니다. page는 1~100입니다.

**Q. 결과가 0건이면 요금이 나가나요?**
문서의 두 안내가 다릅니다. 호출 결과의 api.cost로 직접 확인하세요.

**Q. 좌표 체계는 무엇인가요?**
WGS84 경위도(EPSG:4326)이며 x가 경도, y가 위도입니다. origin은 경도,위도 순서입니다.

![장소 검색 거리 정렬 API 알아둘 점 radius 설명 화면](images/g-place-search-distance-api/04.png)

*스크롤한 화면에 기준점과 radius 규칙 같은 알아둘 점이 이어집니다.*

## 마무리

장소 검색 거리 정렬 API는 기준점을 넣으면 가까운 순 후보와 거리·방위를 한 번에 받는 호출이며, radius가 페이지 안에서만 거른다는 점만 알고 설계하면 비용을 예측하기 쉽습니다. 먼저 문서의 "강남역" 예시를 radius 없이, 그리고 radius 1000으로 두 번 호출해 count가 어떻게 달라지는지 확인하세요. 상세 명세는 [장소 검색·거리 정렬 개발가이드](https://apick.app/dev_guide/geo_place_search)에, 인증키 발급은 [시작하기 문서](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽](https://apick.app)에서 볼 수 있고, 단가는 이용 직전에 다시 확인하세요.

![장소 검색 거리 정렬 API 20P 단가 radius 5000m 도해](images/g-place-search-distance-api/05.png)

*단가 20P와 반경·페이지 한도 숫자를 한 장으로 모았어요.*

#에이픽 #apick #장소검색거리정렬API #장소명검색 #주변장소가까운순 #반경검색 #geo_place_search #공간정보API
