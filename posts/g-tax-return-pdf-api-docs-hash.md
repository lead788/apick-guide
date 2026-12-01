---
id: apick-20261130-g-tax-return-pdf-api-docs-hash
title: 국세 신고서 원본 PDF API, docs 배열과 문서해시 검증법 #에이픽 #국세신고서PDF #국세API
labels: [국세 신고서 원본 PDF API, 신고서 PDF 조회, 에이픽 개발가이드, 에이픽, req_tax_return_pdf, 신고서 PDF 내려받기 API, 국세 신고서 원본 조회, 문서해시 SHA-256, base64 PDF 응답, 간편인증 국세 조회]
status: ready
---
제출했던 신고서 원본은 세무 검토나 서류 제출 때 필요하지만 직접 찾아 내려받기는 번거롭습니다. 에이픽의 국세 신고서 원본 PDF API(`req_tax_return_pdf`, `get_tax_return_pdf`)는 본인이 간편인증으로 동의하면 연도와 세목으로 고른 신고서 PDF를 base64 문자열로 받고, 인증 요청 20P에 결과 80P가 든다고 개발가이드에 적혀 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 어떤 신고서를 받을지 정하는 `docs` 배열, 결과의 문서해시와 파일 저장, 문서가 풀이하지 않는 요금 조건을 중심으로 설명합니다.

![국세 신고서 원본 PDF API 개발가이드 상단, 인증 20P 결과 80P](images/g-tax-return-pdf-api-docs-hash/01.png)

*개발가이드 상단에는 API 이름, POST 주소, 2개 경로와 인증 20P·결과 80P 단가가 표기되어 있습니다.*

## 국세 신고서 원본 PDF API 호출 개요

| 항목 | 개발가이드 표기 |
|---|---|
| 1단계 · 인증 요청 | POST `https://apick.app/rest/req_tax_return_pdf` · 20P · 인증요청 5분 유효 |
| 2단계 · 결과 조회 | POST `https://apick.app/rest/get_tax_return_pdf` · 80P · 결과 24시간 보관 |
| 인증·형식 | Bearer 키, form-data 요청, JSON 응답 |
| 경로·파라미터 | 2개 경로, 인증 요청 12개(필수 5), 결과 조회 1개(필수 1) |
| 응답 필드 | 인증 요청 17개, 결과 조회 41개 |

