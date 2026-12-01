---
id: apick-20261130-g-parcel-tracking-api
title: 택배 배송조회 API 사용법, 운송장번호로 국내외 배송현황 조회 #에이픽 #택배배송조회API #운송장조회
labels: [택배 배송조회 API, 운송장번호 조회 API, 택배 추적 API, 에이픽, 택배 배송 조회 API 연동, 택배사 자동 판별, 국제우편 배송조회, parcel_tracking, apick, 배송 상태 코드]
status: ready
---
주문 상세 화면에 "배송 어디예요"를 바로 보여 주려면 택배사마다 다른 조회 화면과 응답 형식을 하나씩 연동해야 합니다. 택배 배송조회 API는 국내 택배부터 일본·중국·유럽 국제배송까지 운송장번호 하나로 배송현황과 이동내역을 같은 형식의 JSON으로 돌려주는 호출입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 택배사를 아는 경우의 지정조회와 모르는 경우의 자동조회, 무료인 택배사 목록 조회, 13가지 배송상태 값, 오류 코드와 10P 요금을 경로별로 나눠 설명합니다.

![택배 배송조회 API 개발가이드, POST 주소와 기본 단가 10P](images/g-parcel-tracking-api/01.png)

*개발가이드 위쪽에서 국내외 택배 배송현황 조회 소개와 POST 주소, 기본 단가 10P를 확인한 화면입니다.*

## 택배 배송조회 API의 세 가지 경로

문서에는 하나의 개발가이드 아래 세 개 경로가 묶여 있습니다. 모두 POST이며 Bearer 인증, multipart/form-data를 씁니다.

| 경로 | 용도 | 파라미터 | 요금 |
|---|---|---|---|
| `/rest/parcel_tracking` | 택배사를 알 때 지정조회 | `carrier`, `trackingNumber` (모두 필수) | 기본 단가 10P, 건당 |
| `/rest/parcel_tracking_auto` | 운송장번호만 알 때 자동조회 | `trackingNumber` (필수) | 문서에 경로별 단가 표기 없음 |
| `/rest/parcel_tracking_carriers` | 조회 가능한 택배사 목록 | 없음 | 파라미터가 없고 무료 |

문서는 호출할 때마다 그 시점의 최신 배송현황을 돌려준다고 설명합니다. 이 API를 쓰는 대표 장면으로는 쇼핑몰 주문상세의 배송 추적 화면, 고객센터 챗봇의 배송 문의 자동 응답, 물류 관제 대시보드의 지연 건 감시, 중고거래 앱의 안전결제 배송 확인이 소개됩니다.

## 지정조회와 자동조회, 무엇을 고를까

주문 시스템에 택배사 코드가 저장되어 있으면 지정조회가 빠르고 저렴하다고 문서가 안내합니다. 다만 앞의 표처럼 경로별 단가가 따로 적혀 있지 않아서 "저렴하다"가 얼마인지는 이 문서만으로는 알 수 없습니다. 사용자가 운송장번호만 입력하는 화면이라면 자동조회로 택배사를 판별하고, 판별된 택배사를 `data.carrier.code`에서 읽어 저장해 두었다가 다음부터는 지정조회로 바꾸라는 것이 문서의 흐름입니다.

| 상황 | 쓸 경로 | 문서의 설명 |
|---|---|---|
| 주문 DB에 택배사 코드가 있음 | 지정조회 | `carrier=cj`처럼 코드를 함께 보냄 |
| 고객이 번호만 입력함 | 자동조회 | 택배사를 판별해 조회, 코드는 `data.carrier.code`에 담김 |
| 국제우편 번호 (영문 2자 + 숫자 9자 + 국가코드 2자) | 자동조회 | 예: `EE123456789JP` |
| 일본 택배사의 숫자 10·12자리 번호 | 지정조회 | 자동조회 되지 않으므로 `yamato_japan`·`japan_post`로 지정 |
| 자동조회가 택배사를 못 찾음 | 지정조회 | `UNSUPPORTED_CARRIER`가 오면 택배사를 사용자가 고르게 한 뒤 조회 |

운송장번호는 하이픈 없이 숫자만 입력하는 것을 권장하며, 택배사별 자릿수와 형식은 서로 다릅니다. 응답의 `data.trackingNumber`는 하이픈을 빼고 대문자로 맞춘 값입니다.

