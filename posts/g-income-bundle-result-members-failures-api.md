---
id: apick-20261130-g-income-bundle-result-members-failures-api
title: 소득 통합 결과조회 API, 168P 묶음 응답과 확인할 점 정리 #에이픽 #소득통합결과조회API #묶음조회
labels: [소득 통합 결과조회 API, 소득 통합조회, 묶음 조회 API, 에이픽 개발가이드, 소득 통합조회 API, income_bundle, get_income_bundle, 간편인증 조회 API, 에이픽, apick]
status: ready
---
소득 통합 결과조회 API는 소득 관련 조회 여러 건을 요청 한 번에 묶어서 받는 에이픽의 묶음 조회 API입니다. 응답을 구성원별 성공(results)과 실패(failures)로 나눠 돌려주는 독특한 구조라서, 연동하려는 개발자가 단일 조회 API와 어디가 다른지, 168P가 어떻게 청구되는지, 부분 실패를 어떻게 처리할지를 공개 문서 기준으로 먼저 파악해야 합니다. 이 글은 그 세 가지를 정리하고, 문서에 비어 있거나 서로 어긋나는 부분을 숨기지 않고 짚습니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 문서에 없는 값은 "적혀 있지 않습니다"로 쓰며, 소득·세무 판단은 전문가의 영역입니다.

![소득 통합 결과조회 API 개발가이드 첫 화면](images/g-income-bundle-result-members-failures-api/01.png)

*제목과 결과 조회 주소, 168P 요금 칸, 알아둘 점 안내가 보여요.*

## 이 페이지에서 먼저 알아둘 점

소득 통합 결과조회 문서는 다른 간편인증 조회 문서보다 짧고, 읽다 보면 이상한 곳이 있습니다. 먼저 정리합니다.

| 문서에 적힌 것 | 확인해야 할 점 |
|---|---|
| 호출 경로 1개: POST https://apick.app/rest/get_income_bundle | 인증 요청 경로가 이 페이지에는 없음 |
| 요금: 기본 단가 168P · 건당 | 공통 가이드 목록은 같은 상품을 "168P(기본 기간) × 기간 배수"로 적음 |
| "요청 한 번으로 담긴 조회 0종을 함께 받습니다" | 구성원 목록이 비어 있어 어떤 조회가 묶이는지 이 페이지로는 알 수 없음 |
| 응답 예시의 members가 빈 배열 [] | 예시일 뿐, 실제 구성원 코드 값은 적혀 있지 않음 |
| 소개 문구는 "인증요청이 반환한 transactionId로 조회" | 같은 페이지 안내는 "접수·인증 대기 단계가 없다"고 함 |

