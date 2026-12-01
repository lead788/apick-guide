---
id: apick-20261130-g-geojson-area-contains-api
title: GeoJSON 면적 포함 분석 API, 배달 구역 판정과 10P 계산 #에이픽 #GeoJSON면적 #구역포함판정
labels: [GeoJSON 면적 포함 분석 API, GeoJSON 면적 계산, 에이픽 개발가이드, 공간정보 API, 배달 가능 구역 판정, 좌표 폴리곤 포함 여부, point in polygon API, 구역 안팎 판정, 경계 단순화, geo_geojson_analyze]
status: ready
---
주문 좌표가 우리 배달 가능 구역 안인지, 개발 부지가 몇 제곱미터인지 확인하려면 보통 공간 라이브러리부터 붙여야 합니다. GeoJSON 면적 포함 분석 API는 GeoJSON 하나와 확인할 점 하나를 보내면 면적·둘레·중심점·경계 상자와 점의 포함 여부(contained)를 돌려준다고 에이픽 개발가이드(geo_geojson_analyze)가 설명합니다. 이 글은 받는 도형 종류와 계산 규칙, 1MB 한도, contained 읽는 법, 10P 단가 계산을 문서 기준으로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 문서의 예시와 설명을 옮겼고, 코드 블록은 문서의 파라미터로 이 글에서 만든 예시이며 에이픽 제공 코드가 아닙니다.

![GeoJSON 면적 포함 분석 API 개발가이드 화면, POST 주소와 10P 단가](images/g-geojson-area-contains-api/01.png)

*개발가이드 위쪽에 POST 주소, Bearer 인증, 기본 단가 10P가 보입니다.*

## GeoJSON 면적 포함 분석 API가 하는 일

문서의 소개 문구는 "GeoJSON 의 면적·둘레·중심점·경계 상자를 계산하고, 지정한 점이 도형 안에 있는지와 단순화한 경계를 돌려줍니다. 별도 GIS 도구 없이 경계 데이터를 검증할 때 씁니다"입니다. 도입 효과로 공간 라이브러리 없이 바로 분석하는 것, 서비스 구역 안팎 판정을 자동화하는 것, 단순화 경계로 지도 렌더링을 가볍게 하는 것이 적혀 있습니다. 사용처는 배달 플랫폼의 배달 가능 구역 판정, 모빌리티의 주차 허용 구역 확인, 부동산 개발 부지 면적 검토입니다.

행정구역 경계 면적 분석 API(geo_district_boundary)가 "이미 있는 행정구역"을 이름으로 불러오는 반면, 이 API는 내가 가진 도형을 직접 보내 계산합니다. 문서가 "이 API는 계산만 하므로 응답이 빠릅니다"라고 적은 것도 외부 자료를 찾지 않기 때문으로 읽힙니다.

## 호출 개요

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_geojson_analyze |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 10P · 건당 |
| 요청 본문 한도 | 전체 1MB. 넘으면 처리 전에 HTTP 413 |
| 응답 시간 | 보통 1초 이내, 최대 8초. 시간 제한은 13초 이상 권장 |

## 요청 파라미터 6개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| geojson | object | 필수 | GeoJSON 객체. 1MB 이하 |
| simplify | number | 선택 | 단순화 허용 오차(m). 0이면 단순화하지 않음 |
| point | string | 선택 | 포함 여부를 확인할 점. "경도,위도" 문자열 |
| x | number | 선택 | 확인점 경도 |
| y | number | 선택 | 확인점 위도 |
| includeGeometry | boolean | 선택 | 단순화한 도형 포함 여부(기본 true) |

점은 point 하나로 보내거나 x·y로 나눠 보냅니다. 점을 보내지 않으면 contained와 checkPoint 필드는 응답에 없습니다.

## 받을 수 있는 도형과 계산 규칙

문서의 알아둘 점이 규칙을 비교적 자세히 적었습니다.

| 규칙 | 문서의 설명 |
|---|---|
| 받는 종류 | Polygon, MultiPolygon, Feature, FeatureCollection, GeometryCollection |
| 여러 도형 | 하나로 합쳐 계산 |
| 면적·둘레·중심점·경계 상자 | 면(Polygon·MultiPolygon)만 계산 |
| 점·선만 있을 때 | 면적 0, 중심점·경계 상자 null |
| 구멍(내부 고리) | 그 둘레도 perimeterM에 더함 |
| 포함 판정 | point(또는 x·y)를 보내면 contained에 담김 |

파라미터 표의 설명은 Polygon·MultiPolygon·Feature·FeatureCollection만 적고, 알아둘 점은 GeometryCollection까지 적었습니다. 두 문구가 조금 다르니, GeometryCollection을 보낼 때는 먼저 작은 예시로 응답을 확인하는 편이 안전합니다.