![택배 배송조회 API 지정조회 자동조회 택배사 목록 경로](images/g-parcel-tracking-api/02.png)

*지정조회, 자동조회, 택배사 목록 세 경로의 용도를 정리한 도해입니다.*

## 호출 예시

문서의 요청 예제와 사용 예시를 바탕으로 세 경로를 한 번씩 호출하는 예를 모았습니다.

```bash
# 1) 택배사를 알 때: CJ대한통운 지정조회
curl --fail-with-body --request POST 'https://apick.app/rest/parcel_tracking' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'carrier=cj' \
  --form-string 'trackingNumber=123456789012'

# 2) 택배사를 모를 때: 자동조회
curl --fail-with-body --request POST 'https://apick.app/rest/parcel_tracking_auto' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'trackingNumber=123456789012'

# 3) 조회 가능한 택배사 목록 (파라미터 없음)
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/parcel_tracking_carriers' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

## 응답 구조: status, lastEvent, events

지정조회와 자동조회는 같은 형식으로 응답합니다. 문서의 정적 예시에서 `data`는 `carrier`(코드와 이름), `trackingNumber`, `status`, `carrierStatus`, `queriedAt`, `lastEvent`, `events`, `success`로 구성됩니다.

| 필드 | 설명 |
|---|---|
| `carrier` | 택배사 코드와 표시 이름. 코드는 이후 조회의 `carrier` 값으로 사용 |
| `status` | 정규화된 상태 코드(아래 13가지 중 하나) |
| `carrierStatus` | 택배사가 표시한 문구 그대로. 화면에는 이 문구를 쓰라고 안내 |
| `queriedAt` | 조회 시각(ISO 8601) |
| `lastEvent` | 가장 최근 이력. 없으면 null. 구조는 `events[]`와 같음 |
| `events` | 이력 배열. 오래된 순서에서 최신 순서. 없으면 빈 배열 |
| `requestedCarrier`, `actualCarrier` | 요청한 택배사가 다른 택배사에 배송을 맡긴 경우에만 옴 |

각 이벤트에는 `time`, `location`, `status`, `carrierStatus`, `description`이 들어 있습니다. 문서 화면에는 응답 필드가 28개로 표시되며 12개는 접힌 하위 필드라 이 글은 예시에서 확인되는 이름만 다룹니다. 개인정보 보호를 위해 수취인 이름·전화번호·상세주소 등은 응답에 포함하지 않는다고 문서가 밝힙니다.

## 배송상태 status 13가지

`data.status`와 `events[].status`는 아래 값 중 하나만 반환합니다. 택배사별 원문 문구는 `carrierStatus`에 담깁니다.

| status | 의미 |
|---|---|
| `INFO_RECEIVED` | 접수·발송준비·수거지정 등 집화 전 |
| `PICKED_UP` | 집화 완료 |
| `AT_ORIGIN` | 출발지 거점 도착·처리 |
| `IN_TRANSIT` | 이동 중(간선·터미널·상하차 등) |
| `AT_HUB` | 허브·교환국 등 주요 거점 도착 |
| `AT_DESTINATION` | 배송지 인근 거점 도착 |
| `OUT_FOR_DELIVERY` | 배송 출발(배달원 배송 중) |
| `DELIVERED` | 배달 완료 |
| `DELIVERY_FAILED` | 배달 실패·미배달(부재 등) |
| `EXCEPTION` | 예외(취소·분실·지연·사고 등) |
| `RETURNING` | 반송 진행 중 |
| `RETURNED` | 반송 완료 |
| `UNKNOWN` | 정규화 불가(원문 상태만 `carrierStatus`로 제공) |

아래는 이 글을 위해 문서의 상태 이름으로 만든 Python 예시이며 에이픽 제공 코드가 아닙니다. 고객 화면에 보일 문구는 택배사 원문 `carrierStatus`를 쓰고, 내부 처리 분기만 `status`로 나눕니다.

```python
DONE = {"DELIVERED", "RETURNED"}
NEEDS_ACTION = {"DELIVERY_FAILED", "EXCEPTION", "RETURNING"}

def handle(data):
    if data["status"] in DONE:
        mark_order_delivered(data["trackingNumber"])     # 직접 구현
    elif data["status"] in NEEDS_ACTION:
        open_cs_ticket(data["trackingNumber"], data["carrierStatus"])
    return data["carrierStatus"]   # 고객 화면에는 택배사 문구 그대로