설명문은 "문서: 받은 신고서 PDF 묶음. 항목마다 서식 PDF 한 부가 담긴다"로 결과를 요약합니다. 사용처는 세무 플랫폼의 신고서 원본 보관, 대출 심사의 소득 근거 서류 확보, 세무 상담 전 원본 자료 준비이고, 도입 효과로는 연도·세목을 골라 필요한 것만 받는 점과 문서해시로 무결성을 확인하는 점이 적혀 있습니다. 간편인증 두 단계 흐름은 [에이픽 간편인증 공통 가이드](https://apick.app/dev_guide/data)에, 이 API의 원문은 [국세 신고서 원본 PDF 개발가이드](https://apick.app/dev_guide/data_tax_return_pdf)에 있습니다.

## docs 배열: 어떤 신고서를 받을지 정하기

이 API만의 핵심 입력이 필수 파라미터 `docs`(array)입니다. 나머지 열한 개는 본인 확인 `name`, `birthDate`, `phone`, `authProvider`, `telco`(`pass`일 때), 인증서 관련 여섯 개(`business_type`, `auth_type`, `certificate_id`, `cert_file`, `key_file`, `cert_password`)로 다른 간편인증 조회와 같습니다.

| `docs` 항목 | 문서 설명 |
|---|---|
| `year` | 연도 4자리 |
| `taxType` | 세목명 (예: `부가가치세`) |
| `formName` | 신고서명. 같은 연도·세목 신고가 여러 건일 때 함께 지정 |
| `reportDate` | 신고일. 같은 연도·세목 신고가 여러 건일 때 함께 지정 |
| 건수 | 최대 10건 |

문서의 형식 예시는 `[{"year":"2023","taxType":"부가가치세"}]`입니다. 같은 연도·세목의 신고서가 여러 건이면 `formName`과 `reportDate`로 어느 신고서인지 좁혀야 한다는 뜻이며, 그 신고서 목록은 [신고내역조회 API](https://apick.app/dev_guide/data_tax_return_history)로 먼저 확인하는 흐름을 생각해 볼 수 있습니다. 이것은 두 문서를 이어 본 기획 제안이며 문서가 두 API를 연결해 안내하지는 않습니다.

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 개인정보는 자리표시입니다. 이 문서에는 form-data에서 배열을 어떻게 적는지 보여 주는 예시가 없습니다. 오류 표가 "배열 인덱스는 0부터 연속으로 사용"하라고 안내하므로 아래는 인덱스 표기를 쓴다고 가정한 형태이고, 실제 표기는 소량 호출로 확인해야 합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/req_tax_return_pdf' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'name=<이름>' \
  --form-string 'birthDate=<생년월일 8자리>' \
  --form-string 'phone=<휴대전화번호 숫자만>' \
  --form-string 'authProvider=kakao' \
  --form-string 'docs[0][year]=2023' \
  --form-string 'docs[0][taxType]=부가가치세'
```

문서의 cURL 예제와 파라미터 표 예시는 `docs=1234567890`으로 적혀 있어 위의 배열 설명과 맞지 않습니다. 이 불일치는 아래 "확인되지 않는 부분"에 따로 적었습니다. 인증 요청 뒤에는 `transactionId`로 결과를 조회합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/get_tax_return_pdf' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'transactionId=<인증 요청 응답의 transactionId>'
```

![국세 신고서 원본 PDF API docs 지정부터 저장까지 흐름](images/g-tax-return-pdf-api-docs-hash/02.png)

*docs 지정, 인증 요청, 승인, 결과 조회, 검증·저장의 다섯 단계를 순서대로 놓았습니다.*

## 결과: 문서 배열과 문서해시

결과 규격(`result.taxReturnPdf`)은 `문서` 배열 하나이고 각 항목은 서식 PDF 한 부입니다. 모든 항목의 값 존재 열이 `O`입니다.

| 필드 | 타입 | 문서 설명 | 예시 값 |
|---|---|---|---|
| `세목` | String | 신고서의 세목 이름 | `부가가치세` |
| `과세기간` | String(YYYYMM) | 신고서의 과세기간 | `202501` |
| `서식명` | String | 서식 이름 | `부가가치세 확정신고서` |
| `문서파일명` | String | 문서 파일명 | `신고서_D300100.pdf` |
| `문서해시` | String | 문서의 SHA-256 | 32자리 16진 문자열 |
| `문서크기` | Integer | 문서의 바이트 크기 | `165432` |
| `발급문서` | String | PDF 원본을 base64로 인코딩한 문자열 | `JVBERi0xLjQK...` |

예시의 `발급문서`는 `JVBERi0xLjQK`로 시작합니다. 이 문자열을 base64 해독하면 `%PDF-1.4`와 줄바꿈으로 시작하는 PDF 머리말이 됩니다. 예시의 `문서크기` 165,432바이트를 기준으로 단순 계산하면 문서 한 부의 base64 문자열은 약 22만 자이고, `docs`를 최대 10건까지 받으면 한 응답이 2MB를 넘을 수 있습니다. 요청 시간 제한과 응답 크기 제한을 넉넉히 잡고, 결과 보관이 24시간이므로 받은 즉시 저장하세요.

## PDF 저장 전에 크기와 해시 확인하기

문서가 `문서크기`와 `문서해시`를 따로 주는 것은 받은 파일이 온전한지 확인하라는 용도로 읽힙니다. 아래는 문서의 필드로 만든 기획 예시입니다.

```python
# 문서의 필드로 만든 예시이며 에이픽 제공 코드가 아님
import base64, hashlib, pathlib

def save_pdfs(result: dict, outdir: str) -> list[str]:
    warnings = []
    out = pathlib.Path(outdir); out.mkdir(parents=True, exist_ok=True)
    for i, d in enumerate(result.get("문서", [])):
        raw = base64.b64decode(d["발급문서"])
        if len(raw) != d["문서크기"]:
            warnings.append(f"문서[{i}] 크기 불일치")
        if hashlib.sha256(raw).hexdigest() != str(d["문서해시"]).lower():
            warnings.append(f"문서[{i}] SHA-256 불일치 (해시 대상이 디코딩한 바이트인지 확인 필요)")
        if not raw.startswith(b"%PDF"):
            warnings.append(f"문서[{i}] PDF 머리말 없음")
        (out / f"{i:02d}.pdf").write_bytes(raw)   # 파일명은 순번으로 저장, 원래 이름은 별도 기록
    return warnings
```

문서는 `문서해시`가 무엇에 대한 SHA-256인지(디코딩한 PDF 바이트인지, base64 문자열인지) 적지 않았습니다. 위 코드는 디코딩한 바이트를 기준으로 한 가정이므로, 처음 받은 응답으로 어느 쪽과 일치하는지 확인한 뒤 고정하세요. 또 예시의 해시는 32자리 16진 문자열이라 SHA-256의 64자리 표기와 길이가 달라 보이는데, 예시는 가상 값이라고 밝히고 있습니다.

![국세 신고서 원본 PDF API 인증 요청 결과 조회 두 단계와 이용 전 확인 화면](images/g-tax-return-pdf-api-docs-hash/03.png)

*스크롤 화면에는 4단계 안내와 1단계 20P, 2단계 80P, 이용 전 확인 문단이 보입니다.*

## 요금: 결과 80P가 문서 수와 어떻게 연결되나

| 구성 | 문서 값 |
|---|---|
| 인증 요청 | 20P (사용자에게 발송될 때) |
| 결과 단가 | 80P · 건당 |
| 기간 배수 | 이 상품은 조회 기간 입력이 없어 적용 대상 밖 |
| 재조회 | 결과를 받은 뒤 24시간 안에는 무료(`charged=false`) |
| 이용 조건 | 최소 1회 결제 후 충전 포인트 (무료 포인트 제외) |

문서는 결과 단가를 "건당 80P"라고만 적습니다. `docs`를 여러 건 보낼 때 80P가 요청 한 번당인지 문서 한 부당인지는 풀이되어 있지 않습니다. 같은 문서의 상태 표에는 `PARTIAL_SUCCESS`일 때 "선택형 묶음·발급형은 받은 항목 단가만, 받은 항목이 없으면 무과금"이라는 문장이 있지만, 이 상품이 그 유형인지도 적혀 있지 않습니다. 따라서 두 건 이상을 받는 화면을 만들기 전에 1건과 2건을 각각 호출해 `api.cost`를 비교하는 것이 가장 확실합니다.

## 상태와 오류 처리

상태는 `AUTH_REQUESTED`, `AUTH_WAITING`, `AUTH_COMPLETED`, `COLLECTING`, `SUCCESS`, `PARTIAL_SUCCESS`, `FAILED`, `AUTH_REJECTED`, `AUTH_EXPIRED` 아홉 가지입니다. 대기 상태는 같은 `transactionId`로 간격을 두고 다시 조회하고, `SUCCESS`·`PARTIAL_SUCCESS`에서 `resultAvailable=true`이면 저장하고 멈추며, `PARTIAL_SUCCESS`는 `sources`의 항목별 결과를 확인하라고 적혀 있습니다. 부분 성공 자료도 받는 즉시 보관하라는 안내가 있습니다.

| 상황 | HTTP | 문서의 안내 |
|---|---|---|
| 이름·생년월일·휴대전화 누락·형식 오류 | 400 | 값을 고쳐 다시 요청, 발송 전이라 차감 없음 |
| `authProvider` 허용값 아님, `telco` 누락 | 400 | 방식 표의 값, 통신사 코드 |
| 배열 인덱스·필드 이름 오류 | 400 | `FORM_DATA_INVALID`, 인덱스는 0부터 연속 |
| 같은 값과 중첩 경로를 동시에 지정 | 400 | `FORM_DATA_FIELD_CONFLICT` |
| 앞선 요청 처리 중 | 429 | 인증 요청을 다시 보내지 말고 `transactionId`로 조회 |
| 결과 청구 시점 포인트 부족 | 402 | 충전 후 같은 `transactionId`로 재조회 |
| 승인 거부·5분 미승인 | 200 | `AUTH_REJECTED`·`AUTH_EXPIRED`, 인증 요청부터 다시 |
| 조회하지 못함·기관 점검 | 200 | `FAILED`, `COLLECT_FAILED`·`SERVICE_MAINTENANCE`, 결과 단가 없음 |
| 24시간이 지난 재조회 | 200 | `errorCode=RESULT_EXPIRED`, 인증 요청부터 다시 |

결과 대기는 5→10→20→30초 이후 30초 유지가 클라이언트 권장값이고, 폴링 루프에서 인증 요청을 다시 보내지 말라고 안내합니다. 같은 계정·같은 상품으로 진행 중이거나 30초 안에 접수한 요청이 있으면 기존 `transactionId`를 돌려주고 과금하지 않는다고 적혀 있습니다.

## 개인정보·세무 정보 유의

신고서 원본은 소득, 사업, 거래 내용과 개인 식별 정보가 함께 들어 있을 수 있는 서류입니다. 이 API는 본인 간편인증 승인을 전제로 하므로, 받을 신고서의 연도와 세목을 동의 화면에 구체적으로 밝히고 필요한 것만 요청하세요. 받은 PDF와 이름·생년월일·휴대전화는 로그와 분석 도구에 남기지 말고, 저장 위치는 접근 권한과 암호화를 갖춘 곳으로 한정하며, 보관 기간은 서비스 내부 기준과 관련 법령을 확인해 정합니다. 신고서의 해석, 세액 판단, 수정신고 여부는 세무 전문가의 영역입니다. 문서도 조회 결과가 심사·진단·거래 안전을 보장하지 않는다고 적고 있습니다.

## 문서에서 확인되지 않는 부분

- `docs`의 설명은 객체 배열이지만 cURL 예제와 표의 예시는 `docs=1234567890`으로 적혀 있습니다.
- form-data에서 배열과 객체를 어떻게 표기하는지 이 문서에 예시가 없습니다.
- 결과 단가 80P가 요청당인지 문서당인지 풀이가 없습니다.
- `문서해시`의 계산 대상, 예시 해시의 길이(32자리) 불일치.
- 결과 규격 제목은 `result.taxReturnPdf`이지만 응답 예시의 `result`에는 `문서`가 바로 들어 있습니다.
- 예시 과세기간은 `202501`인데 신고서는 확정신고서로 적혀 있어, 과세기간 표기 규칙은 문서만으로 알 수 없습니다.

![국세 신고서 원본 PDF API 문서해시 문서크기 발급문서 필드 비교](images/g-tax-return-pdf-api-docs-hash/04.png)

*문서해시, 문서크기, 발급문서, 과세기간 필드의 타입과 의미를 표로 정리했습니다.*

## 활용 장면 (기획 예시)

아래는 기획 예시이며 실제 고객 사례가 아닙니다.

- 서류 제출 화면: 고객이 연도·세목을 고르고 동의하면 PDF를 서버에 저장한 뒤 제출용 목록에 `서식명`과 `과세기간`만 표시하는 구성.
- 보관 정책 화면: 받은 PDF마다 `문서해시`를 기록해 두고, 나중에 같은 파일인지 대조할 수 있게 하는 구성.
- 비용 점검: 한 번에 받는 `docs` 개수별 `api.cost`를 기록해 요금 안내 문구를 정하는 내부 점검표.

![국세 신고서 원본 PDF API 20P 80P docs 10건 숫자 도해](images/g-tax-return-pdf-api-docs-hash/05.png)

*인증 20P, 결과 80P, docs 최대 10건, 결과 보관 24시간을 숫자로 정리했습니다.*

## 자주 묻는 질문

**한 번에 몇 건까지 받을 수 있나요?**
`docs`는 최대 10건이라고 적혀 있습니다. 같은 연도·세목에 신고서가 여러 건이면 `formName`과 `reportDate`를 함께 주라고 안내합니다.

**PDF는 어떤 형태로 오나요?**
`발급문서` 필드에 PDF 원본을 base64로 인코딩한 문자열로 오고, `문서파일명`, `문서해시`, `문서크기`가 함께 옵니다.

**조회 비용은 어떻게 확인하나요?**
인증 요청이 발송될 때 20P, 결과가 처음 반환될 때 80P가 차감되며, 응답의 `api.cost`와 `data.charged`가 실제 비용입니다. 24시간 안 재조회는 무료입니다.

**자료가 비어 있으면 어떻게 하나요?**
조회가 안 된 경우는 `FAILED`와 `COLLECT_FAILED`로 오며 결과 단가가 없습니다. `data.message`의 안내를 확인한 뒤 입력을 고쳐 인증 요청부터 다시 합니다.

## 마무리와 공식 문서

국세 신고서 원본 PDF API는 `docs`로 필요한 신고서만 고르고, 받은 base64를 크기와 해시로 확인한 뒤 24시간 안에 저장하는 흐름이 핵심입니다. 2026-11-30 공개 문서에서는 배열 표기 예시와 요금의 건 기준이 비어 있으니 소량 호출로 확인하세요. 최신 내용은 [에이픽 바로가기](https://apick.app)와 [공식 개발가이드](https://apick.app/dev_guide/data_tax_return_pdf)에서 확인하세요.

#에이픽 #apick #국세신고서원본PDFAPI #req_tax_return_pdf #신고서PDF #문서해시 #간편인증 #개발가이드
