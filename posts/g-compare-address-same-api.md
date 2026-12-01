---
id: apick-20261130-g-compare-address-same-api
title: 주소 동일성 판정 API, same_parcel·near 판정값 읽는 법 #에이픽 #주소동일성판정 #주소중복
labels: [주소 동일성 판정 API, 주소 중복 확인, 에이픽 개발가이드, 주소 API, 같은 주소 판별, 도로명 지번 같은 주소, 배송지 중복 정리, 필지번호 비교, geo_compare_address, 에이픽]
status: ready
---
주소 동일성 판정 API는 도로명과 지번, 띄어쓰기와 약어처럼 표기만 다른 두 주소가 사실은 같은 곳일 때 중복 회원이나 중복 배송이 생기는 문제를 다룹니다. 에이픽의 개발가이드(geo_compare_address)는 두 주소를 각각 좌표로 바꿔 같은 필지에 속하는지, 같은 건물인지, 거리와 표기 유사도는 얼마인지 판정한다고 설명합니다. 이 글은 verdict 네 가지 값, sameParcel·sameBuilding·distanceM·similarity 필드, 두 주소 쌍마다 10P가 드는 구조가 비용에 미치는 영향을 문서 기준으로 정리했습니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니라 문서에 적힌 예시와 설명만 옮겼습니다.

![주소 동일성 판정 API 개발가이드 화면, 10P 단가와 POST 주소](images/g-compare-address-same-api/01.png)

*개발가이드 위쪽에서 POST 주소, Bearer 인증, 기본 단가 10P를 볼 수 있어요.*

## 주소 동일성 판정 API가 하는 일

문서의 소개는 "두 주소를 각각 좌표로 바꿔 같은 필지·같은 건물인지, 거리와 주소 표기 유사도는 얼마인지 판정한다. 고객·매물·배송지 중복을 정리할 때 쓴다"입니다. 도입 효과는 중복 회원·중복 주문을 주소로 걸러내는 것, 표기가 달라도 같은 건물을 매칭하는 것, 거리와 유사도로 애매한 건도 판단하는 것입니다. 사용처는 쇼핑몰 체험단의 중복 신청 차단, 보험사의 동일 주소 다중 청구 점검, CRM 고객 데이터의 중복 병합으로 적혀 있습니다.

한 번에 주소 하나 쌍만 비교한다는 점이 이 API의 성격을 정합니다. 주소 목록 전체를 묶는 기능은 같은 묶음의 주소록 중복·권역 정비 API(geo_address_cleanup)가 맡고, 이 API는 "이 두 개가 같은가"에 답하고 근거 문장까지 돌려주는 단건 판정입니다.

## 호출 개요

| 항목 | 문서에 적힌 값 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/geo_compare_address |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 10P · 건당(비교 한 쌍당) |
| 응답 시간 | 보통 3초 이내, 최대 22초. 시간 제한은 27초 이상 권장 |

## 요청 파라미터 3개

| 이름 | 타입 | 필수 | 문서의 설명 |
|---|---|---|---|
| addressA | string | 필수 | 첫 번째 주소. 최대 200자 |
| addressB | string | 필수 | 두 번째 주소. 최대 200자 |
| addrType | string | 선택 | 주소 유형(기본 auto). 허용값 auto·parcel·road |

addrType의 auto는 지번·도로명을 알아서 판단하고, parcel(jibun·지번)과 road(도로명)는 한쪽 기준으로만 찾습니다. 두 주소를 따로 지정하는 파라미터는 없으므로, 하나는 지번이고 다른 하나는 도로명인 쌍에는 auto가 어울립니다.

## verdict 네 가지 값

data.verdict는 판정 결과를 담는 문자열이고, 문서의 표는 네 가지입니다.

| verdict | 문서의 의미 |
|---|---|
| same_parcel | 필지번호가 같습니다 |
| near | 필지번호는 다르거나 확인되지 않았지만 두 지점이 50m 이내입니다 |
| different | 필지번호가 다르고 두 지점이 50m보다 멉니다 |
| not_found | 어느 한쪽 주소를 찾지 못해 비교가 어렵습니다. reasons에 어느 쪽인지 담깁니다 |

not_found는 오류가 아니라 정상 응답입니다. 이때 distanceM과 normalized는 null이며, 과금됩니다. 한쪽 주소가 틀렸다는 뜻이니 사용자에게 주소 재입력을 안내하는 분기로 연결하는 구조가 자연스럽습니다.

![주소 동일성 판정 API verdict same_parcel near 값 도해](images/g-compare-address-same-api/02.png)

*same_parcel, near, different, not_found 네 가지 판정 값을 정리했어요.*

## 판정에 쓰이는 필드

응답 필드는 문서 표 기준 59개이며, 판정에 직접 쓰는 것은 다섯 개입니다.

