---
id: apick-20261130-g-document-ai-write-api
title: AI 문서 작성 API, draft·polish 등 5가지 action 호출법 #에이픽 #AI문서작성API #문서초안API
labels: [AI 문서 작성 API, 문서 초안 API, 문장 다듬기 API, 에이픽, 문서 요약 API, 문서 확장 API, document_ai_write, 에이픽 문서 API, apick 문서 자동작성, 회의록 초안 API]
status: ready
---
AI 문서 작성 API를 찾는 개발자가 가장 먼저 확인하는 것은, 빈 문서에서 초안을 받을지 이미 쓴 문장만 다듬을지를 호출 하나로 나눌 수 있느냐입니다. 에이픽의 `document_ai_write`는 `action` 값 하나로 초안·양식 채우기·문장 수정을 고르는 POST 경로이고, 성공 한 건에 20P가 듭니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 것으로, 파라미터·요금·오류 처리를 문서에 적힌 범위에서만 풀어 씁니다.

![AI 문서 작성 API 개발가이드 상단 화면, 주소와 요금 20P](images/g-document-ai-write-api/01.png)

*공개 개발가이드 상단에는 POST 주소, Bearer 키 인증, JSON 응답, 요금 20P가 표시됩니다.*

## 한눈에 보는 AI 문서 작성 API 사양

먼저 문서 상단에 적힌 사양을 표로 모았습니다. 공식 문서는 [개발가이드의 AI 문서 작성 쪽](https://apick.app/dev_guide/document_ai_write)에서 볼 수 있습니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_ai_write |
| 인증 | Bearer 키 (Authorization 헤더) |
| 요청 형식 | 상단 요약은 form-data, 요청 예제 박스는 application/json |
| 응답 | JSON |
| 경로 수 | 1개 |
| 요금 | 20P (성공 1건당) |
| 한 줄 설명 | 에이픽에이전트로 문서 초안·양식 채우기·선택 문장 수정을 제안받습니다 |

요청 형식 칸에는 form-data, 예제 박스에는 application/json으로 적혀 있어 표기가 서로 다릅니다. 예제 명령은 JSON 파일을 `--data-binary`로 보내므로, 처음 붙일 때는 예제 쪽(JSON 본문)을 기준으로 시작하고 막히면 고객지원 문의 게시판에서 확인하는 편이 안전합니다.

## action 다섯 값으로 작업 종류 고르기

`action`은 선택 파라미터이고 기본값은 `draft`입니다. 문서가 허용하는 값은 다섯 가지입니다.

| action 값 | 문서 표기 | 이름으로 짐작되는 용도 |
|---|---|---|
| draft | 기본값 | 문서 초안 작성 |
| fill | 허용값 | 양식 채우기 |
| polish | 허용값 | 문장 다듬기 |
| summarize | 허용값 | 선택 문장 요약 |
| expand | 허용값 | 선택 문장 확장 |

세 번째 열은 값의 이름과 문서 첫 줄 설명("초안·양식 채우기·선택 문장 수정")에서 짐작한 것입니다. 문서에는 값마다 내부 동작을 설명하는 문단이 따로 없으므로, 어떤 결과가 돌아오는지는 이용 전에 직접 시험해 확인해야 합니다. `selection` 파라미터는 "다듬기·요약·확장할 선택 문장"이라고만 적혀 있어, 선택 문장을 넘기는 경우는 polish·summarize·expand 쪽이라고 읽는 것이 자연스럽습니다.

## 요청 파라미터 5개, 필수는 2개

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| action | string | 선택 | draft·fill·polish·summarize·expand 중 하나, 기본 draft |
| text | string | 필수 | 작성할 내용 또는 수정 지시, 최대 3,000자. 빼거나 빈 값이면 요청 거부 |
| document | object | 선택 | title·form·content를 포함한 현재 문서 JSON 객체 |
| selection | string | 선택 | 다듬기·요약·확장할 선택 문장 |
| request_id | string | 필수 | 중복 방지 요청 ID. UUID 권장, 같은 요청의 재시도는 같은 값 |

`text`는 결과 문장이 아니라 "무엇을 써 달라, 어떻게 고쳐 달라"는 지시와 재료를 담는 칸입니다. 3,000자가 상한이므로 긴 원문을 통째로 넣기보다 고칠 대목만 `selection`으로 나눠 보내는 구성이 이 파라미터 설계와 어울립니다. `document`에는 title·form·content 세 이름이 적혀 있고, content의 세부 구조는 같은 개발가이드 묶음의 문서 JSON 예(`type: doc`)를 참고할 수 있습니다.

## 호출 예시: 회의록 초안 요청

문서가 보여 주는 최소 요청은 다음과 같습니다. 요청 본문은 별도 JSON 파일에 저장해 `--data-binary`로 보냅니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_ai_write" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json
```

```json
{"action":"draft","text":"신제품 출시 회의록을 작성해 주세요. 날짜와 참석자는 확인이 필요합니다.","request_id":"YOUR_REQUEST_ID"}
```

문서 예제의 지시문이 "날짜와 참석자는 확인이 필요합니다"로 끝나는 점이 눈에 띕니다. AI가 모르는 사실을 지어내지 않도록 확인이 필요한 항목을 지시문에 미리 적어 두는 방식입니다.

다음 Node.js 코드는 문서의 파라미터 표를 바탕으로 이 글이 구성한 예시이며, 에이픽 문서의 Node.js 탭 코드와 다를 수 있습니다. 선택 문장 하나를 다듬는 요청입니다.

```js
import { randomUUID } from "node:crypto";

const body = {
  action: "polish",
  text: "공손하고 간결한 문장으로 바꿔 주세요.",
  selection: "자료를 잘못 보내서 죄송하다.",
  request_id: randomUUID(), // 재시도할 때는 새로 만들지 말고 이 값을 그대로 재사용
};

const res = await fetch("https://apick.app/rest/document_ai_write", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.APICK_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify(body),
});

