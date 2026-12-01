---
id: apick-20261130-g-coordinate-measure-api
title: 좌표 거리 면적 측량 API, path·polygon 차이와 200개 한도 정리 #에이픽 #좌표거리측량 #폴리곤면적
labels: [좌표 거리 면적 측량 API, 좌표 거리 계산 API, 에이픽 개발가이드, 공간정보 API, 폴리곤 면적 계산, 이동 경로 거리 계산, 거리 행렬 API, 구간 방위 bearing, 경로 총길이, geo_measure]
status: ready
---
러닝 앱의 이동 경로 길이, 조경 구획의 면적, 드론 비행 경로의 구간별 방위를 서버에서 한 번에 확정하고 싶을 때는 좌표 목록만 있으면 됩니다. 좌표 거리 면적 측량 API는 좌표 2~200개를 보내면 구간 거리·방위·총길이를 계산하고, polygon 모드에서는 폐합 면적·둘레·중심점·경계 상자까지 돌려준다고 에이픽 개발가이드(geo_measure)가 설명합니다. 이 글은 path와 polygon의 차이, totalDistance와 perimeterM을 구분하는 법, 거리 행렬 한도, 10P 단가 계산을 문서 기준으로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 문서의 예시와 설명을 옮겼고, 코드 블록은 문서의 파라미터로 이 글에서 만든 예시이며 에이픽 제공 코드가 아닙니다.

![좌표 거리 면적 측량 API 개발가이드 화면, POST 주소와 10P 단가](images/g-coordinate-measure-api/01.png)

*개발가이드 위쪽에 POST 주소, Bearer 인증, 기본 단가 10P가 보입니다.*

## 좌표 거리 면적 측량 API가 하는 일

문서의 소개 문구는 "좌표 목록의 구간 거리·방위·총길이와 폐합 면적·둘레·중심점·경계 상자를 계산합니다. 지도에서 그린 경로나 구역의 길이·면적을 서버에서 확정할 때 씁니다"입니다. 도입 효과는 측량 공식을 직접 구현하고 검증할 필요가 없는 것, 거리·면적·중심점을 한 번에 확보하는 것, 이동 경로와 구역 계산을 즉시 반영하는 것입니다. 사용처는 러닝·등산 앱의 이동 경로 거리 계산, 농업·조경 서비스의 구역 면적 산출, 드론 비행 경로의 길이와 방위 점검입니다.

같은 공간정보 묶음의 GeoJSON 분석 API(geo_geojson_analyze)가 GeoJSON 도형을 받는 것과 달리, 이 API는 [경도, 위도] 좌표의 순서 있는 목록을 받습니다. 경로(path)냐 구역(polygon)이냐를 mode로 정하는 것이 핵심입니다.

## 호출 개요

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_measure |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 10P · 건당 |
| 좌표 수 | 2~200개 |
| 응답 시간 | 보통 1초 이내, 최대 5초. 시간 제한은 10초 이상 권장 |

문서는 이 API가 계산만 하므로 응답이 빠르다고 적었습니다.

## 요청 파라미터 4개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| coordinates | array | 필수 | 좌표 목록(최대 200개). ["127.025,37.504", ...] 또는 [[경도,위도], ...] |
| mode | string | 선택 | path(길이, 기본) 또는 polygon(면적·둘레·중심점) |
| unit | string | 선택 | 거리 단위. m(기본) 또는 km |
| matrix | boolean | 선택 | 지점 간 거리 행렬 포함 여부 |

폼 데이터로 배열을 보낼 때는 문서 예제처럼 coordinates[0]=127.0249,37.5044, coordinates[1]=... 형태로 번호를 붙입니다. 인덱스는 0부터 빈틈없이 이어져야 한다고 폼 입력 오류 표(FORM_DATA_INVALID)가 안내합니다.

mode와 unit의 세부 규칙은 입력 조건 표에 있습니다.