마지막 항목이 특히 눈에 띕니다. 페이지 맨 위 설명은 인증요청이 돌려준 transactionId로 결과를 확인한다고 쓰는데, 아래 안내와 오류표는 "이 묶음은 인증요청 단계가 없다. /rest/req_<묶음>으로 호출하면 400 NATIVE_BUNDLE_NO_AUTH"라고 적습니다. 한편 [조회 API 공통 가이드](https://apick.app/dev_guide/data)의 상품 목록은 소득 통합조회에 /rest/req_income_bundle(20P)과 /rest/get_income_bundle 두 경로를 적어 두었고, 일용·간이·용역 소득내역이나 금융소득 문서에도 "한 번 인증으로 소득 통합조회 전체를 받으려면 소득 통합조회를 쓰세요. 묶음 조회는 결과 단가 168P"라는 안내가 있습니다.

문서끼리 어긋나는 곳은 해석해서 정하지 말고, 처음 호출할 때 실제 응답으로 확인하는 것이 맞습니다. 글 뒤쪽에 그 확인 순서를 적었습니다.

## 소득 통합 결과조회 API의 응답 구조

문서의 응답 필드는 11개입니다. 단일 조회의 status·result 대신 묶음 전용 필드가 있습니다.

| 필드 | 타입 | 문서 설명 요약 |
|---|---|---|
| data.success | boolean | 업무 처리 완료 여부. 구성원이 하나도 성공하지 못하면 false |
| data.product | string | 조회한 상품 코드(예시 값 income_bundle) |
| data.members | array | 이 묶음에 담긴 구성원 코드 목록, 값이 없으면 빈 배열 |
| data.results | object | 성공한 조회 결과 항목, 자료가 없으면 빈 객체이거나 생략 |
| data.failures | object | 실패한 구성원의 오류. 구성원 코드를 키로, 안내 문구를 값으로. 없으면 {} |
| api.success · api.cost · api.ms · api.pl_id | boolean · integer | 서버 처리 여부, 실제 차감 포인트, 처리 시간(ms), 결제 기록 ID |

핵심은 **results와 failures가 구성원 코드를 기준으로 갈라진다**는 점입니다. 일부 구성원만 실패하면 HTTP 200으로 오고 failures.<구성원>에 오류 문구가 담깁니다. 성공한 구성원의 결과는 그대로 받으면 됩니다. 전부 실패하면 역시 HTTP 200이고 success가 false이며 failures의 안내를 확인해 입력을 고친 뒤 다시 요청합니다. 즉 이 API는 HTTP 코드만으로는 성공을 판단할 수 없습니다.

![소득 통합 결과조회 API 문서 설명 비교](images/g-income-bundle-result-members-failures-api/02.png)

*같은 상품이 위치에 따라 다르게 적혀 있어 첫 호출로 확인해야 해요.*

## 요청: 파라미터 6개는 모두 선택

요청 표는 6개이고 필수는 없습니다. 모두 공동인증서 관련 값입니다.

| 이름 | 설명 요약 |
|---|---|
| business_type | corporate(법인)는 공동인증서 필수, personal(개인)은 간편인증·공동인증서 모두 가능, 없으면 personal |
| certificate_id | 등록한 공동인증서 ID, 없으면 기본 인증서 |
| auth_type | certificate 또는 simple, 없으면 business_type·certificate_id로 결정 |
| cert_file | signCert.der를 base64로, key_file·cert_password와 함께 보내면 등록 없이 바로 인증 |
| key_file | signPri.key를 base64로 |
| cert_password | 이번 인증에만 쓰고 보관하지 않음 |

이름·생년월일·휴대전화 같은 간편인증 입력(name, birthDate, phone, authProvider)이 이 페이지의 요청 표에는 없습니다. 단일 조회 문서에서는 이 네 개가 필수이므로 차이가 큽니다. 인증을 어떻게 시작하는지, 간편인증으로도 쓸 수 있는지는 이 페이지만으로는 판단할 수 없고 문서에도 적혀 있지 않습니다. 문서가 "인증요청 단계가 없다"고 하는 점과 맞춰 보면 인증 정보를 요청에 실어 보내는 구조일 수 있지만, 이는 추정이므로 확인이 필요합니다.

## 요금: 168P가 청구되는 순간

문서는 "요청이 처리되면 묶음 단가 168P가 한 번 차감된다"고 적습니다. 접수와 인증 대기 단계가 없으니 요청 하나가 곧 조회이고, 과금도 그 한 번입니다. 입력 오류·대상 없음 같은 업무 실패(data.error, data.success=0)는 api.cost 0으로 과금되지 않습니다.

공통 가이드는 묶음 상품에 "개별 구매 합계에서 30% 할인"이 있다고 설명합니다. 이 숫자를 가지고 계산해 보면, 60P짜리 조회 4건의 합계 240P의 70%가 168P입니다. 다만 이것은 숫자가 맞아떨어진다는 산술일 뿐이고, 문서가 묶음 구성을 적지 않았으므로 구성이 4건이라는 근거가 될 수 없습니다. 단가 비교는 구성원 목록을 확인한 다음에 하세요.

| 상황 | 문서 기준 청구 |
|---|---|
| 요청 처리 성공 | 168P 1회 |
| 입력 오류(400)·대상 없음(404)·시간 초과(408)·처리 실패(424) | api.cost 0 |
| 포인트 부족 | 호출 전 확인은 HTTP 200과 result.error, 과금 없음 |
| 서버 준비 중(503) · 처리 오류(500) | 문서에 요금 차감 여부가 따로 적혀 있지 않음 |

마지막 줄은 문서에 해당 안내가 없는 부분입니다. 503·500 응답의 api.cost를 직접 확인해 로그로 남기세요.

## 오류 코드: 묶음 전용 3가지

| 상황 | HTTP | 코드 | 문서의 안내 |
|---|---|---|---|
| 묶음이 아직 준비 중 | 503 | NATIVE_BUNDLE_UNAVAILABLE | 잠시 뒤 다시 요청, 계속되면 문의게시판 |
| 서버 처리 오류 | 500 | NATIVE_BUNDLE_FAILED | 잠시 뒤 다시 요청, 반복되면 문의 |
| /rest/req_<묶음>으로 호출 | 400 | NATIVE_BUNDLE_NO_AUTH | /rest/get_income_bundle로 요청 |

여기에 업무 실패 응답이 있습니다. 입력값이 맞지 않거나 대상 자료가 없거나 일시적으로 처리하지 못하면 data.error(사유 문구)와 data.success=0이 오고 HTTP는 사유에 따라 400·404·408·424 중 하나입니다. 문서의 권고는 분명합니다. 입력 오류(400)는 값을 고친 뒤 다시 요청하고, 408·424는 잠시 후 한 번만 다시 시도하며, 같은 입력으로 짧은 간격의 자동 반복을 하지 말라는 것입니다.

## 호출 예시와 부분 실패 처리 코드

```bash
# 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.
# 공동인증서 값은 모두 자리표시입니다. 인증서·비밀번호는 서버 환경변수로만 다루세요.
curl --fail-with-body --request POST 'https://apick.app/rest/get_income_bundle' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string "business_type=${APICK_BUSINESS_TYPE}" \
  --form-string "certificate_id=${APICK_CERTIFICATE_ID}" \
  --form-string "auth_type=${APICK_AUTH_TYPE}"
```

```javascript
// 문서의 응답 구조(members·results·failures)로 만든 예시입니다.
function readBundle(body) {
  const d = body.data || {};
  if (d.error) {
    return { kind: 'rejected', message: d.error };      // data.success=0, api.cost 0
  }
  const failed = Object.keys(d.failures || {});
  const ok = Object.keys(d.results || {});
  return {
    kind: ok.length === 0 ? 'all_failed' : failed.length ? 'partial' : 'complete',
    members: d.members || [],
    ok,
    failed: failed.map(k => ({ member: k, reason: d.failures[k] })),
    cost: body.api && body.api.cost,
  };
}
```

`partial`이면 성공한 구성원의 결과는 바로 저장하고, 실패한 구성원만 입력을 확인한 뒤 다시 요청하도록 화면을 나누는 것이 문서의 흐름에 맞습니다. 같은 요청을 통째로 다시 보내면 성공한 구성원까지 다시 청구될 수 있는지는 문서에 적혀 있지 않으니, 재요청 전에 api.cost를 확인하세요.

![소득 통합 결과조회 API 묶음 응답 읽는 순서](images/g-income-bundle-result-members-failures-api/03.png)

*네 필드를 위에서 아래로 확인하면 부분 실패도 놓치지 않아요.*

## 처음 호출할 때의 확인 순서(기획 예시)

문서가 어긋나는 부분을 실제 응답으로 확인하는 순서를 제안합니다. 모두 기획 예시이며 에이픽이 안내하는 절차가 아닙니다.

1. 소득 통합조회의 개별 구성 조회를 문서에서 확인하고 필요한 소득 조회 문서 몇 개를 열어 둡니다.
2. 본인 또는 동의한 사용자의 정보로 한 번만 호출하고, 응답의 data.members 값을 그대로 기록합니다.
3. api.cost와 data.charged(있을 때)를 확인해 168P가 한 번 차감되는지 봅니다.
4. results의 키가 members와 같은지, failures에 어떤 문구가 오는지 저장합니다.
5. 문서와 다른 점은 문의게시판에 응답 일부(개인정보 제외)와 함께 남깁니다.

![소득 통합 결과조회 API 요청 예제와 응답 예시](images/g-income-bundle-result-members-failures-api/04.png)

*스크롤한 화면에서 요청 예제와 members·results·failures 응답 예시가 보여요.*

## 개인정보와 동의

소득 정보는 민감한 개인정보입니다. 에이픽 공통 가이드는 조회 전에 이용자가 본인 정보 조회에 동의했다는 근거를 서비스 약관·동의 화면에서 받아 두라고 안내하고, 결과를 제3자에게 제공하거나 심사에 쓰면 제3자 제공 동의를 따로 받으라고 설명합니다. 인증키는 서버 환경변수에만 두고 브라우저나 앱에 넣지 말라는 연동 팁도 이 문서에 있습니다. 공동인증서 파일과 비밀번호는 더 민감하므로 로그·오류 보고서에 남기지 마세요. 결과는 서비스의 개인정보 처리방침에 맞춰 직접 보관·파기해야 하고, 문서는 조회 결과가 심사·진단·거래 안전을 보증하지 않는다고 밝힙니다.

![소득 통합 결과조회 API 첫 호출 점검표](images/g-income-bundle-result-members-failures-api/05.png)

*문서가 비워 둔 부분은 첫 응답으로 채워 기록해요.*

## 자주 묻는 질문

**소득 통합 결과조회 API에는 인증 요청 호출이 필요한가요?**
이 페이지는 "인증요청 단계가 없다"고 하고 /rest/req_<묶음> 호출을 400으로 거절한다고 적습니다. 반면 공통 가이드 목록에는 req_income_bundle 경로가 있습니다. 어느 쪽이 실제 흐름인지 문서만으로는 확정할 수 없으니 첫 호출로 확인하세요.

**어떤 소득 조회가 묶여 있나요?**
이 페이지는 "담긴 조회 0종"이라고만 적고 구성원 목록을 보여 주지 않습니다. 구성원 코드는 응답의 data.members로 확인해야 합니다.

**일부만 실패하면 요금은 어떻게 되나요?**
문서의 묶음 요금은 "요청이 처리되면 168P가 한 번 차감"이고, 구성원이 하나도 성공하지 못하면 success가 false로 돌아옵니다. 일부 실패 때의 청구 여부는 이 페이지에 명시되어 있지 않으니 api.cost로 확인하세요.

**단일 소득 조회를 여러 번 부르는 것과 어느 쪽이 나은가요?**
구성원이 확인되지 않아 비교할 수 없습니다. 공통 가이드는 묶음이 개별 합계에서 30% 할인이라고 설명하므로, 구성원을 확인한 뒤 필요한 조회 단가의 합과 168P를 직접 비교하는 방식이 가장 정확합니다.

## 마무리

소득 통합 결과조회 API는 한 번 호출로 results와 failures를 받는 묶음형이고, 문서에는 구성원 목록과 인증 단계 설명이 비어 있거나 서로 다른 곳이 있습니다. 원문은 [소득 통합 결과조회 API 문서](https://apick.app/dev_guide/data_income_bundle), 공통 규칙은 [조회 API 공통 가이드](https://apick.app/dev_guide/data), 서비스 소개는 [에이픽](https://apick.app)에서 확인하세요. 이 글은 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #소득통합결과조회API #소득통합조회 #묶음조회API #incomebundle #간편인증조회API #개발가이드
