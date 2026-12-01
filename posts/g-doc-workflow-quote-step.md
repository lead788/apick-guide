---
id: apick-20261130-g-doc-workflow-quote-step
title: 문서 작성 단계 견적 API, 시작 전 비용 확인과 20P 읽기 #에이픽 #문서작성견적API #문서자동작성
labels: [문서 작성 단계 견적 API, 문서 자동작성, 첨부 대조 견적, 에이픽, document_workflow_quote, 문서 작성 견적, 대화형 문서 작성 API, 문서 작성 비용 안내, 문서 자동작성 API, 에이픽 문서 API]
status: ready
---
대화로 문서를 만들 때 어디까지 포인트가 드는지 모르면, 고객에게 비용을 안내하거나 자동화 예산을 잡기 어렵습니다. 에이픽의 문서 작성 단계 견적 API(`document_workflow_quote`)는 문서 분석 한 단계의 총 견적을 시작 전에 확인하는 경로이며, 개발가이드에는 추가 단계와 다운로드는 별도라고 적혀 있습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리해, 세 개의 선택 파라미터와 견적을 읽는 순서, 그리고 문서에 적혀 있지 않은 부분을 구분해 설명합니다.

![문서 작성 단계 견적 API 개발가이드 상단, 한 단계 총 견적 설명과 요금 무료](images/g-doc-workflow-quote-step/01.png)

*개발가이드 상단에는 문서 작성 단계 견적 API 제목, 설명 문장, POST 주소와 요금(무료) 칸이 보입니다.*

## 문서 작성 단계 견적 API 개요

