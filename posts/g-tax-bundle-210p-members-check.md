---
id: apick-20261130-g-tax-bundle-210p-members-check
title: 국세 신고·납부 통합 결과조회 API, 210P 묶음 구성 확인법 #에이픽 #국세통합결과조회 #국세API
labels: [국세 신고·납부 통합 결과조회 API, 국세 통합조회, 에이픽 개발가이드, 에이픽, get_tax_bundle, 국세 신고 납부 통합조회, 국세 묶음 조회 API, 국세 통합조회 210P, results failures, 간편인증 조회 API]
status: ready
---
국세 신고 자료와 납부 자료를 함께 봐야 하는 화면에서는 조회를 두 번 나누어 호출할지, 묶음으로 한 번에 받을지부터 정해야 합니다. 에이픽의 국세 신고·납부 통합 결과조회 API(`get_tax_bundle`)는 요청 한 번에 묶음 단가 210P를 차감하고, 구성원별 성공과 실패를 함께 돌려준다고 개발가이드에 적혀 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 문서가 짧은 만큼 적힌 것과 비어 있는 것을 구분해, 파라미터 6개, 응답 구조, 개별 조회와의 비용 비교 방법을 설명합니다.

![국세 신고·납부 통합 결과조회 API 개발가이드 상단, 210P 묶음 조회](images/g-tax-bundle-210p-members-check/01.png)

*개발가이드 상단에는 API 이름, POST 주소, 인증·요청 형식과 기본 단가 210P가 표기되어 있습니다.*

## 국세 신고·납부 통합 결과조회 API 개요

| 항목 | 개발가이드 표기 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/get_tax_bundle` |
| 인증 | Bearer 키 |
| 요청 형식 | form-data(`multipart/form-data`) |
| 응답 | JSON |
| 경로 | 1개 |
| 요금 | 기본 단가 210P · 건당 (묶음 단가가 한 번 차감) |
| 요청 파라미터 | 6개 (필수 표기 없음) |
| 응답 필드 | 11개 |

이용 전 확인 문단은 "요청 한 번으로 담긴 조회를 함께 받습니다. 접수·인증 대기 단계가 없고, 응답에 구성원별 성공(`results`)·실패(`failures`)가 함께 돌아옵니다"라고 설명합니다. 요청 하나가 곧 조회이고 `polling`이 아니라는 안내도 있습니다. 간편인증을 쓰는 개별 조회의 두 단계 흐름은 [에이픽 간편인증 공통 가이드](https://apick.app/dev_guide/data)를 참고하세요. 이 API의 원문은 [국세 신고·납부 통합 결과조회 개발가이드](https://apick.app/dev_guide/data_tax_bundle)입니다.

## 요청 파라미터 6개는 모두 인증 입력

이 문서의 파라미터 표는 여섯 줄이 전부이고, 모두 선택입니다.

| 파라미터 | 타입 | 문서 설명 |
|---|---|---|
| `business_type` | string | 사업자 구분. `corporate`(법인)는 공동인증서 필수, `personal`(개인)은 간편인증·공동인증서 모두 가능, 없으면 `personal` |
| `certificate_id` | string | 등록한 공동인증서 ID. 없으면 기본 인증서를 씀 |
| `auth_type` | string | 인증 방식 `certificate`(공동인증서) 또는 `simple`(간편인증). 없으면 `business_type`·`certificate_id`로 정함 |
| `cert_file` | string | 공동인증서 인증서 파일(`signCert.der`)을 base64로. `key_file`·`cert_password`와 함께 보내면 등록 없이 바로 인증하며 `certificate_id`보다 우선 |
| `key_file` | string | 공동인증서 개인키 파일(`signPri.key`)을 base64로, `cert_file`과 함께 |
| `cert_password` | string | 공동인증서 비밀번호. 이번 인증에만 쓰고 보관하지 않는다고 적힘 |

눈에 띄는 점은 조회 기간, 귀속연도, 세목 코드 같은 입력이 이 표에 하나도 없다는 것입니다. 국세 납부·환급·체납조회와 신고내역조회 문서에는 `years` 같은 기간 입력이 따로 있습니다. 이 묶음이 기간을 어떻게 정하는지, 이름·생년월일·휴대전화처럼 간편인증을 요청할 때 필요한 값을 어디서 받는지는 문서에 적혀 있지 않습니다. `auth_type`에 `simple`이 있다는 사실만 확인됩니다.

![국세 신고·납부 통합 결과조회 API 210P 파라미터 6개 숫자 도해](images/g-tax-bundle-210p-members-check/02.png)

*묶음 단가 210P, 파라미터 6개, 요청 한 번, 구성원 0종 표시를 숫자로 정리했습니다.*

## 호출 예시

개발가이드 cURL 예제는 여섯 파라미터를 `…` 자리표시로 나열합니다. 아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 값은 모두 자리표시입니다.

```bash
# 공동인증서로 인증하는 경우의 호출 뼈대
curl --fail-with-body --request POST 'https://apick.app/rest/get_tax_bundle' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'business_type=personal' \
  --form-string 'auth_type=certificate' \
  --form-string "cert_file=$APICK_CERT_FILE_B64" \
  --form-string "key_file=$APICK_KEY_FILE_B64" \
  --form-string "cert_password=$APICK_CERT_PASSWORD"
