---
id: apick-20261130-g-hometax-biz-bundle-results-failures
title: 사업자 국세 통합 결과조회 API, 900P 묶음의 failures 읽는 법 #에이픽 #사업자국세통합조회 #국세API
labels: [사업자 국세 통합 결과조회 API, 국세 통합조회, 에이픽 개발가이드, 에이픽, get_hometax_biz_bundle, 사업자 국세 자료 조회, 국세 묶음 조회 API, results failures 응답, 간편인증 조회 API, 에이픽 국세 API]
status: ready
---
사업자 국세 자료를 여러 종류 받아야 하는 서비스는 조회마다 인증과 호출을 따로 설계하느라 흐름이 길어지기 쉽습니다. 에이픽의 사업자 국세 통합 결과조회 API(`get_hometax_biz_bundle`)는 요청 한 번에 묶음 단가 900P를 차감하고, 구성원별 성공(`results`)과 실패(`failures`)를 한 응답에 담아 돌려준다고 개발가이드에 적혀 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 묶음이 하는 일, 실패를 읽는 순서, 문서만으로는 확인되지 않는 부분을 나누어 설명합니다.

![사업자 국세 통합 결과조회 API 개발가이드 상단, 900P 묶음 조회](images/g-hometax-biz-bundle-results-failures/01.png)

*개발가이드 상단에는 API 이름, POST 주소, 인증·요청 형식·응답 형식과 기본 단가 900P가 표기되어 있습니다.*

## 사업자 국세 통합 결과조회 API가 하는 일

개발가이드 상단 설명은 "인증요청이 반환한 transactionId 로 조회 결과를 확인합니다. 결과가 준비되면 표준화된 형식으로 반환합니다. 접수 때 고른 조회의 결과만 담깁니다."로 시작합니다. 같은 페이지의 이용 전 확인 문단은 이 묶음이 요청 한 번으로 담긴 조회를 함께 받는 형태이고, 접수·인증 대기 단계가 없으며, 응답에 구성원별 성공(`results`)과 실패(`failures`)가 함께 돌아온다고 설명합니다.

