---
id: apick-20261130-g-tax-clearance-cert-api-b0006
title: 납세증명서 발급 API, 인증 20P·결과 60P로 문서확인번호 받기 #에이픽 #납세증명서발급API #국세API
labels: [납세증명서 발급 API, 납세증명서 API, 에이픽 개발가이드, 에이픽, req_tax_clearance_cert, 납세증명서 API 연동, 납세증명서 문서확인번호, 체납 여부 확인 API, 간편인증 납세증명서, B0006]
status: ready
---
대금을 지급하거나 계약서를 쓰기 전에 상대방의 납세증명서를 받아야 하는데, 서류를 주고받는 동안 일정이 밀리는 경우가 많습니다. 에이픽의 납세증명서 발급 API(`req_tax_clearance_cert`, `get_tax_clearance_cert`)는 대표자가 간편인증으로 동의하면 납세증명서 발급 자료를 인증 요청 20P, 결과 60P로 받을 수 있다고 개발가이드에 적혀 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 입력 27개와 결과 필드, 두 단계의 과금, 오류 처리 표를 문서 그대로 풀어 설명합니다.

![납세증명서 발급 API 개발가이드 상단, 인증 20P 결과 60P](images/g-tax-clearance-cert-api-b0006/01.png)

*개발가이드 상단에는 API 이름, POST 주소, 2개 경로와 인증 20P·결과 60P 단가가 표기되어 있습니다.*

## 납세증명서 발급 API 호출 개요

| 항목 | 개발가이드 표기 |
|---|---|
| 1단계 · 인증 요청 | POST `https://apick.app/rest/req_tax_clearance_cert` · 20P · 인증요청 5분 유효 |
| 2단계 · 결과 조회 | POST `https://apick.app/rest/get_tax_clearance_cert` · 60P · 결과 24시간 보관 |
| 인증 | Bearer 키 |
| 요청 형식 | form-data(`multipart/form-data`) |
| 응답 | JSON |
| 경로 | 2개 |
| 파라미터 | 인증 요청 27개(필수 10), 결과 조회 1개(필수 1) |
| 응답 필드 | 인증 요청 17개, 결과 조회 32개 |

