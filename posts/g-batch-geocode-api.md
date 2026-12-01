---
id: apick-20261130-g-batch-geocode-api
title: 대량 주소 좌표 변환 API, 엑셀 주소 50건씩 지오코딩하는 법 #에이픽 #대량주소좌표변환 #지오코딩
labels: [대량 주소 좌표 변환 API, 지오코딩 API, 에이픽 개발가이드, 주소 API, 주소 좌표 변환, 엑셀 주소 지도 표시, 주소 일괄 변환, 배송지 목록 좌표, geo_batch_geocode, 에이픽]
status: ready
---
대량 주소 좌표 변환 API를 찾는 분의 상황은 비슷합니다. 엑셀이나 DB에 주소가 수백, 수천 줄 쌓여 있고, 이것을 지도에 올리거나 행정코드와 이어 붙여야 하는데 한 줄씩 호출하고 싶지 않다는 것입니다. 에이픽의 개발가이드(geo_batch_geocode)는 주소 목록을 중복 제거해 최대 50건까지 한 번에 좌표·필지번호·행정코드로 바꾸고 성공·실패를 요약해 준다고 설명합니다. 이 글은 요청 파라미터, summary와 items 읽는 법, 실패 건만 다시 보내는 절차, 요금 계산을 문서 기준으로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 문서의 예시와 설명만 옮겼고, 코드는 문서 파라미터로 이 글에서 구성한 예시입니다.

![대량 주소 좌표 변환 API 개발가이드 화면, 40P 단가와 POST 주소](images/g-batch-geocode-api/01.png)

*개발가이드 위쪽에 POST 주소, Bearer 인증, 기본 단가 40P가 보입니다.*

## 대량 주소 좌표 변환 API가 하는 일

문서의 소개 문구는 "주소 목록을 중복 제거해 최대 50건까지 한 번에 좌표·필지번호·행정코드로 바꾸고 성공·실패를 요약한다"입니다. 도입 효과는 반복 호출 없이 목록을 한 번에 변환하는 것, 중복 주소를 자동으로 걸러 낭비를 줄이는 것, 실패 건만 골라 다시 손볼 수 있는 것으로 적혀 있습니다. 사용처로는 프랜차이즈 본사의 가맹점 지도 일괄 표시, 물류사의 배송지 목록 좌표 변환, 리서치팀의 설문 응답 주소 지도화가 나옵니다.

## 호출 개요

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_batch_geocode |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 40P · 요청 한 번에 한 번 차감 |
| 응답 시간 | 보통 6초 이내, 최대 25초. 시간 제한은 30초 이상 권장 |

## 요청 파라미터 3개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| addresses | array | 필수 | 주소 목록, 최대 50건. 한 개 이상 필요 |
| addrType | string | 선택 | 주소 유형(기본 auto). 허용값 auto·parcel·road |
| dedupe | boolean | 선택 | 중복 주소를 한 번만 조회. 기본 true |

최대 50건은 "중복 제거 전 입력 수" 기준이라고 문서가 못 박습니다. 같은 주소가 30번 들어 있어도 그 30번이 모두 입력 수에 들어갑니다. 중복 제거는 앞뒤와 연속된 공백을 정리한 뒤 글자가 완전히 같은 주소끼리만 합칩니다. "서울 강남구"와 "서울특별시 강남구"처럼 표기가 다른 주소는 같은 곳이어도 별개 줄로 조회됩니다. 표기가 다른 같은 지점을 묶고 싶다면 주소록 중복·권역 정비 API(geo_address_cleanup)의 영역입니다.

배열은 두 가지로 보낼 수 있습니다. addresses[0], addresses[1]처럼 번호를 붙이거나, addresses 하나에 JSON 배열 문자열을 넣습니다. 번호를 붙일 때 인덱스는 0부터 빈틈없이 이어져야 한다고 오류 코드 표가 안내합니다.

## 응답 읽기: summary와 items

응답 필드는 문서 표 기준 40개입니다.

| 위치 | 필드 |
|---|---|
| data.summary | requested, unique, matched, failed, partial, elapsedMs |
| data.items[] | input, indexes, matched, addrType, normalized, codes, point (실패 항목은 error) |
| data.items[].normalized | full, jibunAddress, roadAddress, sido, sigungu, eupmyeondong, ri, adminDong, jibun, detail |
| data.items[].codes | pnu, bjdongCode, lawdCd, adminDongCode, sidoCode, sigunguCode |
| data.items[].point | x(경도), y(위도), crs(EPSG:4326) |

summary의 requested는 입력한 줄 수, unique는 중복 제거 뒤의 수입니다. 문서의 두 번째 예시는 같은 "서울특별시 강남구 역삼동 808"을 두 번 넣은 3줄이며, 이때 requested는 3, unique는 2라고 안내합니다. items[].indexes는 원래 목록의 몇 번째 주소인지를 담는 배열이라서, 중복으로 합쳐진 주소는 한 항목에 위치가 여러 개 담깁니다. 결과를 원본 행에 붙이는 열쇠가 바로 이 indexes입니다.

