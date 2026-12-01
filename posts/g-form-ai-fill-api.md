---
id: apick-20261130-g-form-ai-fill-api
title: 서식 AI 채우기 API, 상황 문장으로 서식 값 채우는 법 #에이픽 #서식AI채우기API #서식자동채우기
labels: [서식 AI 채우기 API, 서식 자동 채우기, 사유서 경위서 작성, 에이픽, 사유서 경위서 작성 API, AI 서식 작성, form_ai_fill, form_list 서식 키, 경위서 자동 작성, 에이픽 서식 AI]
status: ready
---
사유서나 경위서처럼 "무슨 일이 있었는지"를 서술해야 하는 서식은 항목마다 어디에 무엇을 옮겨 적을지 찾는 일부터 번거롭습니다. 서식 AI 채우기 API는 상황을 문장으로 적어 보내면 서식 항목에 맞춰 값을 채우고, 경위·사유 같은 서술 항목은 적은 사실만으로 문장을 다듬어 돌려주는 경로입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며, 에이픽 `form_ai_fill`의 세 가지 요청 값, 결과를 문서 파일로 이어 받는 방법, 두 개발가이드 쪽의 표기 차이까지 문서에 적힌 범위에서 설명합니다.

![서식 AI 채우기 API 개발가이드 상단 화면, 요청당 20P](images/g-form-ai-fill-api/01.png)

*서식 AI 채우기 개발가이드 상단에는 form_ai_fill 주소와 요금(요청당 20P), 설명이 표시됩니다.*

## 서식 AI 채우기 API 사양

