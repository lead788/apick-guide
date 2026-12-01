---
id: apick-20261130-g-document-workflow-answer-api
title: 문서 작성 추가 답변 API, job_id와 새 request_id 규칙 #에이픽 #문서작성추가답변API #대화형문서작성
labels: [문서 작성 추가 답변 API, 대화형 문서 작성, 문서 자동작성, 에이픽, 문서 초안 추가 질문 답변, 대화형 문서 작성 API, document_workflow_answer, job_id request_id max_points, 문서 작성 워크플로 답변, apick]
status: ready
---
대화로 문서 초안을 만들다 보면 서비스가 되묻는 질문이 생깁니다. 날짜와 참석자처럼 사용자가 알려 줘야 하는 값이 대표적입니다. 문서 작성 추가 답변 API는 그 확인 질문에 답을 보내 다음 단계를 접수하는 호출이며, 새 견적과 최대 포인트가 필요합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리해, 일곱 개 파라미터와 포인트 한도 규칙, 요금 표기의 읽는 법, 문서에 적히지 않은 부분을 정리합니다.

![문서 작성 추가 답변 API 개발가이드 상단, 견적 승인 후 작성 20P 요금](images/g-document-workflow-answer-api/01.png)

*개발가이드 상단에는 POST 주소와 인증·요청 형식·응답·경로, 요금(견적 승인 후 작성 20P) 칸이 표시됩니다.*

## 문서 작성 추가 답변 API가 놓인 자리