```

```python
# 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아님
import os, requests

res = requests.post(
    "https://apick.app/rest/get_tax_bundle",
    headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
    files={"business_type": (None, "personal"), "auth_type": (None, "certificate"),
           "certificate_id": (None, "<등록한 인증서 ID>")},
    timeout=30,
)
body = res.json()
data, api = body.get("data", {}), body.get("api", {})
if data.get("error"):
    print("처리 오류", res.status_code, data["error"], "차감", api.get("cost"))
elif not data.get("success"):
    print("전부 실패", data.get("failures"))
else:
    print("성공", list((data.get("results") or {}).keys()), "실패", data.get("failures") or {})
    print("차감", api.get("cost"))
```

인증서 파일과 비밀번호는 환경변수나 비밀 저장소에서 읽고 코드와 로그에 남기지 마세요. 문서의 연동 팁도 인증키를 서버 환경변수에 두고 브라우저·앱에 넣지 말라고 안내합니다.

## 응답 필드와 오류 처리

| 필드 | 타입 | 문서 설명 요약 |
|---|---|---|
| `data.success` | boolean | 업무 처리까지 정상 완료 여부. 구성원이 하나도 성공하지 못하면 `false` |
| `data.product` | string | 상품 코드 (예시 `tax_bundle`) |
| `data.members` | array | 묶음에 담긴 구성원 코드 목록, 없으면 빈 배열 |
| `data.results` | object | 성공한 구성원의 결과. 자료가 없으면 빈 객체이거나 생략 |
| `data.failures` | object | 실패한 구성원 오류. 코드가 키, 안내 문구가 값. 없으면 `{}` |
| `api.success` | boolean | 서버 처리 성공 여부. `true`여도 업무 결과는 실패일 수 있음 |
| `api.cost` | integer | 실제 차감 포인트. 정산 기준 |
| `api.ms`, `api.pl_id` | integer | 처리 시간(ms), 포인트 차감 기록 ID |

| 상황 | HTTP | 코드 | 문서의 안내 |
|---|---|---|---|
| 구성원 일부 실패 | 200 | 없음 | 성공한 결과는 그대로 받고 실패 구성원 입력 확인 후 재요청 |
| 구성원 전부 실패 | 200 | 없음(`success: false`) | `failures` 안내 확인, 입력 수정 후 재요청 |
| 묶음 준비 중 | 503 | `NATIVE_BUNDLE_UNAVAILABLE` | 잠시 뒤 재요청, 계속되면 문의게시판 |
| 서버 처리 오류 | 500 | `NATIVE_BUNDLE_FAILED` | 잠시 뒤 재요청, 반복되면 문의게시판 |
| `/rest/req_<묶음>` 호출 | 400 | `NATIVE_BUNDLE_NO_AUTH` | 인증요청 단계가 없으니 `/rest/get_tax_bundle` 사용 |

공통 오류로 API키 오류·허용되지 않은 IP·비활성화 계정은 401, 포인트 부족과 무료 포인트 사용 불가는 HTTP 200에 `result.error`로 오고 과금되지 않습니다. 입력 오류와 일시 처리 실패는 `data.error`와 `data.success=0`, `api.cost` 0으로 돌아오며 HTTP는 400·404·408·424 중 하나입니다. 문서는 408·424는 잠시 후 한 번만 다시 시도하고 같은 입력의 짧은 간격 반복은 하지 말라고 적었습니다.

![국세 신고·납부 통합 결과조회 API 요청 예제와 응답 예시, get_tax_bundle](images/g-tax-bundle-210p-members-check/03.png)

*스크롤 화면에는 POST /rest/get_tax_bundle 요청 박스, 6개 파라미터 cURL 예제, cost 210 응답 예시가 보입니다.*

## 210P를 개별 조회와 견주는 방법

같은 문서 계열의 개별 조회 문서는 이 묶음을 직접 언급합니다. 납부·환급·체납조회 문서는 "한 번 인증으로 국세 신고·납부 통합조회 전체를 받으려면 … 묶음 조회는 결과 단가 210P"라고 적고, 신고내역조회 문서도 같은 안내와 함께 자신의 단가를 60P로 적습니다. 아래는 이 숫자들을 더한 참고용 산수입니다.

| 조회 | 인증요청 | 결과 단가 (기본 기간) | 합 |
|---|---|---|---|
| 납부·환급·체납조회 | 20P | 240P | 260P |
| 신고내역조회 | 20P | 60P | 80P |
| 두 조회를 따로 호출 | 40P | 300P | 340P |
| 신고·납부 통합 조회 | 단계 없음 | 210P | 210P |

개별 조회의 결과 단가는 기간 배수(`years`)에 따라 달라질 수 있어 위 표는 기본 기간(1년) 기준입니다. 더 중요한 단서는 이 묶음의 구성원 목록이 문서에 비어 있다는 점입니다. "아래 0종 조회가 들어 있습니다"라고 표시되고 응답 예시의 `members`도 빈 배열이어서, 묶음이 위 두 조회와 같은 구성이라고 문서만으로 단정할 수 없습니다. 따라서 이 표는 비용 감각을 잡는 계산일 뿐이고, 실제 비교는 소량 호출로 `api.cost`를 확인한 값으로 하세요.

## 문서에서 확인되지 않는 부분

- 구성원 목록: "0종" 표시와 빈 `members`. 신고·납부 외에 무엇이 들어 있는지 알 수 없습니다.
- 기간·세목 입력: 파라미터 표에 없고 기본 동작도 적혀 있지 않습니다.
- 간편인증 입력: 이름·생년월일·휴대전화·인증 수단 선택값이 표에 없습니다.
- 상단 문장: "인증요청이 반환한 transactionId 로 조회 결과를 확인합니다"라고 시작하지만 표에는 `transactionId`가 없고 인증요청 단계는 없다고 적혀 있습니다.
- 결과 구조: `results` 안의 하위 필드는 문서에 정의되어 있지 않습니다.

![국세 신고·납부 통합 결과조회 API 개별 조회 합산 비용 비교](images/g-tax-bundle-210p-members-check/04.png)

*개별 조회 단가를 더한 값과 통합 조회 210P를 표로 비교했으며 구성이 같은지는 문서에 없습니다.*

## 개인정보·사업자정보 유의

이 API는 대상 본인 또는 위임받은 이용자의 동의를 전제로 한 국세 자료 조회입니다. 공동인증서 파일과 비밀번호를 요청에 싣는 구조이므로 서버에서만 호출하고, 인증서와 비밀번호, 조회 결과를 로그·분석 도구·메신저에 남기지 마세요. 결과 보관 기간과 접근 권한은 서비스 내부 기준과 관련 법령을 확인해 정합니다. 신고·납부 자료를 어떻게 해석하고 세금 판단에 쓸지는 세무 전문가의 영역이며, 이 API는 자료를 전달할 뿐 판단을 대신하지 않습니다.

## 활용 장면 (기획 예시)

아래는 기획 예시이며 실제 고객 사례가 아닙니다.

- 세무 상담 사전 접수에서 고객이 인증서를 선택하면 서버가 한 번만 호출하고, 성공한 구성원 결과는 먼저 저장하며 실패한 구성원은 고객에게 입력 확인을 안내하는 화면.
- 내부 정산 화면에서 개별 조회 합산 비용과 통합 조회의 `api.cost`를 같은 입력으로 나란히 기록해 어느 쪽이 맞는지 판단하는 비교표.
- 운영 점검용으로 `failures` 문구를 그대로 집계해 입력 오류가 몰리는 구간을 찾는 대시보드.

![국세 신고·납부 통합 결과조회 API 호출 전 확인 체크리스트](images/g-tax-bundle-210p-members-check/05.png)

*구성·입력·인증·비용·보안 다섯 가지를 호출 전에 점검할 순서로 적었습니다.*

## 자주 묻는 질문

**간편인증으로도 쓸 수 있나요?**
`business_type` 설명에 개인은 간편인증·공동인증서가 모두 가능하다고 적혀 있고 `auth_type`에 `simple`이 있습니다. 다만 간편인증 요청에 필요한 입력값이 이 표에 없어 방법은 문서만으로 알 수 없습니다.

**인증요청 호출이 따로 있나요?**
이용 전 확인과 오류 표에는 인증요청 단계가 없고 `req_` 경로로 호출하면 400 `NATIVE_BUNDLE_NO_AUTH`라고 적혀 있습니다.

**일부 구성원만 실패하면 어떻게 하나요?**
성공한 구성원 결과는 그대로 받고 `failures`에 나온 구성원의 입력을 고쳐 다시 요청하라고 안내합니다.

**210P는 항상 같은 금액인가요?**
문서의 기본 단가 표기입니다. 실제 차감액은 응답의 `api.cost`로 확인하라고 적혀 있고, 무료 포인트는 사용할 수 없으며 최소 1회 결제 후 충전 포인트로 이용합니다.

## 마무리와 공식 문서

국세 신고·납부 통합 결과조회 API는 문서가 짧아 확인된 사실이 선명한 대신 비어 있는 부분도 분명합니다. 210P라는 묶음 단가와 `results`·`failures` 구조는 확인되지만, 구성원과 입력 항목은 2026-11-30 공개 문서에 없습니다. 도입 전에 [에이픽 바로가기](https://apick.app)의 안내와 [공식 개발가이드](https://apick.app/dev_guide/data_tax_bundle)에서 최신 값을 확인하고, 소량 호출로 `api.cost`와 응답 구성을 직접 확인하세요.

#에이픽 #apick #국세신고납부통합결과조회API #get_tax_bundle #국세통합조회 #묶음조회 #210P #개발가이드