문서가 알려 주는 결과 확인 순서는 짧습니다. data.summary.failed가 0보다 크면 items[].matched가 false인 항목의 error를 확인하고, data.summary.partial이 true이면 실패한 항목만 모아 다시 요청합니다.

![대량 주소 좌표 변환 API 50건 분할과 실패 재요청 흐름 도해](images/g-batch-geocode-api/02.png)

*50건 분할부터 실패 행 재요청까지의 순서를 문서 안내대로 정리했어요.*

## 호출 예시

첫 번째 예시는 번호를 붙여 보내는 방식입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_batch_geocode' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'addresses[0]=서울특별시 강남구 역삼동 808' \
  --form-string 'addresses[1]=서울특별시 강남구 강남대로 396'
```

두 번째 예시는 번호를 붙이기 번거로울 때 JSON 배열 문자열을 addresses 하나에 넣는 방식입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_batch_geocode' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'addresses=["서울특별시 강남구 역삼동 808","서울특별시 강남구 역삼동 808","서울특별시 강남구 강남대로 396"]'
```

문서의 응답 예시(2건 모두 성공)는 이렇게 시작합니다. 첫 항목은 지번 주소 역삼동 808이고 codes.pnu가 채워져 있으며, x는 127.0250516, y는 37.5043681입니다. 예시의 주소·좌표·코드는 설명용 값입니다.

```json
{
  "data": {
    "summary": { "requested": 2, "unique": 2, "matched": 2, "failed": 0, "partial": false, "elapsedMs": 180 },
    "items": [
      {
        "input": "서울특별시 강남구 역삼동 808",
        "indexes": [0],
        "matched": true,
        "addrType": "parcel",
        "point": { "x": 127.0250516, "y": 37.5043681, "crs": "EPSG:4326" }
      }
    ]
  },
  "api": { "cost": 40, "success": true, "ms": 190 }
}
```

위 응답은 지면상 normalized와 codes를 줄인 요약입니다. 실제 필드는 앞의 표를 따릅니다.

## 50건씩 나눠 보내고 실패 건만 다시 보내기

아래는 엑셀에서 읽은 주소 목록을 50건씩 나누고, 결과를 원본 행 번호에 붙이고, 실패한 행만 따로 모으는 예시 코드입니다. 이 글에서 문서의 파라미터로 만든 것이며 공식 코드가 아닙니다.

```python
import os, json, requests

URL = "https://apick.app/rest/geo_batch_geocode"
HEAD = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}

def geocode_all(rows):                       # rows: 원본 주소 문자열 목록
    result, failed = {}, []
    for start in range(0, len(rows), 50):    # 문서의 최대 50건
        chunk = rows[start:start + 50]
        res = requests.post(URL, headers=HEAD, timeout=35,
                            files={"addresses": (None, json.dumps(chunk, ensure_ascii=False))})
        data = res.json()["data"]
        if "error" in data:
            raise RuntimeError(data["error"])
        for item in data["items"]:
            for idx in item["indexes"]:      # 청크 안의 위치 -> 원본 행 번호
                row = start + idx
                if item["matched"]:
                    result[row] = item["point"]
                else:
                    failed.append(row)       # 실패 행만 모아 다시 요청
    return result, failed
```

timeout을 35초로 둔 것은 문서가 권장한 30초 이상을 따른 값입니다. failed에 모인 행은 새 요청으로 다시 보내되, 문서가 같은 입력으로 짧은 간격의 자동 반복은 하지 말라고 안내하니 먼저 오류 문구(error)를 보고 주소를 고친 뒤 재요청하는 순서가 안전합니다.

## 요금 계산 (기획 예시)

가맹점 엑셀이 1,230행이라고 가정합니다. 1,230 ÷ 50 = 24.6이므로 요청은 25번(50건 24번, 30건 1번)이고, 25 × 40P = 1,000P입니다. 실패로 남은 37행을 고쳐서 다시 보내면 요청 한 번이 더 들어가 40P가 추가되어 합계 1,040P가 됩니다. 모두 가정한 숫자이며, 실제 차감액은 응답의 api.cost로 확인합니다.

요금 면에서 눈여겨볼 문장이 있습니다. 모든 주소를 찾지 못해도 시간 초과가 없으면 정상 응답(항목별 matched false)이라 과금됩니다. 전부 시간 초과일 때만 실패로 끝나고 요금이 차감되지 않습니다. 그래서 형식이 어긋난 주소가 많은 파일을 통째로 보내기보다, 앞부분 50건으로 먼저 성공률을 보고 이어 가는 방식이 낭비를 줄입니다. 이것은 이 글의 제안이며 문서의 권장은 아닙니다.

![대량 주소 좌표 변환 API 응답 matched partial pnu 읽는 법 도해](images/g-batch-geocode-api/03.png)