| 파라미터 | 값 | 의미 |
|---|---|---|
| mode | path | 구간 거리·방위·총길이만 계산(기본) |
| mode | polygon | 구간 계산에 더해 닫은 다각형의 면적·둘레·중심점 계산 |
| unit | m | 미터(소수 1자리, 기본). km가 아닌 값은 모두 미터로 처리 |
| unit | km | 킬로미터(소수 3자리). distance·totalDistance·matrix에 적용. 이름이 M으로 끝나는 필드는 항상 미터 |

## totalDistance와 perimeterM을 헷갈리지 않기

문서가 두 번 강조하는 규칙입니다.

- mode=polygon이면 마지막 점과 첫 점을 이어 닫은 다각형으로 면적·둘레를 계산하므로 첫 점을 마지막에 다시 넣지 않아도 됩니다.
- totalDistance와 segments는 입력 순서대로 이은 구간만 셉니다. 닫는 구간까지 포함한 길이는 perimeterM입니다.

문서 예시(좌표 3개, polygon)를 숫자로 보면 이렇습니다. totalDistance는 1135.6m이고 segments는 0→1 구간 785.8m(방위 161.7), 1→2 구간 349.8m(방위 37.3) 두 개입니다. perimeterM은 1790.9m입니다. 두 값의 차이 1790.9 − 1135.6 = 655.3m가 마지막 점에서 첫 점으로 돌아오는 닫는 구간의 길이로 읽힙니다(이 글의 계산이며 응답 필드로 직접 주어지지는 않습니다). 면적은 113,452.09m²(34,319.26평, 0.113452km²)입니다. 예시의 값은 설명용입니다.

## 응답 필드 읽기

응답 필드는 문서 표 기준 26개이고 화면에는 상위 필드가 펼쳐져 있습니다("하위 필드 10개 더 보기").

| 필드 | 문서 설명 |
|---|---|
| data.unit | 적용한 거리 단위 |
| data.count | 받은 좌표 수 |
| data.totalDistance | 경로 총길이(요청한 단위) |
| data.totalDistanceM | 경로 총길이(m) |
| data.segments[] | 구간 목록. 예시에는 from, to, distance, distanceM, bearing |
| data.perimeterM | 닫은 다각형 둘레(m). polygon일 때만 있음 |
| data.area | m2, pyeong, km2 |
| data.centroid | 중심점 x·y |
| data.bbox | [최소 경도, 최소 위도, 최대 경도, 최대 위도]. 두 방식 모두 있음 |
| data.matrix[] | matrix=true일 때의 거리 행렬. matrix[i][j]는 i번째와 j번째 좌표 사이 거리 |

bearing(방위)의 단위는 이 화면에 설명이 없습니다. 예시 값(161.7, 37.3)만 확인할 수 있습니다. 또 data.mode 필드의 설명이 "영상 생성에 사용한 입력 방식…text·image·reference"로 적혀 있는데, 이 API의 mode(path·polygon)와 맞지 않습니다. 문서의 설명 문구가 다른 서비스 것을 가져온 것으로 보이니, mode 필드는 응답 예시(polygon)와 입력 표를 기준으로 읽으세요.

## 호출 예시

경로 길이를 km로 받는 예시입니다(문서의 사용 예시 1과 같은 형태).

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_measure' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'coordinates[0]=127.0249,37.5044' \
  --form-string 'coordinates[1]=127.0277,37.4977' \
  --form-string 'coordinates[2]=127.0301,37.5002' \
  --form-string 'mode=path' \
  --form-string 'unit=km'
```

이때 data.totalDistance는 km이고 data.totalDistanceM은 항상 m라고 문서가 안내합니다. 구역 면적과 거리 행렬을 함께 받는 예시는 다음과 같습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_measure' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'coordinates[0]=127.0249,37.5044' \
  --form-string 'coordinates[1]=127.0277,37.4977' \
  --form-string 'coordinates[2]=127.0301,37.5002' \
  --form-string 'unit=m' \
  --form-string 'mode=polygon' \
  --form-string 'matrix=true'
```

data.area.m2와 pyeong이 면적이고 data.matrix[i][j]가 i번째와 j번째 지점 사이 거리입니다. 거리 행렬은 좌표 50개까지만 계산합니다.

