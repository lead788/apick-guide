---
id: apick-20261130-g-neighborhood-facilities-api
title: 주변 생활시설 분석 API, 반경 안 편의점·지하철역 세는 법 #에이픽 #주변생활시설 #입지분석
labels: [주변 생활시설 분석 API, 입지 분석 API, 에이픽 개발가이드, 상권 비교, 반경 편의시설 조회, 상권 후보지 비교, 매물 주변 시설, 지하철역 거리, geo_neighborhood, 주소 API]
status: ready
---
주변 생활시설 분석 API를 찾는 분은 매물이나 점포 후보마다 근처 편의점, 지하철역, 학교를 사람이 지도에서 세어 적고 있는 경우가 많습니다. 에이픽의 개발가이드(geo_neighborhood)는 기준 주소나 좌표 반경 안의 편의점·지하철역·학교·병원·약국 등을 분류별로 찾아 가까운 순서와 평균 거리로 요약한다고 설명합니다. 이 글은 반경과 분류를 정하는 파라미터 8개, 응답의 count와 averageDistanceM이 무엇을 뜻하는지, 후보지를 비교할 때의 호출 횟수와 40P 단가를 문서 기준으로 풀어 봅니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 문서의 설명과 예시만 옮겼으며, 시설 이름·주소는 문서의 예시 값입니다.

![주변 생활시설 분석 API 개발가이드 화면, 40P 단가와 POST 주소](images/g-neighborhood-facilities-api/01.png)

*개발가이드 위쪽에서 POST 주소, Bearer 인증, 기본 단가 40P를 볼 수 있어요.*

## 주변 생활시설 분석 API가 하는 일

문서의 소개는 "기준 주소·좌표 반경 안의 편의점·지하철역·학교·병원·약국 등을 분류별로 찾아 가까운 순서와 평균 거리로 요약한다. 상권·입지 후보를 빠르게 비교할 때 쓴다"입니다. 도입 효과는 입지 설명 작성 시간 단축, 시설 거리로 하는 객관적인 입지 비교, 매물·점포 상세에 생활정보 자동 표시입니다. 사용처는 부동산 매물 상세의 주변 생활시설 소개, 창업 컨설팅의 후보지 상권 비교, 숙박 앱의 숙소 주변 편의시설 안내입니다.

시설 목록을 통째로 내려받는 API가 아니라, 분류마다 "몇 곳이 반경 안에 있고, 가장 가까운 곳은 어디이며, 평균 거리는 얼마인가"를 요약하는 API라는 점이 핵심입니다.

## 호출 개요

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_neighborhood |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 40P · 건당 |
| 응답 시간 | 보통 10초 이내, 최대 25초. 시간 제한은 30초 이상 권장 |

## 요청 파라미터 8개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| address | string | 조건부 | 기준 주소. 좌표와 둘 중 하나는 필요. 최대 200자(오류 표 기준) |
| x | number | 조건부 | 기준점 경도 |
| y | number | 조건부 | 기준점 위도 |
| point | string | 조건부 | 기준점 "경도,위도" 문자열 |
| radius | number | 선택 | 반경(m). 기본 500, 범위 100~2000 |
| categories | array | 선택 | 분류 이름 목록(최대 6개). 생략하면 편의점·지하철역·학교·병원·약국 |
| limit | integer | 선택 | 분류별 가까운 시설 수. 기본 5, 범위 1~10 |
| addrType | string | 선택 | 주소로 조회할 때만 적용. 기본 auto |

address와 좌표(x·y 또는 point)를 둘 다 보내면 좌표를 쓴다고 문서가 밝힙니다. 분류 이름은 자유롭게 넣을 수 있고 예로 카페, 어린이집, 주차장이 적혀 있습니다. 다만 이름에 따라 시설이 얼마나 잘 찾아지는지는 문서에 적혀 있지 않으니, 처음 쓰는 분류는 소량으로 호출해 count를 확인하세요.

![주변 생활시설 분석 API 주소와 좌표 입력 방식 비교 도해](images/g-neighborhood-facilities-api/02.png)

*address와 x·y·point 중 하나를 보내고, 둘 다 보내면 좌표를 쓴다고 문서에 적혀 있어요.*

## 응답 읽기: count는 전체 시설 수가 아닙니다

응답 필드는 문서 표 기준 28개입니다.

| 위치 | 필드와 설명 |
|---|---|
| data.center | 기준점의 x, y, crs(EPSG:4326) |
| data.label | 기준점의 동네(읍면동, 없으면 시군구) 이름. 확인하지 못하면 빈 문자열 |
| data.radius | 적용한 반경(m) |
| data.summary | categories(분석한 분류 수), total(예시에서는 분류별 count의 합), partial |
| data.categories[] | name, count, nearest[], averageDistanceM |
| nearest[] | name, category, address, point, distanceM |

