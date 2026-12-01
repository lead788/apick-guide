---
id: apick-20261130-g-form-document-api
title: 서식 자동작성 API, 200종 서식을 PDF·DOCX·HWPX로 생성 #에이픽 #서식자동작성API #HWPX생성
labels: [서식 자동작성 API, 계약서 자동 생성, HWPX 생성 API, 에이픽, 서식 자동 작성, 계약서 자동 생성 API, DOCX PDF 생성 API, form_document, 서식 키 form_list, 근로계약서 자동 작성]
status: ready
---
근로계약서나 견적서처럼 정해진 서식을 반복해서 채우다 보면 항목이 빠지거나 서식이 어긋나기 쉽습니다. 서식 자동작성 API는 서식 키와 값만 넘기면 서식에 맞춰 채운 파일을 돌려주는 경로이고, 에이픽 문서는 계약서·증명서·신고서 200종을 PDF·DOCX·HWPX 같은 형식으로 받을 수 있다고 소개합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리해, 일곱 개 경로의 역할과 `form_document`의 요청 값, 입력이 문서에 들어갈 때의 정리 규칙, 요금 구분을 한 편에 모았습니다.

![서식 자동작성 API 개발가이드 상단 화면, 7개 경로](images/g-form-document-api/01.png)

*서식 자동작성 개발가이드 상단에는 form_document 주소와 전체 7개 경로, 요금 구분이 표시됩니다.*

## 서식 자동작성 API 일곱 개 경로