*matched, partial, pnu 값을 어떻게 읽는지 한 장으로 모았어요.*

## 오류와 과금

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 주소 목록 누락 | 400 | 주소 목록이 필요합니다. | addresses에 한 건 이상 |
| 주소 수 초과 | 400 | 한 요청에 주소를 50개까지 보낼 수 있습니다. | 50건씩 나눠 요청 |
| addrType 값 오류 | 400 | 주소 유형이 잘못됐습니다. | auto·parcel·road 중 하나 |
| 모든 주소가 시간 초과 | 424 | 처리 시간이 초과됐습니다. | 건수를 줄여 다시 요청 |
| 일시적 조회 실패 | 424 | 공간정보를 일시적으로 가져오지 못했습니다. | 잠시 후 같은 요청 |

위 실패는 api.cost가 0입니다. 인증은 401, 포인트 부족은 HTTP 200이어도 result.error가 있으면 실패이며 과금되지 않는다고 문서가 안내합니다.

## 한계와 문서에서 확인되지 않은 부분

- 도로명으로 찾은 항목은 codes.pnu가 빈 문자열일 수 있습니다. 문서가 직접 적은 주의이며, 필지번호가 꼭 필요하면 주소 표준화 API로 다시 확인하라고 안내합니다.
- 처리 시간이 모자라 일부를 처리하지 못하면 summary.partial이 true가 되고, 그 항목들은 시간 초과 안내와 함께 실패로 표시됩니다. 어떤 기준으로 몇 건이 남는지는 문서에 없습니다.
- dedupe를 false로 보냈을 때의 동작은 "중복 주소를 한 번만 조회, 기본 true" 외에는 설명이 없습니다.
- 응답 필드 표 일부의 설명(예: summary를 "공고의 짧은 요약"으로 적은 줄)은 이 API와 맞지 않아 보입니다. 필드 의미는 응답 예시를 기준으로 읽으세요.
- 좌표의 정확도 수치(몇 미터 오차인지)는 적혀 있지 않습니다.

## 이런 곳에 어울립니다 (기획 예시)

기획 예시 1. 프랜차이즈 본사가 가맹점 주소 엑셀을 좌표 열로 바꿔 지도 도구에 일괄 올립니다. 실패 행은 점포 담당자에게 되돌려 주소 표기를 고치게 합니다.

기획 예시 2. 물류사가 배송지 목록을 좌표로 바꿔 권역을 나누는 사전 작업에 씁니다. 같은 주소가 반복되는 주문 목록에서는 dedupe가 조회를 한 번으로 줄여 줍니다.

기획 예시 3. 리서치팀이 설문 응답에서 받은 거주지 주소를 지도화합니다. 설문 응답은 표기가 제각각이라 matched false가 많을 수 있으니, 실패 행의 비율을 먼저 확인하는 것이 좋습니다.

![대량 주소 좌표 변환 API 요청 파라미터와 응답 필드 화면](images/g-batch-geocode-api/04.png)

*스크롤한 화면에서 요청 예제와 파라미터 표가 이어집니다.*

## 자주 묻는 질문

**Q. 한 번에 몇 건까지 보낼 수 있나요?**
최대 50건이며, 중복 제거 전 입력 수 기준입니다.

**Q. 같은 주소가 여러 번 들어 있으면 요금이 늘어나나요?**
요금은 요청 한 번에 40P가 차감되는 구조로 적혀 있고, 중복 주소는 한 번만 조회됩니다.

**Q. 어느 줄이 실패했는지 어떻게 아나요?**
items[].matched가 false인 항목의 error에 사유가 담기고, indexes로 원래 목록의 위치를 찾습니다.

**Q. 필지번호는 항상 오나요?**
도로명으로 찾은 항목은 codes.pnu가 빈 문자열일 수 있습니다.

**Q. 좌표 체계는 무엇인가요?**
WGS84(EPSG:4326)이며 x가 경도, y가 위도입니다.

![대량 주소 좌표 변환 API 50건 40P 응답 시간 도해](images/g-batch-geocode-api/05.png)

*한 요청 50건, 단가 40P, 응답 시간 같은 숫자를 모았어요.*

## 마무리

대량 주소 좌표 변환 API는 50건 단위로 나누고, indexes로 결과를 원본에 붙이고, 실패 행만 다시 보내는 세 가지만 정하면 쓰기 쉽습니다. 먼저 문서의 예시 두 줄로 응답 구조를 확인하고, 내 엑셀의 앞 50건으로 성공률을 보세요. 상세 명세는 [대량 주소 좌표 변환 개발가이드](https://apick.app/dev_guide/geo_batch_geocode)에, 인증키 발급은 [시작하기 문서](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽](https://apick.app)에서 볼 수 있고, 단가는 이용 직전 다시 확인하세요.

#에이픽 #apick #대량주소좌표변환API #주소좌표변환 #지오코딩API #엑셀주소지도 #geo_batch_geocode #주소API