## 요금과 오류 처리

성공한 요청 한 건당 10P가 차감됩니다. 입력이 잘못됐거나 조회 자체가 실패하면 data.error로 응답하고 api.cost는 0입니다.

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 좌표 목록 누락 | 400 | 좌표 목록이 필요합니다. | coordinates에 좌표를 넣음 |
| 좌표 수 초과 | 400 | 한 요청에 좌표를 200개까지 보낼 수 있습니다. | 200개 이하로 나눠 계산 |
| 좌표 형식 오류 | 424 | 3번째 좌표가 올바르지 않습니다. | 문구의 번호(1부터) 좌표를 경도,위도 형식과 범위로 고침 |
| 좌표 부족 | 400 | 좌표가 2개 이상 필요합니다. | 2개 이상 보냄 |
| mode 값 오류 | 400 | mode는 path 또는 polygon 입니다. | path 또는 polygon으로 보냄 |
| 거리 행렬 좌표 수 초과 | 400 | 거리 행렬은 좌표 50개까지 계산합니다. | 50개 이하로 줄이거나 matrix를 뺌 |

좌표 형식 오류는 입력 실수인데도 표에는 HTTP 424로 적혀 있습니다(다른 입력 오류는 400). 문서 표를 그대로 옮긴 것이니, 오류 처리 코드는 HTTP 숫자만 보지 말고 data.error 문구와 함께 판단하세요. 문서도 성공 여부는 data.error가 있는지로 판단하라고 안내합니다.

![좌표 거리 면적 측량 API path polygon mode 비교 도해](images/g-coordinate-measure-api/02.png)

*문서의 mode 설명을 계산 범위 표로 다시 묶었어요.*

## 200개를 넘는 경로는 어떻게 나눌까 (기획 예시)

아래 숫자는 모두 가정입니다. 러닝 앱이 1초마다 기록한 GPS 점 500개의 경로를 재야 한다고 합시다. 한 요청 최대 200개라서 나눠 보내야 합니다. 그냥 200개씩 나누면 요청은 3번(200+200+100)이지만, 묶음과 묶음 사이를 잇는 구간 2개가 어느 요청에도 들어가지 않아 총길이가 그만큼 짧게 나옵니다. 앞 묶음의 마지막 점을 다음 묶음의 첫 점으로 겹쳐 넣으면 점 인덱스 0~199, 199~398, 398~497, 497~499로 4번 요청하고 구간 199+199+99+2 = 499개를 모두 셉니다. 4 × 10P = 40P입니다. 이 겹침 방식은 이 글의 제안이며 문서가 알려 준 방법은 아닙니다. 구간 거리를 합산하는 코드는 사용자가 직접 짭니다.

아래는 분할과 합산을 그린 예시 코드로, 문서의 파라미터로 만든 것이며 공식 코드가 아닙니다.

```python
import os, requests

URL = "https://apick.app/rest/geo_measure"
HEAD = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}

def path_length_m(points):                 # points: ["경도,위도", ...]
    total, start = 0.0, 0
    while start < len(points) - 1:
        chunk = points[start:start + 200]  # 문서의 최대 200개
        files = {f"coordinates[{i}]": (None, p) for i, p in enumerate(chunk)}
        files["mode"] = (None, "path")
        data = requests.post(URL, headers=HEAD, files=files, timeout=15).json()["data"]
        if "error" in data:
            raise RuntimeError(data["error"])
        total += data["totalDistanceM"]
        start += len(chunk) - 1            # 마지막 점을 다음 묶음의 첫 점으로 겹침
    return total
```

timeout을 15초로 둔 것은 문서가 권장한 10초 이상을 따른 값입니다.

## 활용 장면 (기획 예시)

기획 예시 1. 조경 업체가 정원 구획 네 꼭짓점의 좌표로 mode=polygon을 호출해 면적을 평(pyeong)으로 받아 견적서 면적 칸에 씁니다. 첫 점을 마지막에 다시 넣지 않아도 되므로 입력 실수가 적습니다.