[개발가이드의 문서 작성 추가 답변 쪽](https://apick.app/dev_guide/document_workflow_answer)은 이 API를 "확인 질문에 답변하여 다음 단계를 접수합니다. 새 견적과 최대 포인트가 필요합니다"라고 소개합니다. 소개 문단은 초안을 만들다 보면 확인이 필요한 항목이 생기고, 물어본 항목에 답하면 그 내용이 문서에 반영되어 빈칸이 줄어든다고 설명합니다. 도입 효과는 빈칸을 대화로 채움, 확인 항목에 바로 응답, 초안 완성도 향상이고, 많이 쓰는 곳은 추가 정보 입력, 누락 항목 보완, 상담 내용 반영입니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_workflow_answer |
| 인증 | Bearer 키 |
| 요청 형식 | form-data 표기, 요청 예제는 application/json |
| 응답 | JSON |
| 요청 파라미터 | 7개, 필수 4 |
| 요금 | 견적 승인 후 작성 20P |

문서가 안내하는 대화형 작성의 순서에서 이 API는 네 번째 이후의 반복 구간입니다. `document_templates`로 기준 확인, `document_workflow_quote`로 견적 확인, `document_workflow_start`로 접수, `document_workflow_get`으로 질문과 초안 확인 다음에 이 API로 답하고, 마지막에 `document_workflow_apply`로 문서함에 저장합니다. 미완료 작업은 `document_workflow_cancel`로 취소합니다. 핵심 문서 작성 기능은 평가 중이라고 문서가 밝혀 두었습니다. 접수 단계는 [대화 문서 작성 시작 개발가이드](https://apick.app/dev_guide/document_workflow_start)에서 다룹니다.

## 요청 파라미터 일곱 개

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| job_id | string | 필수 | 내 문서 작업 ID. 접수에서 반환한 ID(예시 값 표기) |
| text | string | 필수 | 작성 요청 또는 추가 답변에는 필수, 최대 20,000자 |
| form | string | 선택 | 선택한 핵심 서식 키 |
| edition | string | 선택 | 선택한 판본 ID |
| max_points | integer | 필수 | 이 단계의 최대 허용 포인트. 허용 범위를 벗어나면 요청 거부 |
| total_max_points | integer | 선택 | 최초 접수에서 정하는 전체 작성 흐름의 최대 포인트. 생략하면 이 단계 한도와 같고 후속 단계가 상속 |
| request_id | string | 필수 | 중복 방지 요청 ID. UUID 권장, 같은 요청의 재시도는 같은 값 |

필수는 `job_id`, `text`, `max_points`, `request_id` 넷입니다. `job_id`의 예시 값이 "접수에서_반환한_ID"라는 점이 중요합니다. 접수(`document_workflow_start`)의 응답에서 작업 ID를 받아 와야 하는데, 그 ID가 응답의 어느 필드로 오는지는 이 문서에 적혀 있지 않습니다. `text`는 예시 값이 "안녕하세요."로 적혀 있어서 형식 자리만 보여 줄 뿐 답변 문장의 모양은 알려 주지 않습니다.

## 호출 예시

문서의 최소 요청 예제는 다음과 같습니다. 본문 JSON은 예제 값입니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_workflow_answer" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json
```

```json
{"job_id":"YOUR_WORKFLOW_ID","text":"신제품 출시 회의록을 작성해 주세요. 날짜와 참석자는 확인이 필요합니다.","form":"ops_proposal","max_points":20,"total_max_points":100,"request_id":"YOUR_REQUEST_ID"}
```

예제의 `text`는 확인 질문에 대한 답이라기보다 작성 요청 문장에 가깝습니다. 파라미터 설명이 "작성 요청 또는 추가 답변에는 필수"라고 하니 같은 필드를 두 용도로 쓴다고 읽을 수 있습니다. 아래는 이 글이 파라미터 설명을 바탕으로 구성한 추가 답변 예시입니다. 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 작업 ID와 요청 ID는 자리표시이고, 답변 문장은 가상의 내용입니다.

```json
{"job_id":"YOUR_WORKFLOW_ID","text":"회의 날짜는 <날짜>이고 참석자는 <참석자 목록>입니다.","max_points":20,"total_max_points":100,"request_id":"YOUR_NEW_REQUEST_ID"}
```

![문서 작성 추가 답변 API 필수 파라미터 job_id text max_points request_id 도해](images/g-document-workflow-answer-api/02.png)

*필수 파라미터 네 개와 각 의미를 표로 정리했습니다.*

## 새 요청 ID, 새 한도

이 API의 가장 눈에 띄는 규칙은 단계마다 값을 새로 정한다는 점입니다. 문서의 안내는 "추가 답변은 새 요청 ID와 한도로 `document_workflow_answer`에 보냅니다. 같은 접수의 재시도에는 기존 request_id를 유지합니다"입니다.

| 상황 | request_id | max_points |
|---|---|---|
| 같은 답변 요청의 재시도(응답 유실 등) | 기존 값 유지 | 같은 값 |
| 다음 질문에 대한 새 답변 | 새 값 | 이 단계 한도를 새로 정함 |
| 전체 한도 | 최초 접수에서 정한 total_max_points를 후속 단계가 상속 | 생략하면 이 단계 한도와 같음 |

`total_max_points`를 생략하면 이 단계의 한도와 같아진다는 규칙이 있으므로, 질문이 여러 번 오갈 흐름이라면 최초 접수에서 전체 한도를 함께 정해 두는 것이 문서의 설계에 맞습니다. 문서의 예제처럼 `max_points` 20과 `total_max_points` 100이라면 한 단계 20P 기준으로 산수상 다섯 단계 분량입니다. 이 계산은 예제 값을 나눈 산수 예시일 뿐이고, 단계 수와 한도의 정확한 계산 규칙은 문서에 적혀 있지 않습니다.

## 요금 표기 읽는 법

이 API의 요금 칸은 "견적 승인 후 작성 20P"입니다. 같은 쪽의 가격 안내에는 다음 문장이 있습니다.

| 문서의 문장 | 내용 |
|---|---|
| 요금 칸 | 견적 승인 후 작성 20P |
| 분석 안내 | 분석 한 단계는 20P이며 추가 답변과 다운로드는 별도 |
| 공개 API AI 작성 | 성공당 20P, 웹의 하루 20회 무료 체험과 별도 |
| DOCX 다운로드 | 최초 100P, 같은 문서에서 구매한 내용은 무료 재다운로드 |
| 실패한 AI 작업과 파일 생성 | 차감 없음 |

여기서 헷갈리는 점이 있습니다. 요금 칸은 이 API를 20P로 적는데, 분석 안내는 추가 답변이 20P의 분석 한 단계와 별도라고 적습니다. 추가 답변 호출의 정확한 청구 금액이 20P인지, 별도의 다른 금액인지는 문서만으로 단정할 수 없습니다. 이 글은 해석하지 않고 두 문장을 그대로 병기합니다. 이 API는 "새 견적과 최대 포인트가 필요"하다고 하므로, 호출 전에 `document_workflow_quote`의 견적을 확인하고, 실제 청구는 응답의 `api.cost`로 확인하는 순서가 안전합니다. 견적 경로는 [document_workflow_quote 개발가이드](https://apick.app/dev_guide/document_workflow_quote)에서 확인하세요.

## 응답과 오류 처리

공개된 응답 예시는 실제 호출 없이 형식만 보여 주는 실패 형태 하나이고, 성공 응답의 구조는 문서에 없습니다. 다음 질문이나 갱신된 초안은 `document_workflow_get`으로 확인한다고 안내됩니다.

| 응답 확인 순서 | 대상 |
|---|---|
| 1 | HTTP 상태 |
| 2 | api.success |
| 3 | data · result |
| 4 | api.cost |

업무 실패는 `data.error`와 `data.success=0`, HTTP 400·404·408·424 중 하나이며 `api.cost`는 0입니다. 필수 값을 빼거나 `max_points`가 허용 범위를 벗어나면 요청이 거부됩니다. 408과 424는 잠시 뒤 한 번만 재시도하고 같은 입력의 짧은 간격 반복은 하지 않습니다. 인증 오류는 유효하지 않은 API키, 허용되지 않은 IP, 비활성화된 계정이 401이고, 포인트 부족은 오류 표에 HTTP 200과 `result.error`로 적혀 있습니다. 가격 안내가 잔액 부족을 402로 적는 점, 응답 예시의 `api.success`가 형식 예시에서는 false이고 업무 실패 예시 블록에서는 true인 점도 서로 다르게 읽히므로 그대로 병기합니다.

![문서 작성 추가 답변 API 질문 확인과 답변 순서 도해](images/g-document-workflow-answer-api/03.png)

*질문 확인, 새 요청 ID로 답변, 초안 확인, 저장·취소 순서를 정리했습니다.*

## 활용 장면(기획 예시)

**상담 내용 반영.** 상담 후 문서를 만드는 서비스에서 서버가 질문을 사용자에게 보여 주고 답을 받아 이 API로 보내는 구성입니다. 사용자 화면에는 이 단계 최대 포인트와 전체 최대 포인트를 먼저 보여 주고 승인받는 흐름이 문서의 견적 승인 방식과 맞습니다.

**누락 항목 보완.** 초안에 비어 있는 항목을 하나씩 묻고 채우는 화면입니다. 질문마다 호출하면 단계가 늘어 포인트도 늘 수 있으니, 여러 항목을 한 번의 답변 `text`에 모아 보낼지 나눌지는 견적으로 비교해 정합니다. 한 번에 보낼 수 있는 길이는 최대 20,000자입니다.

**중간 취소.** 사용자가 답을 포기하면 `document_workflow_cancel`로 미완료 작업을 취소하는 흐름입니다. 취소 시 예약된 포인트가 어떻게 되는지는 이 문서에 적혀 있지 않습니다. 취소 경로는 [document_workflow_cancel 개발가이드](https://apick.app/dev_guide/document_workflow_cancel)에서 확인하세요.

![문서 작성 추가 답변 API 알아둘 점 화면, 대화로 초안 작성 안내](images/g-document-workflow-answer-api/04.png)

*스크롤한 화면에는 대화로 초안 작성 문단의 추가 답변 안내와 확정 조건이 보입니다.*

## 구현 전에 확인할 점

- 접수 응답에서 받은 작업 ID를 서비스 서버가 저장해 두어야 추가 답변을 보낼 수 있습니다.
- 한도 값은 사용자 입력을 그대로 받지 말고 서버가 정합니다.
- AI가 만든 초안은 사람이 검토해야 합니다. 문서는 개인 경력이나 거래 실재 여부를 보장하지 않고 법적 효력을 자동으로 판단하지 않는다고 밝힙니다.
- 문서를 수정하거나 첨부가 바뀌면 다시 검증해야 한다는 안내가 있으니, 답변 반영 뒤 문서 검증([문서 자료·규칙 검증 개발가이드](https://apick.app/dev_guide/document_verify))을 다시 거칩니다.
- 인증키는 서버 환경변수에 두고 서버에서만 호출합니다.

![문서 작성 추가 답변 API 요금과 한도 숫자 도해](images/g-document-workflow-answer-api/05.png)

*요금 칸 20P, 파라미터 7개, text 20,000자, 예제의 한도 20과 100을 정리했습니다.*

## 자주 묻는 질문

**Q. 어떤 값이 필수인가요?**
`job_id`, `text`, `max_points`, `request_id` 네 개입니다. `form`, `edition`, `total_max_points`는 선택입니다.

**Q. 재시도할 때 request_id는 어떻게 하나요?**
같은 접수의 재시도에는 기존 request_id를 유지하고, 추가 답변은 새 요청 ID와 한도를 씁니다.

**Q. 요금은 얼마인가요?**
요금 칸은 견적 승인 후 작성 20P입니다. 분석 한 단계가 20P이고 추가 답변과 다운로드는 별도라는 문장도 있으니 견적과 `api.cost`로 확인하세요.

**Q. text에는 무엇을 넣나요?**
작성 요청 또는 추가 답변을 최대 20,000자까지 넣습니다. 빼거나 빈 값이면 요청이 거부됩니다.

## 마무리

문서 작성 추가 답변 API는 접수에서 받은 `job_id`와 새 `request_id`, 새 `max_points`로 확인 질문에 답해 문서의 빈칸을 채우는 호출입니다. 요금 표기가 두 문장으로 읽히는 점과 성공 응답 구조가 문서에 없다는 점은 견적과 직접 호출로 확인하고 쓰세요. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [문서 작성 추가 답변 API 개발가이드](https://apick.app/dev_guide/document_workflow_answer)에서 확인하세요.

#에이픽 #apick #문서작성추가답변API #document_workflow_answer #job_id #max_points #개발가이드 #문서자동작성