정리하면 일반 간편인증 조회처럼 `req_` 경로로 인증을 보내고 `get_` 경로로 기다리는 두 단계가 아니라, `get_hometax_biz_bundle` 한 경로가 곧 조회라는 설명입니다. 간편인증 두 단계 흐름 자체는 [에이픽 간편인증 공통 가이드](https://apick.app/dev_guide/data)에 따로 정리되어 있으므로 이 글에서는 반복하지 않고, 이 묶음에서만 다른 점에 집중합니다.

![사업자 국세 통합 결과조회 API results failures 구조 도해](images/g-hometax-biz-bundle-results-failures/02.png)

*요청 한 번의 응답에 results와 failures, api.cost가 함께 오는 구조를 정리한 도해입니다.*

## 호출 개요

| 항목 | 개발가이드 표기 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/get_hometax_biz_bundle` |
| 인증 | Bearer 키 (`Authorization: Bearer YOUR_API_KEY`) |
| 요청 형식 | form-data (`multipart/form-data`) |
| 응답 | JSON |
| 경로 | 1개 |
| 요금 | 기본 단가 900P · 건당, 묶음 단가가 한 번 차감 |
| 요청 파라미터 | 33개 · 필수 10 |
| 응답 필드 | 11개 |

공식 문서는 [사업자 국세 통합 결과조회 개발가이드](https://apick.app/dev_guide/data_hometax_biz_bundle)입니다. 인증키는 서버 환경변수에 두고 브라우저나 앱에 넣지 말라는 연동 팁이 함께 적혀 있습니다.

## 요청 파라미터 33개를 읽는 순서

파라미터 표에는 33개가 한꺼번에 나옵니다. 아래는 역할별로 묶은 것이며, 이름과 설명은 문서 표기를 요약했습니다.

| 묶음 | 파라미터 | 문서 설명 요약 |
|---|---|---|
| 항목 선택 | `products` (선택, array) | 받을 항목을 상품 키 또는 한글 이름으로 고름. 안 주면 전체를 받고 전체 단가로 과금, 주면 고른 항목만 인증·조회하고 고른 항목 단가의 합으로 과금 |
| 대상 사업자 | `businessNo`, `business_no` (둘 다 필수) | 사업자등록번호 10자리 문자열. 빼거나 빈 값이면 거부 |
| 사업자 구분 | `business_type` (선택) | `corporate`(법인)는 공동인증서 필수, `personal`(개인)은 간편인증·공동인증서 모두 가능, 없으면 `personal` |
| 인증 수단 | `auth_type`, `certificate_id`, `cert_file`, `key_file`, `cert_password` (선택) | 공동인증서 파일을 base64로 보내면 등록 없이 바로 인증. 비밀번호는 이번 인증에만 쓰고 보관하지 않는다고 적힘 |
| 기간·연도 | `businessYear`, `year`(필수), `period`, `from`, `to`, `start_month`, `end_month` | 귀속연도 4자리, 과세기간(1기·2기·연간), 조회 연월 `YYYY-MM` 범위 등 |
| 증명 발급 옵션 | `use_purpose`, `submit_to`, `delivery`(모두 필수), `cert_type`(필수), `itrf_cd`(필수), `quantity`, `engl_yn`, `issuance`, `format`, `email`, `fax_no`, `wallet_address` | 사용용도·제출처 코드는 모르면 `99`, 교부방법은 문서를 응답으로 받으므로 보통 `06` |
| 거래 확인 | `approval_nos`(필수, array), `keyword` | 확인할 승인번호 최대 100건, 거래처 이름 일부 필터(40자 이내) |
| 사업자 바인딩 | `bind_id`, `agreed` | 이미 확인한 사업자 바인딩 ID, 바인딩이 없을 때 사업자 정보 확인 동의 |
| 거래 ID | `transactionId` (필수) | 동일 상품의 `req_hometax_biz_bundle` 응답에서 받은 소문자 16진수 32자리 |

표시된 필수는 `businessNo`, `business_no`, `use_purpose`, `submit_to`, `delivery`, `year`, `cert_type`, `itrf_cd`, `approval_nos`, `transactionId`로 모두 열 개입니다. 여러 조회의 입력을 한 표에 합쳐 놓은 모양으로 보이지만, 문서가 그렇게 설명하지는 않습니다. 그래서 실제 호출에서 어떤 값이 반드시 필요한지는 아래 "확인되지 않는 부분" 절을 먼저 읽고 판단하세요.

## 호출 예시와 결과 처리 코드

개발가이드의 cURL 예제는 모든 파라미터를 `…` 자리표시로 나열합니다. 아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 값은 모두 자리표시이고, 실제로 어떤 항목이 필요한지는 선택한 `products`에 따라 달라질 수 있습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/get_hometax_biz_bundle' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'products=<받을 항목의 상품 키 또는 한글 이름>' \
  --form-string 'businessNo=<사업자등록번호 10자리>' \
  --form-string 'business_no=<사업자등록번호 10자리>' \
  --form-string 'business_type=personal' \
  --form-string 'year=<귀속연도 4자리>' \
  --form-string 'use_purpose=99' \
  --form-string 'submit_to=99' \
  --form-string 'delivery=06'
```

응답을 받은 뒤 처리 순서는 문서의 오류 코드 절이 안내하는 순서와 같습니다. HTTP 상태, `api.success`, `data` 안의 업무 결과, `api.cost` 순으로 봅니다.

```python
# 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아님
import os, requests

form = {
    "businessNo": (None, "<사업자등록번호 10자리>"),
    "business_no": (None, "<사업자등록번호 10자리>"),
    "use_purpose": (None, "99"),
    "submit_to": (None, "99"),
    "delivery": (None, "06"),
}
res = requests.post(
    "https://apick.app/rest/get_hometax_biz_bundle",
    headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
    files=form,
    timeout=30,
)
body = res.json()
data, api = body.get("data", {}), body.get("api", {})
if data.get("error"):
    print("입력·처리 오류", res.status_code, data["error"], "차감", api.get("cost"))
else:
    ok = data.get("results") or {}
    ng = data.get("failures") or {}
    print("성공 구성원", list(ok), "실패 구성원", ng, "차감", api.get("cost"))
```

## 응답 필드와 results·failures 읽는 법

| 필드 | 타입 | 문서 설명 요약 |
|---|---|---|
| `data.success` | boolean | 업무 처리까지 정상 완료되었는지. 구성원이 하나도 성공하지 못하면 `false` |
| `data.product` | string | 조회한 상품 코드 (예시는 `hometax_biz_bundle`) |
| `data.members` | array | 이 묶음에 담긴 구성원 코드 목록, 없으면 빈 배열 |
| `data.results` | object | 성공한 구성원의 조회 결과 |
| `data.failures` | object | 실패한 구성원의 오류. 구성원 코드가 키, 안내 문구가 값. 실패가 없으면 `{}` |
| `api.success` | boolean | 서버가 요청을 정상 처리했는지. `true`여도 업무 결과는 실패일 수 있음 |
| `api.cost` | integer | 실제 차감 포인트. 정산은 이 값 기준 |
| `api.ms`, `api.pl_id` | integer | 처리 시간(ms), 포인트 차감 기록 ID |

오류 코드 절의 복구 표는 묶음 전용 상황을 이렇게 나눕니다.

| 상황 | HTTP | 코드 | 문서의 해결 안내 |
|---|---|---|---|
| 구성원 일부가 실패 | 200 | 없음 (`failures`에 문구) | 성공한 구성원 결과는 그대로 받고, 실패한 구성원의 입력을 확인해 다시 요청 |
| 구성원 전부가 실패 | 200 | 없음 (`success: false`) | `failures` 안내를 확인해 입력을 고친 뒤 다시 요청 |
| 묶음이 준비 중 | 503 | `NATIVE_BUNDLE_UNAVAILABLE` | 잠시 뒤 다시 요청, 같은 응답이 이어지면 문의게시판 |
| 서버 처리 오류 | 500 | `NATIVE_BUNDLE_FAILED` | 잠시 뒤 다시 요청, 반복되면 문의게시판 |
| `/rest/req_<묶음>`으로 호출 | 400 | `NATIVE_BUNDLE_NO_AUTH` | 이 묶음은 인증요청 단계가 없으므로 `/rest/get_hometax_biz_bundle`로 요청 |

여기에 공통 오류가 더해집니다. API키가 유효하지 않거나 허용되지 않은 IP, 비활성화된 계정은 401, 포인트 부족은 HTTP 200이어도 `result.error`가 있으면 실패입니다. 입력 형식 문제는 `FORM_DATA_INVALID`, `FORM_DATA_FIELD_CONFLICT`, `MULTIPART_LIMIT_OR_PARSE_ERROR`로 구분됩니다. 업무 실패 응답은 `data.error`와 `data.success=0`을 돌려주며 이때 `api.cost`는 0이라고 적혀 있습니다. 문서는 400은 값을 고친 뒤 다시 요청하고, 408·424는 잠시 후 한 번만 다시 시도하며 같은 입력의 짧은 간격 자동 반복은 하지 말라고 안내합니다.

![사업자 국세 통합 결과조회 API 요청 예제와 응답 예시 화면](images/g-hometax-biz-bundle-results-failures/03.png)

*스크롤 화면에는 API 요청 박스와 cURL 요청 예제, 응답 예시의 시작 부분이 보입니다.*

## 요금: 묶음 단가 900P는 한 번 차감

| 상황 | 문서 표기 |
|---|---|
| 기본 단가 | 900P · 건당 |
| 차감 시점 | 요청이 처리되면 묶음 단가가 한 번 차감 |
| 항목 선택 시 | `products`를 주면 고른 항목 단가의 합으로 과금, 안 주면 전체 단가 |
| 이용 조건 | 최소 1회 결제 후 충전 포인트로 이용 (무료 포인트 제외) |
| 실제 금액 확인 | 응답의 `api.cost`, 상세 요금은 요금정책 화면 |

같은 문서 안에 "묶음 단가 900P가 한 번 차감"이라는 표기와 "고른 항목 단가의 합으로 과금"이라는 표기가 함께 있습니다. 두 문장이 어떤 조건에서 각각 적용되는지는 문서에 풀이되어 있지 않으니, 처음에는 소량으로 호출해 `api.cost`를 확인하고, 화면의 표시 단가가 아니라 응답 값으로 정산하세요.

## 문서에서 확인되지 않는 부분과 어긋나는 표기

이 문서를 읽으며 해석하지 않고 병기해 둘 부분입니다.

- **인증요청 단계의 유무**: 상단 설명과 파라미터 표(`transactionId` 필수, `req_hometax_biz_bundle` 응답에서 받는다고 적힘)는 인증요청이 있는 것처럼 읽히지만, 이용 전 확인과 오류 표는 인증요청 단계가 없고 `req_` 호출은 400 `NATIVE_BUNDLE_NO_AUTH`라고 적습니다. cURL 예제에도 `transactionId`가 없습니다.
- **묶음 구성**: "이 묶음에는 아래 0종 조회가 들어 있습니다", 응답 예시의 `members`가 빈 배열입니다. 어떤 조회가 몇 종 들어 있는지 이 문서 본문만으로는 알 수 없습니다.
- **`data.success`의 형식**: 필드 설명은 정수 코드(1·0)처럼 쓰여 있지만 예시는 `true`입니다.
- **중복되는 이름**: `businessNo`와 `business_no`가 둘 다 필수로 표기됩니다.

구성원 목록과 항목별 단가는 개발가이드의 "받을 수 있는 항목" 영역에 있다고 안내되는데, 이 글이 정리한 시점의 공개 화면에는 비어 있었습니다. 필요한 항목이 정해졌다면 화면의 테스트 API 또는 문의게시판으로 구성과 단가를 먼저 확인하세요.

![사업자 국세 통합 결과조회 API 문서 표기 비교](images/g-hometax-biz-bundle-results-failures/04.png)

*같은 문서 안에서 서로 다르게 읽히는 네 가지 표기를 표로 나란히 놓았습니다.*

## 개인정보·사업자정보 유의

이 API는 사업자 본인 또는 위임받은 이용자의 동의를 전제로 하는 국세 조회입니다. 문서에 따르면 공동인증서 파일(`cert_file`, `key_file`)과 비밀번호(`cert_password`)를 요청에 실을 수 있고, 비밀번호는 이번 인증에만 쓰고 보관하지 않는다고 합니다. 그렇더라도 인증서와 비밀번호, 사업자등록번호, 조회 결과는 로그와 분석 도구에 남기지 않는 것이 안전합니다. 호출은 서버에서만 하고, 인증키는 서버 환경변수에 두며, 조회 결과의 보관 기간과 접근 권한은 서비스 내부 기준과 관련 법령을 확인해 정하세요. 조회 결과는 세무 판단이 아니라 자료입니다. 세액 계산이나 신고 판단은 세무 전문가의 영역입니다.

![사업자 국세 통합 결과조회 API 도입 전 확인 체크리스트](images/g-hometax-biz-bundle-results-failures/05.png)

*구성·인증 수단·실패 기록·정산·키 보관 다섯 가지를 점검 순서로 적었습니다.*

## 활용 장면 (기획 예시)

아래는 기획 예시이며 실제 고객 사례가 아닙니다.

- 사업자 고객 온보딩 화면에서 "필요한 국세 자료 고르기" 체크박스를 두고, 체크한 항목 이름을 `products`로 넘기는 구성. 선택 결과에 따라 과금이 달라질 수 있으므로 화면에 응답의 `api.cost`를 기록해 둡니다.
- 일부 구성원만 실패했을 때 전체 재요청 대신 `failures`에 나온 항목 입력만 고쳐 다시 요청하는 재처리 큐. 성공한 구성원 결과는 먼저 저장합니다.
- 운영 대시보드에서 `failures` 문구를 그대로 집계해 자주 나오는 입력 오류를 찾는 용도.

## 자주 묻는 질문

**접수 단계가 없다는데 인증은 어떻게 하나요?**
문서에는 `auth_type`, `certificate_id`, 공동인증서 파일 파라미터와 `business_type` 규칙이 적혀 있습니다. 개인 사업자는 간편인증·공동인증서가 모두 가능하고 법인은 공동인증서가 필수라고 나옵니다. 이 묶음에서 간편인증 승인을 어떻게 받는지는 문서에 별도 설명이 없습니다.

**일부가 실패하면 요금은 어떻게 되나요?**
문서는 실패한 구성원의 오류가 `failures`로 오고 성공한 구성원 결과는 그대로 받는다고 적습니다. 일부 실패 시 차감액은 표로 풀이되어 있지 않으니 `api.cost`로 확인하세요. 업무 실패 응답(`data.error`)은 차감이 0이라고 적혀 있습니다.

**테스트는 어떻게 하나요?**
개발가이드 메뉴에 "테스트 API (포인트 없이 호출)" 항목이 있습니다. 이 문서의 예시 응답은 정적 연동 예시이며 실제 계정과 개인정보를 조회하지 않는다고 적혀 있습니다. 테스트 API가 이 묶음을 어디까지 다루는지는 이 문서에 설명이 없으니 해당 안내에서 확인하세요.

**무료 포인트로 쓸 수 있나요?**
문서에는 최소 1회 결제 후 충전 포인트로 이용할 수 있고 무료 포인트는 제외라고 적혀 있습니다.

## 마무리와 공식 문서

사업자 국세 통합 결과조회 API는 한 번의 요청으로 묶음을 받고 `results`와 `failures`로 성공과 실패를 나눠 읽는 구조입니다. 다만 이 글이 정리한 2026-11-30 공개 문서에서는 구성원 목록이 비어 있고 인증요청 단계에 대한 표기가 서로 달라, 도입 전 구성과 단가 확인이 필요합니다. 자세한 내용은 [에이픽 바로가기](https://apick.app)와 [공식 개발가이드](https://apick.app/dev_guide/data_hometax_biz_bundle)에서 최신 값을 확인하세요.

#에이픽 #apick #사업자국세통합결과조회API #get_hometax_biz_bundle #국세통합조회 #묶음조회 #failures #개발가이드
