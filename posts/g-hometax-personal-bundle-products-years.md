---
id: apick-20261130-g-hometax-personal-bundle-products-years
title: 개인 국세 통합 결과조회 API, 720P 묶음과 공개 여부 옵션 정리 #에이픽 #개인국세통합조회 #국세API
labels: [개인 국세 통합 결과조회 API, 국세 통합조회, 에이픽 개발가이드, 에이픽, get_hometax_bundle, 개인 국세 자료 조회, 국세 통합조회 API, products 항목 선택, 주민등록번호 공개 여부, 간편인증 조회 API]
status: ready
---
개인 고객의 국세 관련 자료를 소득·세목별로 따로 받다 보면 조회 항목과 비용 계산이 화면마다 갈라집니다. 에이픽의 개인 국세 통합 결과조회 API(`get_hometax_bundle`)는 요청 한 번에 묶음 기본 단가 720P를 적용하고, 받을 항목을 `products`로 고르며, 금액·주소·주민등록번호 공개 여부 같은 옵션을 함께 보낼 수 있다고 개발가이드에 적혀 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 파라미터 28개의 역할과 기본값, 개인정보 관련 옵션, 확인되지 않는 부분을 차례로 설명합니다.

![개인 국세 통합 결과조회 API 개발가이드 상단, 기본 단가 720P](images/g-hometax-personal-bundle-products-years/01.png)

*개발가이드 상단에는 API 이름, POST 주소, 인증 방식과 기본 단가 720P가 표기되어 있습니다.*

## 개인 국세 통합 결과조회 API 한눈에 보기