문서는 "실제 API 호출은 인증 요청·결과 조회 두 종류이고, 사용자 승인과 결과 준비는 중간 상태이며 별도 호출이 아니다"라고 설명합니다. 사용처로는 기업 협력사 등록 서류 접수, 부동산 매매 계약 전 체납 확인, 외주 대금 지급 전 확인이 적혀 있습니다. 간편인증 공통 흐름은 [에이픽 간편인증 공통 가이드](https://apick.app/dev_guide/data)에, 이 API의 원문은 [납세증명서 발급 개발가이드](https://apick.app/dev_guide/data_tax_clearance_cert)에 있습니다.

![납세증명서 발급 API 20P 60P 5분 24시간 숫자 도해](images/g-tax-clearance-cert-api-b0006/02.png)

*인증 요청 20P, 결과 60P, 승인 유효 5분, 결과 보관 24시간을 숫자로 정리했습니다.*

## 요청 파라미터 27개: 누구를 어떻게 확인하나

| 묶음 | 파라미터 | 문서 설명 요약 |
|---|---|---|
| 본인 확인 | `name`, `birthDate`, `phone`, `authProvider` (모두 필수) | 이름, 생년월일 8자리(하이픈·공백 없음), 본인 명의 휴대전화(숫자만), 간편인증 수단 식별자 |
| 통신사 | `telco` (조건부) | `authProvider=pass`일 때 필수. `S`(SKT)·`K`(KT)·`L`(LGU+)·`SA`·`KA`·`LA`(각 알뜰폰). 빠지면 400으로 거절 |
| 사업자 | `business_no` (필수) | 사업자등록번호 10자리(숫자만). 대표자 본인 확인에 쓰므로 반드시 보냄 |
| 동의 | `agreed` (조건부), `bind_id` | `bind_id`가 없으면 `agreed=true` 필수. 이전 조회에서 받은 `bind_id`는 같은 계정·같은 사업자등록번호이고 90일 안이면 `agreed` 없이 접수 |
| 인증서 | `business_type`, `auth_type`, `certificate_id`, `cert_file`, `key_file`, `cert_password` | 법인은 공동인증서 필수, 개인은 간편인증·공동인증서 모두 가능. 비밀번호는 이번 인증에만 쓰고 보관하지 않는다고 적힘 |
| 증명 종류 | `cert_type` (필수) | `B0006` 납세증명서, `B0010` 해외이주용. 해외이주용은 `submit_to`를 `06`으로 |
| 기간·세목 | `year`(필수), `start_month`, `end_month`, `itrf_cd`(필수) | 귀속연도 4자리(최근 5년), 수납기간 시작·종료월(생략 시 01·12), 세목 코드 `10` 종합소득세·`41` 부가가치세·`99` 기타 |
| 발급 옵션 | `issuance`, `submit_to`(필수), `delivery`(필수), `quantity`, `format` | 발급유형 `1` 한글·`2` 영문, 제출처 코드(모르면 `99`), 교부방법 `06` 프린터·`10` 화면·`04` 팩스·`12` 전자문서지갑, 수량 1~5, 응답 형식 `pdf`·`json`·`both` |
| 전달 | `email`, `fax_no`, `wallet_address` | 이메일은 전체 주소, 팩스 발송 시 팩스번호, 지갑 발급 시 지갑 주소 |

`authProvider`는 `kakao`, `naver`, `toss`, `pass`, `samsung`, `kb`, `shinhan`, `hana`, `woori`, `ibk`, `nh`, `kakaobank`, `banksalad` 열세 가지가 문서 표에 있습니다. 필수 열 개는 `name`, `birthDate`, `phone`, `authProvider`, `business_no`, `cert_type`, `year`, `itrf_cd`, `submit_to`, `delivery`입니다. 납세증명서에 `year`와 `itrf_cd`가 필수로 붙는 이유는 문서에 설명이 없고, 문서 예시는 `year=2025`, `itrf_cd=10`을 보냅니다.

## 호출 예시: 인증 요청부터 결과 대기까지

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 이름·생년월일·휴대전화·사업자등록번호는 모두 자리표시입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/req_tax_clearance_cert' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'name=<이름>' \
  --form-string 'birthDate=<생년월일 8자리>' \
  --form-string 'phone=<휴대전화번호 숫자만>' \
  --form-string 'authProvider=kakao' \
  --form-string 'business_no=<사업자등록번호 10자리>' \
  --form-string 'cert_type=B0006' \
  --form-string 'year=<귀속연도 4자리>' \
  --form-string 'itrf_cd=10' \
  --form-string 'submit_to=99' \
  --form-string 'delivery=06' \
  --form-string 'format=both' \
  --form-string 'agreed=true'
```

응답의 `data.transactionId`를 저장하고 사용자에게 인증 앱에서 승인하도록 안내합니다. 이 응답은 자료 조회 완료가 아니라 접수 결과이며 `status`는 `AUTH_REQUESTED`, `resultAvailable`은 `false`, `approvals`는 1입니다. 이어서 결과를 확인합니다.

```python
# 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아님
import os, time, requests

URL = "https://apick.app/rest/get_tax_clearance_cert"
HEAD = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}
tx = "<인증 요청 응답의 transactionId>"

for wait in (5, 10, 20, 30, 30, 30):          # 문서의 권장 간격 5→10→20→30초
    body = requests.post(URL, headers=HEAD, files={"transactionId": (None, tx)}, timeout=30).json()
    data, api = body.get("data", {}), body.get("api", {})
    if data.get("error"):
        print("오류", data["error"], "차감", api.get("cost")); break
    if data.get("resultAvailable"):
        print(data["status"], data.get("result"), "차감", api.get("cost"), "charged", data.get("charged")); break
    if data.get("status") in ("FAILED", "AUTH_REJECTED", "AUTH_EXPIRED"):
        print("종료", data["status"], data.get("errorCode"), data.get("message")); break
    time.sleep(wait)