가장 먼저 읽어야 할 문장은 count의 정의입니다. 문서는 분류별 count가 "분류마다 가까운 후보 최대 20곳 안에서 반경 안에 든 수"라고 밝히며, 밀집 지역의 전체 시설 수가 아니라 입지 비교용 지표로 쓰라고 당부합니다. 편의점이 반경 안에 50곳 있어도 count는 20을 넘지 않는다는 뜻으로 읽을 수 있습니다. 이 해석은 문서의 "최대 20곳" 표현에서 끌어낸 것입니다.

data.summary.partial이 true이면 일부 분류를 분석하지 못한 것이니 분류 수를 줄여 다시 요청하라고 안내합니다.

### 문서의 응답 예시

요청은 "서울특별시 강남구 역삼동 808", 반경 800m, 분류 편의점·지하철역·약국, limit 1입니다. 응답의 label은 "역삼동", summary는 categories 3, total 14이고, 분류별로 편의점 count 6(가장 가까운 곳 33.9m, 평균 210.4m), 지하철역 count 2(가장 가까운 곳 강남역 775.4m, 평균 640.2m), 약국 count 6(173.8m, 평균 180.9m)입니다. 예시 숫자는 설명용이라고 문서가 밝힙니다. 지하철역 줄을 보면 가장 가까운 시설 거리가 평균보다 큰 모양이라서, 예시 값을 계산 검증용 데이터로 쓰면 안 됩니다. 형식을 확인하는 용도로만 읽으세요.

## 호출 예시

후보 주소 반경 800m 안의 편의점·지하철역·약국을 분류별로 세는 첫 번째 예시입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_neighborhood' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'categories[0]=편의점' \
  --form-string 'categories[1]=지하철역' \
  --form-string 'categories[2]=약국' \
  --form-string 'limit=1' \
  --form-string 'address=서울특별시 강남구 역삼동 808' \
  --form-string 'radius=800'
```

좌표만 있을 때 분류를 생략하는 두 번째 예시입니다. 기본 분류 5개를 봅니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_neighborhood' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'x=127.0283226' \
  --form-string 'y=37.4981701' \
  --form-string 'radius=500' \
  --form-string 'limit=3'
```

문서의 안내대로 data.categories[].count와 averageDistanceM을 후보지끼리 비교하고, nearest[]로 가장 가까운 시설의 이름과 거리를 보여 줍니다. 다음은 이 글에서 문서의 파라미터로 구성한 비교 표 만들기 예시입니다. 공식 코드가 아닙니다.

```python
import os, requests

def neighborhood(address, radius=800, cats=("편의점", "지하철역", "약국")):
    files = {"address": (None, address), "radius": (None, str(radius)), "limit": (None, "1")}
    for i, c in enumerate(cats):                 # 문서: 분류는 최대 6개
        files[f"categories[{i}]"] = (None, c)
    res = requests.post("https://apick.app/rest/geo_neighborhood",
                        headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
                        files=files, timeout=35)  # 문서 권장: 30초 이상
    data = res.json()["data"]
    if "error" in data:
        raise RuntimeError(data["error"])
    return {c["name"]: (c["count"], c["averageDistanceM"]) for c in data["categories"]}
```

![주변 생활시설 분석 API count nearest 평균 거리 응답 도해](images/g-neighborhood-facilities-api/03.png)

*count가 전체 시설 수가 아니라는 점과 nearest, 평균 거리의 뜻을 정리했어요.*

## 후보지 비교 설계와 비용 (기획 예시)

비교가 목적이면 모든 후보에 같은 반경, 같은 분류, 같은 limit을 써야 숫자가 비교됩니다. 후보 5곳을 분류 5개(기본값), 반경 500m로 비교한다면 요청은 5번이고 5 × 40P = 200P입니다. 분류가 최대 6개로 제한되어 있으니, 카페·어린이집·주차장까지 포함해 분류가 11개 필요하다면 후보 한 곳에 요청이 2번이 되어, 5곳이면 10번, 10 × 40P = 400P입니다. 모두 단가에 요청 수를 곱한 가정 계산이고 실제 차감액은 api.cost로 확인합니다.

반경도 비교에 영향을 줍니다. 문서의 범위는 100~2000m이고 기본은 500m입니다. 도보 접근성을 보려는 목적이라면 작은 반경을, 차량 이동을 포함한다면 큰 반경을 쓰는 식의 선택은 서비스의 몫이며, 문서가 특정 반경을 권하지는 않습니다.

