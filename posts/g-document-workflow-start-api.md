---
id: apick-20261130-g-document-workflow-start-api
title: 대화 문서 작성 시작 API, max_points로 포인트 한도 정하기 #에이픽 #대화문서작성API #문서작성워크플로
labels: [대화 문서 작성 시작 API, 대화형 문서 작성, 문서 작성 워크플로, 에이픽, 대화형 문서 작성 API, 문서 작성 워크플로 API, document_workflow_start, max_points 포인트 한도, 첨부 대조 API, 문서 초안 자동 작성]
status: ready
---
문서 종류도 서식도 잘 모르는 상태에서 "이런 일이 있었고 이런 문서가 필요하다"는 문장만으로 작성을 시작하고 싶다면, 그 입구가 대화 문서 작성 시작 API입니다. 에이픽의 `document_workflow_start`는 최대 포인트 한도 안에서 작업을 접수하고, 결과는 작업 ID로 조회하는 방식이며, 견적을 승인한 뒤 작성 20P와 첨부 대조 파일당 20P가 듭니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리해, 아홉 개 파라미터와 포인트 한도 설계를 중심으로 이 API의 위치를 설명합니다.

![대화 문서 작성 시작 API 개발가이드 상단, 견적 승인 후 20P](images/g-document-workflow-start-api/01.png)

*개발가이드 상단에는 POST 주소와 설명, 요금(견적 승인 후 작성 20P·첨부 대조 파일당 20P)이 표시됩니다.*

## 대화 문서 작성 시작 API 사양

