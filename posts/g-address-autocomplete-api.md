---
id: apick-20261130-g-address-autocomplete-api
title: 주소 자동완성 API 사용법, 도로명·지번 후보와 10P 단가 정리 #에이픽 #주소자동완성API #주소입력
labels: [주소 자동완성 API, 주소 API, 에이픽 개발가이드, 배송지 입력, 주소 입력 자동완성, 도로명 지번 후보 API, 주소 후보 제안, 배송지 주소 자동완성, geo_address_autocomplete, 에이픽]
status: ready
---
주소 자동완성 API를 결제 화면이나 방문 접수 폼에 붙이려는 개발자는 "키를 칠 때마다 호출해도 되나, 후보는 어떤 순서로 오나, 한 건에 얼마인가"를 가장 먼저 궁금해합니다. 이 글은 에이픽의 주소 자동완성 개발가이드(geo_address_autocomplete)를 따라 요청 파라미터 3개, 응답 필드, rank 값, 오류와 과금, 호출 횟수를 줄이는 방법까지 한 번에 정리했습니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 문서에 없는 값은 "적혀 있지 않습니다"라고 쓰고, 직접 호출해 얻은 결과인 것처럼 쓰지 않습니다.

![주소 자동완성 API 개발가이드 화면, POST 주소와 10P 단가](images/g-address-autocomplete-api/01.png)

*개발가이드 위쪽에서 POST 주소, Bearer 인증, 기본 단가 10P가 보입니다.*

## 주소 자동완성 API가 하는 일

문서는 이 API를 "입력 중인 주소의 도로명·지번 후보를 합쳐 일치도 순으로 제안"하는 기능이라고 소개합니다. 사용자가 몇 글자만 입력해도 후보 목록을 돌려주기 때문에, 주소를 끝까지 치게 만들 때 생기는 오타와 결제 직전 이탈을 줄이려는 입력 폼에 맞는 구조입니다. 도입 효과로는 주소 오타를 입력 단계에서 차단하는 것, 입력 피로와 이탈 감소, 도로명이든 지번이든 어느 쪽으로 쳐도 검색되는 것 세 가지가 적혀 있습니다.

문서가 꼽은 사용처는 쇼핑몰 결제 화면의 배송지 자동완성, 배달 앱 주소 입력창의 실시간 제안, 렌털·설치 서비스의 방문지 접수 폼입니다. 이 글의 장면도 이 세 가지 안에서만 잡습니다.

## 호출 개요: 메서드·주소·인증

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_address_autocomplete |
| 인증 | Authorization: Bearer 헤더에 내 계정의 API 인증키 |
| 요청 형식 | multipart/form-data (form-data) |
| 응답 형식 | JSON |
| 기본 단가 | 10P · 건당 |
| 응답 시간 | 보통 2초 이내, 최대 15초 (요청 시간 제한은 20초 이상 권장) |