| 항목 | 개발가이드 표기 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/get_hometax_bundle` |
| 인증 | Bearer 키 |
| 요청·응답 형식 | form-data(`multipart/form-data`) · JSON |
| 경로 | 1개 |
| 요금 | 기본 단가 720P · 건당 |
| 요청 파라미터 | 28개 · 필수 6 |
| 응답 필드 | 11개 |

상단 설명은 "인증요청이 반환한 transactionId 로 조회 결과를 확인합니다 … 접수 때 고른 조회의 결과만 담깁니다"입니다. 반면 이용 전 확인 문단은 접수·인증 대기 단계가 없고 요청 하나가 곧 조회라고 적습니다. 이 어긋남은 아래 "확인되지 않는 부분"에서 다시 다룹니다. 간편인증의 일반 흐름은 [에이픽 간편인증 공통 가이드](https://apick.app/dev_guide/data)를, 이 API의 원문은 [개인 국세 통합 결과조회 개발가이드](https://apick.app/dev_guide/data_hometax_bundle)를 보세요.

![개인 국세 통합 결과조회 API 720P 파라미터 28개 숫자 도해](images/g-hometax-personal-bundle-products-years/02.png)

*기본 단가 720P, 파라미터 28개, 필수 6개, 응답 필드 11개를 숫자로 정리했습니다.*

## products로 받을 항목 고르기와 과금

`products`는 선택 파라미터입니다. 문서 설명은 이렇습니다. 상품 키 또는 한글 이름을 배열로 보내거나 쉼표로 구분하고, 주지 않으면 전체를 받고 전체 단가로 과금하며, 주면 고른 항목만 인증·조회하고 고른 항목 단가의 합으로 과금합니다.

| 보내는 방식 | 받는 범위 | 과금 (문서 표기) |
|---|---|---|
| `products` 생략 | 전체 | 전체 단가 (화면 표기는 기본 단가 720P) |
| `products` 지정 | 고른 항목만 | 고른 항목 단가의 합 |

문서는 항목별 단가가 "받을 수 있는 항목" 목록에 표시된다고 하는데, 이 글이 정리한 시점의 공개 화면에는 "이 묶음에는 아래 0종 조회가 들어 있습니다"로 목록이 비어 있고 응답 예시의 `members`도 빈 배열입니다. 그래서 어떤 항목을 고를 수 있는지, 항목별로 얼마인지는 이 문서 본문만으로는 알 수 없습니다. 항목 이름과 단가는 화면의 테스트 API나 문의게시판에서 확인한 값을 쓰세요.

## 요청 파라미터 28개, 역할별로 읽기

| 묶음 | 파라미터 | 문서 설명 요약 |
|---|---|---|
| 항목 선택 | `products` | 위 표 참고 |
| 인증 수단 | `business_type`, `auth_type`, `certificate_id`, `cert_file`, `key_file`, `cert_password` | `corporate`는 공동인증서 필수, `personal`은 간편인증·공동인증서 모두 가능, 없으면 `personal`. `auth_type`은 `certificate` 또는 `simple`. 인증서 파일은 base64, 비밀번호는 이번 인증에만 쓰고 보관하지 않는다고 적힘 |
| 귀속·기간 | `year`(필수), `years`, `incomeYears`, `start_month`, `end_month` | 아래 기간 절 참고 |
| 세목 | `itrf_cd`(필수) | 세목 코드 2자리: `10` 종합소득세, `41` 부가가치세, `99` 기타 |
| 발급 정보 | `use_purpose`(필수), `submit_to`(필수), `delivery`(필수), `quantity`, `issuance`, `format` | 사용용도·제출처는 모르면 `99`, 교부방법은 `06` 프린터·`10` 화면·`04` 팩스·`12` 전자문서지갑(문서는 응답으로 받으므로 보통 `06`), 수량 1~5, 발급유형 `1` 한글·`2` 영문 |
| 전달 수단 | `email`, `fax_no`, `wallet_address` | 이메일은 전체 주소 형식, 팩스 발송 시 팩스번호, 지갑 발급 시 지갑 주소 |
| 공개 여부 | `amount_open_yn` 외 4개 | 아래 절 참고 |
| 거래 ID | `transactionId`(필수) | `req_hometax_bundle` 응답의 소문자 16진수 32자리 (`^[a-f0-9]{32}$`) |

표시된 필수는 `year`, `use_purpose`, `submit_to`, `delivery`, `itrf_cd`, `transactionId` 여섯 개입니다. 사업자 쪽 묶음과 달리 사업자등록번호 파라미터는 없고, 이름·생년월일·휴대전화·간편인증 수단을 받는 파라미터도 이 표에는 없습니다.

## 공개 여부 옵션 5개와 기본값

이 묶음의 파라미터 표에서 눈에 띄는 것이 다섯 개의 Y/N 옵션입니다.

| 파라미터 | 문서 설명 | 생략 시 |
|---|---|---|
| `amount_open_yn` | 금액 공개 여부 | N |
| `income_source_open_yn` | 소득발생처 공개 여부 | Y |
| `withholding_all_print_yn` | 원천징수의무자 전체 표시 | N |
| `address_open_yn` | 주소 공개 여부 | N |
| `resno_open_yn` | 주민등록번호 공개 여부 | N |

문서에는 이 옵션이 결과의 어떤 항목, 어떤 서류에 적용되는지까지는 적혀 있지 않습니다. 다만 기본값을 보면 주민등록번호와 주소, 금액은 생략하면 공개하지 않는 쪽(N)으로, 소득발생처만 공개 쪽(Y)으로 되어 있습니다. 최소한의 정보만 받는 기본 설정을 유지하고, 정말 필요한 서류에서만 Y로 바꾸는 쪽이 개인정보 취급 범위를 좁힙니다. 필요한 값은 응답을 직접 확인해 결정하세요.

## 기간 파라미터가 세 가지로 보이는 이유

| 파라미터 | 타입 | 문서 설명 | 범위·기본값 |
|---|---|---|---|
| `year` | string, 필수 | 귀속연도 4자리(최근 5년) | 빼거나 빈 값이면 거부 |
| `years` | number | 이번 달부터 몇 년치를 거슬러 조회할지. 연수를 늘리면 응답 크기와 처리 시간이 늘어남 | 1~10 정수, 생략 시 1년 |
| `incomeYears` | number | 조회 연수 | 1~5, 기본 1, 범위를 벗어나면 거부 |
| `start_month` / `end_month` | string | 수납기간 시작월·종료월 2자리 | 01~12, 생략 시 각각 01·12 |

세 가지가 한 표에 나란히 있지만 어떤 항목이 어떤 기간 파라미터를 쓰는지는 문서에 풀이되어 있지 않습니다. 항목을 정한 뒤 해당 항목에서 실제로 쓰는 값만 보내고, 연수를 늘릴수록 응답이 커진다는 문서 안내에 맞춰 요청 시간 제한을 넉넉히 잡으세요.

![개인 국세 통합 결과조회 API 요청 예제 화면, get_hometax_bundle](images/g-hometax-personal-bundle-products-years/03.png)

*스크롤 화면에는 API 요청 박스와 cURL 요청 예제가 보이고, 파라미터 이름이 자리표시로 나열됩니다.*

## 호출 예시와 응답 처리

개발가이드의 cURL 예제는 모든 값을 `…`로 두고 파라미터만 나열합니다. 아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 자리표시를 실제 값으로 바꾸기 전에 항목 구성부터 확인하세요.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/get_hometax_bundle' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'products=<받을 항목의 상품 키 또는 한글 이름>' \
  --form-string 'year=<귀속연도 4자리>' \
  --form-string 'itrf_cd=10' \
  --form-string 'use_purpose=99' \
  --form-string 'submit_to=99' \
  --form-string 'delivery=06' \
  --form-string 'format=json' \
  --form-string 'resno_open_yn=N' \
  --form-string 'address_open_yn=N'
```

