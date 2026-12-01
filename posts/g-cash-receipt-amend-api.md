---
id: apick-20261130-g-cash-receipt-amend-api
title: 현금영수증 정정 API 사용법, 원승인번호 연결과 60P 단가 정리 #에이픽 #현금영수증정정API #간편인증조회
labels: [현금영수증 정정 API, 현금영수증 API, 에이픽 개발가이드, 간편인증 조회 API, 현금영수증 정정, 현금영수증 금액 정정, 현금영수증 승인번호 정정, req_cash_receipt_amend, get_cash_receipt_amend, 에이픽]
status: ready
---
현금영수증 정정 API는 이미 발급한 현금영수증의 금액이나 용도가 틀렸을 때, 취소하고 다시 발급하는 대신 원래 승인번호와 바뀐 값을 넘겨 정정 결과를 받는 에이픽의 간편인증 API입니다. 매장 정산 도구나 마감 점검 화면을 만드는 개발자가 호출 두 번의 순서, 필수 입력 7개, 응답 3개 항목, 20P와 60P 과금을 한 번에 확인하도록 정리했습니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 문서에 없는 값은 "적혀 있지 않습니다"라고 쓰고, 직접 호출해서 얻은 결과처럼 쓰지 않습니다.

![현금영수증 정정 API 개발가이드 첫 화면](images/g-cash-receipt-amend-api/01.png)

*개발가이드 첫 화면에 호출 주소와 인증 20P·결과 60P 요금 요약이 보여요.*

## 현금영수증 정정 API가 하는 일

문서는 이 API를 "본인 간편인증 후 현금영수증 정정 자료를 확인"하는 기능이라고 소개합니다. 응답에 담기는 값은 정정승인번호(정정된 현금영수증 승인번호), 원승인번호(당초 발급 승인번호), 합계금액(정정된 총 거래금액, 원) 세 가지입니다. 문서가 밝힌 도입 효과는 취소·재발급보다 빠른 정정, 원거래 이력이 그대로 유지되는 것, 정정 결과를 즉시 확인할 수 있는 것입니다.

소개 문구에는 "당일 발급분의 금액이나 내용이 틀리면 취소 후 재발급 대신 정정으로 정리할 수 있다"고 적혀 있습니다. 금액 착오 정정, 용도 구분 정정, 발급 내용 즉시 수정이 대표 사용처로 나옵니다. 어떤 거래가 정정 대상인지, 며칠 지난 건도 되는지에 대한 세부 기준은 문서에 적혀 있지 않으므로, 제도상의 정정 가능 범위는 국세청 안내나 세무 전문가에게 따로 확인해야 합니다.

## 호출 개요: 경로 2개와 공통 계약

