---
id: apick-20261130-g-tax-invoice-third-party-check-api
title: 전자세금계산서 발급사실 확인 API, 다섯 값 입력에 건당 40P #에이픽 #세금계산서진위API #발급사실확인
labels: [전자세금계산서 발급사실 확인 API, 세금계산서 진위확인, 승인번호 조회, 에이픽, tax_invoice_third_party_check, 전자세금계산서 진위확인, 승인번호 조회 API, 전자계산서 발급 확인, 세금계산서 위조 확인, 계산서 증빙 검증 자동화]
status: ready
---
거래처가 보낸 전자세금계산서가 실제로 발급된 것인지 결산 직전에야 확인하려면 시간이 많이 걸립니다. 에이픽의 전자세금계산서 발급사실 확인 API(`tax_invoice_third_party_check`)는 공급자·공급받는자 등록번호와 승인번호, 작성일자, 공급가액 다섯 값으로 전자세금계산서와 전자계산서의 발급 사실을 확인하고, 개발가이드에는 조회 한 건당 40P가 표시되어 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리해, 입력 값의 형식과 응답 필드의 대응, false 해석과 과금, 개인정보 유의점을 설명합니다.

![전자세금계산서 발급사실 확인 API 개발가이드 상단, 승인번호 확인 설명과 건당 40P](images/g-tax-invoice-third-party-check-api/01.png)

*개발가이드 상단에는 전자세금계산서 발급사실 확인 API 제목, 설명, POST 주소와 요금(기본 단가 40P·건당) 칸이 보입니다.*

## 전자세금계산서 발급사실 확인 API 개요

[전자세금계산서 발급사실 확인 개발가이드](https://apick.app/dev_guide/tax_invoice_third_party_check)의 상단 표기입니다.

| 항목 | 개발가이드 표기 |
|---|---|
| 설명 | 공급자·공급받는자 등록번호와 승인번호·작성일자·공급가액으로 전자세금계산서·전자계산서의 발급 사실을 확인합니다 |
| 사용처 | 거래처가 제출한 계산서가 실제 발급된 것인지 위조 여부를 판정할 때 |
| 메서드·주소 | POST https://apick.app/rest/tax_invoice_third_party_check |
| 인증 | Bearer 키 |
| 요청 형식 | 상단 요약 form-data, 본문은 multipart/form-data |
| 요금 | 기본 단가 40P · 건당 |

도입 효과로는 계산서 발급 사실 확인, 위조·변조 계산서 선별, 지출 증빙 검증 자동화가 적혀 있고, 많이 쓰는 곳은 거래처 제출 계산서 검증, 회계 결산 전 증빙 점검, 사고 계산서 사후 확인입니다.

## 요청 파라미터 다섯 개, 모두 필수

| 이름 | 문서 설명 | 형식 |
|---|---|---|
| splr_no | 공급자 사업자등록번호 | 숫자 10자리 |
| dmnr_no | 공급받는자 등록번호. 사업자 10자리 또는 주민 13자리 | 숫자 10자리 또는 13자리 |
| etan | 승인번호. 24자리 이상, 공백·하이픈 제거 후 사용 | 별도 형식 표기 없음 |
| wrt_dt | 작성일자 | YYYYMMDD 숫자 8자리 |
| sum_amt | 공급가액(원, 숫자만) | 숫자 1~13자리 |

다섯 값 모두 문자열로 보내며, 빼거나 빈 값으로 보내면 요청이 거부된다고 적혀 있습니다. 승인번호는 화면이나 서류에 하이픈과 공백이 섞여 있을 수 있으니 서버에서 제거한 뒤 보내는 편이 좋습니다. 아래 Node.js 예시는 그 입력 정리를 포함한 기획 예시이며, 문서의 파라미터로 만든 예시이고 에이픽 제공 코드가 아닙니다.

```javascript
// 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아님
function normalize(input) {
  return {
    splr_no: input.supplierNo.replace(/\D/g, ""),
    dmnr_no: input.recipientNo.replace(/\D/g, ""),
    etan: input.approvalNo.replace(/[\s-]/g, ""),     // 공백·하이픈 제거
    wrt_dt: input.writeDate.replace(/\D/g, ""),        // YYYYMMDD
    sum_amt: String(input.supplyAmount).replace(/\D/g, ""), // 원 단위 숫자만
  };
}

const form = new FormData();
for (const [k, v] of Object.entries(normalize(row))) form.append(k, v);

const res = await fetch("https://apick.app/rest/tax_invoice_third_party_check", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.APICK_API_KEY}` },
  body: form,
  signal: AbortSignal.timeout(20000), // 문서 권장: 20초 이상
});
const json = await res.json();
```

## 호출 예시

개발가이드의 cURL 예제는 다섯 값을 `--form-string`으로 하나씩 보냅니다. 값은 자리표시로 바꿨습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/tax_invoice_third_party_check' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'splr_no=<공급자 사업자등록번호 10자리>' \
  --form-string 'dmnr_no=<공급받는자 등록번호>' \
  --form-string 'etan=<승인번호 24자리 이상>' \
  --form-string 'wrt_dt=<작성일자 YYYYMMDD>' \
  --form-string 'sum_amt=<공급가액 숫자>'
```