기획 예시 2. 드론 점검 팀이 비행 경로 좌표를 보내 구간별 방위(bearing)와 총길이를 확인합니다. 구간별 길이가 비정상적으로 긴 곳을 찾으면 좌표 오기입을 의심할 수 있습니다.

기획 예시 3. 방문 영업 앱이 거점 후보 20곳의 좌표로 matrix=true를 호출해 지점 간 거리 표를 얻습니다. 20개는 행렬 한도 50개 안입니다. 다만 이 거리는 좌표 사이의 계산값이며 도로 주행 거리가 아니라는 점은 문서에 명시되지 않았으니 이동 경로 계산 용도로 쓰기 전에 확인이 필요합니다.

## 한계와 문서에서 확인되지 않은 부분

- 하위 필드 10개는 이 화면에 펼쳐져 있지 않아, 위 응답 표는 보이는 필드와 예시 중심입니다.
- 거리 계산 방식(대원 거리 등)의 이름과 오차 수치는 적혀 있지 않습니다. 거리·면적은 지구를 구로 본 근사값이며 필지·행정구역 규모에서는 오차가 작다는 안내만 있습니다.
- bearing의 단위와 기준(북쪽 기준 시계 방향 등)은 이 화면에 없습니다.
- polygon 모드에서 꼭짓점이 꼬이는(자기 교차) 경우의 면적 계산은 문서에 없습니다.
- 응답 필드 표의 data.mode 설명이 영상 생성 문구로 적혀 있습니다.

![좌표 거리 면적 측량 API totalDistance perimeterM 구분 도해](images/g-coordinate-measure-api/03.png)

*길이 필드 네 가지가 무엇을 세는지 한 장으로 구분했어요.*

## 자주 묻는 질문

**Q. polygon 모드에서 첫 점을 마지막에 반복해야 하나요?**
아니요. 마지막 점과 첫 점을 이어 닫은 다각형으로 계산하므로 반복하지 않아도 됩니다.

**Q. 총길이와 둘레는 무엇이 다른가요?**
totalDistance는 입력 순서대로 이은 구간만 셉니다. 닫는 구간까지 포함한 길이는 perimeterM입니다.

**Q. km로 받으면 모든 값이 km인가요?**
distance·totalDistance·matrix에 적용됩니다. 이름이 M으로 끝나는 필드는 항상 미터입니다.

**Q. 한 번에 몇 개의 좌표를 보낼 수 있나요?**
2~200개이며, 거리 행렬(matrix=true)은 50개까지입니다.

**Q. 좌표 체계는 무엇인가요?**
WGS84 경위도(EPSG:4326)이며 x가 경도, y가 위도입니다. 좌표 문자열은 경도,위도 순서입니다.

![좌표 거리 면적 측량 API 알아둘 점과 요청 예제 화면](images/g-coordinate-measure-api/04.png)

*스크롤한 화면에 좌표 개수와 mode 규칙 같은 알아둘 점이 이어집니다.*

## 마무리

좌표 거리 면적 측량 API는 좌표를 순서대로 보내고, 경로면 path, 구역이면 polygon을 고르고, 200개 한도를 넘으면 겹쳐서 나누는 세 가지만 정하면 쓰기 쉽습니다. 먼저 문서의 좌표 3개 예시로 totalDistance와 perimeterM이 어떻게 다른지 확인하세요. 상세 명세는 [좌표 거리·면적 측량 개발가이드](https://apick.app/dev_guide/geo_measure)에, 인증키 발급은 [시작하기 문서](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽](https://apick.app)에서 볼 수 있고, 단가는 이용 직전에 다시 확인하세요.

![좌표 거리 면적 측량 API 10P 단가 200개 한도 도해](images/g-coordinate-measure-api/05.png)

*단가 10P와 좌표 200개 한도 같은 숫자를 한 장으로 모았어요.*

#에이픽 #apick #좌표거리면적측량API #좌표거리계산 #폴리곤면적 #이동경로거리 #geo_measure #공간정보API