## 오류와 과금

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 주소·좌표 누락 | 400 | 주소 또는 좌표가 필요합니다. | address 또는 범위 안의 좌표를 보냄 |
| 반경 범위 오류 | 400 | 반경은 100~2000m 입니다. | radius를 100~2000으로 |
| 분류 누락 | 400 | 분류 이름이 필요합니다. | categories를 비우지 말고 생략하거나 이름을 넣음 |
| 분류 수 초과 | 400 | 분류는 6개까지 분석합니다. | 6개 이하로 나눠 요청 |
| 주소 길이 초과 | 400 | 주소가 너무 깁니다. | 200자 이내 |
| 처리 시간 초과 | 408 | 처리 시간이 초과됐습니다. | 목록 건수·반경·분류 수를 줄여 다시 요청 |
| 일시적 조회 실패 | 424 | 공간정보를 일시적으로 가져오지 못했습니다. | 잠시 후 같은 요청 |

위 실패는 api.cost가 0입니다. 인증은 401이며, 포인트가 부족하면 HTTP 200이어도 result.error가 있으면 실패이고 과금되지 않습니다.

## 한계와 문서에서 확인되지 않은 부분

- 시설을 하나도 찾지 못했을 때의 동작이 문서 안에서 다르게 읽힙니다. 알아둘 점에는 summary.total 0과 빈 categories 배열이 정상 응답으로 오며 과금된다고 있고, 두 번째 사용 예시 아래에는 data.error로 실패하며 과금되지 않는다고 있습니다. 비어 있는 지역을 호출할 가능성이 있다면 두 경우를 모두 처리하도록 코드를 짜고, 소량 호출로 api.cost를 확인하세요.
- 시설 데이터의 출처와 갱신 주기는 문서에 적혀 있지 않습니다. 응답의 category 값("가정,생활 > 편의점" 같은 분류 경로)으로 보아 별도 분류 체계가 있다는 점만 확인됩니다.
- 영업 상태, 운영 시간, 시설 규모는 응답 필드에 없습니다.
- 응답 필드 표 일부의 설명(예: data.categories를 "상품 카테고리 목록"으로 적은 줄)은 이 API와 맞지 않아 보이니, 필드 의미는 이 글의 표와 응답 예시를 함께 보세요.

## 이런 곳에 어울립니다 (기획 예시)

기획 예시 1. 매물 상세 화면의 생활정보 칸입니다. 반경 500m의 편의점·지하철역·약국을 표로 보여 주고, 가장 가까운 시설의 이름과 거리를 한 줄로 요약합니다.

기획 예시 2. 창업 컨설팅의 후보지 상권 비교입니다. 같은 반경과 분류로 후보를 호출해, 학교와 지하철역 count를 나란히 놓은 비교표를 만듭니다. 판단은 컨설턴트가 하고, 이 API는 숫자 정리를 맡습니다.

기획 예시 3. 숙박 앱의 숙소 주변 안내입니다. 분류를 카페, 편의점, 약국으로 바꿔 숙소별 주변 편의시설 문구를 만듭니다.

![주변 생활시설 분석 API 요청 파라미터와 응답 필드 화면](images/g-neighborhood-facilities-api/04.png)

*스크롤한 화면에서 요청 예제와 파라미터 표가 이어집니다.*

## 자주 묻는 질문

**Q. 반경은 어디까지 정할 수 있나요?**
100~2000m이고 기본은 500m입니다. 범위를 벗어나면 400과 함께 "반경은 100~2000m 입니다."가 옵니다.

**Q. 분류는 몇 개까지 되나요?**
최대 6개이며, 생략하면 편의점·지하철역·학교·병원·약국 5개를 봅니다.

**Q. 주소와 좌표를 둘 다 보내면요?**
좌표를 씁니다.

**Q. count가 시설의 전체 수인가요?**
아닙니다. 분류마다 가까운 후보 최대 20곳 안에서 반경 안에 든 수입니다.

**Q. 점수로 비교해 주는 API는 없나요?**
같은 묶음의 입지 종합 점수 API(geo_site_score)가 접근성·다양성·주소 확인도를 0~100점으로 합산합니다. 이 API는 점수 없이 count와 거리만 돌려줍니다.

![주변 생활시설 분석 API 반경 분류 limit 단가 도해](images/g-neighborhood-facilities-api/05.png)

*기본 반경 500m, 분류 6개, limit 1~10, 단가 40P를 한 장에 모았어요.*

## 마무리

주변 생활시설 분석 API는 반경, 분류, limit 세 값을 후보지마다 똑같이 맞추는 것이 가장 중요합니다. 먼저 문서의 두 예시로 응답 구조를 확인하고, 비교하려는 후보 한 곳으로 소량 호출해 보세요. 상세 명세는 [주변 생활시설 분석 개발가이드](https://apick.app/dev_guide/geo_neighborhood)에, 인증키 발급은 [시작하기 문서](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽](https://apick.app)에서 볼 수 있고, 단가는 이용 직전 다시 확인하세요.

#에이픽 #apick #주변생활시설분석API #반경편의시설 #입지분석API #상권비교 #geo_neighborhood #주소API