const json = await res.json();
if (!res.ok || json.data?.success === 0 || json.result?.error) {
  console.error(res.status, json.data?.error ?? json.result?.error);
}
```

![AI 문서 작성 API action 5가지 비교 도해](images/g-document-ai-write-api/02.png)

*문서가 허용하는 action 값과 이름에서 짐작되는 용도를 정리한 표입니다.*

## 응답 처리: 성공 응답 필드는 문서에 없습니다

이 경로의 "응답 필드" 칸에는 "오른쪽 응답 예시를 확인하세요"라고만 적혀 있고, 응답 예시는 실패 형태 하나입니다. 따라서 성공했을 때 초안 문장이 어느 필드에 들어오는지는 2026-11-30 공개 문서만으로는 알 수 없습니다. 이 글도 추측해서 필드 이름을 만들지 않습니다.

문서가 알려 주는 것은 확인 순서입니다.

| 순서 | 볼 곳 | 의미 |
|---|---|---|
| 1 | HTTP 상태 | 전송·인증·입력 오류 |
| 2 | api.success | API 처리 여부 |
| 3 | data 또는 result | 업무 결과와 오류 문구 |
| 4 | api.cost | 이번 요청의 과금 |

업무 실패는 `data.error`에 사유 문구가, `data.success`에 0이 담겨 돌아오고 HTTP 상태는 400·404·408·424 중 하나입니다. 이때 `api.cost`는 0입니다. 흥미로운 점은 문서 상단의 응답 예시에서는 `api.success`가 false이고, 오류 코드 절의 같은 모양 예시에서는 true라는 것입니다. 그래서 `api.success` 하나만 보고 성공을 판단하지 말고 `data.error`와 `data.success`를 함께 보는 처리가 필요합니다.

## 요금과 보관: 성공당 20P

- 공개 API의 AI 작성은 성공당 20P이며, 웹 화면의 하루 20회 무료 체험과는 별도로 계산됩니다.
- 실패한 AI 작업은 차감이 없습니다.
- 문서 저장·열기·목록·수정·삭제·견적은 무료입니다.
- 문서는 최초 저장 또는 마지막 수정·다운로드 후 14일간 보관되고, 기한이 지나면 문서와 파일이 삭제됩니다.

잔액 부족은 문서 안에서도 표기가 둘로 나뉩니다. 공통 안내문은 402로 알려 준다고 하고, 오류 표에는 HTTP 200이어도 `result.error`가 있으면 실패이며 과금되지 않는다고 적혀 있습니다. 클라이언트는 두 경우를 모두 실패로 처리하는 편이 안전합니다.

![AI 문서 작성 API 알아둘 점 화면, 문서 JSON 예시](images/g-document-ai-write-api/03.png)

*스크롤한 화면에는 문서 JSON 예시와 지원 노드, 서명·도장 이미지 속성 설명이 보입니다.*

## 이웃 API와 이어 쓰는 흐름

문서 묶음에는 AI 작성 말고도 같은 흐름의 API가 이어집니다. 이 글에서는 문서에 적힌 이름과 역할만 짧게 짚습니다.

- `document_create`로 문서를 만들고 `document_get`으로 엽니다.
- 편집 뒤 `document_update`에 현재 `version`을 넣어 저장하며, 수정 충돌은 409로 알려 줍니다.
- `document_quote`의 `version`과 `content_hash`를 `document_download`에 전달하면 DOCX를 받습니다.
- 대화형으로 질문을 주고받는 작성은 `document_workflow_start` 계열이며, "핵심 문서 작성 기능은 평가 중"이라고 적혀 있습니다.

## 활용 장면(기획 예시)

아래는 문서의 파라미터와 요금으로 계산해 본 기획 예시이며, 실제 성과를 말하는 것이 아닙니다.

**장면 A. 회의 직후 초안.** 담당자가 회의 메모를 `text`에 넣고 `draft`를 호출합니다. 하루 30건을 호출한다고 가정하면 30 × 20P = 600P, 영업일 22일이면 13,200P입니다.

**장면 B. 편집기 속 문장 하나 다듬기.** 사용자가 문단에서 한 문장을 드래그하면 그 문장을 `selection`에, 말투 지시를 `text`에 담아 `polish`를 보냅니다. 호출 단위가 한 문장이어도 요금은 성공당 20P이므로, 호출 횟수를 줄이려면 선택 범위를 한 번에 묶는 UI가 필요합니다.

**장면 C. 서식 칸 채우기.** `fill` 값이 있지만 서식 전용 경로(`form_ai_fill`)도 따로 있습니다. 서식 키로 항목을 채워야 한다면 전용 경로 쪽 문서를 먼저 읽어 보세요.

![AI 문서 작성 API 요금과 한도 숫자 도해](images/g-document-ai-write-api/04.png)

*요금 20P, text 3,000자, 파라미터 5개, 보관 14일을 한 장에 모았습니다.*

## 구현 전에 확인할 주의사항

- 인증키는 서버 환경변수에 두고 브라우저·앱에 넣지 않습니다.
- `request_id`는 같은 요청의 재시도에만 재사용하고, 새 작업에는 새 UUID를 씁니다.
- 408·424는 잠시 후 한 번만 다시 시도하고, 같은 입력의 짧은 간격 자동 반복은 하지 않습니다.
- AI가 제안한 문장은 사람이 검토해야 합니다. 법률·세무·의료 판단이 필요한 문서는 전문가 확인이 필요하며, 이 API가 법적 효력을 판단해 주는 것은 아닙니다.

![AI 문서 작성 API 연동 점검 체크리스트](images/g-document-ai-write-api/05.png)

*호출 전에 확인할 다섯 가지를 체크리스트로 정리했습니다.*

## 자주 묻는 질문

**Q. 필수 파라미터는 무엇인가요?**
`text`와 `request_id` 두 개입니다. 빼거나 빈 값으로 보내면 요청이 거부된다고 적혀 있습니다.

**Q. 실패하면 포인트가 빠지나요?**
업무 실패 응답은 `api.cost`가 0이라 과금되지 않고, 실패한 AI 작업도 차감이 없다고 적혀 있습니다.

**Q. 웹의 무료 체험 횟수가 API에도 적용되나요?**
아니요. 문서는 웹의 하루 20회 무료 체험과 공개 API의 성공당 20P를 별도라고 밝힙니다.

**Q. 응답에서 초안 문장은 어느 필드인가요?**
2026-11-30 공개 문서에는 성공 응답 필드가 적혀 있지 않습니다. 테스트 API로 응답 모양을 확인한 뒤 연동하세요.

## 마무리

`document_ai_write`는 `text`·`request_id` 두 필수 값과 다섯 가지 `action`으로 초안과 문장 수정을 요청하는 단일 경로입니다. 연동하기 전에 가입과 키 발급은 [에이픽 바로가기](https://apick.app)에서 시작하고, 공식 사양은 [AI 문서 작성 API 개발가이드](https://apick.app/dev_guide/document_ai_write)에서 최신 내용을 다시 확인하세요.

#에이픽 #apick #AI문서작성API #문서초안API #문장다듬기API #document_ai_write #문서자동작성 #개발가이드