인증키는 공개 저장소나 웹페이지가 아니라 서버 환경변수에만 보관하라고 문서가 반복해서 안내합니다. 그래서 브라우저 입력창이 에이픽을 직접 부르는 구조는 맞지 않고, 내 서버가 한 번 받아 대신 호출하는 구조로 짜야 합니다. 키 발급과 첫 호출 순서는 [시작하기 문서](https://apick.app/dev_guide/start)에 따로 있습니다.

## 요청 파라미터 3개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| query | string | 필수 | 입력 중인 주소(예: 테헤란로). 최대 50자. 빼거나 빈 값이면 요청이 거부됩니다 |
| size | integer | 선택 | 후보 수. 기본 5, 범위 1~10. 범위를 벗어나면 요청이 거부됩니다 |
| category | string | 선택 | 검색 범위. 기본 auto, 허용값은 auto·road·parcel |

category 값의 뜻은 이렇게 갈립니다. auto는 도로명·지번 결과를 합치고 같은 필지는 한 번만 담는 기본값입니다. road는 도로명 주소 결과만, parcel은 지번 주소 결과만 받습니다. 예를 들어 "역삼동 80"처럼 동 이름과 번지로 치는 접수 담당자가 많은 업무라면 문서의 예시 2처럼 parcel을 지정해 후보를 좁힐 수 있습니다.

## 응답 필드: suggestions와 items는 같은 순서

응답 필드는 문서 표 기준 20개이고, 자주 쓰는 것은 다음과 같습니다.

| 필드 | 설명 |
|---|---|
| data.query | 검색에 쓴 키워드를 그대로 돌려준 값 |
| data.count | 제안 수. 0이면 후보 없음 |
| data.suggestions | 화면 목록에 바로 넣을 주소 문자열 배열. 도로명이 있으면 도로명, 없으면 지번 주소 |
| data.items | 후보 상세 배열. index, pnu, roadAddress, parcelAddress, buildingName, zipcode, point, rank |
| data.items[].point | x(경도), y(위도), crs(EPSG:4326) |
| api.cost | 이번 호출에서 실제 차감된 포인트 |
| api.success | 서버가 요청을 정상 처리했는지 |
| api.ms | 서버 처리 시간(밀리초) |

문서가 알려 주는 사용 방식은 단순합니다. suggestions를 목록에 그대로 보여 주고, 사용자가 하나를 고르면 필요한 좌표와 우편번호는 "같은 순서의 items"에서 가져옵니다. 후보는 rank가 큰 순으로, rank가 같으면 주소가 짧은 순으로 정렬되어 옵니다.

### rank 값 읽기

| rank | 의미 |
|---|---|
| 3 | 후보 주소(도로명·지번·건물명 중 하나)가 입력으로 시작 |
| 2 | 후보 주소에 입력이 그대로 들어 있음 |
| 1 | 입력의 낱말이 모두 후보 주소에 들어 있음 |
| 0 | 그 밖의 후보 |

![주소 자동완성 API rank 값 비교 도해](images/g-address-autocomplete-api/02.png)

*문서의 rank 값 표를 네 줄로 옮겼어요.*

## 호출 예시 (curl)

문서의 최소 요청 예시입니다. APICK_API_KEY 환경변수를 먼저 설정해야 하고, Windows에서는 Unicode를 지원하는 cURL을 쓰라고 안내합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_address_autocomplete' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'query=강남대로' \
  --form-string 'size=5'
```

문서의 응답 예시는 후보 1건이 오는 모양입니다. 주소·좌표는 설명용 값이라고 문서가 밝히니 실제 응답과 같다고 읽으면 안 됩니다.

```json
{
  "data": {
    "query": "강남대로",
    "count": 1,
    "items": [
      {
        "index": 0,
        "pnu": "1168010100108580000",
        "roadAddress": "서울특별시 강남구 강남대로 396",
        "parcelAddress": "서울특별시 강남구 역삼동 858",
        "buildingName": "강남역",
        "zipcode": "06232",
        "point": { "x": 127.0283226, "y": 37.4981701, "crs": "EPSG:4326" },
        "rank": 2
      }
    ],
    "suggestions": ["서울특별시 강남구 강남대로 396"]
  },
  "api": { "cost": 10, "success": true, "ms": 55 }
}
```

지번 후보만 받는 두 번째 예시는 이렇습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_address_autocomplete' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'query=역삼동 80' \
  --form-string 'size=10' \
  --form-string 'category=parcel'
```

## 호출 횟수를 줄이는 방법과 비용 계산

문서에서 가장 실무적인 문장은 "입력할 때마다 호출하면 그만큼 과금되므로, 2글자 이상 입력되고 잠시 멈췄을 때(예: 300ms) 호출하는 방식을 권장"한다는 대목입니다. 후보가 없어서 count 0, 빈 배열로 와도 정상 응답이라 과금되기 때문에 호출 횟수가 곧 비용입니다.

기획 예시로 숫자를 잡아 보겠습니다. 방문 접수 폼에서 하루 1,000명이 주소를 입력하고, 한 명이 "강남대로 396" 정도를 칠 때 글자마다 호출하면 평균 8번이 나간다고 가정합니다. 8,000회 × 10P = 80,000P입니다. 같은 입력을 300ms 멈춤 기준으로 평균 2번만 호출하게 만들면 2,000회 × 10P = 20,000P입니다. 가정 값이라 실제 숫자는 아니고, 단가 10P가 호출 횟수에 그대로 곱해진다는 구조를 보여 주는 계산입니다. 실제 차감액은 응답의 api.cost로 확인하세요.

아래는 서버가 받아 대신 호출하는 구조를 문서의 파라미터로 구성한 예시 코드입니다. 문서에 실려 있는 공식 코드가 아니라 이 글에서 만든 것입니다.

```javascript
// 서버(Node.js 18 이상) 예시 - 키는 환경변수에서만 읽는다
async function suggestAddress(query) {
  if (query.trim().length < 2) return [];          // 2글자 미만은 호출하지 않음
  const form = new FormData();
  form.append('query', query.slice(0, 50));        // 문서의 최대 길이 50자
  form.append('size', '5');
  const res = await fetch('https://apick.app/rest/geo_address_autocomplete', {
    method: 'POST',
    headers: { Authorization: `Bearer ${process.env.APICK_API_KEY}` },
    body: form,
    signal: AbortSignal.timeout(20000),            // 문서 권장: 20초 이상
  });
  const json = await res.json();
  if (json.data && json.data.error) throw new Error(json.data.error);
  return json.data.suggestions;
}
```

브라우저 쪽에서는 입력이 300ms 멈췄을 때만 내 서버의 이 함수를 부르는 타이머를 두면 됩니다.

![주소 자동완성 API 호출 흐름 도해, 디바운스와 서버 호출](images/g-address-autocomplete-api/03.png)

*입력 멈춤 확인부터 선택 항목 상세까지의 호출 순서를 정리했어요.*

## 오류와 과금

| 상황 | HTTP | data.error | 조치 |
|---|---|---|---|
| 검색어 누락 | 400 | 검색어가 필요합니다. | query를 보냄 |
| 검색어 길이 초과 | 400 | 검색어가 너무 깁니다. | 50자 이내로 줄임 |
| category 값 오류 | 400 | category는 auto·road·parcel 중 하나입니다. | 허용값으로 보내거나 생략 |
| 처리 시간 초과 | 408 | 처리 시간이 초과됐습니다. | 범위를 줄여 다시 시도 |
| 일시적 조회 실패 | 424 | 공간정보를 일시적으로 가져오지 못했습니다. | 잠시 후 다시 요청 |

위 오류는 모두 api.cost가 0이라 과금되지 않습니다. 숫자·참거짓 항목에 형식이 맞지 않는 값을 보내면 처리 전에 HTTP 400으로 거절되고 요금 차감이 없습니다. 인증 쪽은 다르게 읽어야 합니다. 유효하지 않은 API 키와 허용되지 않은 IP 주소는 401이고, 포인트가 부족하면 HTTP 200으로 와도 result.error가 있으면 실패이며 과금되지 않습니다. 같은 입력으로 짧은 간격의 자동 반복을 하지 말라는 안내도 있으니, 408·424는 한 번만 다시 시도하세요.

![주소 자동완성 API 응답 예시와 rank 값 표 화면](images/g-address-autocomplete-api/04.png)

*스크롤한 화면에서 요청 예제와 응답 예시, 파라미터 표를 볼 수 있어요.*

## 한계와 문서에서 확인되지 않은 부분

- 초당 호출 횟수 제한(rate limit)이나 하루 호출 한도는 문서에 적혀 있지 않습니다. 대량 호출 설계 전에 확인이 필요합니다.
- 후보에서 제외되는 주소 종류(예: 신축 건물의 반영 시점)는 문서에 없습니다. 후보가 비는 경우는 count 0으로 오며 과금된다는 점만 확인됩니다.
- 한 번에 받는 후보는 최대 10개입니다. 목록을 페이지로 넘기는 기능은 이 API에 없고, 페이지 번호가 필요하면 주소 검색 API(geo_address_search)를 봐야 합니다.
- 좌표는 WGS84(EPSG:4326)이며 x가 경도, y가 위도입니다. 지도 라이브러리에 넣을 때 순서를 바꾸지 않도록 주의하세요.

## 이런 곳에 어울립니다 (기획 예시)

기획 예시 1. 배송지 입력 단계에서 후보를 고르게 하는 쇼핑몰 결제 화면입니다. 사용자가 선택한 순간 items의 우편번호와 좌표가 함께 확정되므로 별도 검증 호출이 필요 없는 구조입니다.

기획 예시 2. 설치 기사 방문지를 접수하는 폼입니다. 접수 직원이 지번으로 부르는 경우가 많다면 category를 parcel로 두고, 도로명 안내 문자를 보내야 하면 선택된 항목의 roadAddress를 저장하는 식으로 나눌 수 있습니다.

기획 예시 3. 배달 앱의 주소 입력창입니다. 입력창에서는 suggestions만 쓰고, 선택 뒤에만 items[index]의 point를 지도에 올리면 화면 전환이 가볍습니다.

![주소 자동완성 API 단가와 파라미터 범위 도해](images/g-address-autocomplete-api/05.png)

*단가 10P, 검색어 50자, 후보 1~10개 같은 핵심 숫자를 모았어요.*

## 자주 묻는 질문

**Q. 한 건에 얼마가 차감되나요?**
성공한 요청 한 건당 10P입니다. 후보가 0건이어도 정상 응답이면 과금되고, 입력 오류나 시간 초과 같은 실패는 api.cost 0입니다.

**Q. 글자마다 호출해도 되나요?**
문서는 2글자 이상 입력되고 잠시 멈췄을 때(예: 300ms) 호출하라고 권장합니다. 호출마다 과금되기 때문입니다.

**Q. 입력 길이 제한이 있나요?**
query는 최대 50자입니다. 초과하면 400과 함께 "검색어가 너무 깁니다."가 옵니다.

**Q. 좌표와 우편번호는 어디서 얻나요?**
사용자가 고른 항목과 같은 순서의 data.items[]에서 point와 zipcode를 가져옵니다.

**Q. 주소를 문서에 실린 대로 정확히 믿어도 되나요?**
문서의 주소·좌표·코드는 설명용 값이라고 밝혀 두었습니다. 실제 서비스 반영 전에 본인 계정으로 호출해 응답을 확인하세요.

## 마무리

주소 자동완성 API는 파라미터가 3개뿐이어서 붙이기 쉽지만, 비용은 호출 횟수로 정해집니다. 2글자 이상·300ms 멈춤 기준을 먼저 정하고, 인증키를 서버에만 두는 구조로 시작하세요. 상세 명세는 [주소 자동완성 개발가이드](https://apick.app/dev_guide/geo_address_autocomplete)에서, 서비스 전체는 [에이픽](https://apick.app)에서 확인할 수 있고, 단가는 바뀔 수 있으니 이용 직전 요금정책 화면에서 다시 확인하세요.

#에이픽 #apick #주소자동완성API #주소입력자동완성 #도로명지번후보 #배송지입력 #geo_address_autocomplete #주소API