```

![택배 배송조회 API 요청 예제와 응답 예시, 배송상태와 이동내역](images/g-parcel-tracking-api/03.png)

*스크롤 화면에서 요청 예제와 배송상태·이동내역이 담긴 응답 예시를 확인한 화면입니다.*

## 오류 코드: data.code 14가지

배송정보를 찾지 못했거나 조회에 실패하면 `data.error`(안내 문구)와 `data.code`가 담기며 요금이 차감되지 않습니다. 처음 보는 `data.code`가 와도 `data.error`가 있으면 실패로 처리하라는 안내가 있습니다. 문서의 14개 코드를 성격별로 묶었습니다.

| 성격 | 코드 | 문서의 대처 |
|---|---|---|
| 입력 문제 | `INVALID_TRACKING_NUMBER` | 영문·숫자·하이픈만으로 다시 보냄. 같은 번호의 재시도는 같은 결과 |
| 택배사 문제 | `UNSUPPORTED_CARRIER` | 택배사 목록의 code로 지정조회 |
| 발송 직후 | `NOT_FOUND` | 번호·택배사 확인. 발송 직후라면 몇 시간 뒤 다시 조회 |
| 일시적 지연·장애 | `UPSTREAM_TIMEOUT`, `UPSTREAM_NETWORK_ERROR`, `UPSTREAM_UNAVAILABLE`, `RESPONSE_CHANGED`, `PARSE_FAILED`, `INTERNAL_ERROR` | 잠시 후 다시 조회. 계속되면 문의 |
| 조회 제한 | `UPSTREAM_RATE_LIMITED`, `UPSTREAM_BLOCKED` | 몇 분 뒤 다시 조회. 같은 번호의 짧은 간격 반복은 쉼 |
| 조회 대상 밖 | `LOGIN_REQUIRED`, `AUTH_REQUIRED`, `PUBLIC_TRACKING_UNAVAILABLE` | 목록에 없음. 택배사 앱·홈페이지에서 확인 |

`LOGIN_REQUIRED`는 택배사 회원 로그인 후에만 볼 수 있는 운송장, `AUTH_REQUIRED`는 이름·전화번호 같은 본인확인이 필요한 운송장입니다. 이런 운송장은 이 API로 조회할 수 없으므로, 화면에서는 택배사 앱이나 홈페이지로 안내하는 대체 문구를 준비해 두어야 합니다. 공통 인증·포인트 오류(HTTP 401, 포인트 부족의 `result.error`, 424)와 폼 입력 오류는 다른 에이픽 API와 같으며 [시작하기 가이드](https://apick.app/dev_guide/start)에 정리되어 있습니다.

## 택배사 목록: 36곳과 점검 중 2곳

`/rest/parcel_tracking_carriers`는 파라미터가 없고 무료이며, 지금 조회 가능한 택배사는 `activeCarriers`, 점검 중인 택배사는 `maintenanceCarriers`에 담깁니다. 문서 화면의 표에는 2026. 11. 30. 오후 8:15:01 반영 기준으로 정상조회 가능 36개, 점검중 2개가 표시되어 있습니다. 앞쪽 일부와 국제 쪽 일부를 옮겼습니다.

| 택배사 | carrier 코드 |
|---|---|
| CJ대한통운 | `cj` |
| 한진택배 | `hanjin` |
| 롯데글로벌로지스 | `lotte` |
| 로젠택배 | `logen` |
| 우체국 국내등기/소포 | `epost_domestic` |
| 경동택배 | `kdexp` |
| EMS 국제우편 | `ems_international` |
| 일본우편(Japan Post) | `japan_post` |
| 야마토운수(일본) | `yamato_japan` |
| TNT Express | `tnt` |

점검 중으로 표시된 곳은 건영택배(`kunyoung`)와 발렉스 특수물류(`valex`)입니다. 상태 값은 `ACTIVE`(조회 가능), `MAINTENANCE`(점검 중), `CHECKING`(확인 중), `UNAVAILABLE`(상태 정보 없음) 네 가지이고, 목록 응답에는 `stale`(상태 정보가 갱신 기준을 넘겼는지), `aliases`(같은 택배사의 다른 이름), `publicTracking`(택배사가 고객용 조회 페이지를 공개하는지) 같은 필드가 있습니다. 고객이 입력한 택배사 이름을 `aliases`와 맞춰 코드로 바꾸는 용도로 쓰라는 안내가 문서에 있습니다. 목록은 수시로 바뀔 수 있으니 이 글의 표를 코드에 고정하지 말고 이 API로 내려받아 쓰세요.

## 요금 계산과 활용 장면 (기획 예시)

요금은 지정조회 기준 건당 10P이고 실패는 과금되지 않으며 목록 조회는 무료입니다. 아래는 문서의 단가로 만든 기획 예시이며 실제 이용 사례가 아닙니다. 쇼핑몰이 배송 중인 주문 300건을 하루 두 번 갱신한다면 300 × 2 × 10P = 6,000P입니다. 이미 배달 완료(`DELIVERED`)가 된 주문은 조회 대상에서 빼면 호출 수가 빠르게 줄어듭니다. 점검 중인 택배사로 가는 주문은 목록 API로 미리 확인해 조회를 미루면 실패 호출 자체를 줄일 수 있습니다. 자동조회의 단가는 문서에 따로 적혀 있지 않으므로 사용량이 큰 경우에는 `api.cost`로 실제 차감을 확인하세요.

![택배 배송조회 API 단가 10P와 택배사 36곳 현황](images/g-parcel-tracking-api/04.png)

*지정조회 단가, 배송상태 값 수, 조회 가능 택배사 수, 점검 중 택배사 수를 요약한 도해입니다.*

## 문서 안에서 어긋나 보이는 부분

해석하지 않고 병기합니다. 첫째, 파라미터 표의 `carrier` 예시는 `epost-domestic`(하이픈)이고 사용 예시 2도 같은 값을 쓰지만, 택배사 목록 표의 코드는 `epost_domestic`(밑줄)입니다. 문서는 "택배사 코드는 목록 조회 결과의 code 값을 그대로 쓴다"고 하므로 목록 값을 따르는 편이 안전합니다. 둘째, 개요에는 "전체 3개 경로"라고 하면서 요금은 기본 단가 10P 한 가지만 표시합니다. 셋째, 응답 필드 개수 표시(28개)와 달리 12개가 접혀 있어 전체 확인은 [원문 가이드](https://apick.app/dev_guide/parcel_tracking)에서 하셔야 합니다.

개인정보와 관련해서는 운송장번호가 수취인과 연결된 정보라는 점을 기억하세요. 이 API는 수취인 이름·전화번호·상세주소를 응답에서 빼지만, 내 서비스가 주문자 정보와 운송장번호를 함께 보관한다면 그 보관은 서비스의 책임입니다. 고객 동의와 보관 기준, 관련 법령은 직접 확인하고 법률 판단은 전문가와 상의하세요.

![택배 배송조회 API 연동 점검 목록](images/g-parcel-tracking-api/05.png)

*배송조회를 연동할 때 확인할 다섯 가지 항목입니다.*

## 자주 묻는 질문

**운송장번호만 있으면 택배사를 몰라도 되나요?**
자동조회 경로가 택배사를 판별합니다. 판별 결과는 `data.carrier.code`에 담기며, 못 찾으면 `UNSUPPORTED_CARRIER`입니다.

**발송 직후 번호를 넣었더니 NOT_FOUND가 와요.**
문서는 배송정보가 집화 이후에 조회된다고 설명하며, 발송 직후라면 몇 시간 뒤 다시 조회하라고 안내합니다. 이 경우 과금은 없습니다.

**수취인 이름이나 주소도 받을 수 있나요?**
받을 수 없습니다. 수취인 이름·전화번호·상세주소 등은 개인정보 보호를 위해 응답에서 제외됩니다.

**택배사 목록 조회에도 포인트가 드나요?**
문서에는 파라미터가 없고 무료라고 적혀 있습니다.

## 정리와 공식 문서 링크

택배 배송조회 API는 지정조회·자동조회·택배사 목록 세 경로로 국내외 운송장을 같은 형식으로 조회하며, 지정조회는 건당 10P입니다. 택배사 코드는 목록 API 값을 쓰고, 화면 문구는 `carrierStatus`, 내부 분기는 13가지 `status`로 나누면 구조가 단순해집니다. 최신 명세는 [택배 배송조회 개발가이드](https://apick.app/dev_guide/parcel_tracking)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있으며, 가격과 택배사 현황은 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #택배배송조회API #운송장번호조회 #택배추적API #택배사자동판별 #국제우편조회 #배송상태코드