| 필드 | 설명 |
|---|---|
| data.sameParcel | 두 주소의 필지번호가 같으면 true. 한쪽이라도 필지번호를 확인하지 못하면 false |
| data.sameBuilding | 같은 필지이면서 건물명 등 상세 표기가 같으면 true |
| data.distanceM | 두 지점 거리(m, 소수 1자리) |
| data.similarity | 두 주소를 표준 표기로 바꾼 뒤 낱말이 겹치는 정도(0~1, 소수 3자리) |
| data.reasons | 판정 근거 문장 배열. 화면에 그대로 보여 줄 수 있음 |

그 밖에 data.a와 data.b에는 각 주소의 input, normalized, codes, point가 같은 구성으로 담깁니다. 문서가 덧붙인 설명 가운데 similarity 해석이 중요합니다. 같은 필지로 확인되면 표기가 달랐어도 1에 가깝게 나올 수 있으므로, 유사도 하나만 보고 판단하지 말고 sameParcel과 함께 보라는 취지입니다.

### 문서의 응답 예시 읽기

요청은 addressA가 "서울특별시 강남구 역삼동 808", addressB가 "서울특별시 강남구 테헤란로 152"입니다. 응답은 verdict가 same_parcel, sameParcel이 true, sameBuilding이 false, distanceM이 0, similarity가 1입니다. 흥미로운 지점은 b의 normalized가 "서울특별시 강남구 역삼동 808"로 정리되어 도로명 입력이 지번으로 풀린다는 점이고, 두 주소의 pnu가 1168010100108080000으로 같아서 reasons에 "필지번호가 같습니다."와 "두 지점 거리는 0m 입니다."가 담깁니다. sameBuilding이 false인 이유는 문서에 적혀 있지 않지만, 정의가 "건물명 등 상세 표기가 같을 때"이므로 두 주소에 상세 표기가 없는 경우로 읽힙니다. 이 해석은 정의에서 추정한 것입니다. 예시의 주소와 코드는 설명용 값입니다.

## 호출 예시

지번과 도로명 주소가 같은 곳인지 확인하는 첫 번째 예시입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_compare_address' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'addressA=서울특별시 강남구 역삼동 808' \
  --form-string 'addressB=서울특별시 강남구 테헤란로 152'
```

두 번째 예시는 배송지 중복 정리입니다. 약어가 섞인 도로명과 정식 표기의 지번 주소를 비교합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/geo_compare_address' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'addressA=서울 강남구 강남대로 396' \
  --form-string 'addressB=서울특별시 강남구 역삼동 858'
```

문서의 안내는 두 가지입니다. data.verdict가 same_parcel이면 같은 필지이고, near는 50m 이내의 다른 필지입니다. 배송지 중복 정리에서는 data.sameParcel이 true이면 하나로 합치고, 표기 차이는 data.similarity(0~1)로 봅니다.

아래는 문서의 파라미터와 값으로 이 글에서 구성한 분기 예시입니다. 공식 코드가 아닙니다.

```javascript
// verdict 별 처리 예시 - 키는 서버 환경변수에서만 읽는다
function decide(data) {
  switch (data.verdict) {
    case 'same_parcel': return data.sameBuilding ? 'merge' : 'review-unit'; // 같은 필지, 상세 표기까지 같으면 병합
    case 'near':        return 'review';        // 50m 이내 다른 필지: 사람이 확인
    case 'different':   return 'keep-separate';
    case 'not_found':   return 'ask-reenter';   // reasons 에 어느 쪽인지 담김
    default:            return 'review';
  }
}
```

same_parcel이어도 sameBuilding이 false이면 같은 필지 안의 다른 동·호나 다른 매장일 가능성이 남습니다. 위 코드가 병합 대신 검토로 보내는 이유입니다.

![주소 동일성 판정 API sameParcel sameBuilding 필드 도해](images/g-compare-address-same-api/03.png)

*판정에 쓰는 네 필드가 각각 무엇을 뜻하는지 정리했어요.*

## 쌍 단위 과금이 비용에 주는 영향 (기획 예시)

단가는 비교 한 쌍에 10P입니다. 주소가 n개인 목록에서 모든 쌍을 비교하면 n × (n - 1) ÷ 2쌍이 필요합니다. 계산해 보면 다음과 같습니다.

| 주소 수 | 전수 비교 쌍 | 포인트(쌍 × 10P) |
|---|---|---|
| 5개 | 10쌍 | 100P |
| 10개 | 45쌍 | 450P |
| 20개 | 190쌍 | 1,900P |

모두 제가 문서의 단가에 쌍 수를 곱한 계산입니다. 쌍 수가 주소 수의 제곱에 가깝게 늘기 때문에, 목록 전체의 중복을 찾는 작업에는 단건 비교보다 한 번에 50건을 묶는 주소록 중복·권역 정비 API가 문서상 40P로 더 적합해 보입니다. 이 API는 신규 가입 때 기존 회원 몇 명과만 비교하는 식의 "소수의 쌍"에 어울립니다. 어느 쪽이 더 낫다는 단정은 아니며 사용 장면에 따라 달라집니다.

