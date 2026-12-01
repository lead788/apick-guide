---
id: apick-20261130-g-business-cert-bundle-api
title: 사업자 증빙서류 통합 발급 API, 126P 묶음 호출과 입력 21개 #에이픽 #증빙서류통합발급API #묶음발급
labels: [사업자 증빙서류 통합 발급 API, 국세 증명서 API, 에이픽 개발가이드, 묶음 발급, 사업자 증빙서류 통합발급, 증빙서류 묶음 발급 API, get_business_cert_bundle, results failures 응답, 공동인증서 발급 API, 간편인증 조회 API]
status: ready
---
사업자 증빙서류 통합 발급 API는 사업자 증빙서류 여러 종을 한 번의 요청으로 묶어 받는 에이픽의 국세 발급 API입니다. 다른 간편인증 조회 API와 달리 인증 요청·결과 조회로 나뉘지 않고 `POST /rest/get_business_cert_bundle` 하나뿐이며, 한 번 처리될 때 126P가 차감되고 응답에 구성원별 성공(results)과 실패(failures)가 함께 담깁니다. 이 글은 입력 21개를 용도별로 나누고, 응답을 코드에서 어떻게 다룰지, 그리고 문서 안에서 서로 어긋나 보이는 부분이 무엇인지 공개 문서 기준으로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출한 결과가 아니며, 문서에 없는 값은 짐작하지 않고 "적혀 있지 않습니다"로 표시합니다. 원문은 [사업자 증빙서류 통합 발급 개발가이드](https://apick.app/dev_guide/data_business_cert_bundle), 간편인증 공통 설명은 [공통 가이드](https://apick.app/dev_guide/data)에서 볼 수 있습니다.

![사업자 증빙서류 통합 발급 API 개발가이드 첫 화면](images/g-business-cert-bundle-api/01.png)

*첫 화면에서 POST 주소와 경로 1개, 기본 단가 126P 표기를 볼 수 있어요.*

## 사업자 증빙서류 통합 발급 API 한눈에 보기

| 항목 | 문서 값 |
|---|---|
| 호출 | POST `https://apick.app/rest/get_business_cert_bundle` |
| 인증 | Authorization: Bearer 키 |
| 요청 형식 | form-data(multipart/form-data) |
| 응답 | JSON |
| 경로 수 | 1개 |
| 요금 | 기본 단가 126P, 건당 |
| 접수·인증 대기 단계 | 없음. 요청 하나가 곧 조회 |
| 응답 핵심 | data.members, data.results, data.failures |
| 문서 소개문 | 발급된 문서를 확인하며, 문서 원본과 문서확인번호를 반환 |

요청이 처리되면 묶음 단가 126P가 한 번 차감되고, 구성원이 하나도 성공하지 못하면 `success`가 false로 돌아온다고 문서가 설명합니다. 이 묶음 조회는 폴링(반복 조회) 용도가 아니라는 점도 적혀 있습니다.

![사업자 증빙서류 통합 발급 API와 개별 발급 API 비교](images/g-business-cert-bundle-api/02.png)

*호출 경로 수와 요금 구조가 달라요.*

## 개별 발급 API와 통합 발급 API는 어떻게 다른가

사업자등록증명, 폐업사실증명, 표준재무제표증명 같은 개별 발급 문서에는 공통으로 "한 번 인증으로 사업자 증빙서류 통합발급 전체를 받으려면 통합발급을 쓰세요. 묶음 조회는 결과 단가 126P이고, 지금 이 조회는 60P입니다"라는 안내가 있습니다. 그 문서들의 요금은 인증 요청 20P와 결과 60P로 나뉩니다. 두 방식을 호출 구조 기준으로 놓고 보면 다음과 같습니다.

| 구분 | 개별 발급 API | 통합 발급 API |
|---|---|---|
| 호출 경로 | 인증 요청 + 결과 조회, 2개 | 묶음 조회, 1개 |
| 사용자 승인 대기 | 있음(5분 안에 승인) | 접수·인증 대기 단계 없음 |
| 요금 | 인증 20P + 결과 60P | 126P, 건당 |
| 결과 모양 | `data.result` 아래 항목 | `data.results`·`data.failures` |
| 부분 실패 | 상태값 PARTIAL_SUCCESS로 구분 | failures에 구성원 코드별 문구 |

다만 묶음이 어떤 증빙서류 몇 종을 담는지는 이 문서에서 확인할 수 없습니다. 본문에 "이 묶음에는 아래 0종 조회가 들어 있습니다"라고만 나오고 응답 예시의 `members`도 빈 배열이기 때문에, 개별 호출 합계와 126P를 단순 비교하는 것은 구성이 확인된 뒤에 하는 것이 안전합니다.

## 요청 파라미터 21개를 용도별로 읽기

문서 표는 21개 항목에 필수 6개로 표시합니다. 이름 순서대로 읽으면 헷갈리므로 용도별로 묶어 정리했습니다. 필수는 `business_no`, `use_purpose`, `submit_to`, `delivery`, `year`, `transactionId` 여섯 개입니다.

| 묶음 | 이름 | 문서 설명 요약 |
|---|---|---|
| 대상 | business_no(필수) | 사업자등록번호 10자리 문자열 |
| 대상 | year(필수) | 귀속연도 4자리, 최근 5년 |
| 대상 | period | 과세기간. 1=1기, 2=2기, all=연간 |
| 사업자 구분 | business_type | corporate(법인)는 공동인증서 필수, personal(개인)은 간편인증·공동인증서 모두 가능, 없으면 personal |
| 인증 수단 | auth_type | certificate(공동인증서) 또는 simple(간편인증). 없으면 business_type·certificate_id로 결정 |
| 인증 수단 | certificate_id | 등록한 공동인증서 ID. 없으면 기본 인증서 |
| 인증 수단 | cert_file, key_file | 인증서 파일(signCert.der), 개인키 파일(signPri.key)을 base64로 전송 |
| 인증 수단 | cert_password | 공동인증서 비밀번호. 이번 인증에만 쓰고 보관하지 않는다고 문서에 명시 |
| 증명서 옵션 | use_purpose(필수), submit_to(필수) | 2자리 코드. 모르면 99(기타) |
| 증명서 옵션 | delivery(필수) | 06 프린터, 10 화면, 04 팩스, 12 전자문서지갑. 응답으로 받으므로 보통 06 |
| 증명서 옵션 | engl_yn, quantity, format | 영문 여부 Y/N(기본 N), 발급 수량 1~5(기본 1), 응답 형식 pdf·json·both(기본 both) |
| 전달 | email, fax_no, wallet_address | 이메일, 팩스(팩스 발송 시 필수), 전자문서지갑 주소(지갑 발급 시 필수) |
| 동의 | agreed, bind_id | 대표자 본인 확인 동의. bind_id가 없으면 agreed=true가 필요, bind_id는 같은 계정·같은 사업자등록번호이고 90일 안이면 agreed 없이 접수 |
| 연결 | transactionId(필수) | 소문자 16진수 32자리, 형식 `^[a-f0-9]{32}$` |

`agreed`를 빠뜨리면 인증을 보내지 않고 무과금으로 거절한다고 하며, 결과에 대표자명이 있으면 응답의 `bind_id`를 다음 조회에 다시 쓸 수 있다고 설명합니다. 이웃 발급 문서의 오류 표에는 bind_id가 만료되면 HTTP 410, 존재하지 않으면 404, 다른 사업자등록번호면 400으로 거절된다는 사례가 있는데, 이 통합 발급 문서의 오류 표에는 그 항목이 따로 없습니다.

![사업자 증빙서류 통합 발급 API 요청 예제와 응답 예시 화면](images/g-business-cert-bundle-api/03.png)

*스크롤한 화면에서 POST /rest/get_business_cert_bundle 요청 예제와 응답 예시를 볼 수 있어요.*

## 호출 예시와 응답 처리 코드

아래 예시는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 문서의 요청 예제는 값 자리에 말줄임표(…)만 두었기 때문에, 필수 항목을 중심으로 자리표시를 채웠습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/get_business_cert_bundle' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'business_no=<사업자등록번호 10자리>' \
  --form-string 'year=2025' \
  --form-string 'use_purpose=99' \
  --form-string 'submit_to=99' \
  --form-string 'delivery=06' \
  --form-string 'agreed=true' \
  --form-string 'transactionId=<문서 표의 필수 항목, 아래 불일치 절 참고>'
```

응답은 `data.results`와 `data.failures`를 나눠 읽는 것이 핵심입니다. 문서는 failures가 "구성원 코드를 키로, 안내 문구를 값으로" 담고 실패가 없으면 빈 객체 `{}`라고 설명합니다.

```python
def split_bundle(resp):
    data = resp.get("data", {})
    ok = data.get("results") or {}
    failed = data.get("failures") or {}
    return {
        "succeeded": sorted(ok.keys()),          # 성공한 구성원 코드
        "failed": failed,                          # {구성원 코드: 안내 문구}
        "cost": resp.get("api", {}).get("cost"),   # 정산은 이 값 기준
        "all_failed": data.get("success") in (False, 0),
    }
```

성공한 구성원은 즉시 저장하고, 실패한 구성원만 입력을 고쳐 다시 요청하는 것이 문서가 안내하는 복구 방식입니다. 다만 다시 요청하면 묶음 단가가 다시 적용되는지는 문서에 적혀 있지 않으니 `api.cost`로 확인하세요.

## 응답 구조 members·results·failures

| 필드 | 타입 | 문서 설명 요약 |
|---|---|---|
| data.success | boolean | 업무 처리 결과. 같은 응답의 다른 필드와 함께 판단 |
| data.product | string | 조회한 상품 코드(예시는 business_cert_bundle) |
| data.members | array | 묶음에 담긴 구성원 코드 목록, 없으면 빈 배열 |
| data.results | object | 조회 결과 항목, 자료가 없으면 빈 객체이거나 생략 |
| data.failures | object | 실패한 구성원의 오류, 구성원 코드가 키 |
| api.success, api.cost, api.ms, api.pl_id | 메타 | 처리 여부, 실제 차감 포인트, 처리 시간, 차감 기록 ID |

오류와 복구 표에서 이 묶음 경로가 돌려주는 값은 다음과 같습니다.

| 상황 | HTTP | 코드 | 조치 |
|---|---|---|---|
| 구성원 일부 실패 | 200 | failures 안의 문구 | 성공분은 그대로 사용, 실패분 입력 확인 |
| 구성원 전부 실패 | 200 | success: false | failures 안내를 보고 입력 수정 |
| 묶음이 아직 준비 중 | 503 | NATIVE_BUNDLE_UNAVAILABLE | 잠시 뒤 재요청, 반복되면 문의게시판 |
| 서버 처리 오류 | 500 | NATIVE_BUNDLE_FAILED | 잠시 뒤 재요청 |
| /rest/req_<묶음>으로 호출 | 400 | NATIVE_BUNDLE_NO_AUTH | 이 묶음은 인증요청 단계가 없음 |

입력 오류나 대상 자료 없음은 `data.error`와 `data.success=0`으로 오고 HTTP는 400·404·408·424 중 하나이며 `api.cost`는 0입니다. 400은 값을 고쳐 다시 보내고, 408·424는 잠시 후 한 번만 다시 시도하되 같은 입력으로 짧은 간격의 자동 반복은 하지 말라고 안내합니다.

![사업자 증빙서류 통합 발급 API 수치 요약](images/g-business-cert-bundle-api/04.png)

*경로 수와 단가, 입력 수를 한 장에 모았어요.*

## 문서 안에서 서로 어긋나 보이는 부분

문서를 그대로 옮기면 서로 맞지 않는 곳이 있습니다. 해석하지 않고 병기하니 연동 전에 직접 확인하세요.

1. 소개문은 "인증요청이 반환한 transactionId로 발급된 문서를 확인"한다고 하지만, 본문과 오류 표는 이 묶음에 인증요청 단계가 없다고 설명합니다(`/rest/req_<묶음>` 호출은 400 NATIVE_BUNDLE_NO_AUTH).
2. 요청 표는 `transactionId`를 필수로 표시하고 "req_business_cert_bundle 응답에서 받은 값"이라고 쓰지만, 요청 예제 curl에는 이 항목이 없습니다.
3. 본문은 묶음에 "0종 조회"가 들어 있다고 쓰고 응답 예시의 `members`, `results`도 비어 있어서 실제 구성원을 알 수 없습니다.
4. `auth_type`에 simple(간편인증)이 있지만 이름·생년월일·휴대전화·간편인증 수단을 받는 입력이 이 표에는 없습니다.
5. `data.success`는 필드 설명에서 1/0 코드이면서 true/false로도 풀이되어 있고, 응답 예시는 true입니다.

이런 경우 문서가 안내하듯 응답의 `api.cost`와 `data.failures` 문구를 기록해 두고, 에이픽 개발가이드의 테스트 API나 문의게시판으로 확인하는 것이 가장 정확합니다.

## 요금 126P를 어떻게 계산할까

묶음 단가는 건당 126P이고 접수·인증 대기 단계가 없어서 호출 한 번이 곧 과금 단위입니다. 사업자 한 곳에 대해 1회 호출하면 126P, 서로 다른 사업자 10곳이면 단순 곱으로 1,260P입니다. 업무 실패 응답(`data.error`)은 `api.cost`가 0이라고 문서가 밝히고 있어서, 입력 오류로 거절된 요청은 포인트가 나가지 않습니다. 반면 일부 구성원만 실패한 경우의 과금은 문서에 별도 설명이 없으니 `api.cost`를 기록해 정산하세요. 무료 포인트로는 쓸 수 없고 최소 1회 결제 후 충전 포인트로 이용할 수 있다는 조건도 적혀 있습니다.

## 공동인증서와 사업자정보 유의 사항

이 묶음에는 공동인증서 파일(`cert_file`), 개인키 파일(`key_file`), 비밀번호(`cert_password`)를 보내는 입력이 있습니다. 대표자 본인(또는 위임받은 이용자)의 동의가 전제이고, 서비스 쪽에서는 아래를 점검해야 합니다.

- 인증서 파일과 비밀번호는 요청이 끝나면 서비스 서버에도 남기지 않습니다. 문서는 비밀번호를 이번 인증에만 쓰고 보관하지 않는다고 적고 있습니다.
- 로그, 오류 리포트, 분석 도구에 인증서·비밀번호·사업자등록번호가 평문으로 흘러가지 않게 합니다.
- 발급 결과에는 문서 원본(PDF)과 사업자 정보가 있으므로 접근 권한을 사업주 본인과 위임받은 담당자로 제한합니다.
- API 키는 서버 환경변수에만 두고 브라우저·앱에 넣지 않습니다.
- 관련 법령과 개인정보·전자서명 관련 의무는 서비스 운영자가 직접 확인해야 합니다.

## 활용 장면(기획 예시)

아래는 고객 사례가 아니라 문서 구조에서 그려 본 기획 예시입니다. 세무·회계 서비스에서 거래처가 금융기관 서류를 준비하는 장면을 가정합니다. 거래처 대표가 서비스 화면에서 사업자등록번호, 귀속연도, 용도·제출처(모르면 99), 대표자 동의를 한 화면에 입력하면 서버가 126P짜리 묶음 요청을 한 번 보냅니다. 응답의 results는 서류함에 저장하고, failures가 있으면 어떤 구성원이 왜 실패했는지 문구 그대로 화면에 보여 줍니다. 이때 서류가 제출 기관의 요건을 충족하는지, 어떤 서류가 필요한지는 서비스가 판단하지 않고 안내만 합니다. 세무·금융 판단은 전문가의 영역입니다.

![사업자 증빙서류 통합 발급 API 호출 점검표](images/g-business-cert-bundle-api/05.png)

*입력 몇 가지만 먼저 확인해도 거절을 줄일 수 있어요.*

## 문서에 적혀 있지 않은 것

- 묶음에 포함되는 증빙서류의 종류와 개수(본문은 0종)
- results 안의 구성원 코드 이름과 각 항목의 필드 구성
- 일부 구성원 실패 시 포인트 차감 방식과 재요청 시 과금
- 간편인증으로 보낼 때의 본인 정보 입력 이름
- PDF 응답이 base64인지 다른 형식인지, 크기 제한

## 자주 묻는 질문

**사업자 증빙서류 통합 발급 API는 호출을 몇 번 하나요?**
경로가 1개이고 접수·인증 대기 단계가 없어 요청 한 번이 곧 조회입니다. 응답에 결과가 바로 담깁니다.

**요금은 얼마인가요?**
기본 단가는 126P, 건당입니다. 입력 오류나 대상 자료 없음으로 거절되면 `api.cost`가 0입니다.

**일부만 성공하면 어떻게 되나요?**
HTTP 200으로 오고 성공한 구성원은 results에, 실패한 구성원은 failures에 구성원 코드와 안내 문구로 담깁니다. 전부 실패하면 success가 false입니다.

**transactionId는 어디서 받나요?**
요청 표는 필수로 적었지만 이 묶음에 인증요청 단계가 없다는 설명과 어긋납니다. 위 불일치 절을 참고해 호출 전에 문의 채널이나 테스트 API로 확인하세요.

## 마무리

사업자 증빙서류 통합 발급 API는 한 번의 호출로 여러 서류를 받는 구조가 장점이지만, 문서만으로는 구성원과 transactionId 처리가 확정되지 않습니다. 2026-11-30 기준 원문은 [사업자 증빙서류 통합 발급 개발가이드](https://apick.app/dev_guide/data_business_cert_bundle), 인증 흐름과 요금 체계는 [공통 가이드](https://apick.app/dev_guide/data)에서 확인하세요. 서비스 소개는 [에이픽](https://apick.app)에 있습니다.

#에이픽 #apick #사업자증빙서류통합발급API #증빙서류묶음발급 #results_failures #국세증명서API #공동인증서 #세무회계개발