[문서 작성 단계 견적 개발가이드](https://apick.app/dev_guide/document_workflow_quote)의 상단 표기를 표로 옮겼습니다.

| 항목 | 개발가이드 표기 |
|---|---|
| 설명 | 문서 분석 한 단계의 총 견적을 확인합니다. 추가 단계와 다운로드는 별도입니다 |
| 메서드·주소 | POST https://apick.app/rest/document_workflow_quote |
| 인증 | Bearer 키 |
| 요청 형식 | 상단 요약 form-data, 호출 예제는 application/json |
| 응답 | JSON |
| 요금 | 무료 |

"왜 문서 작성 단계 견적인가" 문단은 여러 단계를 거쳐 문서를 만들면 어디까지 비용이 드는지 알기 어려우니, 시작 전에 단계별 견적을 확인해 예상 비용을 안내하고 진행 여부를 정하라고 설명합니다. 도입 효과는 시작 전 예상 비용 확인, 단계별 비용 안내, 진행 여부 판단 근거이고, 많이 쓰는 곳은 작성 시작 화면 견적, 고객 비용 안내, 자동화 예산 점검입니다.

## 요청 파라미터 세 개, 모두 선택

파라미터 표 머리에는 "3개"만 적혀 있고 필수 표시가 없습니다. 세 개가 모두 선택으로 표기됩니다.

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| action | string | 선택 | `attachment_review`이면 첨부 수에 따른 총 견적. 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다 |
| document_id | string | 선택 | 첨부 대조 대상 문서 ID |
| version | integer | 선택 | "요청한 제품의 세대·버전. 버전에 따라 지원 길이·해상도·가격이 다릅니다" |

`action`의 값은 이 개발가이드에서 `attachment_review`만 설명하고, 호출 예제의 JSON은 `{"action":"draft"}`입니다. 대화 문서 작성 시작 개발가이드의 `action` 설명이 "기본 작성, attachment_review는 저장 문서의 첨부 전체 대조"라고 되어 있어, `draft`는 기본 작성 쪽 값으로 읽히지만 이 문서 안에서 `draft`의 의미를 따로 풀어 쓴 문장은 없습니다. `version`의 설명도 길이·해상도를 언급하는 범용 문구라 문서 작성과 맞지 않아 보이고, 문서 작성 견적에서 어떤 버전을 가리키는지는 적혀 있지 않습니다.

## 호출 예시

개발가이드의 cURL 예제는 `--data-binary @document-request.json`에 `{"action":"draft"}`를 담는 구조입니다. 아래는 그 구조와 첨부 대조 견적용 변형으로 만든 예시이며, 문서의 파라미터로 만든 예시이고 에이픽 제공 코드가 아닙니다.

```bash
# 기본 작성 견적 (개발가이드 예제 구조)
curl --fail-with-body --request POST "https://apick.app/rest/document_workflow_quote" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json

# document-request.json
# {"action":"draft"}

# 첨부 대조 견적 변형 (파라미터 표 기준)
# {"action":"attachment_review","document_id":"YOUR_DOCUMENT_ID"}
```

Node.js로 견적을 읽는 기획 예시입니다. 응답 필드는 문서에 없으므로 원문 JSON을 그대로 반환하도록 했습니다.

```javascript
// 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아님
async function fetchQuote(payload) {
  const res = await fetch("https://apick.app/rest/document_workflow_quote", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.APICK_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify(payload),
  });
  return res.json(); // 견적 금액이 담기는 필드 이름은 실제 응답으로 확인
}

const draftQuote = await fetchQuote({ action: "draft" });
```

## 응답 처리와 문서에 없는 부분

응답 필드 칸은 "이 경로의 응답 형식은 오른쪽 응답 예시를 확인하세요"뿐이고, 응답 예시는 실패 형태입니다. 다음은 문서에 적혀 있지 않습니다.

- 견적 금액이 담기는 필드의 이름과 단위
- 첨부 수에 따른 총 견적의 계산 방식. 시작 개발가이드에는 첨부 대조 파일당 20P라는 요금 표기가 있지만, 이 문서의 응답 설명에는 없습니다
- 견적의 유효 시간이나 시작 요청과 연결되는 방식
- `version`을 보냈을 때 달라지는 결과

오류는 문서의 규칙대로 확인합니다. HTTP 상태, `api.success`, `data`·`result`, `api.cost` 순서이며, 업무 실패는 `data.error`와 `data.success=0`, HTTP 400·404·408·424, `api.cost` 0입니다. 408·424는 잠시 후 한 번만 재시도하고 같은 입력의 짧은 간격 자동 반복은 하지 않습니다.

![문서 작성 단계 견적 API 파라미터 action document_id version 비교 도해](images/g-doc-workflow-quote-step/02.png)

*견적 API의 세 파라미터와 문서 설명 요지를 표로 정리했습니다.*

## 두 견적 API를 헷갈리지 않기

같은 문서의 "알아둘 점"에는 이름이 비슷한 두 견적이 나옵니다.

| 이름 | 쓰이는 곳 | 문서에 적힌 내용 |
|---|---|---|
| `document_workflow_quote` (이 글) | 대화로 초안 작성 시작 전 | 분석 한 단계의 총 견적, 추가 단계·다운로드 별도 |
| `document_quote` | 다운로드 전 | `version`과 `content_hash`를 `document_download`에 전달해 DOCX를 받음 |

앞의 것은 작성 단계 비용, 뒤의 것은 다운로드 대상 문서의 견적입니다. 이 글의 호출 주소는 `/rest/document_workflow_quote`이고, 다운로드용 견적은 별도의 개발가이드로 확인해야 합니다.

![문서 작성 단계 견적 API 알아둘 점 화면, 대화로 초안 작성과 견적 안내](images/g-doc-workflow-quote-step/03.png)

*스크롤한 화면에는 문서 JSON 예와 지원 요소, 대화로 초안 작성 문단이 보입니다.*

## 견적 숫자를 읽는 기획 예시

문서에서 확인되는 숫자는 분석 한 단계 20P, DOCX 다운로드 최초 100P, 같은 문서에서 구매한 내용의 재다운로드 무료입니다. 추가 답변의 요금은 "별도"라고만 적혀 있습니다. 아래 표는 이 숫자로 만든 계산 예시이며 실제 고객 사례나 실제 견적이 아닙니다.

| 시나리오(가정) | 계산 | 합계 |
|---|---|---|
| 한 단계 분석만 확인 | 20P | 20P |
| 한 단계 분석 뒤 DOCX 한 번 다운로드 | 20P + 100P | 120P |
| 세 단계 분석 뒤 DOCX 한 번 다운로드 | 20P × 3 + 100P | 160P |
| 같은 내용의 DOCX 재다운로드 | 무료 | 0P |

추가 답변 단계가 몇 포인트인지는 문서에 없어 표에서 뺐습니다. 실제 화면에는 견적 API 응답과 `api.cost`를 기준으로 표시하세요. 시작 개발가이드에는 `max_points` 한도를 정하는 파라미터가 있으므로, 견적에서 읽은 값을 시작 요청의 한도에 반영하는 연결이 자연스럽다고 볼 수 있습니다. 이 연결 방식은 문서가 아닌 제안입니다.

![문서 작성 단계 견적 API 관련 20P 100P 숫자 도해](images/g-doc-workflow-quote-step/04.png)

*분석 한 단계 20P, DOCX 최초 100P, 견적 무료, 추가 답변은 별도라는 안내를 정리했습니다.*

## 연동 점검표

![문서 작성 단계 견적 API로 비용을 확인한 뒤 시작하는 순서 도해](images/g-doc-workflow-quote-step/05.png)

*견적 확인, 비용 안내, 승인, 시작 접수로 이어지는 기획 예시입니다.*

- `action`에 보내는 값은 `draft`나 `attachment_review`처럼 문서에 나온 값만 씁니다.
- 첨부 대조 견적에는 `document_id`를 함께 보냅니다.
- 견적 금액 필드는 실제 응답으로 확인한 뒤 화면에 표시합니다.
- 견적은 무료지만, 비용 안내 화면에서 시작 요청의 한도와 맞추는 흐름을 설계합니다.
- 인증키는 서버 환경변수에 두고 브라우저·앱에 넣지 않습니다.

## 자주 묻는 질문

**견적을 확인하는 데도 포인트가 드나요?**
요금 칸이 무료이고, 가격 문단에도 견적이 무료로 분류됩니다.

**필수 파라미터가 있나요?**
세 파라미터 모두 선택으로 표기되어 있습니다. 어떤 값을 보내느냐에 따라 견적 대상이 달라지므로 `action`을 명시하는 편이 읽기 쉽습니다.

**견적에 다운로드 비용도 포함되나요?**
설명 문장에 추가 단계와 다운로드는 별도라고 적혀 있습니다. 다운로드는 DOCX 최초 100P입니다.

**견적 금액을 어느 필드에서 읽나요?**
응답 필드는 문서에 적혀 있지 않습니다. 실제 호출 결과로 확인하세요.

**이 기능은 정식 제공인가요?**
같은 문서에 핵심 문서 작성 기능은 평가 중이라고 적혀 있습니다. 이용 전에 최신 안내를 확인하세요.

## 마무리와 공식 문서

견적 API는 비용을 모른 채 작성을 시작하는 일을 막는 첫 단계입니다. 파라미터는 모두 선택이지만 `action` 값의 의미와 응답 필드가 문서에 충분히 적혀 있지 않으니, 실제 응답으로 확인한 뒤 화면을 만드세요. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [문서 작성 단계 견적 API 개발가이드](https://apick.app/dev_guide/document_workflow_quote)에서 확인하세요.

#에이픽 #apick #문서작성견적API #document_workflow_quote #첨부대조견적 #문서자동작성 #비용안내 #개발가이드