## 오류와 과금

| 상황 | HTTP | data.error | 해결 |
|---|---|---|---|
| 주소 누락 | 400 | 비교할 두 주소가 필요합니다. | addressA와 addressB를 모두 보냄 |
| 주소 길이 초과 | 400 | 주소가 너무 깁니다. | 200자 이내로 줄임 |
| addrType 값 오류 | 400 | 주소 유형이 잘못됐습니다. | auto·parcel·road 중 하나 |
| 처리 시간 초과 | 408 | 처리 시간이 초과됐습니다. | 범위를 줄여 다시 시도 |
| 일시적 조회 실패 | 424 | 공간정보를 일시적으로 가져오지 못했습니다. | 잠시 후 같은 요청 |

위 실패는 api.cost가 0입니다. 인증은 401이고, 포인트가 부족하면 HTTP 200이어도 result.error가 있으면 실패이며 과금되지 않습니다.

## 한계와 문서에서 확인되지 않은 부분

- near의 50m 기준은 문서에 값이 있지만, 이 값을 바꾸는 파라미터는 없습니다.
- similarity가 몇 이상이면 같은 주소로 본다는 기준은 문서에 없습니다. 임계값은 서비스에서 정해야 합니다.
- 동·호수까지 같은 집인지 판정하는 기능은 적혀 있지 않습니다. sameBuilding은 건물명 등 상세 표기의 일치만 말합니다.
- 응답 필드 표의 일부 타입 표기(예: distanceM, similarity가 integer로 적혀 있음)는 설명의 소수 표기와 맞지 않습니다. 코드에서는 숫자(number)로 받는 것이 안전합니다.
- 응답 필드 표 일부 문구(예: data.a를 "'a' 관련 값을 묶은 객체"로 적은 줄)는 일반적인 설명이라, 구성은 응답 예시로 확인하세요.

## 이런 곳에 어울립니다 (기획 예시)

기획 예시 1. 체험단 신청의 중복 확인입니다. 신청서의 배송지를 이미 접수된 소수의 신청자와만 비교해 sameParcel이 true인 건을 담당자에게 알립니다.

기획 예시 2. 보험 청구의 동일 주소 점검입니다. 같은 기간 접수된 청구 두 건의 사고 장소를 비교하고, reasons 문장을 그대로 심사 메모에 붙입니다. 판단은 심사자가 합니다.

기획 예시 3. CRM 고객 병합입니다. 이름과 전화번호가 같은 후보 두 줄을 먼저 추리고, 주소만 이 API로 확인해 sameBuilding까지 true인 경우에만 병합 후보로 표시합니다.

![주소 동일성 판정 API 요청 파라미터와 verdict 표 화면](images/g-compare-address-same-api/04.png)

*스크롤한 화면에서 요청 예제와 파라미터 표 영역이 이어집니다.*

## 자주 묻는 질문

**Q. 한 번에 몇 쌍을 비교하나요?**
한 번에 한 쌍(addressA, addressB)입니다. 여러 쌍은 쌍마다 요청해야 합니다.

**Q. 주소를 못 찾으면 요금이 나가나요?**
한쪽을 못 찾으면 verdict가 not_found인 정상 응답이며 과금됩니다.

**Q. 지번과 도로명을 섞어 비교해도 되나요?**
문서의 첫 예시가 지번과 도로명의 조합이며, 같은 필지이면 same_parcel로 판정됩니다.

**Q. near는 같은 곳인가요?**
아닙니다. 필지번호가 다르거나 확인되지 않았지만 두 지점이 50m 이내라는 뜻입니다.

**Q. 거리 단위는 무엇인가요?**
distanceM은 미터이며 소수 1자리까지입니다.

![주소 동일성 판정 API 쌍 단위 비용 계산 도해](images/g-compare-address-same-api/05.png)

*주소 10개를 모두 비교하면 45쌍이라는 계산을 단가 10P와 함께 보여 줘요.*

## 마무리

주소 동일성 판정 API는 verdict, sameParcel, sameBuilding 세 값을 함께 읽어야 안전합니다. 먼저 문서의 두 예시로 same_parcel이 어떻게 나오는지 확인하고, 병합 규칙은 sameBuilding까지 true일 때로 시작해 보세요. 상세 명세는 [주소 동일성 판정 개발가이드](https://apick.app/dev_guide/geo_compare_address)에, 인증키 발급은 [시작하기 문서](https://apick.app/dev_guide/start)에 있습니다. 서비스 전체는 [에이픽](https://apick.app)에서 볼 수 있고, 단가는 이용 직전 다시 확인하세요.

#에이픽 #apick #주소동일성판정API #같은주소판별 #주소중복확인 #배송지중복 #geo_compare_address #주소API