```

## 결과 필드와 상태 값

결과 규격 표는 `문서확인번호`만 값이 항상 있고(`O`), 나머지는 조건부로 표기합니다.

| 필드 | 타입 | 값 존재 | 설명 |
|---|---|---|---|
| `문서확인번호` | String | O | 발급된 납세증명서의 문서확인번호 |
| `상호` | String | 조건부 | 사업자 상호 |
| `사업자등록번호` | String | 조건부 | 대상 사업자등록번호 10자리 |
| `주소` | String | 조건부 | 사업장 주소 |
| `유효기간` | String | 조건부 | 증명서 유효기간 |
| `PDF데이터` | Object | 조건부 | PDF를 JSON으로 파싱한 값 |

상태는 아홉 가지입니다. `AUTH_REQUESTED`(인증 요청 접수), `AUTH_WAITING`(승인 대기), `AUTH_COMPLETED`(승인 완료·조회 전), `COLLECTING`(결과 준비 중), `SUCCESS`, `PARTIAL_SUCCESS`, `FAILED`, `AUTH_REJECTED`, `AUTH_EXPIRED`입니다. 앞의 네 상태는 같은 `transactionId`로 간격을 두고 다시 조회하고, `SUCCESS`·`PARTIAL_SUCCESS`는 `resultAvailable=true`이면 결과를 저장하고 반복을 멈추며, 나머지 셋은 자동 반복을 멈추고 사용자에게 안내합니다. `RESULT_EXPIRED`는 `status`가 아니라 `errorCode`입니다. `errorCode`는 `RESULT_EXPIRED`, `AUTH_EXPIRED`, `AUTH_REJECTED`, `COLLECT_FAILED`, `SERVICE_MAINTENANCE` 다섯 가지이고, 기관 점검일 때는 `maintenance=true`가 오며 입력값을 고칠 필요가 없다고 적혀 있습니다.

![납세증명서 발급 API 인증 요청 결과 조회 두 단계와 이용 전 확인 화면](images/g-tax-clearance-cert-api-b0006/03.png)

*스크롤 화면에는 인증 요청·승인·결과 준비·결과 조회 4칸과 1단계 20P, 2단계 60P 안내가 보입니다.*

## 요금: 인증 20P와 결과 60P가 붙는 순서

문서는 "과금은 인증요청 발송 성공과 결과 최초 제공 두 번만 발생하고 그 사이 반복 조회는 무과금"이라고 적습니다. 문서 설명으로 정리한 경우별 차감입니다.

| 상황 | 인증 요청 20P | 결과 60P | 합계 |
|---|---|---|---|
| 승인 후 결과 수령 | 차감 | 차감 | 80P |
| 사용자가 승인 거부 | 차감 | 없음 | 20P |
| 5분 안에 승인하지 않음 | 차감 | 없음 | 20P |
| 승인 후 조회 실패·기관 점검 | 차감 | 없음 | 20P |
| 입력 오류로 발송 전 거절 | 없음 | 없음 | 0P |
| 결과 수령 후 24시간 안 재조회 | 해당 없음 | 없음 | 0P (`charged=false`) |

거부 뒤 다시 시도하면 인증 요청 단가가 다시 발생한다고 문서에 적혀 있으니, 거부 한 번 뒤 성공하면 20P + 20P + 60P로 계산됩니다(문서 문장에서 유추한 계산이며 실제 차감은 `api.cost`로 확인하세요). 같은 계정·같은 상품으로 진행 중이거나 30초 안에 접수한 요청이 있으면 인증을 다시 보내지 않고 기존 `transactionId`를 돌려주며 과금하지 않습니다. 이 상품은 조회 기간 입력이 없어 기간 배수가 적용되지 않는다고 적혀 있습니다. 최소 1회 결제 후 충전 포인트로 이용하며 무료 포인트는 제외입니다.

## 오류 처리 표 읽는 법

입력 오류와 처리 중 거절은 `data.error`에 안내 문구가 오고 `api.cost`가 0입니다. 인증 거부·만료·조회 실패처럼 진행이 끝난 상태는 HTTP 200으로 오며 `data.status`와 `data.errorCode`로 구분합니다.

| 상황 | HTTP | 문서의 안내 |
|---|---|---|
| 이름·생년월일·휴대전화가 비었거나 형식이 틀림 | 400 | 값을 고쳐 다시 요청, 발송 전이라 차감 없음 |
| `authProvider`가 허용값이 아님 | 400 | 간편인증 방식 표의 값으로 |
| 개인 인증서로 법인(`corporate`) 조회, 법인 인증서로 개인 조회 | 400 | 인증서 종류에 맞는 `business_type`으로 |
| `business_no`가 없거나 10자리가 아님 | 400 | 숫자 10자리로 |
| `bind_id` 없이 `agreed`를 빠뜨림 | 400 | `agreed=true` 함께 |
| `bind_id` 유효기간 경과·폐기 | 410 | `bind_id`를 빼고 `agreed=true`로 다시 접수 |
| 없는 `bind_id` | 404 | 같은 방법 |
| `bind_id`의 사업자등록번호와 `business_no`가 다름 | 400 | 같은 번호로 보내거나 `bind_id` 없이 접수 |
| 앞선 요청을 처리하는 중 | 429 | 인증 요청을 다시 보내지 말고 받은 `transactionId`로 조회 |
| 결과 청구 시점에 포인트 부족 | 402 | 충전 후 같은 `transactionId`로 재조회, 결과는 24시간 보관 |
| 없는 `transactionId` 또는 다른 상품의 조회 경로 | 404 | 해당 상품의 `/rest/get_tax_clearance_cert` 사용 |
| 24시간이 지난 재조회 | 200 | `errorCode=RESULT_EXPIRED`, 인증 요청부터 다시 |

`COLLECT_FAILED`일 때 원인이 분명하면 `data.message`에 조치 문구가 오며, 예로 기관 서비스 점검·중지, 사업자 세적정보를 확인하지 못함, 휴업·폐업 사업자, 로그인한 계정과 사업자 구분이 다름이 적혀 있습니다. 공통 오류(API키·허용 IP·비활성화 계정 401, 포인트 부족은 HTTP 200 `result.error`)와 폼 입력 오류(`FORM_DATA_INVALID` 등)는 다른 간편인증 문서와 같습니다. 결과 대기는 5→10→20→30초 이후 30초를 유지하는 클라이언트 권장 간격이 있고, 서버 제한이 아니며, 최대 대기시간을 정하고 폴링 루프에서 인증 요청을 다시 보내지 말라고 안내합니다.

## 개인정보·사업자정보 유의

이 API는 대표자 본인의 간편인증 승인과 동의(`agreed`)를 전제로 합니다. 이름, 생년월일, 휴대전화, 사업자등록번호는 개인정보 또는 사업자 정보이므로 로그와 분석 도구에 남기지 않고, 호출은 서버에서만 하며 인증키는 서버 환경변수에 둡니다. `bind_id`는 같은 사업자에 대해 90일 동안 `agreed` 없이 접수하게 해 주는 값이므로 보관 위치와 접근 권한을 정해 두세요. 결과를 받았다면 24시간 보관 안에 필요한 값을 저장하고, 서비스 내부 보관 기간은 관련 법령을 확인해 정합니다. 체납 여부와 계약 판단은 세무·법률 전문가의 영역이며, 문서도 조회 결과가 심사·진단·거래 안전을 보장하지 않는다고 적고 있습니다.

## 문서에서 확인되지 않는 부분

- 결과 규격 제목은 `result.taxClearanceCert`이지만 응답 예시의 `result`에는 `문서확인번호`가 바로 들어 있습니다.
- 예시 응답 `result`에는 `문서확인번호`만 있어 `상호`·`주소`·`유효기간`이 어느 조건에서 오는지 알 수 없습니다.
- `year`, `itrf_cd`, `start_month`, `end_month`가 납세증명서 발급에 어떻게 쓰이는지 설명이 없습니다.
- `PDF데이터` 공통 구조는 이 문서에 정의되어 있지 않습니다.

![납세증명서 발급 API 인증 요청부터 결과 저장까지 호출 순서](images/g-tax-clearance-cert-api-b0006/04.png)

*인증 요청, transactionId 저장, 승인, 결과 조회, 저장의 다섯 단계를 순서대로 놓았습니다.*

## 활용 장면 (기획 예시)

아래는 기획 예시이며 실제 고객 사례가 아닙니다.

- 협력사 등록 화면: 대표자가 인증 앱에서 승인하면 `문서확인번호`와 `유효기간`을 접수 서류 목록에 연결하고, 24시간 안에 PDF를 서버에 저장하는 흐름.
- 대금 지급 전 점검: 지급 요청서에 `transactionId`와 조회 시각(`checkedAt`)을 남겨 어떤 시점의 자료인지 구분하는 구성.
- 오류 안내 문구 정리: `AUTH_REJECTED`, `AUTH_EXPIRED`, `SERVICE_MAINTENANCE`마다 다른 안내를 보여 주고 재시도 때는 인증 요청 단가가 다시 발생한다는 점을 미리 알리는 화면.

![납세증명서 발급 API 경우별 차감 포인트 비교](images/g-tax-clearance-cert-api-b0006/05.png)

*결과 수령, 승인 거부, 5분 미승인, 입력 오류에서 인증과 결과 단가가 붙는지를 표로 비교했습니다.*

## 자주 묻는 질문

**납세증명서 발급에서 어떤 자료를 받나요?**
`문서확인번호`가 기본이고 상호, 사업자등록번호, 주소, 유효기간, `PDF데이터`는 조건부입니다. `cert_type`으로 `B0006` 납세증명서와 `B0010` 해외이주용을 고릅니다.

**요금은 얼마나 드나요?**
인증 요청이 사용자에게 발송되면 20P, 결과가 처음 반환되면 60P이고, 받은 뒤 24시간 안의 재조회는 무료입니다. 실제 차감은 `api.cost`와 `charged`로 확인하세요.

**여러 조회를 한 번 인증으로 받을 수 있나요?**
문서는 여러 조회를 한 번 인증으로 받으려면 [사업자 국세 통합조회](https://apick.app/dev_guide/data_hometax_biz_bundle)를 쓰라고 안내합니다. 받을 조회를 직접 고르고 고른 조회 단가의 합으로 과금하며, 지금 조회는 60P라고 적혀 있습니다.

**자료가 비어 오면 어떻게 처리하나요?**
`FAILED`와 `COLLECT_FAILED`는 결과 단가가 발생하지 않습니다. `data.message`가 있으면 그 안내대로 입력값과 대표자 본인 여부를 확인하고 잠시 뒤 인증 요청부터 다시 합니다.

## 마무리와 공식 문서

납세증명서 발급 API는 인증 요청과 결과 조회 두 단계, 20P와 60P 두 번의 과금 지점을 기억하면 구조가 단순합니다. 입력이 많은 편이므로 필수 열 개와 `bind_id` 규칙을 먼저 정리하고, 문서에서 비어 있는 결과 필드는 소량 호출로 확인하세요. 최신 내용은 [에이픽 바로가기](https://apick.app)와 [공식 개발가이드](https://apick.app/dev_guide/data_tax_clearance_cert)에서 확인하세요. 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #납세증명서발급API #req_tax_clearance_cert #납세증명서 #문서확인번호 #간편인증 #개발가이드