[개발가이드의 서식 AI 채우기 쪽](https://apick.app/dev_guide/form_ai_fill)에 적힌 내용입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/form_ai_fill |
| 인증 | Bearer 키 |
| 요청 | multipart/form-data |
| 응답 | JSON |
| 요금 | 요청당 20P, 처리하지 못하면 차감 없음 |
| 설명 | 상황을 문장으로 적으면 AI가 서식 항목에 맞춰 값을 채우고, 서술 항목은 적은 사실만으로 문장을 다듬음. 적지 않은 항목은 빈칸 |

문서가 꼽은 도입 효과는 항목별 옮겨 적기를 줄임, 서술 항목 문장을 다듬어 채움, 적지 않은 항목은 빈칸으로 남김 세 가지입니다. 마지막 항목이 중요합니다. 사실을 만들어 채우지 않고 빈칸으로 남긴다는 설명이므로, 결과를 받은 쪽에서 빈칸을 사람이 채우는 흐름이 전제됩니다.

## 요청 파라미터 3개

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| form | string | 필수 | 서식 키(예: hr_written_explanation, labor_contract_standard). 전체 목록은 form_list(무료) |
| text | string | 필수 | 상황 설명 문장. 최대 3,000자 |
| data | object | 선택 | 이미 정한 값. 이 값은 그대로 두고 나머지만 채움 |

세 값의 역할을 한 줄로 줄이면 "어떤 서식인지(form), 무슨 일인지(text), 이미 정해진 값은 무엇인지(data)"입니다. `data`로 보낸 항목은 AI가 바꾸지 않고, 나머지 항목만 채운다고 설명됩니다. 예를 들어 근로자 이름처럼 시스템에 이미 있는 값을 `data`로 고정하고, 상황 설명만 `text`에 맡기는 구성이 가능합니다. 문서의 `text` 예시는 "(주)에이픽 김철수 대리가 11월 3일 고객 자료를 잘못 보냈다"입니다.

## 두 개발가이드 쪽 표기가 다른 부분

같은 `form_ai_fill`이 [서식 자동작성 개발가이드](https://apick.app/dev_guide/form_document)의 4번 경로로도 나오는데, 2026-11-30 공개 화면에서 표기가 서로 다른 곳이 있습니다.

| 비교 | 서식 AI 채우기 쪽 | 서식 자동작성 쪽(4번 경로) |
|---|---|---|
| text 필수 여부 | 필수 | 선택 |
| text 최대 길이 | 3,000자 | 5,000자 |
| 예시 값 | 상황 문장 예시 | 영업팀 김철수 대리 사례 예시 |
| 요청 형식 표시 | multipart/form-data(입력 조건에는 JSON 객체라는 문구도 있음) | multipart/form-data |

이 차이는 문서 표시의 불일치로 보이며 어느 쪽이 서버의 실제 규칙인지는 공개 문서만으로 알 수 없습니다. 안전하게는 `text`를 항상 보내고 3,000자 이내로 맞추면 두 표기 모두를 만족합니다. 요청 형식도 예제 명령이 `--form-string`을 쓰므로 멀티파트로 보내는 것이 예제와 맞습니다.

![서식 AI 채우기 API text 파라미터 표기 차이 비교](images/g-form-ai-fill-api/02.png)

*두 개발가이드의 text 필수 여부와 최대 길이 표기를 비교했습니다.*

## 호출 예시: 경위서 서식 채우기

서식 자동작성 쪽 문서가 보여 주는 4번 경로의 예제입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/form_ai_fill' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'form=hr_written_explanation' \
  --form-string 'text=영업팀 김철수 대리가 11월 3일 고객 자료를 다른 고객에게 잘못 보냈습니다. 앞으로 발송 전 두 번 확인하겠습니다.'
```

다음 Node.js 코드는 문서의 파라미터 표를 바탕으로 이 글이 구성한 예시이며, `data[emp_name]` 같은 대괄호 표기는 같은 문서 묶음의 `form_document` 예제에서 가져온 방식입니다. 에이픽 문서의 Node.js 탭 코드와 다를 수 있습니다. 이미 아는 값(`emp_name`)은 `data`로 고정합니다.

```js
const form = new FormData();
form.append("form", "hr_written_explanation");
form.append("text", "영업팀 김철수 대리가 11월 3일 고객 자료를 다른 고객에게 잘못 보냈습니다.");
form.append("data[emp_name]", "김철수");

const res = await fetch("https://apick.app/rest/form_ai_fill", {
  method: "POST",
  headers: { Authorization: `Bearer ${process.env.APICK_API_KEY}` },
  body: form, // 멀티파트 경계(boundary)는 FormData가 만들어 줌
});
const json = await res.json();
if (!res.ok || json.data?.success === 0 || json.result?.error) {
  console.error(res.status, json.data?.error ?? json.result?.error);
}
```

![서식 AI 채우기 API 결과와 사용 방법, 요청 예제 화면](images/g-form-ai-fill-api/03.png)

*스크롤한 화면에는 values 설명, 요금 안내, form_ai_fill 요청 예제와 응답 예시가 보입니다.*

## 결과를 받는 방법: values를 문서 파일로

문서가 설명하는 결과 처리는 짧고 분명합니다.

1. 결과의 `values`는 서식 필드 키와 값으로 구성된 객체입니다.
2. 입력하지 않은 항목은 빈칸으로 남습니다.
3. 생성된 값을 확인하고 필요한 항목을 보완합니다.
4. 문서 파일이 필요하면 `values`를 `/rest/form_document`의 `data`로 전달합니다. 파일 생성은 별도 요청이며 요금은 서식 자동작성 안내에서 확인합니다.

공개된 응답 예시는 실패 형태 하나뿐이어서 성공 응답에서 `values`가 어느 깊이에 있는지는 적혀 있지 않습니다. 필드 위치는 테스트 응답으로 먼저 확인하세요.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/form_document' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'form=hr_written_explanation' \
  --form-string 'data[emp_name]=김철수' \
  --form-string 'data[incident_date]=2026-11-03' \
  --form-string 'format=docx' \
  --output result.docx
```

위 명령은 두 번째 단계의 모양을 보여 주려고 `form_document` 예제의 값(`emp_name`, `incident_date`)으로 구성한 것입니다. 실제 서식 항목 이름은 `form_fields`로 확인하세요.

![서식 AI 채우기 API 결과를 문서 파일로 만드는 순서](images/g-form-ai-fill-api/04.png)

*값 채우기, 결과 확인, 빈칸 보완, 파일 생성으로 이어지는 순서입니다.*


## 요금 계산: 채우기와 파일 생성은 따로

| 단계 | 경로 | 요금(문서 표기) |
|---|---|---|
| 값 채우기 | form_ai_fill | 요청당 20P, 처리 못 하면 차감 없음 |
| 값만 확인하는 포맷 | form_document, format=json 등 | 30P |
| 문서 파일 | form_document, format=docx 등 | 100P |

기획 예시로 한 건을 채우고 DOCX로 받으면 20P + 100P = 120P이고, 채운 값을 JSON으로만 받으면 20P + 30P = 50P입니다. 하루 40건이면 각각 4,800P, 2,000P입니다. 채우기 결과를 사람이 검토하며 여러 번 다시 호출하면 그만큼 20P씩 늘어나므로, 재호출 횟수를 화면에서 제한하는 설계가 필요합니다.

![서식 AI 채우기 API 요금 합산 예시 도해](images/g-form-ai-fill-api/05.png)

*채우기 20P에 JSON 30P 또는 DOCX 100P를 더한 단순 합산 예시입니다.*

## 활용 장면(기획 예시)

**사유서·경위서 작성.** 담당자가 일어난 일을 몇 문장으로 쓰면, 서술 항목에는 다듬은 문장이, 날짜·이름 항목에는 값이 채워진 초안이 만들어지는 흐름입니다. 적지 않은 항목은 빈칸이라 사람이 이어서 채웁니다.

**신청서 초안 채우기.** 이미 시스템에 있는 신청인 정보는 `data`로 고정하고, 신청 사유만 `text`로 보냅니다.

**고객 문의 내용을 서식으로 정리.** 고객 문의 원문을 `text`에 넣어 서식 항목으로 정리하는 용도입니다. 문의에 개인정보가 포함되면 외부 전송 범위와 보관 기간을 서비스 정책으로 먼저 정해야 합니다.


## 구현 전 확인할 점

- AI가 채운 서술 문장은 사람이 읽고 확인해야 합니다. 문서도 "생성된 값을 확인하고 필요한 항목을 보완하세요"라고 안내합니다.
- 사유서·경위서는 인사·법률 판단과 이어질 수 있는 문서입니다. 사실관계와 문구의 책임은 작성자에게 있고, 필요하면 전문가에게 확인하세요.
- 서식 키는 `form_list`(무료)로 찾고, 임의의 키를 지어 쓰지 않습니다.
- 인증키는 서버 환경변수에 보관하고 브라우저·앱에 넣지 않습니다.


## 자주 묻는 질문

**Q. 이미 아는 값은 AI가 바꾸지 않나요?**
`data`로 보낸 값은 그대로 두고 나머지만 채운다고 적혀 있습니다.

**Q. 적지 않은 항목은 어떻게 되나요?**
빈칸으로 남습니다. 없는 사실을 만들어 채우지 않는다는 뜻으로 읽을 수 있고, 보완은 사람이 합니다.

**Q. 실패하면 요금이 드나요?**
처리하지 못하면 차감 없음이라고 적혀 있고, 업무 실패 응답은 `api.cost`가 0입니다.

**Q. 바로 DOCX가 나오나요?**
아니요. `form_ai_fill`은 값을 돌려주고, 파일은 `values`를 `form_document`의 `data`로 보내는 별도 요청입니다.

## 마무리

`form_ai_fill`은 `form`·`text`와 선택 값 `data`로 서식 항목을 채우는 20P 경로이며, 파일 생성은 `form_document`가 맡습니다. 두 개발가이드의 `text` 표기 차이는 3,000자 이내로 항상 보내는 방식으로 피할 수 있습니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [서식 AI 채우기 API 개발가이드](https://apick.app/dev_guide/form_ai_fill)에서 확인하세요.

#에이픽 #apick #서식AI채우기API #서식자동채우기 #사유서경위서작성 #AI서식작성 #form_ai_fill #개발가이드