```python
# 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아님
import os, requests

res = requests.post(
    "https://apick.app/rest/get_hometax_bundle",
    headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
    files={"year": (None, "<귀속연도 4자리>"), "itrf_cd": (None, "10"),
           "use_purpose": (None, "99"), "submit_to": (None, "99"), "delivery": (None, "06")},
    timeout=30,
)
body = res.json()
data, api = body.get("data", {}), body.get("api", {})
if data.get("error"):
    print("처리 오류", res.status_code, data["error"], "차감", api.get("cost"))
else:
    print("성공", list((data.get("results") or {}).keys()))
    print("실패", data.get("failures") or {})
    print("차감", api.get("cost"))
```

응답 필드는 `data.success`, `data.product`(예시는 `hometax_bundle`), `data.members`, `data.results`, `data.failures`와 `api.success`, `api.cost`, `api.ms`, `api.pl_id` 등 11개입니다. 구성원이 하나도 성공하지 못하면 `success`는 `false`로 돌아오고, 일부만 실패하면 HTTP 200에 `failures.<구성원>`으로 오류 문구가 옵니다. 묶음이 준비 중이면 503 `NATIVE_BUNDLE_UNAVAILABLE`, 서버 처리 오류는 500 `NATIVE_BUNDLE_FAILED`, `/rest/req_<묶음>`으로 호출하면 400 `NATIVE_BUNDLE_NO_AUTH`입니다. 포인트 부족은 HTTP 200이어도 `result.error`가 있으면 실패이고 과금되지 않습니다.

## 문서에서 확인되지 않는 부분

- 접수·인증 대기 단계가 없다고 적히면서도 `transactionId`가 필수이고 "`req_hometax_bundle` 응답에서 받은" 값이라는 설명이 함께 있습니다. cURL 예제에는 `transactionId`가 없습니다.
- 구성원 목록과 항목별 단가가 비어 있어 이 묶음이 어떤 조회로 이루어지는지 본문만으로는 알 수 없습니다.
- 간편인증 승인에 필요한 이름·생년월일·휴대전화 입력이 이 묶음의 표에는 없습니다. 개인이 간편인증으로 가능하다는 `business_type` 설명만 있습니다.
- `data.success` 필드 설명은 정수 코드(1·0)이지만 응답 예시는 `true`입니다.

과금이 걸린 부분은 응답의 `api.cost`로 확인하고, 화면에 표시된 720P는 기본 단가 표기로 보세요.