[개발가이드의 서식 자동작성 쪽](https://apick.app/dev_guide/form_document)은 한 화면에 전체 일곱 개 경로를 묶어 보여 줍니다.

| 번호 | 경로 | 응답 | 역할(문서의 설명·파라미터 기준) |
|---|---|---|---|
| 1 | /rest/form_document | 파일 | 서식을 채워 문서 파일 생성 |
| 2 | /rest/form_document_batch | 파일 | forms 배열(최대 10건)로 여러 서식 생성 |
| 3 | /rest/form/hr_written_explanation | JSON | 특정 서식 전용 경로(예제에 data[emp_name] 등) |
| 4 | /rest/form_ai_fill | JSON | 상황 문장으로 서식 값 채우기 |
| 5 | /rest/form_list | JSON | 서식 목록(분류·검색어로 좁힘) |
| 6 | /rest/form_fields | JSON | 서식 키 하나의 항목 정보 |
| 7 | /rest/form_preview | JSON | 서식 키와 값으로 미리보기 |

네 번째 경로는 별도 개발가이드(서식 AI 채우기)가 있고, 나머지 경로의 응답 필드는 문서에 "응답 예시를 확인하세요"라고만 적혀 있습니다. 공통 사양은 Bearer 키 인증과 multipart/form-data 요청입니다. 요약 요금은 "PDF·DOCX·HWPX·RTF 100P / 값·미리보기 포맷 30P"입니다.

## form_document 요청 파라미터 6개

문서가 소개한 첫 번째 경로의 파라미터입니다. 필수는 `form` 하나입니다.

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| form | string | 필수 | 서식 키(예: re_lease_housing). 전체 목록은 form_list |
| text | string | 선택 | 자유 문장. 라벨 없이도 전화·주소·금액·날짜를 형식으로 인식, 최대 5,000자 |
| data | object | 선택 | 정형 필드. 같은 키는 text보다 우선 |
| format | string | 선택 | 결과 형식, 기본 pdf. 허용값 pdf docx hwpx rtf html md txt json xlsx |
| signature_image | string | 선택 | 서명 이미지. data:image/png 또는 jpeg의 base64 data URL, 300KB 이하 |
| stamp_image | string | 선택 | 도장·직인 이미지. 서명 이미지와 같은 형식·크기 제한 |

핵심 규칙은 두 가지입니다. 첫째, 자유 문장(`text`)과 정형 필드(`data`)를 함께 보내면 같은 키는 `data`가 이깁니다. 둘째, 입력하지 않은 항목은 오류가 아니라 빈칸으로 남습니다. 문서의 말대로 "없는 항목은 빈칸으로 남겨 손으로 마무리할 수 있습니다."

## 출력 형식 9가지와 요금 구분

| 구분 | 형식 | 요금(문서 표기) |
|---|---|---|
| 문서 파일 | pdf, docx, hwpx, rtf | 100P |
| 값·미리보기 | html, md, txt, json, xlsx | 30P |

서식 키 하나를 채워 HWPX까지 받을 수 있다는 점이 이 API의 특징입니다. 같은 입력으로 `format`만 json으로 바꾸면 30P에 값을 확인하고, 마음에 들면 docx나 pdf로 100P에 받는 두 단계 흐름을 계산해 볼 수 있습니다(기획 예시: 30P + 100P = 130P). 다만 같은 입력으로 다시 호출할 때의 재다운로드 할인 같은 규칙은 이 문서에 적혀 있지 않습니다.

![서식 자동작성 API 서식 수·출력 형식·요금 도해](images/g-form-document-api/02.png)

*서식 200종, 출력 형식 9가지, 문서 100P와 값·미리보기 30P를 정리했습니다.*

## 입력이 문서에 들어가는 방식

문서는 보낸 표기가 서식에 들어갈 때 이렇게 정리된다고 표로 보여 줍니다.

| 보낸 표기 | 문서에 들어가는 값 |
|---|---|
| 01012345678 | 010-1234-5678 |
| 1234567890 | 123-45-67890 |
| 2026.1.1 | 2026-01-01 |
| 3백만원 · 1억 5천만원 | 3,000,000 원 · 150,000,000 원(한글 금액 병기) |

주민등록번호 모양의 숫자도 하이픈이 들어간 형태로 정리하는 예가 표에 있습니다. 개인정보가 들어가는 서식이라면 서버 로그에 입력값을 남기지 않는 설계가 필요합니다. 형식이 맞지 않는 값은 문서를 막지 않고 그 항목만 빈칸으로 두며, 사유는 응답 헤더 `X-Form-Missing` 또는 JSON 포맷의 `invalid`에 표시된다고 합니다.

![서식 자동작성 API 입력 표기 정리 규칙 비교](images/g-form-document-api/03.png)

*전화번호·사업자번호·날짜·금액 표기가 서식에 들어갈 때 정리되는 예입니다.*

## 응답은 파일: 헤더로 채움 정도 확인

`form_document`의 응답은 파일 자체입니다. 문서가 알려 주는 헤더는 다음과 같습니다.

| 헤더 | 내용 |
|---|---|
| Content-Disposition | 한글 파일명 |
| X-Form-Filled | 채워진 항목 수에 해당하는 값 |
| X-Form-Total | 서식 전체 항목에 해당하는 값 |
| X-Form-Missing | 빈 필수 항목 |

문서는 "채움 정도와 빈 필수 항목이 실린다"고만 설명하고 각 헤더 값의 정확한 형식은 적지 않았습니다. 자동화에서는 채움 정도(`X-Form-Filled`·`X-Form-Total`)를 읽어 일정 수준 아래이면 사람이 확인하도록 분기하는 설계를 생각할 수 있습니다. 파일 저장 전에는 HTTP 상태와 Content-Type을 먼저 확인하라고 문서가 안내합니다.

## 호출 예시: 근로계약서를 DOCX로

문서의 최소 요청 예입니다. 한글 자유 문장은 `__apick_encoding[text]=base64-utf8`로 알리고 base64 문자열로 보냅니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/form_document' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'form=labor_contract_standard' \
  --form-string '__apick_encoding[text]=base64-utf8' \
  --form-string 'text=7IKs7JeF7LK066qFOiAo7KO8KeyXkOydtO2UvQrqt7zroZzsnpAg7ISx66qFOiDquYDssqDsiJgK7J6E6riI7JWhOiAz67Cx66eM7JuQCuq3vOuhnOqwnOyLnOydvDogMjAyNi0xMS0wMg==' \
  --form-string 'format=docx' \
  --dump-header response.headers --output result.bin
```

이 base64를 풀면 "사업체명: (주)에이픽 / 근로자 성명: 김철수 / 임금액: 3백만원 / 근로개시일: 2026-11-02"라는 네 줄입니다. 문서가 예시로 든 가상의 내용이며, 위 표대로라면 임금액은 한글 금액 병기로 정리될 수 있습니다. 정형 필드만 보내는 방식은 문서의 전체 예제가 보여 줍니다.

```json
{
  "form": "biz_estimate",
  "data": {
    "supplier_name": "(주)에이픽",
    "client_name": "(주)고객사",
    "estimate_date": "2026-11-02",
    "supply_amount": "12000000",
    "total_amount": "13200000"
  },
  "format": "pdf"
}
```

여러 서식을 한 번에 만드는 `form_document_batch`는 `forms` 배열에 `forms[0][form]`, `forms[0][format]`, `forms[0][data][emp_name]` 같은 이름으로 최대 10건을 보냅니다. 배치의 요금과 응답 파일 묶음 형태는 문서에 따로 적혀 있지 않으므로 소량으로 먼저 시험하세요. 경로 3의 `hr_written_explanation`에는 `data[emp_name]`, `data[incident_date]`, `format` 값이 예제에 쓰이며, 파라미터 표에는 다른 경로의 항목(`category`·`keyword`·`forms`)이 함께 섞여 보여 이 글에서는 예제의 값만 옮겼습니다.

![서식 자동작성 API 7개 경로 목록과 form_document 요청 화면](images/g-form-document-api/04.png)

*스크롤한 화면에는 7개 경로 목록과 form_document 요청 예제가 이어서 보입니다.*


## 서식 키를 찾는 순서(이 글의 제안)

서식 키는 서식마다 정해진 영문 키입니다. 문서가 설명하는 도구는 다음과 같습니다.

- `form_list`: `category`(예: 노무, 부동산, 사업)와 `keyword`(서식 이름·키·용도 검색어)로 목록을 좁힙니다. 요청 본문이 비어도 되는 경로이며 예제는 빈 멀티파트 본문을 보냅니다.
- `form_fields`: `form` 하나를 넣어 서식의 항목을 확인하는 경로입니다.
- `form_preview`: `form`, `text`, `data`를 넣는 미리보기 경로입니다.

![서식 자동작성 API 서식 키 찾기부터 파일 생성까지 순서](images/g-form-document-api/05.png)

*목록 조회에서 파일 생성까지 이 글이 제안하는 네 단계입니다.*


## 활용 장면(기획 예시)

**계약·신청 서식 자동 작성.** 인사 담당자가 입력 화면에서 사업체명·근로자 성명·임금액·시작일만 입력하면 `data`로 보내 근로계약서 DOCX를 받는 흐름입니다. 빈 필수 항목이 있는지는 `X-Form-Missing` 헤더로 확인합니다.

**사내 문서 표준화.** 부서마다 다르게 쓰던 서식을 서식 키 하나로 통일하고, 값만 시스템에서 채웁니다.

**대량 서류 생성.** 거래처 10곳의 견적서를 `form_document_batch` 한 번에 요청하는 설계입니다. 건수가 늘 때는 오류가 난 건을 구분하는 방법을 먼저 시험하세요.


## 주의할 점

- 서식 200종의 목록과 항목은 `form_list`·`form_fields`로 확인해야 하며, 이 글은 키 값을 만들어 쓰지 않았습니다.
- 계약서·증명서·신고서는 법률·세무 판단이 필요한 문서일 수 있습니다. 자동 작성 결과가 법적 요건을 충족하는지는 전문가가 확인해야 합니다.
- 서명·도장 이미지는 300KB 이하 PNG·JPEG data URL입니다.
- 인증키는 서버 환경변수에 보관하고, 실패 응답은 HTTP 상태와 `data.error` 문구를 그대로 기록하세요. 업무 실패는 과금되지 않습니다.

## 자주 묻는 질문

**Q. 필수 파라미터는 무엇인가요?**
`form` 하나입니다. 나머지는 선택이며 입력하지 않은 항목은 빈칸으로 남습니다.

**Q. text와 data를 같이 보내면?**
같은 키는 `data`가 `text`보다 우선합니다.

**Q. PDF와 JSON의 요금이 다른가요?**
PDF·DOCX·HWPX·RTF는 100P, HTML·MD·TXT·JSON·XLSX는 30P라고 적혀 있습니다.

**Q. 형식이 틀린 값을 넣으면 실패하나요?**
문서는 막지 않고 그 항목만 빈칸으로 두며 사유를 `X-Form-Missing` 또는 JSON의 `invalid`에 표시한다고 합니다.

## 마무리

`form_document`는 서식 키와 값만으로 계약서·증명서·신고서를 PDF·DOCX·HWPX 등 아홉 가지 형식으로 만드는 경로입니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [서식 자동작성 API 개발가이드](https://apick.app/dev_guide/form_document)에서 확인하세요.

#에이픽 #apick #서식자동작성API #계약서자동생성 #HWPX생성API #서식자동작성 #form_document #개발가이드