문서는 응답 시간이 보통 3초 이내이고 최대 15초이며, 15초 안에 끝나지 않으면 시간 초과로 응답하고 요금 차감이 없다고 안내합니다. 요청 시간 제한은 20초 이상을 권장합니다.

## 요청 이름과 응답 필드의 대응

요청에서 보낸 값은 응답에서 다른 이름과 타입으로 돌아옵니다. 문서의 예시와 필드 표를 맞춰 보면 다음과 같습니다.

| 보낸 값 | 응답 필드 | 타입 |
|---|---|---|
| splr_no | data.supplier_no | string |
| dmnr_no | data.recipient_no | string |
| etan | data.approval_no | string |
| wrt_dt | data.write_date (YYYYMMDD) | string |
| sum_amt | data.supply_amount | integer |

그 밖에 `data.verified`(true면 발급 이력 확인, false면 이력 없음), `data.reason`(false일 때 사유 코드 `NOT_FOUND`), `data.issue_date`, `data.issue_time`(null 허용), `data.doc_type`(전자세금계산서·전자계산서), `data.supplier_name`, `data.recipient_name`(null 허용), `data.tax_amount`(세액, null 허용)가 있고, 호출 정보는 `api.success`, `api.cost`, `api.ms`, `api.pl_id`입니다. 필드는 모두 19개로 표기됩니다. 확인된 경우 예시는 `doc_type` "전자세금계산서", `supply_amount` 100000, `tax_amount` 10000, `api.cost` 40이며, 문서가 가상 값이라고 밝힌 정적 예시입니다.

![전자세금계산서 발급사실 확인 API 요청 값과 응답 필드 대응 도해](images/g-tax-invoice-third-party-check-api/02.png)

*다섯 개 요청 값이 응답에서 어떤 필드로 돌아오는지 표로 정리했습니다.*

## verified=false를 읽는 법과 과금

문서는 입력 값이 서로 맞지 않거나 발급 이력이 없는 계산서는 `verified=false`라고 적습니다. 발급 이력이 없을 때의 예시는 HTTP 200에 `verified` false, `reason` "NOT_FOUND", `api.cost` 40이며 `approval_no`·`write_date`·`supplier_no`·`recipient_no`만 되돌아옵니다. 다섯 값 중 하나라도 어긋나면 같은 응답이 올 수 있다는 점은 문서의 "입력 값이 서로 맞지 않거나"라는 문장에서 읽히는 해석입니다. 특히 공급가액을 소수점이나 세액 포함 금액으로 잘못 보내는 입력 실수가 있는지 먼저 점검한 뒤 반려 여부를 정하는 편이 안전합니다.

![전자세금계산서 발급사실 확인 API 요청 예제 화면, 다섯 값 cURL 호출](images/g-tax-invoice-third-party-check-api/03.png)

*스크롤한 화면 아래쪽에는 POST 경로와 cURL 요청 예제, 응답 예시 시작 부분이 보입니다.*

| 상황 | HTTP | 과금 |
|---|---|---|
| 발급 이력 확인 | 200 | 40P |
| 발급 이력 없음 (`verified` false) | 200 | 40P. 정상 조회이므로 차감됨 |
| 입력 형식 오류 | 400 | 차감 없음. "공급자 사업자등록번호를 올바르게 입력하세요." 등 안내 문구 |
| 일시적 조회 실패 | 424 | 차감 없음. "전자(세금)계산서 발급사실을 확인하지 못했습니다." 잠시 후 같은 요청을 다시 보냄 |
| 시간 초과 | 문서에 HTTP 코드 없음 | 차감 없음 |
| 무료 포인트 사용 | 200 | "무료 포인트로 사용할 수 없는 서비스입니다." 최소 1회 결제 후 충전 포인트로 이용 |

## 개인정보와 이용 조건에 대한 유의

공급받는자 등록번호에는 사업자 10자리뿐 아니라 주민 13자리도 받는다고 적혀 있습니다. 개인에게 발행한 계산서를 확인하는 경우 주민등록번호 전체가 입력값이 되므로, 확인 대상 거래의 당사자 동의와 처리 목적이 분명한 업무에서만 사용해야 합니다. 개발가이드는 등록번호를 조회에 필요한 값이라고 하며, 응답에는 보낸 값만 되돌아오고 계산서 원문과 기재 내용은 제외한다고 적습니다. 이 글의 코드 예시에는 실제 번호를 쓰지 않았고, 서비스에 저장하는 경우 로그와 화면에서 번호를 가리는 정책을 내부에서 정하세요. 관련 법령은 업무마다 다를 수 있으니 필요하면 전문가에게 확인하세요.