조회 계열 API는 항목마다 인증 요청 경로와 결과 조회 경로가 짝으로 있고, 그 아래 계약은 모두 같습니다. 공통 부분은 [조회 API 공통 가이드](https://apick.app/dev_guide/data)에 한 번만 설명되어 있어서, 이 글에서는 정정 API에만 해당하는 값을 중심으로 씁니다.

| 항목 | 문서에 적힌 값 |
|---|---|
| 인증 요청 | POST https://apick.app/rest/req_cash_receipt_amend |
| 결과 조회 | POST https://apick.app/rest/get_cash_receipt_amend |
| 인증 | Authorization: Bearer 헤더에 API 인증키 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON (data와 api 두 덩어리) |
| 기본 단가 | 인증 20P, 결과 60P |
| 기간 배수 | 조회 기간 입력이 없어 적용 대상 밖 |

문서는 요청 하위 객체(user, requestData, options 같은 묶음)를 쓰지 않고 모든 입력을 최상위 이름 그대로 보내라고 안내합니다. 인증키는 서버 환경변수에 두고 브라우저나 앱에 넣지 말라는 설명이 공통 가이드에 반복됩니다.

![현금영수증 정정 API 호출 순서 4단계](images/g-cash-receipt-amend-api/02.png)

*인증 요청과 결과 조회 두 번의 호출이 전부예요.*

## 요청 파라미터 17개 중 반드시 보낼 7개

요청 표는 17개 항목이고 필수는 7개입니다. 사용자 식별 4개, 정정 대상 2개, 금액 1개로 나누면 외우기 쉽습니다.

| 이름 | 필수 | 문서의 설명 요약 |
|---|---|---|
| name | 필수 | 인증받는 본인의 성명 |
| birthDate | 필수 | 생년월일 8자리, 하이픈·공백 없음 |
| phone | 필수 | 본인 명의 휴대전화, 숫자만 |
| authProvider | 필수 | 간편인증 수단 식별자(kakao, naver, toss, pass 등) |
| approval_no | 필수 | 당초 발급 승인번호 |
| receipt_no | 필수 | 발급수단번호(휴대전화·주민등록번호·카드·사업자등록번호) |
| amount | 필수 | 정정할 총 거래금액(원), 숫자 |
| telco | 조건부 | authProvider=pass일 때 필수, S·K·L·SA·KA·LA |
| purpose | 선택 | 용도구분 0 소득공제, 1 지출증빙. 기본 0 |
| transaction_type | 선택 | 거래유형 01 과세, 02 면세, 03 간이. 기본 01 |
| tin | 선택 | 가맹점 사업자등록번호. 없으면 로그인 세션 값 |

나머지 6개는 인증 방식 선택용입니다. business_type(corporate는 공동인증서 필수, personal은 간편인증·공동인증서 모두 가능, 기본 personal), certificate_id, auth_type(certificate 또는 simple), cert_file, key_file, cert_password가 그것이고, 인증서 파일을 직접 보내는 경우 비밀번호는 이번 인증에만 쓰고 보관하지 않는다고 적혀 있습니다.

간편인증 수단 값은 kakao, naver, toss, pass, samsung, kb, shinhan, hana, woori, ibk, nh, kakaobank, banksalad 13가지입니다. pass를 고르고 telco를 빠뜨리면 인증 요청 자체가 나가지 않고 HTTP 400으로 거절되며 요금은 나가지 않습니다.

## 호출 예시: 인증 요청과 결과 조회

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 값은 모두 자리표시이고, 키는 환경변수로 읽습니다.

```bash
# 1단계: 인증 요청 (성공하면 transactionId 가 즉시 돌아옵니다)
curl --fail-with-body --request POST 'https://apick.app/rest/req_cash_receipt_amend' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'name=<이름>' \
  --form-string 'birthDate=<생년월일 8자리>' \
  --form-string 'phone=<휴대전화 숫자만>' \
  --form-string 'authProvider=kakao' \
  --form-string 'approval_no=<당초 승인번호>' \
  --form-string 'receipt_no=<발급수단번호>' \
  --form-string 'amount=<정정할 총 거래금액>'

# 2단계: 사용자가 승인한 뒤 결과 조회
curl --fail-with-body --request POST 'https://apick.app/rest/get_cash_receipt_amend' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'transactionId=<1단계 응답의 transactionId>'
```

결과 조회는 사용자가 승인하기 전까지 AUTH_WAITING 같은 대기 상태를 돌려줍니다. 아래는 같은 방식으로 대기 간격을 늘리며 조회하는 파이썬 예시입니다. 권장 간격 5, 10, 20, 30초는 서버 제한이 아니라 클라이언트 권장값이라고 문서에 적혀 있습니다.

```python
import os, time, requests

KEY = os.environ["APICK_API_KEY"]  # 서버 환경변수에서만 읽기
URL = "https://apick.app/rest/get_cash_receipt_amend"
waits = [5, 10, 20, 30]

def fetch(transaction_id, max_seconds=300):
    started, i = time.time(), 0
    while time.time() - started < max_seconds:
        r = requests.post(URL, headers={"Authorization": f"Bearer {KEY}"},
                          files={"transactionId": (None, transaction_id)})
        data = r.json().get("data", {})
        if data.get("resultAvailable"):
            return data["result"]            # 정정승인번호·원승인번호·합계금액
        if data.get("status") in ("FAILED", "AUTH_REJECTED", "AUTH_EXPIRED"):
            return None                      # 종료 상태: 자동 반복 중단
        time.sleep(waits[min(i, len(waits) - 1)])
        i += 1
    return None
```

폴링 루프 안에서 인증 요청을 다시 보내면 안 됩니다. 문서는 같은 계정·같은 상품으로 진행 중이거나 30초 안에 접수한 요청이 있으면 인증을 다시 보내지 않고 기존 transactionId를 돌려주며 과금하지 않는다고 설명하지만, 그 보호 장치에 기대기보다 transactionId를 저장해 두고 조회만 반복하는 편이 안전합니다.

![현금영수증 정정 API 요청과 응답 화면](images/g-cash-receipt-amend-api/03.png)

*스크롤한 화면에서 경로 2개와 요청 예제 영역이 이어져요.*

## 응답 읽는 법: 정정승인번호·원승인번호·합계금액

결과 조회가 성공하면 data.result 안에 세 값이 옵니다. 문서의 예시 응답은 정정승인번호 Z53164703, 원승인번호 Z53164701, 합계금액 2000입니다. 이 값들은 정적 예시이며 실제 계정을 조회한 결과가 아닙니다.

| 필드 | 타입 | 뜻 |
|---|---|---|
| 정정승인번호 | String | 정정된 현금영수증 승인번호 |
| 원승인번호 | String | 당초 발급 승인번호 |
| 합계금액 | Integer | 정정된 총 거래금액(원) |

결과 판정은 HTTP 코드만 보지 말고 data.resultAvailable과 data.status를 함께 봐야 합니다. status는 AUTH_REQUESTED, AUTH_WAITING, AUTH_COMPLETED, COLLECTING, SUCCESS, PARTIAL_SUCCESS, FAILED, AUTH_REJECTED, AUTH_EXPIRED 9가지입니다. 대기 상태 4개는 결과가 없을 뿐 실패가 아니고, SUCCESS면 결과를 저장하고 폴링을 멈추며, FAILED·AUTH_REJECTED·AUTH_EXPIRED는 종료 상태입니다. 재조회 기간(24시간)이 지난 경우는 status가 아니라 errorCode=RESULT_EXPIRED로 옵니다. 기관 점검 때문에 못 만든 경우는 errorCode=SERVICE_MAINTENANCE와 maintenance=true이고, 입력값을 고칠 필요가 없습니다.

## 요금 계산: 20P와 60P가 나가는 순간

문서의 기본 단가는 인증 20P, 결과 60P입니다. 인증 요청이 사용자에게 발송된 순간 20P, 결과가 처음 반환되는 응답에서 60P가 나가고, 결과를 받은 뒤 24시간 안의 재조회는 무료입니다. 정정 API는 조회 기간 입력이 없어서 기간 배수는 적용되지 않습니다.

| 상황 | 인증 | 결과 | 합계 |
|---|---|---|---|
| 승인 후 정상 완료 | 20P | 60P | 80P |
| 사용자가 승인 거부 | 20P | 0P | 20P |
| 5분 안에 승인하지 않음 | 20P | 0P | 20P |
| 입력 오류로 요청 거절 | 0P | 0P | 0P |
| 결과 수신 후 24시간 안 재조회 | 0P | 0P | 0P |

![현금영수증 정정 API 상황별 과금 비교](images/g-cash-receipt-amend-api/04.png)

*인증 요청과 결과 제공에서만 포인트가 나가요.*

거부나 만료로 끝나도 이미 나간 인증 20P는 돌아오지 않는다고 공통 가이드에 적혀 있습니다. 포인트 부족은 두 갈래입니다. 호출 전 잔액이 모자라면 HTTP 200이어도 result.error가 오고, 결과를 청구하는 순간 모자라면 HTTP 402로 중단됩니다. 두 경우 모두 그 호출은 과금되지 않으며, 충전 뒤 같은 transactionId로 다시 조회하면 됩니다. 결과는 24시간 보관됩니다. 실제 차감액은 화면 표시 단가가 아니라 응답의 api.cost와 charged로 확인하라고 문서가 안내합니다.

## 개인정보·사업자정보 유의

이 API는 인증받는 본인의 동의를 전제로 합니다. 공통 가이드는 성명·생년월일·휴대전화번호가 인증받는 본인의 것이어야 하고, 승인은 사용자가 직접 휴대폰에서 해야 하며 승인 대행이나 자동 승인, 인증 정보 저장은 없다고 설명합니다. 조회 전에 이용자 동의를 서비스 약관이나 동의 화면에서 받아 두고, 결과를 제3자에게 넘기거나 심사에 쓰면 별도의 제3자 제공 동의가 필요하다는 안내도 있습니다. 관련 법령 조문은 이 글에서 단정하지 않으니 서비스 성격에 맞게 확인해 주세요.

정정 요청에는 승인번호, 발급수단번호(휴대전화·주민등록번호·카드·사업자등록번호 중 하나), 금액, 가맹점 사업자등록번호가 오갑니다. 응답 결과는 24시간 뒤 재조회가 만료되므로, 보관이 필요하면 내 시스템이 직접 저장하고 개인정보 처리방침에 맞게 파기해야 합니다. 로그에 발급수단번호와 승인번호를 그대로 남기지 않는 것, 입력 항목을 필요한 만큼만 받는 것이 기본입니다. 발급수단번호 자리에 주민등록번호가 들어갈 수 있으므로, 주민등록번호는 상품 요청 표에 그 입력이 있을 때만 받으라는 공통 가이드의 안내를 입력 화면 설계에 반영하세요.

## 문서 안에서 확인이 필요한 부분

- 공통 가이드는 진행 절차를 5단계로, 정정 페이지는 4단계로 묶어 표기합니다. 내용은 같고 과금 지점도 두 곳으로 같습니다.
- 공통 가이드는 "샌드박스·모의 승인은 없고 테스트도 실제 과금"이라고 쓰는 반면, 상품 페이지 하단에는 "테스트 API는 충전 없이도 연동 응답을 확인합니다"라는 문구가 있습니다. 어느 쪽이 어떤 호출에 해당하는지는 [시작하기와 테스트 API 안내](https://apick.app/dev_guide/start)에서 직접 확인하는 것이 안전합니다.
- 요청 표의 예시값은 HRD-0000-0000 같은 자리표시이며 실제 승인번호 형식이 아닙니다. 승인번호 자릿수나 형식 규칙은 문서에 적혀 있지 않습니다.
- 정정 가능 시점, 같은 건의 정정 횟수 제한, 정정 후 원거래의 상태는 문서에 적혀 있지 않습니다.
- purpose, transaction_type을 생략하면 "서버 기본값이 적용되거나 해당 조건이 해제된다"고만 적혀 있어, 정정 시 원거래 값과 어떻게 이어지는지는 알 수 없습니다. 원거래와 값이 다르면 안 되는 서비스라면 명시해서 보내는 쪽을 검토하세요.

![현금영수증 정정 API 필수 항목과 시간 규칙 수치](images/g-cash-receipt-amend-api/05.png)

*입력 수와 시간, 요금을 한 장에 모았어요.*

## 활용 장면 (기획 예시)

아래는 실제 고객 사례가 아니라 기획 예시입니다. 한 동네 매장의 마감 점검 화면을 만든다고 가정합니다. 점원이 금액을 잘못 눌러 발급한 건이 있으면, 화면에서 원승인번호와 바른 금액을 입력하고 정정을 요청합니다. 사장이 휴대폰에서 간편인증을 승인하면 정정승인번호와 합계금액이 돌아오고, 시스템은 이 값을 원승인번호와 한 줄로 묶어 마감 장부의 해당 거래 옆에 남깁니다. 문서가 제안하는 활용 사례도 정정승인번호를 원승인번호와 연결해 보관하기, 정정한 합계금액을 장부와 대조하기, 원래 거래의 정정 이력을 정리하기 세 가지입니다.

화면 설계에서는 승인 대기 시간 5분을 남은 시간으로 보여주고, 만료되면 "다시 시도하시겠습니까"를 묻는 흐름을 넣는 편이 좋습니다. 재시도는 인증 요청부터 다시 하므로 20P가 다시 나가는 점도 미리 안내해야 합니다. 정정이 세무상 어떻게 처리되는지는 이 API가 판단해 주지 않으며, 세무 판단은 전문가의 영역입니다.

## 자주 묻는 질문

**Q. 정정과 취소는 어떻게 다른가요?**
문서는 당일 발급분의 금액이나 내용이 틀린 경우 취소 후 재발급 대신 정정으로 정리할 수 있다고 설명합니다. 취소는 별도의 현금영수증 취소 API(req_cash_receipt_cancel)가 있고, 응답에 취소승인번호와 취소사유가 담깁니다. 어느 쪽이 맞는지는 거래 상황과 제도에 따라 다르므로 세무 전문가와 확인하세요.

**Q. 정정 결과가 비어 있으면 어떻게 하나요?**
문서의 FAQ 항목 제목에 같은 질문이 있지만, 접힌 답변은 수집한 화면 본문에 보이지 않습니다. 대기 상태(AUTH_WAITING, COLLECTING)는 실패가 아니니 간격을 두고 같은 transactionId로 조회하고, FAILED면 data.message의 안내를 먼저 읽으세요.

**Q. 승인 5분을 넘기면 어떻게 되나요?**
status가 AUTH_EXPIRED로 끝나며 결과 단가는 나가지 않습니다. 인증 요청부터 다시 해야 하고 인증 요청 단가가 다시 발생합니다.

**Q. 같은 정정을 두 번 호출하면 두 번 과금되나요?**
같은 계정·같은 상품으로 진행 중이거나 30초 안에 접수한 요청이 있으면 기존 transactionId를 돌려주며 과금하지 않는다고 적혀 있습니다. 승인까지 끝나 결과를 받은 transactionId의 재조회도 24시간 안에는 charged=false입니다.

**Q. 웹훅으로 결과를 받을 수 있나요?**
공통 가이드의 FAQ에 따르면 웹훅·콜백은 목록에 없고, 결과 조회 API를 폴링해 resultAvailable=true를 확인하는 방식만 제공됩니다.

## 마무리와 공식 문서

현금영수증 정정 API는 필수 입력 7개, 두 번의 호출, 정정승인번호·원승인번호·합계금액 세 값으로 요약됩니다. 연동 전에는 [현금영수증 정정 API 개발가이드](https://apick.app/dev_guide/data_cash_receipt_amend)에서 요청·응답 표를, [조회 API 공통 가이드](https://apick.app/dev_guide/data)에서 간편인증 흐름과 오류 처리를 확인하세요. 같은 묶음에는 [현금영수증 취소](https://apick.app/dev_guide/data_cash_receipt_cancel), [현금영수증 발급](https://apick.app/dev_guide/data_cash_receipt_issue), [현금영수증 발급내역 조회](https://apick.app/dev_guide/data_cash_receipt_list), [현금영수증 소득공제 내역](https://apick.app/dev_guide/data_cash_receipt_deduction) API도 있습니다. 서비스 소개는 [에이픽](https://apick.app)에서 볼 수 있고, 금액과 단가는 2026-11-30 공개 문서 기준이라 호출 직전에 다시 확인하는 것이 좋습니다.

#에이픽 #apick #현금영수증정정API #현금영수증정정 #현금영수증금액정정 #간편인증조회API #원승인번호 #현금영수증API