[개발가이드의 대화 문서 작성 시작 쪽](https://apick.app/dev_guide/document_workflow_start) 기준입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_workflow_start |
| 인증 | Bearer 키 |
| 요청 | application/json (요약 칸은 form-data) |
| 응답 | JSON |
| 설명 | 최대 포인트 한도 내에서 문서 분석 작업을 접수합니다. 작업 ID로 결과를 조회합니다 |
| 요금 | 견적 승인 후 작성 20P · 첨부 대조 파일당 20P |

문서가 꼽은 효과는 문장만으로 작성 시작, 문서 종류 자동 선택, 단계별 진행 안내입니다. 용도와 상황을 적으면 문서 종류를 정하고 초안 작성 단계로 넘어간다고 설명하며, 많이 쓰는 곳으로는 처음 쓰는 문서, 상황 설명만으로 초안, 상담 후 문서 작성이 적혀 있습니다.

## 시작 API가 놓인 자리: 대화형 작성의 첫 단계

이 API는 혼자 쓰는 경로가 아니라 대화형 작성 흐름의 첫 호출입니다. 문서의 설명을 순서대로 옮기면 다음과 같습니다.

1. `document_templates`에서 작성 기준을 확인합니다.
2. `document_workflow_quote`의 견적을 확인합니다.
3. `request_id`와 `max_points`로 `document_workflow_start`를 요청합니다.
4. `document_workflow_get`으로 질문과 초안을 확인합니다.
5. 추가 답변은 새 요청 ID와 한도로 `document_workflow_answer`에 보냅니다.
6. `document_workflow_apply`로 문서함에 저장하고, 미완료 작업은 `document_workflow_cancel`로 취소합니다.

같은 접수의 재시도에는 기존 `request_id`를 유지합니다. 문서는 "핵심 문서 작성 기능은 평가 중"이라고 밝히므로, 이 흐름의 동작과 조건은 앞으로 바뀔 수 있습니다. 이 글도 2026-11-30 공개 문서의 내용만 옮깁니다.

![대화 문서 작성 시작 API 포함 대화형 작성 순서 도해](images/g-document-workflow-start-api/02.png)

*작성 기준 확인에서 문서함 저장까지 이어지는 다섯 단계입니다.*

## 요청 파라미터 9개, 필수는 max_points와 request_id

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| action | string | 선택 | 기본은 작성, attachment_review는 저장 문서의 첨부 전체 대조 |
| document_id | string | 선택 | 첨부 대조할 내 문서 ID |
| version | integer | 선택 | 문서 표는 공통 문구("제품의 세대·버전")로 적혀 있음 |
| text | string | 선택 | 작성 요청 또는 추가 답변에는 필수, 최대 20,000자 |
| form | string | 선택 | 선택한 핵심 서식 키 |
| edition | string | 선택 | 선택한 판본 ID |
| max_points | integer | 필수 | 이 단계의 최대 허용 포인트. 허용 범위를 벗어나면 요청 거부 |
| total_max_points | integer | 선택 | 최초 접수에서 정하는 전체 작성 흐름의 최대 포인트. 생략하면 이 단계 한도와 같고 후속 단계가 상속 |
| request_id | string | 필수 | 중복 방지 요청 ID, UUID 권장, 같은 요청의 재시도는 같은 값 |

표에서 `text`는 선택으로 보이지만 설명이 "작성 요청 또는 추가 답변에는 필수"라서, 작성을 시작할 때는 사실상 넣어야 하는 값입니다. 반대로 `document_id`·`version`은 첨부 대조(`attachment_review`)에서 쓰는 값으로 읽힙니다. 필수 표시는 `max_points`와 `request_id` 둘이라는 점이 이 API의 가장 큰 특징입니다. 사용자가 쓴 글자 수 상한은 20,000자로, 문서 AI 작성(3,000자)보다 훨씬 넉넉하게 적혀 있습니다.

## 포인트 한도 설계: max_points와 total_max_points

이 API는 쓰는 쪽이 "이 단계에서 최대 얼마까지 쓰겠다"를 먼저 선언하는 구조입니다.

| 값 | 의미 | 예제의 값 |
|---|---|---|
| max_points | 이 단계의 최대 허용 포인트 | 20 |
| total_max_points | 전체 작성 흐름의 최대 포인트(최초 접수에서 결정) | 100 |

문서의 요금 안내는 "분석 한 단계는 20P이며 추가 답변과 다운로드는 별도"입니다. 예제의 20과 100을 단순히 나누면 한 단계 20P 기준으로 다섯 단계 분량이지만, 단계 수와 한도의 정확한 계산 규칙은 문서에 적혀 있지 않습니다. 따라서 이 글은 "20P × 5단계 = 100P"를 산수 예시로만 보여 주고, 실제 접수 가능 여부와 차감은 `document_workflow_quote`의 견적과 응답의 `api.cost`로 확인하라고 권합니다. `total_max_points`를 생략하면 이 단계 한도와 같아져서, 추가 답변이 이어질 흐름에서는 처음부터 전체 한도를 함께 정해 두는 편이 안전합니다.

![대화 문서 작성 시작 API max_points 한도 비교 도해](images/g-document-workflow-start-api/03.png)

*max_points와 total_max_points의 의미와 예제 값을 비교했습니다.*

## 호출 예시: 회의록 작성 접수

문서의 최소 요청 예입니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_workflow_start" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json
```

```json
{"action":"draft","text":"신제품 출시 회의록을 작성해 주세요. 날짜와 참석자는 확인이 필요합니다.","form":"ops_proposal","max_points":20,"total_max_points":100,"request_id":"YOUR_REQUEST_ID"}
```

다음은 이 글이 파라미터 설명을 바탕으로 구성한 첨부 대조 요청 예시입니다. 첨부 대조는 파일당 20P이므로 첨부가 3개라면 단순 산수로 60P이고, `max_points`를 그 이상으로 정한 가정입니다. 한도와 파일 수의 관계는 문서에 적혀 있지 않으니 견적을 먼저 확인하세요.

```json
{"action":"attachment_review","document_id":"YOUR_DOCUMENT_ID","version":1,"max_points":60,"request_id":"YOUR_REQUEST_ID"}
```

## 응답과 오류

공개된 응답 예시는 실패 형태 하나이고, 성공 시 작업 ID가 어느 필드로 돌아오는지는 문서에 적혀 있지 않습니다. 결과 조회는 "작업 ID로" 한다는 설명만 있으며, 조회에 쓰는 경로는 이웃 API(`document_workflow_get`)로 안내됩니다.

| 상황 | 문서 안내 |
|---|---|
| 입력값 오류·대상 없음·일시 처리 불가 | data.error와 data.success=0, HTTP 400·404·408·424, api.cost 0 |
| 400 | 값을 고친 뒤 다시 요청 |
| 408·424 | 잠시 후 한 번 재시도, 같은 입력의 짧은 간격 반복 금지 |
| 포인트 부족 | HTTP 200이어도 result.error가 있으면 실패, 과금 없음 |
| max_points 범위 초과 | 요청 거부 |

실패한 AI 작업과 파일 생성은 차감이 없다고 같은 문서 묶음에 적혀 있습니다. 같은 접수의 재시도에 기존 `request_id`를 유지해야 중복 접수가 생기지 않으며, 추가 답변처럼 새 단계에는 새 요청 ID를 쓴다는 규칙이 함께 안내됩니다.

![대화 문서 작성 시작 API 알아둘 점 화면, 대화로 초안 작성 안내](images/g-document-workflow-start-api/04.png)

*스크롤한 화면에는 대화로 초안 작성, 첨부와 출력 안내 문단이 보입니다.*


## 활용 장면(기획 예시)

**상담 후 문서 작성.** 상담 메모를 `text`에 넣어 작성을 접수하고, 돌아온 질문(`document_workflow_get`)을 사용자에게 보여 주는 흐름입니다. 사용자 화면에는 "이 단계 최대 20P, 전체 최대 100P"를 먼저 보여 주고 승인받는 구조가 문서의 견적 승인 방식과 맞습니다.

**처음 쓰는 문서.** 서식 키를 모르는 사용자는 `form`을 비우고 상황만 적게 하는 방식입니다. 문서가 말하는 "문서 종류 자동 선택"이 어떤 기준으로 동작하는지는 공개 문서에 적혀 있지 않습니다.

**첨부 대조.** 저장 문서에 첨부한 자료와 본문을 대조하는 작업입니다. 파일 수가 늘면 비용이 비례하는 구조이므로, 대조할 첨부를 사용자가 고르는 화면이 필요합니다. 첨부 관리는 `document_attachment_add`·`list`·`remove`가 맡는다고 문서가 안내합니다.

![대화 문서 작성 시작 API 요금과 한도 숫자 도해](images/g-document-workflow-start-api/05.png)

*작성 20P, 첨부 대조 파일당 20P, text 20,000자, 파라미터 9개를 정리했습니다.*


## 구현 전에 확인할 주의사항

- 평가 중인 기능이므로 응답 구조와 조건이 바뀔 수 있습니다. 호출 코드를 한 모듈에 모아 두세요.
- AI가 작성한 초안은 사람이 검토해야 합니다. 문서는 개인 경력이나 거래 실재 여부를 보장하지 않고 법적 효력을 자동으로 판단하지 않는다고 밝힙니다.
- 현재 공식 요건을 확인하지 못한 문서는 확정이 어렵다고 적혀 있습니다. 제출용 문서는 공식 양식과 기준을 사람이 다시 확인해야 합니다.
- 인증키는 서버에서만 쓰고 `max_points`는 서버가 정해 사용자 입력을 그대로 받지 않도록 합니다.

## 자주 묻는 질문

**Q. 필수 파라미터는 무엇인가요?**
`max_points`와 `request_id`입니다. `text`는 작성 요청이나 추가 답변을 보낼 때 필수라고 설명됩니다.

**Q. 요금은 얼마인가요?**
견적 승인 후 작성이 20P이고 첨부 대조는 파일당 20P입니다. 추가 답변과 다운로드는 별도입니다.

**Q. 접수 뒤 결과는 어떻게 받나요?**
작업 ID로 결과를 조회한다고 적혀 있고, 질문과 초안은 `document_workflow_get`으로 확인한다고 안내됩니다.

**Q. 재시도할 때 request_id는?**
같은 접수의 재시도에는 기존 `request_id`를 유지합니다. 추가 답변은 새 요청 ID와 한도를 씁니다.


## 마무리

`document_workflow_start`는 `max_points`로 한도를 정해 놓고 상황 문장에서 문서 작성을 시작하는 경로이며, 평가 중인 기능이라는 점과 한도 계산 규칙이 문서에 적혀 있지 않다는 점을 염두에 두어야 합니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [대화 문서 작성 시작 API 개발가이드](https://apick.app/dev_guide/document_workflow_start)에서 확인하세요.

#에이픽 #apick #대화문서작성API #문서작성워크플로 #max_points #첨부대조 #document_workflow_start #개발가이드