## 활용 장면 기획 예시

아래는 설명을 위한 기획 예시이며 실제 고객 사례가 아닙니다.

- 결산 전 증빙 점검: 월말에 거래처에서 받은 계산서 120건의 다섯 값을 CSV로 모아 순서대로 조회한다면, 건당 40P 기준 120 × 40 = 4,800P가 듭니다. `verified`가 false인 건만 담당자 검토 목록으로 보냅니다.
- 사고 계산서 사후 확인: 문제가 생긴 계산서 한 건의 승인번호와 작성일자로 발급 사실을 다시 확인하고, 확인 시각과 `api.pl_id`를 기록해 둡니다.
- 지출 증빙 자동 점검: 비용 처리 화면에서 계산서 입력을 마칠 때마다 한 번 조회하고, 오류 문구는 입력 화면에 그대로 보여 줍니다.

## 문서 안에서 서로 다르게 읽히는 부분

| 항목 | 한쪽 표기 | 다른 쪽 표기 |
|---|---|---|
| 되돌아오는 값 | 등록번호는 응답에 보낸 값만 되돌아옴 | 응답 예시에 상호·발급일·세액 등 추가 필드가 있음 |
| 용도 | 설명이 위조 여부 판정에 쓴다고 함 | `verified=false`는 값 불일치나 이력 없음을 뜻함 |
| 분류 | 경로 표시는 진위 확인 | 이름은 발급사실 확인 |
| 요청 형식 | 상단 요약 form-data | 본문 형식 표는 multipart/form-data |

의미가 애매하면 응답의 `data.verified`, `data.reason`, `api.cost`를 기준으로 처리하세요. 문서도 정산은 `api.cost`를 기준으로 하라고 안내합니다.

![전자세금계산서 발급사실 확인 API 5개 입력 40P 숫자 도해](images/g-tax-invoice-third-party-check-api/04.png)

*필수 입력 다섯 개, 건당 40P, 승인번호 24자리 이상, 시간 제한 20초 이상을 정리했습니다.*

## 연동 점검표

![전자세금계산서 발급사실 확인 API로 거래처 계산서를 확인하는 흐름 도해](images/g-tax-invoice-third-party-check-api/05.png)

*입력 정리부터 호출, verified 분기, 재확인, 기록으로 이어지는 기획 예시입니다.*

- 다섯 값을 서버에서 형식 검사한 뒤 보냅니다. `wrt_dt`는 YYYYMMDD, `sum_amt`는 원 단위 숫자만입니다.
- 승인번호는 공백·하이픈을 제거하고 24자리 이상인지 확인합니다.
- `verified` false는 오류가 아니라 별도 분기로 처리합니다.
- 요청 시간 제한은 20초 이상으로 두고, 424는 같은 요청을 잠시 후 다시 보냅니다.
- 주민 13자리를 받는 경우 저장·로그·화면 노출 정책을 먼저 정합니다.

## 자주 묻는 질문

**발급 이력이 없는 계산서도 과금되나요?**
문서는 조회가 정상으로 끝났으므로 이때도 40P가 차감된다고 적습니다. 입력 오류나 조회 실패는 차감이 없습니다.

**전자계산서도 확인되나요?**
설명과 `doc_type` 필드에 전자세금계산서와 전자계산서가 함께 적혀 있습니다.

**공급가액은 세액을 포함하나요?**
파라미터 설명은 공급가액(원, 숫자만)이며, 세액은 응답의 `tax_amount`로 따로 나옵니다.

**승인번호가 24자리가 아니면요?**
문서에는 24자리 이상이며 공백·하이픈을 제거한 값을 쓰라고 적혀 있습니다. 그 이하 길이에 대한 별도 설명은 없습니다.

**계산서 원문도 받을 수 있나요?**
원문과 기재 내용은 제외한다고 적혀 있습니다.

## 마무리와 공식 문서

전자세금계산서 발급사실 확인 API는 다섯 값이 모두 맞아야 이력이 확인되는 구조이므로, 입력 정리와 `false` 처리 규칙을 먼저 정해 두면 연동이 수월합니다. 이 글은 개발가이드의 정리이며 세무·법률 판단은 전문가 영역입니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [전자세금계산서 발급사실 확인 API 개발가이드](https://apick.app/dev_guide/tax_invoice_third_party_check)에서 확인하세요.

#에이픽 #apick #전자세금계산서발급사실확인API #tax_invoice_third_party_check #세금계산서진위확인 #승인번호조회 #증빙검증 #개발가이드