## 응답 필드 읽기

응답 필드는 문서 표 기준 30개이고, 화면에는 상위 필드가 펼쳐져 있습니다("하위 필드 12개 더 보기").

| 필드 | 문서 설명 |
|---|---|
| data.geometryType | 도형 종류. 도형이 여러 개면 GeometryCollection |
| data.featureCount | 계산한 도형 수 |
| data.area | m2, pyeong, km2 |
| data.perimeterM | 둘레(m) |
| data.centroid | 면적 중심 좌표(x 경도, y 위도). 면이 없으면 null |
| data.bbox | [최소 경도, 최소 위도, 최대 경도, 최대 위도]. 면이 없으면 null |
| data.vertexCount·simplifiedVertexCount | 원본·단순화 뒤 정점 수 |
| data.simplifyToleranceM | 적용한 단순화 오차. 단순화하지 않았으면 null |
| data.contained | 확인할 점이 도형 안에 있으면 true. 점을 보내지 않으면 필드 없음 |
| data.checkPoint | 포함 여부를 확인한 점 |
| data.geometry | 단순화한 도형(GeometryCollection). includeGeometry=false면 없음 |

문서 예시는 꼭짓점 4개(첫 점을 마지막에 다시 닫은 삼각형)의 Polygon입니다. 면적 113,452.09m²(34,319.26평, 0.113452km²), 둘레 1,790.94m, 중심 (127.0275667, 37.5007667)이고, 확인점 (127.0276, 37.5008)은 contained가 true입니다. 예시의 좌표와 값은 설명을 위한 것이라 실제 응답과 다를 수 있다고 문서가 적었습니다.

## 호출 예시

배달 구역 GeoJSON과 주문 좌표를 보내 구역 안인지 확인하는 예시입니다(문서의 사용 예시 1과 같은 형태).

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_geojson_analyze' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'geojson={"type":"Polygon","coordinates":[[[127.0249,37.5044],[127.0277,37.4977],[127.0301,37.5002],[127.0249,37.5044]]]}' \
  --form-string 'point=127.0276,37.5008' \
  --form-string 'includeGeometry=false'
```

도형이 필요 없으면 includeGeometry=false로 응답을 줄입니다. 반대로 정점이 많은 경계를 지도 표시용으로 가볍게 만들 때는 simplify를 씁니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_geojson_analyze' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'geojson={"type":"Polygon","coordinates":[[[127.0249,37.5044],[127.0277,37.4977],[127.0301,37.5002],[127.0249,37.5044]]]}' \
  --form-string 'simplify=20'
```

두 번째 예시에서 문서는 data.vertexCount와 simplifiedVertexCount로 줄어든 정점 수를 확인하고 data.geometry를 지도에 그리라고 안내합니다.

## 요금과 오류 처리

성공한 요청 한 건당 10P가 차감됩니다. 입력이 잘못됐거나 조회 자체가 실패하면 data.error로 응답하고 api.cost는 0입니다.

| 상황 | HTTP | 표시 | 해결 |
|---|---|---|---|
| GeoJSON 형식 오류 | 400 | GeoJSON을 읽지 못했습니다. 1MB 이하의 올바른 GeoJSON을 보내세요. | JSON 문법과 type·coordinates 구조 확인 |
| 도형 없음 | 400 | GeoJSON에 도형이 없습니다. | Feature의 geometry나 FeatureCollection의 features가 비었는지 확인 |
| 요청 본문 1MB 초과 | 413 | 본문 최상위 error.code가 REQUEST_TOO_LARGE | simplify로 미리 줄이거나 도형을 나눠 보냄 |

413은 data.error가 아니라 본문 최상위 error.code로 오고, 둘 다 과금되지 않는다고 문서가 안내합니다. 오류를 읽는 코드는 data.error와 최상위 error.code를 모두 확인하도록 짜는 편이 안전합니다(이 글의 제안). 시간 초과(408)나 일시적 실패(424)가 났을 때의 공통 안내는 잠시 후 한 번만 다시 시도하고 같은 입력으로 짧은 간격의 자동 반복은 하지 말라는 것입니다.

![GeoJSON 면적 포함 분석 API 구역 안팎 판정 순서 도해](images/g-geojson-area-contains-api/02.png)

*도형과 점을 보내 contained 를 읽는 순서를 문서 안내대로 정리했어요.*

## 비용 계산과 활용 장면 (기획 예시)