![개인 국세 통합 결과조회 API 기간 파라미터 years incomeYears 비교](images/g-hometax-personal-bundle-products-years/04.png)

*year, years, incomeYears, start_month·end_month의 범위와 기본값을 표로 비교했습니다.*

## 개인정보 유의와 세무 판단

이 API는 본인 또는 위임받은 이용자의 동의를 전제로 합니다. 결과에는 소득과 세목 관련 자료가 들어갈 수 있고, 주민등록번호·주소·금액 공개 옵션이 따로 있는 것은 그만큼 민감한 값이 다뤄질 수 있다고 보고 접근해야 합니다. 공개 옵션은 필요한 범위에서만 켜고, 인증서 파일과 비밀번호, 조회 결과를 로그와 분석 도구에 남기지 마세요. 호출은 서버에서만 하고, 인증키는 서버 환경변수에 두며, 보관 기간과 접근 권한은 서비스 내부 기준과 관련 법령을 확인해 정하세요. 세액 계산과 신고 판단은 세무 전문가의 영역이며, 이 API가 돌려주는 값은 판단이 아니라 자료입니다.

![개인 국세 통합 결과조회 API 호출 설계 순서 도해](images/g-hometax-personal-bundle-products-years/05.png)

*항목 선택부터 결과 읽기까지 다섯 단계를 순서대로 놓은 기획 도해입니다.*

## 활용 장면 (기획 예시)

아래는 기획 예시이며 실제 고객 사례가 아닙니다.

- 세무 상담 접수 화면에서 고객이 "받을 자료"를 체크하면 그 이름을 `products`로 넘기고, 체크하지 않은 항목은 아예 요청하지 않는 구성. 응답의 `api.cost`를 접수 건에 기록합니다.
- 공개 여부 옵션을 서비스 설정 화면에 두고 기본값을 N으로 고정한 뒤, 예외가 필요한 건만 담당자 승인으로 Y를 허용하는 구성.
- `years` 값을 1년, 3년 같은 선택지로 묶어 보여 주고, 연수가 늘면 응답이 커진다는 안내와 함께 대기 시간을 길게 잡는 화면.

## 자주 묻는 질문

**개인 사업자도 이 API로 받을 수 있나요?**
문서의 `business_type` 설명에 개인(`personal`)은 간편인증·공동인증서가 모두 가능하고, 법인(`corporate`)은 공동인증서가 필수라고 적혀 있습니다. 어떤 항목이 개인 사업자에게 해당하는지는 문서에 없습니다.

**전체를 받는 것과 골라 받는 것 중 어느 쪽이 저렴한가요?**
문서는 전체 단가와 고른 항목 단가의 합으로 과금한다고만 적었고 항목별 단가가 비어 있어 비교할 수 없습니다. 같은 입력으로 두 방식을 호출해 `api.cost`를 비교해 보세요.

**공개 여부 옵션을 모두 Y로 보내면 어떻게 되나요?**
각 옵션이 무엇에 적용되는지 문서에 설명이 없어 알 수 없습니다. 기본값(N 4개, Y 1개)이 문서에 적힌 값입니다.

**무료 포인트로 쓸 수 있나요?**
최소 1회 결제 후 충전 포인트로 이용하며 무료 포인트는 제외라고 적혀 있습니다.

## 마무리와 공식 문서

개인 국세 통합 결과조회 API는 `products`로 범위를 정하고 공개 여부 옵션으로 결과의 노출 범위를 조절하는 묶음 조회입니다. 2026-11-30 공개 문서에서는 구성원 목록과 인증 단계 표기가 불명확하므로, 도입 전에 항목 구성과 단가를 확인하는 것이 먼저입니다. 최신 내용은 [에이픽 바로가기](https://apick.app)와 [공식 개발가이드](https://apick.app/dev_guide/data_hometax_bundle)에서 확인하세요.

#에이픽 #apick #개인국세통합결과조회API #get_hometax_bundle #국세통합조회 #products #공개여부옵션 #개발가이드