아래 숫자는 모두 가정입니다. 배달 플랫폼이 하루 주문 400건의 구역 안 여부를 모두 이 API로 판정한다면 400 × 10P = 4,000P입니다. 구역이 자주 바뀌지 않는 서비스라면 구역 도형을 자체 서버에서 보관하고, 구역을 새로 그렸을 때만 이 API로 면적과 정상 여부를 검증하는 설계도 있습니다. 문서는 어느 쪽이 좋은지 정하지 않았으며, 위 설계는 이 글의 제안입니다.

기획 예시 1. 매장이 배달 가능 구역을 지도에서 그려 GeoJSON으로 저장할 때, 저장 전에 한 번 보내 면적(km2)과 둘레(perimeterM)가 상식적인 범위인지 확인합니다. 값이 극단적이면 점 순서나 좌표 오기입을 의심할 수 있습니다.

기획 예시 2. 모빌리티 서비스가 주차 허용 구역 도형에 반납 좌표를 point로 넣어 contained를 확인합니다. 허용 구역이 여러 조각이면 MultiPolygon으로 묶어 한 번에 판정합니다.

기획 예시 3. 개발 부지를 검토하는 팀이 부지 도형의 면적을 평(pyeong)으로 받아 후보지를 비교합니다. 평 변환 값은 응답에 이미 들어 있습니다.

## 한계와 문서에서 확인되지 않은 부분

- 하위 필드 12개는 이 화면에 펼쳐져 있지 않아, 위 응답 표는 보이는 필드와 예시 중심입니다.
- 응답 예시는 simplify=5로 보냈고 정점이 4개에서 4개로 같은데 autoSimplified가 true입니다. 필드 설명은 "simplify로 단순화했으면 true"라서, 정점 수가 변하지 않아도 true일 수 있다고 읽을 수 있으나 문서가 직접 설명하지는 않습니다.
- 경계선 위에 놓인 점이 contained에서 true인지 false인지는 문서에 없습니다. 경계에 가까운 좌표가 많은 업무라면 따로 확인하세요.
- 도형이 겹치거나 꼬였을 때(자기 교차)의 계산 결과는 문서에 적혀 있지 않습니다.
- 면적·둘레는 지구를 구로 본 근사값이며 행정구역 규모에서는 오차가 작다고 문서가 안내합니다. 오차 수치는 없습니다.

![GeoJSON 면적 포함 분석 API 도형 종류별 계산 범위 도해](images/g-geojson-area-contains-api/03.png)

*문서의 알아둘 점을 도형별 계산 결과로 다시 묶었어요.*

## 자주 묻는 질문

**Q. 점을 보내지 않아도 되나요?**
됩니다. 점을 보내지 않으면 면적·둘레 같은 계산만 하고, contained와 checkPoint는 응답에 없습니다.

**Q. 점이나 선만 보내면 어떻게 되나요?**
면적은 0, 중심점과 경계 상자는 null입니다. 면적 계산은 Polygon·MultiPolygon만 합니다.

**Q. 도형을 여러 개 보내면요?**
하나로 합쳐 계산합니다. featureCount에 계산한 도형 수가 담깁니다.

**Q. 1MB를 넘으면요?**
처리 전에 HTTP 413으로 중단되고 과금되지 않습니다. 큰 경계는 미리 단순화하거나 나눠서 보냅니다.

**Q. 좌표는 어떤 순서인가요?**
문서 예시는 [경도, 위도] 순서입니다. 좌표계는 WGS84 경위도(EPSG:4326)이며 x가 경도, y가 위도입니다.

![GeoJSON 면적 포함 분석 API 알아둘 점 화면](images/g-geojson-area-contains-api/04.png)

*스크롤한 화면에 1MB 한도와 도형 종류 같은 알아둘 점이 이어집니다.*

## 마무리

GeoJSON 면적 포함 분석 API는 도형 하나와 점 하나를 보내 면적과 안팎 판정을 한 번에 받는 호출입니다. 먼저 문서의 삼각형 예시를 그대로 보내 contained 값을 확인하고, 내 구역 도형의 용량이 1MB 안인지 점검하세요. 상세 명세는 [GeoJSON 면적·포함 분석 개발가이드](https://apick.app/dev_guide/geo_geojson_analyze)에, 인증키 발급은 [시작하기 문서](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽](https://apick.app)에서 볼 수 있고, 단가는 이용 직전에 다시 확인하세요.

![GeoJSON 면적 포함 분석 API 10P 단가 1MB 한도 도해](images/g-geojson-area-contains-api/05.png)

*단가 10P와 1MB 한도 같은 숫자를 한 장으로 모았어요.*

#에이픽 #apick #GeoJSON면적포함분석API #GeoJSON면적계산 #배달구역판정 #폴리곤포함여부 #geo_geojson_analyze #공간정보API
