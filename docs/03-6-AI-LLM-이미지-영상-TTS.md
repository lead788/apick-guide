# API 개발가이드 03-6 — AI·LLM·이미지·영상·TTS

에이픽(apick.app) REST API 개발가이드 중 **AI·LLM·이미지·영상·TTS** 항목입니다. 인증 방식·공통 요청/응답·공통 오류는 [03-API-개발가이드](03-API-개발가이드.md)에 정리되어 있고, 이 문서는 상품(엔드포인트)별 요청 파라미터·응답 필드·샘플 JSON·오류·요금 조건을 담습니다.

- 출처: 에이픽 공개 개발가이드(https://apick.app/dev_guide/ 아래 각 페이지), 2026-11-30 기준 공개 화면 내용을 정리했습니다. 가격·한도·필드는 바뀔 수 있으므로 호출 전 해당 공식 페이지에서 다시 확인하세요.
- 샘플 JSON의 값(이름·번호·주소 등)은 공개 문서에 실린 가상의 예시입니다. 실제 개인정보가 아닙니다.
- 코드 예시는 cURL만 싣고, `$APICK_API_KEY`는 서버 환경변수에서 읽는다는 뜻의 자리표시자입니다. Node.js·Python 예시는 [04-연동-가이드](04-연동-가이드.md)를 보세요.
- 응답의 `api.success`·`api.cost`·`api.ms`·`api.pl_id`와 `data.success` 같은 공통 필드, 인증·포인트 오류와 폼 입력 오류 표는 상품마다 같으므로 개별 항목에서는 생략했습니다. 공통 설명은 [03-API-개발가이드](03-API-개발가이드.md)를 보세요.

관련 문서: [README](../README.md) · [01-시작하기](01-시작하기.md) · [02-주요-기능](02-주요-기능.md) · [03-API-개발가이드](03-API-개발가이드.md) · [04-연동-가이드](04-연동-가이드.md) · [05-요금과-결제](05-요금과-결제.md) · [06-자주-묻는-질문](06-자주-묻는-질문.md)

## 이 문서의 상품 목록

| 상품 | 엔드포인트 | 요금(공개 화면 표기) | 문서 번호 |
|---|---|---|---|
| [LLM(대규모 언어 모델) 서비스 API](#llm) | `POST /rest/llm/chat`<br>`POST /rest/llm/models` | 서비스별 요금 조건 확인 | `llm` |
| [LLM 모델 카탈로그·가격·컨텍스트](#llm_models) | `POST /rest/llm/models` | 서비스별 요금 조건 확인 | `llm_models` |
| [LLM 채팅 API 레퍼런스](#llm_chat) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P | `llm_chat` |
| [LLM 단발 호출 가이드](#llm_single) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P | `llm_single` |
| [LLM 멀티챗 가이드](#llm_multichat) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P | `llm_multichat` |
| [LLM 챗봇 구축 가이드](#llm_build_chatbot) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P | `llm_build_chatbot` |
| [AI 에이전트(비서) 구축 가이드](#llm_build_agent) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P | `llm_build_agent` |
| [DeepSeek Flash·Pro 대화 API](#llm_deepseek) | `POST /rest/llm/chat` | 모델별 가격표 참고 · 요청당 기본 5P | `llm_deepseek` |
| [LLM 대화 세션 관리 API](#llm_sessions) | `POST /rest/llm/sessions/create`<br>`POST /rest/llm/sessions/list`<br>`POST /rest/llm/sessions/get`<br>`POST /rest/llm/sessions/reset` 외 1개 | 서비스별 요금 조건 확인 | `llm_sessions` |
| [텍스트 요약 AI API](#text_summary) | `POST /rest/llm/text_summary` | 기본 단가 100P · 건당 | `text_summary` |
| [텍스트 다듬기 AI API](#text_polish) | `POST /rest/llm/text_polish` | 기본 단가 100P · 건당 | `text_polish` |
| [한글 표기 정규화 AI API](#text_pronunciation) | `POST /rest/llm/text_pronunciation` | 100자까지 20P · 이후 100자당 10P | `text_pronunciation` |
| [에이픽 이미지 AI API](#ai_image_generation) | `POST /rest/image-generation/generate`<br>`POST /rest/image-generation/edit`<br>`POST /rest/image-generation/jobs/generate`<br>`POST /rest/image-generation/jobs/edit` 외 3개 | 기본 단가 40P · 성공 이미지 수 | `ai_image_generation` |
| [Seedance 영상 생성 AI API](#seedancejobs) | `POST /rest/seedance/jobs`<br>`GET /rest/seedance/jobs/:job_id`<br>`GET /rest/seedance/jobs/:job_id/result` | 초당 480p 560P·720p 1,250P·1080p 2,810P | `seedancejobs` |
| [Veo 영상 생성 AI API](#veojobs) | `POST /rest/veo/jobs`<br>`GET /rest/veo/jobs/:job_id`<br>`GET /rest/veo/jobs/:job_id/result` | 초당 standard 900P·fast 360P | `veojobs` |
| [Gemini Omni 영상 생성 AI API](#geminijobs) | `POST /rest/gemini/jobs`<br>`GET /rest/gemini/jobs/:job_id`<br>`GET /rest/gemini/jobs/:job_id/result` | 초당 570P (예: 5초 2,850P) | `geminijobs` |
| [Kling 영상 생성 AI API](#klingjobs) | `POST /rest/kling/jobs`<br>`GET /rest/kling/jobs/:job_id`<br>`GET /rest/kling/jobs/:job_id/result` | 초당 std 410P·pro 550P | `klingjobs` |
| [한국어 AI 내레이션 TTS API](#tts) | `POST /rest/tts/jobs`<br>`POST /rest/tts/gemini/jobs`<br>`POST /rest/tts/openai/jobs`<br>`GET /rest/tts/jobs/:job_id` 외 7개 | 사용량 기준(작업당 기본요금 5P) + 정규화 스킬 요금 | `tts` |

---

<a id="llm"></a>

## LLM(대규모 언어 모델) 서비스 API

![LLM(대규모 언어 모델) 서비스 API 엔드포인트·요금·요청 파라미터 정리](../images/api/llm.png)

> 공식 페이지: https://apick.app/dev_guide/llm · 분류: AI

범용·추론·코딩·멀티모달·경제형 30개 언어 모델을 POST 요청 하나로 호출합니다. 대화 기록은 저장되지 않으므로, 이어지는 대화는 매 요청에 이전 메시지를 함께 보냅니다.

**POST** `https://apick.app/rest/llm/chat`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · SSE · 경로 2개 · 요금 서비스별 요금 조건 확인

### 경로와 요금

| Method | URL | 요금 | 용도 |
|---|---|---|---|
| POST | /rest/llm/chat | 토큰 사용량 기준 | 대화 요청. 한 번 묻고 답 받기, 여러 턴 대화, 챗봇·에이전트 모두 이 경로를 씁니다. |
| POST | /rest/llm/models | 무료 | 모델 목록, 모델별 1M 토큰당 단가, 최대 컨텍스트 조회. 인증키 없이도 호출할 수 있습니다. |

대화 요청은 실제로 쓴 입력·출력 토큰 수 × 모델별 단가로 정산합니다. 모델별 단가는 [AI LLM 요금정책](https://apick.app/ai_llm_pricing)에서 확인할 수 있으며, 요청 합계를 포인트 단위로 올림합니다. 요청당 기본요금 5P가 최소액입니다. 1포인트 = 1원(부가세 별도)이며 실제 차감액은 응답의 `api.cost`로 확인합니다.

### 목적별 가이드

모두 `/rest/llm/chat` 하나를 쓰지만, 목적에 따라 보내는 값이 다릅니다.

| 목적 | 가이드 | 주로 쓰는 값 |
|---|---|---|
| 한 번 묻고 답 받기 | [단발 호출 가이드](https://apick.app/dev_guide/llm_single) | `content`, `system`, `temperature` |
| 여러 턴에 걸친 대화 | [멀티챗 가이드](https://apick.app/dev_guide/llm_multichat) | `messages[n][role]`·`messages[n][content]`, `compact[strategy]` |
| 말투·역할이 정해진 챗봇 | [챗봇 구축 가이드](https://apick.app/dev_guide/llm_build_chatbot) | `system`, `speed`, `max_tokens`, `stream` |
| 업무 규칙을 지키는 AI 비서 | [에이전트 구축 가이드](https://apick.app/dev_guide/llm_build_agent) | `system`(정책·형식·거절 규칙), 모범 문답, 낮은 `temperature` |
| 전체 입력·응답 명세 | [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat) | 모든 입력, 응답 필드, SSE 형식, 오류 |
| 모델 고르기 | [모델 카탈로그](https://apick.app/dev_guide/llm_models) | `family`, `tag`, `use_case`, `multimodal` |

### 제한 사항

| 구분 | 내용 |
|---|---|
| 대화 기록 | 남지 않습니다. 이어지는 대화는 앱이 기록을 보관하고 매 요청에 `messages`로 보냅니다. |
| 모델 | 카탈로그에 있는 30개 모델만 사용할 수 있습니다. |
| 최소 잔액 | 대화 요청은 1포인트 이상 남아 있어야 접수됩니다. 부족하면 402를 받습니다. |

### 요청과 응답

#### 1 API 요청

**POST** `/rest/llm/chat`

- Bearer 인증
- multipart/form-data
- JSON · SSE 응답

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string "model=${APICK_MODEL}" \
  --form-string 'content=한 문장으로 자기소개 해 줘.'
```

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": {
      "role": "assistant",
      "content": "안녕하세요, 질문에 답하고 글을 정리해 드리는 AI 도우미입니다."
    },
    "usage": {
      "prompt_tokens": 61,
      "completion_tokens": 21,
      "total_tokens": 82
    },
    "compacted_messages": [
      {
        "role": "system",
        "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다."
      },
      {
        "role": "user",
        "content": "한 문장으로 자기소개 해 줘."
      },
      {
        "role": "assistant",
        "content": "안녕하세요, 질문에 답하고 글을 정리해 드리는 AI 도우미입니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 5,
    "ms": 812,
    "pl_id": 12345
  }
}
```

##### 요청 파라미터 23개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `model` string 필수 | 모델 id (llm_models Tool로 조회 가능, 예: openai/gpt-oss-120b) 예시`모델_목록에서_선택한_ID` |
| `content` string 조건부 | 단발 입력 — 사용자 메시지 한 건만 보내는 간편 형태. messages 와 둘 중 하나는 필수 예시`한 문장으로 자기소개 해 줘.` |
| `messages[0][role]` string 조건부 | 각 메시지의 작성자. messages를 사용하면 각 항목에 필요합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `messages[0][content]` string 조건부 | 각 메시지의 본문. 0부터 연속된 인덱스로 대화 순서를 전달합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[1][role]` string 조건부 | 두 번째 메시지의 역할. 보통 모델의 이전 답변인 assistant. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[1][content]` string 조건부 | 두 번째 메시지의 내용. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[2][role]` string 조건부 | 세 번째 메시지의 역할. 마지막 메시지는 보통 이번에 묻는 user 메시지입니다. |
| `messages[2][content]` string 조건부 | 세 번째 메시지의 내용. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `system` string 선택 | system 프롬프트 (역할·페르소나·정책·배경지식). 미지정 시 기본 한국어 어시스턴트 프롬프트가 적용됩니다 |
| `compact[strategy]` string 선택 | 대화 유지 방식. none은 전체 유지, sliding_window는 최근 대화쌍을 유지, relevance는 최근 대화쌍과 마지막 질문에 필요한 이전 대화쌍만 모델에 보냅니다. 가능한 값은 3가지입니다. none = 해당 옵션을 적용하지 않는 값입니다. 생략했을 때의 기본 동작과 같습니다. sliding_window = 최근 대화쌍만 유지하는 압축 방식입니다. 오래된 대화는 모델에 전달되지 않습니다. relevance = 검색어와의 관련도가 높은 순서로 정렬하는 값입니다. 기본 정렬로 가장 많이 쓰입니다. 허용값`none` `sliding_window` `relevance` 기본값`none` |
| `temperature` number 선택 | 출력 다양성 0.0~2.0. 낮을수록 재현성, 높을수록 창의성 (미지정 시 모델 기본값) |
| `max_tokens` integer 선택 | 응답 최대 토큰. 미지정 시 모델 컨텍스트 기반 안전 상한으로 자동 설정, 명시한 값은 클램프 없이 그대로 적용 |
| `speed` string 선택 | 응답 속도/추론 깊이 — 'fast'(얕게, 빠름) \| 'medium' \| 'slow'(깊게, 느림). 한글 '빠름'\|'중간'\|'느림' 허용. 추론 특화 모델에서 효과가 큽니다 |
| `messages` array 선택 | OpenAI 형식 [{role, content}] 배열. role 은 'system'\|'user'\|'assistant'. content 와 둘 중 하나는 필수, 동시 지정 시 messages 우선. 멀티턴 대화는 응답의 compacted_messages 를 다음 턴에 그대로 전송 |
| `compact` object 선택 | 히스토리 압축 옵션 { strategy: 'none'(기본) \| 'sliding_window' \| 'relevance', window_pairs: 유지할 user/assistant 페어 수 (기본 10, 최소 1) }. relevance 는 최근 대화와 함께 최신 질문에 필요한 이전 대화를 골라 남긴다. 긴 대화의 input 토큰 누적 방지 |
| `messages[0][name]` string 선택 | 메시지 작성자의 이름. 사용하는 모델의 지원 여부를 확인하세요. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][0][type]` string 조건부 | 여러 종류의 콘텐츠를 담을 때 항목의 종류. 같은 메시지의 content 문자열과 함께 보낼 수 없습니다. 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image_url = 이미지 주소를 담은 콘텐츠 조각입니다. 텍스트와 함께 보낼 수 있습니다. input_audio = 음성 입력을 담은 콘텐츠 조각입니다. 지원 모델에서만 사용할 수 있습니다. 허용값`text` `image_url` `input_audio` |
| `messages[0][content][0][text]` string 조건부 | 콘텐츠 항목이 text일 때 실제 텍스트입니다. 빈 문자열은 허용되지 않으며, 같은 메시지의 다른 콘텐츠와 순서대로 결합됩니다. |
| `messages[0][content][0][image_url][url]` string 조건부 | type=image_url일 때 이미지 URL 또는 data URL. 모델이 이미지 입력을 지원해야 합니다. |
| `messages[0][content][0][image_url][detail]` string 선택 | 이미지 입력을 분석할 때 사용할 해상도 힌트입니다. auto는 모델 기본값, low는 빠르고 저렴, high는 작은 글자·세부 묘사에 유리합니다. 모델이 지원하지 않으면 무시됩니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. 허용값`auto` `low` `high` |
| `messages[0][content][0][input_audio][data]` string 조건부 | type=input_audio일 때 음성 Base64 값. 음성 입력 지원 모델에서만 사용합니다. |
| `messages[0][content][0][input_audio][format]` string 조건부 | 음성 입력 형식. 모델에서 지원하는 형식을 사용합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `compact[window_pairs]` integer 선택 | sliding_window·relevance에서 모델에 보낼 대화쌍 수. 최소 1, 기본 10입니다. 기본값`10` 최솟값1 |

#### 2 API 요청

**POST** `/rest/llm/models`

- Bearer 인증
- multipart/form-data
- JSON · SSE 응답

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/models' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'content=안녕하세요.'
```

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": {
      "role": "assistant",
      "content": "안녕하세요, 질문에 답하고 글을 정리해 드리는 AI 도우미입니다."
    },
    "usage": {
      "prompt_tokens": 61,
      "completion_tokens": 21,
      "total_tokens": 82
    },
    "compacted_messages": [
      {
        "role": "system",
        "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다."
      },
      {
        "role": "user",
        "content": "한 문장으로 자기소개 해 줘."
      },
      {
        "role": "assistant",
        "content": "안녕하세요, 질문에 답하고 글을 정리해 드리는 AI 도우미입니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 5,
    "ms": 812,
    "pl_id": 12345
  }
}
```

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 입력 조건·전송 규칙

요청 본문은 form-data 항목으로 보냅니다. 배열·객체는 `messages[0][role]`, `compact[strategy]`처럼 항목 이름에 위치를 붙여 나눠 보냅니다. 아래 항목 외에 `top_p`, `seed`, `stop`, `tools`, `response_format` 같은 값은 보내도 결과에 그대로입니다.

### 사용 예시

#### 예시 1. 모델 목록부터 확인

처음 연동할 때 쓸 수 있는 모델 ID와 단가를 먼저 확인합니다. 인증키 없이도 호출할 수 있습니다.

- `data.models[].id` 중 하나를 대화 요청의 `model`에 그대로 넣습니다.
- `data.models[].price.input_point_per_1m`·`output_point_per_1m`으로 예상 비용을 계산합니다.

#### 예시 2. 질문 하나 보내기

가장 간단한 대화 요청입니다. 모델 ID와 질문만 보냅니다.

- 답변은 `data.message.content`에 있습니다.
- `api.cost`가 이번 요청에서 차감된 포인트입니다.

#### 예시 3. 이전 대화를 이어서 묻기

앞선 질문과 답변을 `messages`로 함께 보내 맥락을 이어 갑니다.

- 다음 요청에는 `data.compacted_messages`를 그대로 `messages`로 보내고 새 질문만 끝에 붙입니다.

### 응답 처리

**응답 형식** stream=true의 SSE는 생성문을 정리한 뒤 choices[].delta.content를 전송합니다. event: done에는 model, usage, cost, pl_id, compacted_messages가 포함되고 실패는 event: error로 전달됩니다. 토큰별 즉시 전송을 보장하지 않습니다.

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": { "role": "assistant", "content": "안녕하세요, 질문에 답하고 글을 정리해 드리는 AI 도우미입니다." },
    "usage": { "prompt_tokens": 61, "completion_tokens": 21, "total_tokens": 82 },
    "compacted_messages": [
      { "role": "system", "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다." },
      { "role": "user", "content": "한 문장으로 자기소개 해 줘." },
      { "role": "assistant", "content": "안녕하세요, 질문에 답하고 글을 정리해 드리는 AI 도우미입니다." }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 5, "ms": 812, "pl_id": 12345 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.message.content | String | 모델의 답변 본문입니다. |
| data.usage.prompt_tokens | Integer | 입력 토큰 수입니다. |
| data.usage.completion_tokens | Integer | 출력 토큰 수입니다. |
| data.compacted_messages | Array | 다음 턴에 `messages`로 그대로 보낼 대화 기록입니다. 이번 답변이 마지막에 붙어 있습니다. |
| api.cost | Integer | 이번 요청에서 차감된 포인트입니다. |

### 요금·이용 조건

서비스별 요금 조건 확인

### 관련 API

- [LLM 모델 카탈로그·가격·컨텍스트](https://apick.app/dev_guide/llm_models)
- [LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)
- [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)
- [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)
- [LLM 챗봇 구축 가이드](https://apick.app/dev_guide/llm_build_chatbot)

---

<a id="llm_models"></a>

## LLM 모델 카탈로그·가격·컨텍스트

![LLM 모델 카탈로그·가격·컨텍스트 엔드포인트·요금·요청 파라미터 정리](../images/api/llm_models.png)

> 공식 페이지: https://apick.app/dev_guide/llm_models · 분류: AI

대화 API에서 쓸 수 있는 30개 모델의 ID, 계열·크기, 멀티모달 지원 여부, 추천 용도, 1M 토큰당 입력·출력 단가(포인트), 최대 컨텍스트를 한 번에 조회합니다. 무료이며 인증키 없이도 호출할 수 있습니다.

**POST** `https://apick.app/rest/llm/models`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · 경로 1개 · 요금 서비스별 요금 조건 확인

### 이럴 때 씁니다

| 상황 | 보내는 값 |
|---|---|
| 대화 API의 `model`에 넣을 ID 찾기 | 아무 값 없이 호출하고 `data.models[].id`를 사용합니다. |
| 이미지를 읽는 모델만 고르기 | `multimodal=true` |
| 추론·코딩에 강한 모델 고르기 | `tag=reasoning` 또는 `tag=coder` |
| 대량 처리용 저렴한 모델 고르기 | `use_case=economy` |
| 긴 문서를 넣기 전에 한도 확인 | 응답의 `max_context`와 입력 길이를 비교합니다. |

### 모델 선택 가이드

| 용도 | 추천 모델 | 이유 |
|---|---|---|
| 일반 챗봇·간단한 질의응답·대량 처리 | `meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo` | 단가가 가장 낮은 편이라 짧은 답변을 많이 만들 때 적합합니다. |
| 업무 규칙을 지키는 상담·에이전트 | `meta-llama/Llama-3.3-70B-Instruct-Turbo` | 지시를 잘 따르고 응답이 빠릅니다. |
| 빠르고 경제적인 범용 대화·이미지 이해 | `deepseek-flash` | 1M 토큰 컨텍스트, 이미지 입력 지원. `speed=fast`면 생각 단계 없이 바로 답합니다. [DeepSeek 대화 가이드](https://apick.app/dev_guide/llm_deepseek) |
| 고난도 추론·코딩·긴 문서 분석 | `deepseek-pro` | 1M 토큰 컨텍스트. `speed=slow`로 깊게 생각한 답을 받습니다. |
| 복잡한 추론·정책 해석 | `deepseek-ai/DeepSeek-V4-Pro` (`tag: reasoning`) | 대화 요청에 `speed=slow`를 함께 보내면 단계적인 추론이 깊어집니다. |
| 코드 작성·리팩터링 | `Qwen/Qwen3-Coder-480B-A35B-Instruct-Turbo` (`tag: coder`) | 코딩 특화 모델입니다. |
| 이미지 이해 | `google/gemma-4-31B-it` · `Qwen/Qwen3-VL-30B-A3B-Instruct` | `multimodal: true` 모델만 이미지를 읽습니다. 이미지 전달 형식은 [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat)를 참고하세요. |

고른 `id`를 [/rest/llm/chat](https://apick.app/dev_guide/llm_chat)의 `model`에 넣으면 됩니다. 사용 방식별 안내는 [단발 호출](https://apick.app/dev_guide/llm_single), [멀티챗](https://apick.app/dev_guide/llm_multichat), [챗봇 구축](https://apick.app/dev_guide/llm_build_chatbot), [에이전트 구축](https://apick.app/dev_guide/llm_build_agent) 가이드를 참고하세요.

### 요청과 응답

#### API 요청

**POST** `/rest/llm/models`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/models' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'family=qwen'
```

```json
{
  "data": {
    "count": 1,
    "currency": "POINT",
    "price_unit": "1,000,000 토큰당 포인트 (input/output 별도 단가, 1포인트 = 1원, 부가세별도)",
    "billing_rule": "실제 입력·캐시·출력 토큰 사용량에 모델별 단가(price)를 곱하고 요청 합계에서 한 번 올림합니다. 사용량 미확정은 정산 보류합니다.",
    "token_mapping": {
      "prompt_tokens": "input",
      "completion_tokens": "output"
    },
    "examples": [],
    "models": [
      {
        "id": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
        "family": "llama",
        "size": "8B",
        "multimodal": false,
        "tag": null,
        "use_cases": [
          "economy"
        ],
        "price": {
          "input_point_per_1m": 92.3,
          "output_point_per_1m": 184.6,
          "cached_input_point_per_1m": 92.3,
          "checked_at": "2026-10-20T00:00:00.000Z",
          "available": true
        },
        "max_context": 131072
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 14,
    "pl_id": null
  }
}
```

##### 요청 파라미터 4개

| 파라미터 | 설명 |
|---|---|
| `family` string 선택 | 모델 계열 필터 (deepseek, qwen, glm, google, nvidia, llama, mistral, gpt-oss, moonshot, seed, mimo, phi) 예시`qwen` |
| `tag` string 선택 | 특수 태그 필터 — 'reasoning'(추론 특화) \| 'coder'(코딩 특화) |
| `use_case` string 선택 | 추천 용도 필터 — 'general' \| 'reasoning' \| 'coding' \| 'multimodal' \| 'economy' |
| `multimodal` boolean 선택 | 멀티모달(이미지 이해) 지원 여부 필터 (true/false) true/false로 보내며, 생략하면 서버 기본값이 적용됩니다. true = 이미지 입력을 함께 이해하는 모델만 요청한 경우, false = 텍스트 전용 모델만 요청한 경우입니다. 조회 필터로 쓰이며 응답의 모델 목록을 좁힙니다. |

#### 입력 조건·전송 규칙

모든 항목은 선택입니다. 여러 조건을 함께 보내면 모두 만족하는 모델만 돌려줍니다. 조건에 맞는 모델이 없으면 빈 목록(`count: 0`)을 받습니다.

### 사용 예시

#### 예시 1. 전체 모델 목록

필터 없이 호출해 30개 모델을 모두 받습니다. 앱 시작 시 한 번 받아 두고 모델 선택 화면에 씁니다.

- `data.count`가 받은 모델 수입니다.
- `data.models[].price.available`이 `false`인 모델은 단가가 `null`이니 잠시 후 다시 조회하거나 다른 모델을 고릅니다.

#### 예시 2. 이미지를 읽는 모델만

사진·영수증·화면 캡처를 함께 보내야 할 때 멀티모달 모델만 고릅니다.

- 모든 항목의 `data.models[].multimodal`이 `true`입니다.
- 고른 `id`로 대화 API에 `messages[0][content][0][type]`·`image_url` 형식을 보냅니다.

#### 예시 3. 추론 특화 모델만

정책 해석·수학·복잡한 판단처럼 깊은 추론이 필요한 작업에 쓸 모델을 고릅니다.

- `data.models[].tag`가 모두 `reasoning`입니다. 대화 요청에 `speed=slow`를 함께 보내면 추론이 깊어집니다.

#### 예시 4. 대량 처리용 경제형 모델

수천 건의 분류·요약처럼 단가가 중요한 작업용 모델을 고릅니다.

- `data.models[].price.output_point_per_1m`이 낮은 순으로 비교해 고릅니다.
- 긴 입력을 넣을 계획이면 `data.models[].max_context`도 함께 확인합니다.

### 응답 처리

단가는 환율에 따라 바뀔 수 있습니다. 비용을 미리 계산하려면 호출 직전에 조회한 값을 쓰고, 실제 차감액은 대화 응답의 `api.cost`로 확인하세요.

```json
{
  "data": {
    "count": 1,
    "currency": "POINT",
    "price_unit": "1,000,000 토큰당 포인트 (input/output 별도 단가, 1포인트 = 1원, 부가세별도)",
    "billing_rule": "실제 입력·캐시·출력 토큰 사용량에 모델별 단가(price)를 곱하고 요청 합계에서 한 번 올림합니다. 사용량 미확정은 정산 보류합니다.",
    "token_mapping": { "prompt_tokens": "input", "completion_tokens": "output" },
    "examples": [],
    "models": [
      {
        "id": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
        "family": "llama",
        "size": "8B",
        "multimodal": false,
        "tag": null,
        "use_cases": ["economy"],
        "price": { "input_point_per_1m": 92.3, "output_point_per_1m": 184.6, "cached_input_point_per_1m": 92.3, "checked_at": "2026-10-20T00:00:00.000Z", "available": true },
        "max_context": 131072
      }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 0, "ms": 14, "pl_id": null }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.count | Integer | 조건에 맞는 모델 수 |
| data.currency | String | 항상 `POINT`. 1포인트 = 1원(부가세 별도) |
| data.price_unit | String | 단가 단위 설명 |
| data.billing_rule | String | 정산 규칙 요약 |
| data.token_mapping | Object | 대화 응답의 `usage.prompt_tokens`는 입력, `usage.completion_tokens`는 출력 단가로 계산한다는 뜻입니다. |
| data.models[].id | String | 대화 API의 `model`에 그대로 넣는 값 |
| data.models[].family | String | 모델 계열 |
| data.models[].size | String | 크기 표시. 예: `8B`, `35B-MoE`, `flagship` |
| data.models[].multimodal | Boolean | 이미지 입력 지원 여부 |
| data.models[].tag | String/null | `reasoning`, `coder` 또는 `null` |
| data.models[].use_cases | Array | 추천 용도 목록 |
| data.models[].price.input_point_per_1m | Number | 입력 1M 토큰당 포인트 |
| data.models[].price.output_point_per_1m | Number | 출력 1M 토큰당 포인트 |
| data.models[].price.cached_input_point_per_1m | Number | 반복된 입력으로 할인되는 토큰의 1M당 포인트. 할인이 없는 모델은 입력 단가와 같습니다. |
| data.models[].price.available | Boolean | `false`면 지금 단가를 확인할 수 없어 단가 값이 `null`입니다. 잠시 후 다시 조회하거나 다른 모델을 고르세요. |
| data.models[].price.checked_at | String | 단가 확인 시각 |
| data.models[].max_context | Integer/null | 모델이 한 번에 받을 수 있는 최대 토큰 수(대화 기록 전체 포함). 확인할 수 없으면 `null`입니다. |
| api.cost | Integer | 항상 0 |

### 오류 코드

#### 업무 실패 응답 data.error

```json
{
  "data": {
    "error": "입력값을 확인해 주세요.",
    "success": 0
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 5
  }
}
```

### 요금·이용 조건

서비스별 요금 조건 확인

### 관련 API

- [LLM(대규모 언어 모델) 서비스](https://apick.app/dev_guide/llm)
- [LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)
- [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)
- [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)
- [LLM 챗봇 구축 가이드](https://apick.app/dev_guide/llm_build_chatbot)

---

<a id="llm_chat"></a>

## LLM 채팅 API 레퍼런스

![LLM 채팅 API 레퍼런스 엔드포인트·요금·요청 파라미터 정리](../images/api/llm_chat.png)

> 공식 페이지: https://apick.app/dev_guide/llm_chat · 분류: AI

선택한 모델에 질문이나 대화 기록을 보내고 답변을 받는 API의 전체 명세입니다. 입력 항목, 응답 필드, SSE 형식, 오류와 요금을 모두 정리했습니다.

**POST** `https://apick.app/rest/llm/chat`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · SSE · 경로 1개 · 요금 모델별 가격표 참고 · 요청당 기본 5P

### 상황별 가이드

| 목적 | 가이드 |
|---|---|
| 한 번 묻고 답 받기 | [단발 호출 가이드](https://apick.app/dev_guide/llm_single) |
| 여러 턴 대화 이어가기 | [멀티챗 가이드](https://apick.app/dev_guide/llm_multichat) |
| 대화 기록을 서버에 맡기기 | [대화 세션 관리](https://apick.app/dev_guide/llm_sessions) |
| DeepSeek Flash·Pro 쓰기 | [DeepSeek 대화 가이드](https://apick.app/dev_guide/llm_deepseek) |
| 말투·역할이 정해진 챗봇 | [챗봇 구축 가이드](https://apick.app/dev_guide/llm_build_chatbot) |
| 업무 규칙을 지키는 AI 비서 | [에이전트 구축 가이드](https://apick.app/dev_guide/llm_build_agent) |
| 모델 ID·단가 확인 | [모델 카탈로그](https://apick.app/dev_guide/llm_models) |

### 대화 기록과 compact

- 기본은 대화 기록을 저장하지 않습니다. 앱이 기록을 보관하고, 매 요청에 지금까지의 메시지를 `messages`로 보냅니다. 기록을 서버에 맡기려면 `session_id`를 씁니다([대화 세션 관리](https://apick.app/dev_guide/llm_sessions)).
- `session_id`를 쓰면 응답에 `compacted_messages` 대신 `data.session`이 오고, compact는 모델에 보내는 대화에만 적용됩니다. 세션에는 줄이지 않은 대화가 남습니다.
- 응답의 `data.compacted_messages`를 다음 요청의 `messages`로 그대로 쓰고, 끝에 새 `user` 메시지만 붙이세요. 받은 답변을 직접 이어 붙이면 compact가 적용된 기록과 어긋납니다.
- `compacted_messages`의 맨 앞에는 `system` 메시지가 있습니다. `system`을 보내지 않았다면 기본 한국어 지시문이 들어 있습니다.
- `sliding_window`: `system` 메시지는 모두 남기고, 질문·답변 쌍은 최근 `window_pairs`개만 모델에 보냅니다. `compacted_messages`도 같은 범위로 줄어듭니다.
- `relevance`: 최근 2쌍과, 마지막 질문에 답하는 데 필요한 이전 쌍을 골라 `window_pairs`개 이내로 모델에 보냅니다. `compacted_messages`에는 다음 질문에서 다시 고를 수 있도록 최근 50쌍까지 남습니다.
- 요약해서 줄이는 방식은 없습니다. 아주 긴 대화는 앞부분을 대화 API로 따로 요약한 뒤 그 결과를 `system`에 넣어 대체하세요.

### SSE 스트림 받기

`stream=true`로 보내면 아래 순서로 이벤트가 옵니다. 답변 전체가 첫 `data` 이벤트 하나에 담겨 오므로, 글자 단위로 나눠 받는 용도가 아니라 SSE 클라이언트로 받아야 하는 환경에서 씁니다.

| 순서 | 이벤트 | 내용 |
|---|---|---|
| 1 | `data: {...}` | `choices[0].delta.content`에 답변 본문 전체가 들어 있습니다. |
| 2 | `event: done` | `model`, `usage`, `cost`(차감 포인트), `pl_id`, `compacted_messages`(세션 대화면 `session`)가 들어 있습니다. 이 이벤트를 받으면 연결이 닫힙니다. |
| 실패 시 | `event: error` | `msg`에 실패 사유가 들어 있습니다. `done`을 받지 못했다면 차감 여부를 포인트 사용 내역에서 확인한 뒤 다시 요청하세요. |

```
data: {"choices":[{"delta":{"content":"옛날 어느 바닷가 마을에..."}}]}

event: done
data: {"model":"meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo","usage":{"prompt_tokens":64,"completion_tokens":512,"total_tokens":576},"cost":5,"pl_id":12345,"compacted_messages":[...]}
```

### 요금

입력·출력 토큰 수 × 모델별 1M 토큰당 단가로 정산합니다. 요청 합계는 포인트 단위로 올림합니다. 요청당 기본요금 5P가 최소액입니다. `relevance`에서 이전 대화를 고르는 데 쓴 사용량도 같은 요청에 합산됩니다. 모델별 단가는 [모델 카탈로그](https://apick.app/dev_guide/llm_models)의 `price`에서 확인합니다.

### 요청과 응답

#### API 요청

**POST** `/rest/llm/chat`

- Bearer 인증
- multipart/form-data
- JSON · SSE 응답

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string "model=${APICK_MODEL}" \
  --form-string 'content=한 문장으로 자기소개 해 줘.'
```

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": {
      "role": "assistant",
      "content": "반갑습니다. 질문에 답하고 글을 정리해 드리는 AI 도우미입니다."
    },
    "usage": {
      "prompt_tokens": 62,
      "completion_tokens": 20,
      "total_tokens": 82
    },
    "compacted_messages": [
      {
        "role": "system",
        "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다."
      },
      {
        "role": "user",
        "content": "한 문장으로 자기소개 해 줘."
      },
      {
        "role": "assistant",
        "content": "반갑습니다. 질문에 답하고 글을 정리해 드리는 AI 도우미입니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 5,
    "ms": 482,
    "pl_id": 12345
  }
}
```

##### 요청 파라미터 32개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `model` string 필수 | 모델 id (llm_models Tool로 조회 가능, 예: openai/gpt-oss-120b) 예시`모델_목록에서_선택한_ID` |
| `content` string 조건부 | 단발 입력 — 사용자 메시지 한 건만 보내는 간편 형태. messages 와 둘 중 하나는 필수 예시`한 문장으로 자기소개 해 줘.` |
| `messages[0][role]` string 조건부 | 각 메시지의 작성자. messages를 사용하면 각 항목에 필요합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `messages[0][content]` string 조건부 | 각 메시지의 본문. 0부터 연속된 인덱스로 대화 순서를 전달합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[1][role]` string 조건부 | 두 번째 메시지 역할. 대화 순서대로 번호를 늘립니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[1][content]` string 조건부 | 두 번째 메시지 내용. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[2][role]` string 조건부 | 세 번째 메시지 역할. 마지막 메시지는 보통 이번에 묻는 user 메시지입니다. |
| `messages[2][content]` string 조건부 | 세 번째 메시지 내용. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][0][type]` string 조건부 | 여러 종류의 콘텐츠를 담을 때 항목의 종류. 같은 메시지의 content 문자열과 함께 보낼 수 없습니다. 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image_url = 이미지 주소를 담은 콘텐츠 조각입니다. 텍스트와 함께 보낼 수 있습니다. input_audio = 음성 입력을 담은 콘텐츠 조각입니다. 지원 모델에서만 사용할 수 있습니다. 허용값`text` `image_url` `input_audio` |
| `messages[0][content][0][text]` string 조건부 | 콘텐츠 항목이 text일 때 실제 텍스트입니다. 빈 문자열은 허용되지 않으며, 같은 메시지의 다른 콘텐츠와 순서대로 결합됩니다. |
| `messages[0][content][1][type]` string 조건부 | 두 번째 조각의 종류. 이미지면 image_url. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][1][image_url][url]` string 조건부 | 이미지 주소. 로그인 없이 누구나 열 수 있는 https 주소를 넣습니다. |
| `system` string 선택 | system 프롬프트 (역할·페르소나·정책·배경지식). 미지정 시 기본 한국어 어시스턴트 프롬프트가 적용됩니다 |
| `compact[strategy]` string 선택 | 대화 유지 방식. none은 전체 유지, sliding_window는 최근 대화쌍을 유지, relevance는 최근 대화쌍과 마지막 질문에 필요한 이전 대화쌍만 모델에 보냅니다. 가능한 값은 3가지입니다. none = 해당 옵션을 적용하지 않는 값입니다. 생략했을 때의 기본 동작과 같습니다. sliding_window = 최근 대화쌍만 유지하는 압축 방식입니다. 오래된 대화는 모델에 전달되지 않습니다. relevance = 검색어와의 관련도가 높은 순서로 정렬하는 값입니다. 기본 정렬로 가장 많이 쓰입니다. 허용값`none` `sliding_window` `relevance` 기본값`none` |
| `compact[window_pairs]` integer 선택 | sliding_window·relevance에서 모델에 보낼 대화쌍 수. 최소 1, 기본 10입니다. 기본값`10` 최솟값1 |
| `temperature` number 선택 | 출력 다양성 0.0~2.0. 낮을수록 재현성, 높을수록 창의성 (미지정 시 모델 기본값) |
| `max_tokens` integer 선택 | 응답 최대 토큰. 미지정 시 모델 컨텍스트 기반 안전 상한으로 자동 설정, 명시한 값은 클램프 없이 그대로 적용 |
| `speed` string 선택 | 응답 속도/추론 깊이 — 'fast'(얕게, 빠름) \| 'medium' \| 'slow'(깊게, 느림). 한글 '빠름'\|'중간'\|'느림' 허용. 추론 특화 모델에서 효과가 큽니다 |
| `thinking` boolean 선택 | 생각 모드 켜기·끄기(deepseek-flash·deepseek-pro 전용). true면 생각한 뒤 답하고 false면 바로 답합니다. 보내면 speed보다 우선합니다. 다른 모델에 보내면 400입니다. |
| `thinking_effort` string 선택 | 생각 깊이 low·high·max(DeepSeek 모델 전용). 보내면 생각 모드가 켜집니다. thinking=false와 함께 보내면 400입니다. 가능한 값은 3가지입니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. false = 조건이 성립하지 않음을 뜻하는 값입니다. 이 필드가 항상 false인 경로에서는 정상 응답의 고정값입니다. |
| `include_reasoning` boolean 선택 | true면 생각 과정을 data.message.reasoning_content로 함께 돌려줍니다(DeepSeek 모델 전용). 기본 false. true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `stream` boolean 선택 | true이면 SSE 응답을 받습니다. false이면 완성된 JSON 응답을 받습니다. 생성된 내용을 정리한 뒤 전송하며 토큰별 전송을 보장하지 않습니다. 기본값`false` |
| `session_id` string 선택 | 대화 세션 ID. 보내면 저장된 대화 뒤에 이번 메시지를 붙여 모델에 보내고 답변을 세션에 저장합니다. 이때 content·messages에는 이번 턴의 새 메시지만 넣고, system 메시지는 넣지 않습니다(system 항목으로 바꿉니다). |
| `messages` array 선택 | OpenAI 형식 [{role, content}] 배열. role 은 'system'\|'user'\|'assistant'. content 와 둘 중 하나는 필수, 동시 지정 시 messages 우선. 멀티턴 대화는 응답의 compacted_messages 를 다음 턴에 그대로 전송 |
| `compact` object 선택 | 히스토리 압축 옵션 { strategy: 'none'(기본) \| 'sliding_window' \| 'relevance', window_pairs: 유지할 user/assistant 페어 수 (기본 10, 최소 1) }. relevance 는 최근 대화와 함께 최신 질문에 필요한 이전 대화를 골라 남긴다. 긴 대화의 input 토큰 누적 방지 |
| `messages[0][name]` string 선택 | 메시지 작성자의 이름. 사용하는 모델의 지원 여부를 확인하세요. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][0][image_url][url]` string 조건부 | type=image_url일 때 이미지 URL 또는 data URL. 모델이 이미지 입력을 지원해야 합니다. |
| `messages[0][content][0][image_url][detail]` string 선택 | 이미지 입력을 분석할 때 사용할 해상도 힌트입니다. auto는 모델 기본값, low는 빠르고 저렴, high는 작은 글자·세부 묘사에 유리합니다. 모델이 지원하지 않으면 무시됩니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. 허용값`auto` `low` `high` |
| `messages[0][content][0][input_audio][data]` string 조건부 | type=input_audio일 때 음성 Base64 값. 음성 입력 지원 모델에서만 사용합니다. |
| `messages[0][content][0][input_audio][format]` string 조건부 | 음성 입력 형식. 모델에서 지원하는 형식을 사용합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `message[role]` string 선택 | 단일 메시지 객체의 역할. content 대신 객체로 보낼 때 사용합니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `message[content]` string 선택 | 단일 메시지 방식에서 사용하는 본문입니다. 문자열 또는 콘텐츠 배열을 받으며, messages 배열과 동시에 보내지 마세요. |

#### 입력 조건·전송 규칙

배열·객체는 항목 이름에 위치를 붙여 나눠 보냅니다. 예를 들어 세 번째 메시지는 `messages[2][role]`, `messages[2][content]`입니다. 번호는 0부터 빠짐없이 이어서 씁니다. 표에 없는 `top_p`, `seed`, `stop`, `tools`, `response_format` 같은 값은 보내도 결과에 그대로입니다.

### 사용 예시

#### 예시 1. 지시문과 함께 단발 질문

`system`으로 답의 형식을 정하고 질문 한 건을 보냅니다.

- 답변은 `data.message.content`, 사용 토큰은 `data.usage.prompt_tokens`·`completion_tokens`입니다.
- `data.result`가 0이면 `data.msg`와 `data.hint`를 보고 입력을 고칩니다.

#### 예시 2. 긴 대화를 최근 10쌍만 보내기

대화가 길어져 입력 토큰이 늘어날 때 `sliding_window`로 최근 대화만 모델에 보냅니다.

- `data.compacted_messages`를 다음 요청의 `messages`로 그대로 보냅니다. 오래된 대화는 이미 빠져 있습니다.

#### 예시 3. 이미지와 질문을 함께 보내기

멀티모달 모델에 이미지 주소와 질문을 한 메시지로 보냅니다. 이미지는 로그인 없이 열리는 https 주소여야 합니다.

- `multimodal: true`가 아닌 모델에 보내면 이미지를 읽지 못합니다. 모델 카탈로그에서 먼저 확인합니다.

#### 예시 4. SSE로 받기

이미 SSE 클라이언트를 쓰는 환경에서 `stream=true`로 받습니다.

- 첫 `data` 이벤트의 `choices[0].delta.content`에 답변 전체가 옵니다.
- `event: done`의 `cost`가 차감 포인트, `compacted_messages`가 다음 턴 기록입니다.

#### 예시 5. 복잡한 판단을 깊게 추론

정책 해석·계산처럼 단계적 추론이 필요하면 추론 모델에 `speed=slow`를 보냅니다. 응답까지 몇 분이 걸릴 수 있습니다.

- `data.usage.completion_tokens`가 커질수록 비용이 늘어납니다. `api.cost`로 실제 차감액을 확인합니다.

### 응답 처리

**응답 형식** stream=true의 SSE는 생성문을 정리한 뒤 choices[].delta.content를 전송합니다. event: done에는 model, usage, cost, pl_id, compacted_messages가 포함되고 실패는 event: error로 전달됩니다. 토큰별 즉시 전송을 보장하지 않습니다.

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": { "role": "assistant", "content": "반갑습니다. 질문에 답하고 글을 정리해 드리는 AI 도우미입니다." },
    "usage": { "prompt_tokens": 62, "completion_tokens": 20, "total_tokens": 82 },
    "compacted_messages": [
      { "role": "system", "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다." },
      { "role": "user", "content": "한 문장으로 자기소개 해 줘." },
      { "role": "assistant", "content": "반갑습니다. 질문에 답하고 글을 정리해 드리는 AI 도우미입니다." }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 5, "ms": 482, "pl_id": 12345 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.model | String | 답변한 모델 ID |
| data.message.role | String | 항상 `assistant` |
| data.message.content | String | 답변 본문 |
| data.usage.prompt_tokens | Integer | 입력 토큰 수(입력 단가 적용) |
| data.usage.completion_tokens | Integer | 출력 토큰 수(출력 단가 적용) |
| data.usage.total_tokens | Integer | 입력 + 출력 토큰 수 |
| data.usage.reasoning_tokens | Integer | 생각에 쓴 토큰 수. `completion_tokens`에 이미 들어 있습니다. 생각하는 모델에서만 나옵니다. |
| data.message.reasoning_content | String | `include_reasoning=true`일 때 생각 과정 |
| data.compacted_messages | Array | 다음 요청의 `messages`로 그대로 보낼 대화 기록. compact를 적용한 기록 끝에 이번 답변이 붙어 있습니다. `session_id`를 보낸 요청에는 없습니다. |
| data.session.session_id | String | 세션 대화일 때 그 세션 ID |
| data.session.saved | Boolean | 이번 질문·답변을 세션에 저장했으면 `true`. `false`면 답변은 정상이지만 세션에는 남지 않았으니 다음 요청에 이번 내용을 함께 보내세요. |
| data.session.message_count | Integer | 세션에 저장된 메시지 수(`system` 제외) |
| data.session.expires_at | String | 세션이 지워지는 시각(ISO 8601). 대화할 때마다 7일 뒤로 늘어납니다. |
| data.result | Integer | 1 성공, 0 실패 |
| data.msg | String | 실패 사유. 성공하면 빈 문자열 |
| data.hint | String | 잘못된 `model`·`speed`·`compact` 값으로 실패했을 때 고치는 방법 |
| data.retryable | Boolean | 502 실패에서 `true`면 잠시 후 같은 요청을 다시 보내도 됩니다. |
| api.cost | Integer | 이번 요청에서 차감된 포인트. 실패하면 0 |
| api.ms | Integer | 처리 시간(밀리초) |
| api.pl_id | Integer/null | 포인트 사용 내역 번호 |

### 오류 코드

| HTTP | data.msg | 대처 |
|---|---|---|
| 400 | model required | `model`을 보내세요. |
| 400 | unsupported model (text-generation 카탈로그 외) | 모델 카탈로그의 `id`를 그대로 쓰세요. |
| 400 | content/message/messages required | `content` 또는 `messages`를 보내세요. |
| 400 | unsupported speed | `fast`·`medium`·`slow`(또는 한글 값)만 씁니다. |
| 400 | unknown compact.strategy | `none`·`sliding_window`·`relevance`만 씁니다. |
| 400 | 세션 대화의 messages[] 에는 role:system 을 넣지 않습니다. | 지시문은 `system` 항목으로 보내세요. |
| 404 | 세션을 찾을 수 없습니다. … | 만료(마지막 사용 후 7일)·삭제됐거나 다른 계정의 세션입니다. 새 세션을 만드세요. |
| 409 | 이 세션은 다른 요청을 처리하는 중입니다. … | 같은 세션의 앞 요청이 끝난 뒤 보내세요. 한 세션은 한 번에 한 요청만 처리합니다. |
| 400 | thinking_effort 는 'low' \| 'high' \| 'max' 만 허용 | `thinking`·`thinking_effort`·`include_reasoning` 값과 모델(DeepSeek 전용)을 확인하세요. |
| 402 | 잔액 부족 (최소 1포인트 필요) | 포인트를 충전한 뒤 다시 요청하세요. |
| 402 | 잔액 부족 (진행 중인 요청의 예상 청구를 뺀 사용 가능 …) | 동시에 보낸 요청은 각 요청의 예상 최대 금액을 함께 잔액에서 확인합니다. 앞 요청이 끝난 뒤 보내거나 충전하세요. |
| 402 | payment failed after call | 포인트 차감을 마치지 못했습니다. 잔액을 확인한 뒤 다시 요청하세요. |
| 500 | 서비스 설정 확인이 어렵습니다. | 잠시 후 다시 시도하고, 계속되면 문의하세요. |
| 503 | 현재 이용 요금 확인이 어렵습니다. … | 잠시 후 다시 요청하세요. 요금 차감 없음. |
| 502 | 외부 처리 서비스 응답 오류 | `data.retryable`이 `true`면 1~2초 뒤 한 번만 다시 보내세요. 요금 차감 없음. |

400·402·404·409·500·502·503 실패는 모두 `api.cost`가 0입니다. 같은 요청을 무한히 반복하지 말고, 400·402는 입력이나 잔액을 고친 뒤 보내세요.

### 요금·이용 조건

모델별 가격표 참고 · 요청당 기본 5P

### 관련 API

- [LLM(대규모 언어 모델) 서비스](https://apick.app/dev_guide/llm)
- [LLM 모델 카탈로그·가격·컨텍스트](https://apick.app/dev_guide/llm_models)
- [LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)
- [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)
- [LLM 챗봇 구축 가이드](https://apick.app/dev_guide/llm_build_chatbot)

---

<a id="llm_single"></a>

## LLM 단발 호출 가이드

![LLM 단발 호출 가이드 엔드포인트·요금·요청 파라미터 정리](../images/api/llm_single.png)

> 공식 페이지: https://apick.app/dev_guide/llm_single · 분류: AI

질문 하나를 보내고 답 하나를 받는 가장 간단한 호출 방법입니다. 이전 대화를 기억할 필요가 없을 때 model과 content만 보내면 됩니다.

**POST** `https://apick.app/rest/llm/chat`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · SSE · 경로 1개 · 요금 모델별 가격표 참고 · 요청당 기본 5P

### 이런 상황에 사용하세요

| 상황 | 단발 호출이 맞는 이유 |
|---|---|
| 상품 설명·이메일 본문 자동 작성 | 건마다 독립적으로 만들면 됩니다. |
| 리뷰·댓글 감성 분류, 문의 유형 분류 | 한 건씩 판단하며 앞 건의 맥락이 필요 없습니다. |
| 문장 번역·요약 | 원문과 결과가 한 번에 끝납니다. |
| 문장에서 이름·날짜·금액 같은 값 뽑기 | 정해진 형식으로 한 번 답하면 됩니다. |

앞선 대화를 이어가야 하면 [멀티챗 가이드](https://apick.app/dev_guide/llm_multichat), 말투·역할이 정해진 챗봇은 [챗봇 구축 가이드](https://apick.app/dev_guide/llm_build_chatbot)를 보세요.

### system으로 답 모양 정하기

단발 호출에서도 `system` 한 줄로 답의 형식과 길이를 고정할 수 있습니다. 아래 지시문을 그대로 넣어 시작해 보세요.

| 목적 | system 지시문 | 함께 보낼 값 |
|---|---|---|
| JSON으로 분류 | 사용자 문장의 감성을 분류합니다. 다음 JSON만 출력하세요. 설명 금지. {"sentiment":"positive\|negative\|neutral","confidence":0.0~1.0} | `temperature=0.1`, `max_tokens=64` |
| 짧은 답 | 답은 반드시 1문장, 50자 이내로 작성하세요. | `max_tokens=80` |
| 번역 | 자연스러운 영어로 번역합니다. 번역문만 출력하고 원문이나 설명을 덧붙이지 마세요. | `temperature=0.3` |
| 값 추출 | 문장에서 날짜(YYYY-MM-DD)와 금액(숫자)만 뽑아 {"date":"","amount":0} JSON으로 출력하세요. 없으면 null. | `temperature=0.1` |

JSON을 받을 때는 `data.message.content`에서 첫 `{`부터 마지막 `}`까지만 잘라 파싱하면 앞뒤에 문장이 붙어도 안전하게 읽을 수 있습니다.

### 실패 처리

| HTTP | 뜻 | 앱에서 할 일 |
|---|---|---|
| 400 | 입력 오류(모델 ID, 빈 질문 등) | 다시 보내지 말고 `data.msg`·`data.hint`를 보고 입력을 고칩니다. |
| 402 | 잔액 부족 | 충전 안내를 보여 줍니다. |
| 502 | 일시적 처리 실패 | `data.retryable`이 `true`면 1~2초 뒤 한 번만 다시 보냅니다. |

실패한 요청은 요금 차감 없음(`api.cost` 0). 추론 모델이나 긴 답변은 몇 분이 걸릴 수 있으니 클라이언트 시간 제한을 넉넉히(최대 10분) 두세요.

### 요청과 응답

#### API 요청

**POST** `/rest/llm/chat`

- Bearer 인증
- multipart/form-data
- JSON · SSE 응답

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string "model=${APICK_MODEL}" \
  --form-string 'content=한 문장으로 자기소개 해 줘.'
```

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": {
      "role": "assistant",
      "content": "{\"sentiment\":\"positive\",\"confidence\":0.95}"
    },
    "usage": {
      "prompt_tokens": 74,
      "completion_tokens": 14,
      "total_tokens": 88
    },
    "compacted_messages": [
      {
        "role": "system",
        "content": "사용자 문장의 감성을 분류합니다. 다음 JSON만 출력하세요. 설명 금지. {\"sentiment\":\"positive|negative|neutral\",\"confidence\":0.0~1.0}"
      },
      {
        "role": "user",
        "content": "이 상품 정말 최고예요! 배송도 빨랐어요."
      },
      {
        "role": "assistant",
        "content": "{\"sentiment\":\"positive\",\"confidence\":0.95}"
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 5,
    "ms": 640,
    "pl_id": 12345
  }
}
```

##### 요청 파라미터 22개 · 필수 2

| 파라미터 | 설명 |
|---|---|
| `model` string 필수 | 모델 id (llm_models Tool로 조회 가능, 예: openai/gpt-oss-120b) 예시`모델_목록에서_선택한_ID` |
| `content` string 필수 | 단발 입력 — 사용자 메시지 한 건만 보내는 간편 형태. messages 와 둘 중 하나는 필수 예시`한 문장으로 자기소개 해 줘.` |
| `system` string 선택 | system 프롬프트 (역할·페르소나·정책·배경지식). 미지정 시 기본 한국어 어시스턴트 프롬프트가 적용됩니다 |
| `temperature` number 선택 | 출력 다양성 0.0~2.0. 낮을수록 재현성, 높을수록 창의성 (미지정 시 모델 기본값) |
| `max_tokens` integer 선택 | 응답 최대 토큰. 미지정 시 모델 컨텍스트 기반 안전 상한으로 자동 설정, 명시한 값은 클램프 없이 그대로 적용 |
| `speed` string 선택 | 응답 속도/추론 깊이 — 'fast'(얕게, 빠름) \| 'medium' \| 'slow'(깊게, 느림). 한글 '빠름'\|'중간'\|'느림' 허용. 추론 특화 모델에서 효과가 큽니다 |
| `messages` array 선택 | OpenAI 형식 [{role, content}] 배열. role 은 'system'\|'user'\|'assistant'. content 와 둘 중 하나는 필수, 동시 지정 시 messages 우선. 멀티턴 대화는 응답의 compacted_messages 를 다음 턴에 그대로 전송 |
| `compact` object 선택 | 히스토리 압축 옵션 { strategy: 'none'(기본) \| 'sliding_window' \| 'relevance', window_pairs: 유지할 user/assistant 페어 수 (기본 10, 최소 1) }. relevance 는 최근 대화와 함께 최신 질문에 필요한 이전 대화를 골라 남긴다. 긴 대화의 input 토큰 누적 방지 |
| `messages[0][role]` string 조건부 | 각 메시지의 작성자. messages를 사용하면 각 항목에 필요합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `messages[0][content]` string 조건부 | 각 메시지의 본문. 0부터 연속된 인덱스로 대화 순서를 전달합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][name]` string 선택 | 메시지 작성자의 이름. 사용하는 모델의 지원 여부를 확인하세요. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][0][type]` string 조건부 | 여러 종류의 콘텐츠를 담을 때 항목의 종류. 같은 메시지의 content 문자열과 함께 보낼 수 없습니다. 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image_url = 이미지 주소를 담은 콘텐츠 조각입니다. 텍스트와 함께 보낼 수 있습니다. input_audio = 음성 입력을 담은 콘텐츠 조각입니다. 지원 모델에서만 사용할 수 있습니다. 허용값`text` `image_url` `input_audio` |
| `messages[0][content][0][text]` string 조건부 | 콘텐츠 항목이 text일 때 실제 텍스트입니다. 빈 문자열은 허용되지 않으며, 같은 메시지의 다른 콘텐츠와 순서대로 결합됩니다. |
| `messages[0][content][0][image_url][url]` string 조건부 | type=image_url일 때 이미지 URL 또는 data URL. 모델이 이미지 입력을 지원해야 합니다. |
| `messages[0][content][0][image_url][detail]` string 선택 | 이미지 입력을 분석할 때 사용할 해상도 힌트입니다. auto는 모델 기본값, low는 빠르고 저렴, high는 작은 글자·세부 묘사에 유리합니다. 모델이 지원하지 않으면 무시됩니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. 허용값`auto` `low` `high` |
| `messages[0][content][0][input_audio][data]` string 조건부 | type=input_audio일 때 음성 Base64 값. 음성 입력 지원 모델에서만 사용합니다. |
| `messages[0][content][0][input_audio][format]` string 조건부 | 음성 입력 형식. 모델에서 지원하는 형식을 사용합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `message[role]` string 선택 | 단일 메시지 객체의 역할. content 대신 객체로 보낼 때 사용합니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `message[content]` string 선택 | 단일 메시지 방식에서 사용하는 본문입니다. 문자열 또는 콘텐츠 배열을 받으며, messages 배열과 동시에 보내지 마세요. |
| `compact[strategy]` string 선택 | 대화 유지 방식. none은 전체 유지, sliding_window는 최근 대화쌍을 유지, relevance는 최근 대화쌍과 마지막 질문에 필요한 이전 대화쌍만 모델에 보냅니다. 가능한 값은 3가지입니다. none = 해당 옵션을 적용하지 않는 값입니다. 생략했을 때의 기본 동작과 같습니다. sliding_window = 최근 대화쌍만 유지하는 압축 방식입니다. 오래된 대화는 모델에 전달되지 않습니다. relevance = 검색어와의 관련도가 높은 순서로 정렬하는 값입니다. 기본 정렬로 가장 많이 쓰입니다. 허용값`none` `sliding_window` `relevance` 기본값`none` |
| `compact[window_pairs]` integer 선택 | sliding_window·relevance에서 모델에 보낼 대화쌍 수. 최소 1, 기본 10입니다. 기본값`10` 최솟값1 |
| `stream` boolean 선택 | true이면 SSE 응답을 받습니다. false이면 완성된 JSON 응답을 받습니다. 생성된 내용을 정리한 뒤 전송하며 토큰별 전송을 보장하지 않습니다. 기본값`false` |

##### 응답 필드 21개

| 응답 필드 | 설명 |
|---|---|
| `data.model` string | 응답을 생성한 모델 ID입니다. 요청에서 지정한 모델과 같으며, 모델 목록 API의 id 값과 비교해 확인합니다. |
| `data.message` object | 모델이 생성한 응답 메시지 묶음입니다. 작성자 역할과 답변 본문이 들어 있습니다. |
| `data.usage` object | 이번 응답의 토큰 사용량 묶음입니다. 입력·출력·합계 토큰 수가 들어 있으며 과금 계산의 기준이 됩니다. |
| `data.compacted_messages` array | 문맥 압축으로 요약된 이전 메시지 목록입니다. 대화가 길어져 오래된 메시지를 압축했을 때 포함됩니다. |
| `data.ic_id` string | 이번 조회에 부여된 식별자입니다. 같은 요청의 결과를 추적하거나 문의할 때 사용하며, 값이 없으면 null입니다. null 허용. |
| `data.result` integer | 조회 결과 본문입니다. 서비스가 찾은 실제 데이터가 들어 있으며, 자료가 없거나 조회에 실패하면 null이거나 필드가 생략됩니다. |
| `data.msg` string | 처리 결과를 사람이 읽을 수 있는 문장으로 설명합니다. 성공·실패 사유가 담기며, 오류 코드는 별도 필드에서 확인합니다. |

**하위 필드 7개 더 보기**

| 응답 필드 | 설명 |
|---|---|
| `data.message.role` string | 메시지 작성자 역할입니다. 응답에서는 assistant입니다. |
| `data.message.content` string | 모델이 생성한 답변 텍스트입니다. |
| `data.usage.prompt_tokens` integer | 입력(프롬프트)에 사용한 토큰 수입니다. 과금 계산의 입력 단가에 적용됩니다. |
| `data.usage.completion_tokens` integer | 출력(응답)에 사용한 토큰 수입니다. 과금 계산의 출력 단가에 적용됩니다. |
| `data.usage.total_tokens` integer | 입력과 출력 토큰을 합한 수입니다. 숫자로 오며, 단위·범위는 같은 응답의 다른 필드나 이 문서의 설명을 확인하세요. |
| `data.compacted_messages[].role` string | 압축된 이전 메시지의 작성자 역할입니다. |
| `data.compacted_messages[].content` string | 문맥 압축으로 요약된 이전 메시지 내용입니다. |

#### 입력 조건·전송 규칙

전체 입력 항목은 [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat)에 있습니다.

### 사용 예시

#### 예시 1. 리뷰 감성을 JSON으로 분류

리뷰 한 건씩 정해진 JSON으로 분류합니다. 같은 입력에 같은 답이 나오도록 `temperature`를 낮춥니다.

- `data.message.content`에서 첫 `{`부터 마지막 `}`까지 잘라 JSON으로 읽습니다.
- 읽기에 실패하면 같은 요청을 한 번 더 보내거나 수동 확인 목록으로 넘깁니다.

#### 예시 2. 문장 번역

번역문만 받도록 `system`에 지시합니다.

- 번역문은 `data.message.content`에 있습니다.

#### 예시 3. 한 문장으로 짧게 답하기

알림·툴팁처럼 짧은 답만 필요하면 문장 수 지시와 `max_tokens`를 함께 씁니다.

- `data.usage.completion_tokens`가 작을수록 비용이 줄어듭니다.

### 응답 처리

**응답 형식** stream=true의 SSE는 생성문을 정리한 뒤 choices[].delta.content를 전송합니다. event: done에는 model, usage, cost, pl_id, compacted_messages가 포함되고 실패는 event: error로 전달됩니다. 토큰별 즉시 전송을 보장하지 않습니다.

답변은 `data.message.content`, 차감 포인트는 `api.cost`입니다. 단발 호출에서는 `data.compacted_messages`를 쓰지 않아도 됩니다.

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": { "role": "assistant", "content": "{\"sentiment\":\"positive\",\"confidence\":0.95}" },
    "usage": { "prompt_tokens": 74, "completion_tokens": 14, "total_tokens": 88 },
    "compacted_messages": [
      { "role": "system", "content": "사용자 문장의 감성을 분류합니다. 다음 JSON만 출력하세요. 설명 금지. {\"sentiment\":\"positive|negative|neutral\",\"confidence\":0.0~1.0}" },
      { "role": "user", "content": "이 상품 정말 최고예요! 배송도 빨랐어요." },
      { "role": "assistant", "content": "{\"sentiment\":\"positive\",\"confidence\":0.95}" }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 5, "ms": 640, "pl_id": 12345 }
}
```

### 요금·이용 조건

모델별 가격표 참고 · 요청당 기본 5P

### 관련 API

- [LLM(대규모 언어 모델) 서비스](https://apick.app/dev_guide/llm)
- [LLM 모델 카탈로그·가격·컨텍스트](https://apick.app/dev_guide/llm_models)
- [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)
- [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)
- [LLM 챗봇 구축 가이드](https://apick.app/dev_guide/llm_build_chatbot)

---

<a id="llm_multichat"></a>

## LLM 멀티챗 가이드

![LLM 멀티챗 가이드 엔드포인트·요금·요청 파라미터 정리](../images/api/llm_multichat.png)

> 공식 페이지: https://apick.app/dev_guide/llm_multichat · 분류: AI

이전 대화를 이어 가며 질문하는 방법입니다. 대화 기록은 저장되지 않으므로, 앱이 기록을 보관하고 매 요청에 messages로 함께 보냅니다.

**POST** `https://apick.app/rest/llm/chat`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · SSE · 경로 1개 · 요금 모델별 가격표 참고 · 요청당 기본 5P

### 이런 상황에 사용하세요

| 상황 | 이전 대화가 필요한 이유 |
|---|---|
| 코드 설명 → 수정 요청 → 다시 설명 | 앞에서 보여 준 코드와 피드백을 알아야 합니다. |
| 번역 후 "좀 더 공손하게" 같은 수정 | 원문과 첫 번역이 맥락입니다. |
| 여행·운동·학습 계획 세우기 | 앞에서 고른 조건을 반영해 다음을 제안합니다. |
| 문서 하나를 두고 여러 번 질문 | 첫 메시지에 넣은 문서를 계속 참고합니다. |

역할·말투·회사 정책처럼 매번 같은 배경지식이 필요하면 [챗봇 구축](https://apick.app/dev_guide/llm_build_chatbot), [에이전트 구축](https://apick.app/dev_guide/llm_build_agent) 가이드를 함께 보세요.

### 대화를 이어 가는 순서

| 단계 | 할 일 |
|---|---|
| 1 | 앱에 사용자별 대화 기록(빈 목록)을 만듭니다. |
| 2 | 기록 끝에 새 `user` 메시지를 붙여 전체를 `messages[0]`부터 순서대로 보냅니다. |
| 3 | 응답의 `data.compacted_messages`로 기록을 **통째로 바꿉니다**. 이번 답변은 이미 끝에 붙어 있습니다. |
| 4 | 다음 질문에서 2~3단계를 반복합니다. |

받은 답변(`data.message`)을 기록에 직접 붙이지 마세요. `compact`로 앞부분이 줄었을 때 앱의 기록과 실제로 보낸 기록이 어긋납니다. `compacted_messages` 맨 앞에는 `system` 메시지가 들어 있으니 그대로 다시 보내면 됩니다.

### 긴 대화 비용 줄이기

대화가 길어질수록 매번 보내는 기록이 커져 입력 토큰과 비용이 늘어납니다. `compact[strategy]`로 모델에 보낼 범위를 줄이세요.

| 값 | 모델에 보내는 범위 | compacted_messages에 남는 범위 | 추천 상황 |
|---|---|---|---|
| `none` | 보낸 기록 전체 | 보낸 기록 전체 + 이번 답변 | 짧은 대화 |
| `sliding_window` | `system` 메시지 + 최근 `window_pairs`쌍 | 모델에 보낸 범위 + 이번 답변 | 최근 대화만 중요할 때 |
| `relevance` | `system` + 최근 2쌍 + 지금 질문에 필요한 이전 쌍(합계 `window_pairs`쌍 이내) | `system` + 최근 50쌍 + 이번 답변 | 앞에서 말한 이름·조건·숫자를 다시 묻는 긴 상담 |

`window_pairs`는 최근 2~3턴만 중요하면 5, 일반 대화는 10, 긴 상담·튜터링은 20을 권장합니다. 클수록 맥락을 많이 기억하지만 입력 토큰이 늘어납니다. 사용량은 응답의 `data.usage.prompt_tokens`로 확인하세요.

### 자주 묻는 질문

| 질문 | 답 |
|---|---|
| 새로고침해도 대화를 유지하려면? | 앱의 저장소(브라우저 저장소나 앱 DB)에 `compacted_messages`를 저장해 두고 다음 요청에 보냅니다. |
| 여러 사용자를 동시에 응대하려면? | 사용자마다 기록을 따로 보관합니다. 한 사용자의 기록을 다른 사용자 요청에 섞지 마세요. |
| 대화가 아주 길어지면? | 앞부분을 대화 API로 따로 요약한 뒤, 요약문을 `system` 메시지로 넣고 오래된 메시지를 빼서 보냅니다. |
| 요청이 실패하면 기록은? | 실패한 요청의 `user` 메시지는 기록에 반영하지 말고, 이전 `compacted_messages`에 다시 붙여 보냅니다. 400·402는 입력이나 잔액을 고친 뒤, 502는 `data.retryable`이 `true`일 때 한 번만 다시 보냅니다. |
| 같은 질문에 항상 같은 답을 받으려면? | `temperature`를 0.1~0.2로 낮춥니다. 그래도 완전히 같은 답은 요청마다 조금씩 다를 수 있습니다. |

### 요청과 응답

#### API 요청

**POST** `/rest/llm/chat`

- Bearer 인증
- multipart/form-data
- JSON · SSE 응답

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string "model=${APICK_MODEL}" \
  --form-string 'messages[0][role]=user' \
  --form-string 'messages[0][content]=내 이름은 홍길동이야.' \
  --form-string 'messages[1][role]=assistant' \
  --form-string 'messages[1][content]=반가워요, 홍길동님.' \
  --form-string 'messages[2][role]=user' \
  --form-string 'messages[2][content]=내 이름 기억해?'
```

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": {
      "role": "assistant",
      "content": "네, 홍길동님이라고 하셨어요."
    },
    "usage": {
      "prompt_tokens": 98,
      "completion_tokens": 12,
      "total_tokens": 110
    },
    "compacted_messages": [
      {
        "role": "system",
        "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다."
      },
      {
        "role": "user",
        "content": "내 이름은 홍길동이야."
      },
      {
        "role": "assistant",
        "content": "반가워요, 홍길동님."
      },
      {
        "role": "user",
        "content": "내 이름 기억해?"
      },
      {
        "role": "assistant",
        "content": "네, 홍길동님이라고 하셨어요."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 5,
    "ms": 702,
    "pl_id": 12345
  }
}
```

##### 요청 파라미터 26개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `model` string 필수 | 모델 id (llm_models Tool로 조회 가능, 예: openai/gpt-oss-120b) 예시`모델_목록에서_선택한_ID` |
| `messages[0][role]` string 조건부 | 각 메시지의 작성자. messages를 사용하면 각 항목에 필요합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` 예시`user` |
| `messages[0][content]` string 조건부 | 각 메시지의 본문. 0부터 연속된 인덱스로 대화 순서를 전달합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 예시`내 이름은 홍길동이야.` |
| `messages[1][role]` string 조건부 | 두 번째 메시지 역할. 보통 모델의 이전 답변인 assistant. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 예시`assistant` |
| `messages[1][content]` string 조건부 | 두 번째 메시지 내용. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 예시`반가워요, 홍길동님.` |
| `messages[2][role]` string 조건부 | 세 번째 메시지 역할. 이어지는 메시지는 번호를 1씩 늘립니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 예시`user` |
| `messages[2][content]` string 조건부 | 세 번째 메시지 내용. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 예시`내 이름 기억해?` |
| `compact[strategy]` string 선택 | 대화 유지 방식. none은 전체 유지, sliding_window는 최근 대화쌍을 유지, relevance는 최근 대화쌍과 마지막 질문에 필요한 이전 대화쌍만 모델에 보냅니다. 가능한 값은 3가지입니다. none = 해당 옵션을 적용하지 않는 값입니다. 생략했을 때의 기본 동작과 같습니다. sliding_window = 최근 대화쌍만 유지하는 압축 방식입니다. 오래된 대화는 모델에 전달되지 않습니다. relevance = 검색어와의 관련도가 높은 순서로 정렬하는 값입니다. 기본 정렬로 가장 많이 쓰입니다. 허용값`none` `sliding_window` `relevance` 기본값`none` |
| `compact[window_pairs]` integer 선택 | sliding_window·relevance에서 모델에 보낼 대화쌍 수. 최소 1, 기본 10입니다. 기본값`10` 최솟값1 |
| `messages` array 선택 | OpenAI 형식 [{role, content}] 배열. role 은 'system'\|'user'\|'assistant'. content 와 둘 중 하나는 필수, 동시 지정 시 messages 우선. 멀티턴 대화는 응답의 compacted_messages 를 다음 턴에 그대로 전송 |
| `content` string 선택 | 단발 입력 — 사용자 메시지 한 건만 보내는 간편 형태. messages 와 둘 중 하나는 필수 |
| `system` string 선택 | system 프롬프트 (역할·페르소나·정책·배경지식). 미지정 시 기본 한국어 어시스턴트 프롬프트가 적용됩니다 |
| `compact` object 선택 | 히스토리 압축 옵션 { strategy: 'none'(기본) \| 'sliding_window' \| 'relevance', window_pairs: 유지할 user/assistant 페어 수 (기본 10, 최소 1) }. relevance 는 최근 대화와 함께 최신 질문에 필요한 이전 대화를 골라 남긴다. 긴 대화의 input 토큰 누적 방지 |
| `temperature` number 선택 | 출력 다양성 0.0~2.0. 낮을수록 재현성, 높을수록 창의성 (미지정 시 모델 기본값) |
| `max_tokens` integer 선택 | 응답 최대 토큰. 미지정 시 모델 컨텍스트 기반 안전 상한으로 자동 설정, 명시한 값은 클램프 없이 그대로 적용 |
| `speed` string 선택 | 응답 속도/추론 깊이 — 'fast'(얕게, 빠름) \| 'medium' \| 'slow'(깊게, 느림). 한글 '빠름'\|'중간'\|'느림' 허용. 추론 특화 모델에서 효과가 큽니다 |
| `messages[0][name]` string 선택 | 메시지 작성자의 이름. 사용하는 모델의 지원 여부를 확인하세요. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][0][type]` string 조건부 | 여러 종류의 콘텐츠를 담을 때 항목의 종류. 같은 메시지의 content 문자열과 함께 보낼 수 없습니다. 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image_url = 이미지 주소를 담은 콘텐츠 조각입니다. 텍스트와 함께 보낼 수 있습니다. input_audio = 음성 입력을 담은 콘텐츠 조각입니다. 지원 모델에서만 사용할 수 있습니다. 허용값`text` `image_url` `input_audio` |
| `messages[0][content][0][text]` string 조건부 | 콘텐츠 항목이 text일 때 실제 텍스트입니다. 빈 문자열은 허용되지 않으며, 같은 메시지의 다른 콘텐츠와 순서대로 결합됩니다. |
| `messages[0][content][0][image_url][url]` string 조건부 | type=image_url일 때 이미지 URL 또는 data URL. 모델이 이미지 입력을 지원해야 합니다. |
| `messages[0][content][0][image_url][detail]` string 선택 | 이미지 입력을 분석할 때 사용할 해상도 힌트입니다. auto는 모델 기본값, low는 빠르고 저렴, high는 작은 글자·세부 묘사에 유리합니다. 모델이 지원하지 않으면 무시됩니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. 허용값`auto` `low` `high` |
| `messages[0][content][0][input_audio][data]` string 조건부 | type=input_audio일 때 음성 Base64 값. 음성 입력 지원 모델에서만 사용합니다. |
| `messages[0][content][0][input_audio][format]` string 조건부 | 음성 입력 형식. 모델에서 지원하는 형식을 사용합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `message[role]` string 선택 | 단일 메시지 객체의 역할. content 대신 객체로 보낼 때 사용합니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `message[content]` string 선택 | 단일 메시지 방식에서 사용하는 본문입니다. 문자열 또는 콘텐츠 배열을 받으며, messages 배열과 동시에 보내지 마세요. |
| `stream` boolean 선택 | true이면 SSE 응답을 받습니다. false이면 완성된 JSON 응답을 받습니다. 생성된 내용을 정리한 뒤 전송하며 토큰별 전송을 보장하지 않습니다. 기본값`false` |

##### 응답 필드 21개

| 응답 필드 | 설명 |
|---|---|
| `data.model` string | 응답을 생성한 모델 ID입니다. 요청에서 지정한 모델과 같으며, 모델 목록 API의 id 값과 비교해 확인합니다. |
| `data.message` object | 모델이 생성한 응답 메시지 묶음입니다. 작성자 역할과 답변 본문이 들어 있습니다. |
| `data.usage` object | 이번 응답의 토큰 사용량 묶음입니다. 입력·출력·합계 토큰 수가 들어 있으며 과금 계산의 기준이 됩니다. |
| `data.compacted_messages` array | 문맥 압축으로 요약된 이전 메시지 목록입니다. 대화가 길어져 오래된 메시지를 압축했을 때 포함됩니다. |
| `data.ic_id` string | 이번 조회에 부여된 식별자입니다. 같은 요청의 결과를 추적하거나 문의할 때 사용하며, 값이 없으면 null입니다. null 허용. |
| `data.result` integer | 조회 결과 본문입니다. 서비스가 찾은 실제 데이터가 들어 있으며, 자료가 없거나 조회에 실패하면 null이거나 필드가 생략됩니다. |
| `data.msg` string | 처리 결과를 사람이 읽을 수 있는 문장으로 설명합니다. 성공·실패 사유가 담기며, 오류 코드는 별도 필드에서 확인합니다. |

**하위 필드 7개 더 보기**

| 응답 필드 | 설명 |
|---|---|
| `data.message.role` string | 메시지 작성자 역할입니다. 응답에서는 assistant입니다. |
| `data.message.content` string | 모델이 생성한 답변 텍스트입니다. |
| `data.usage.prompt_tokens` integer | 입력(프롬프트)에 사용한 토큰 수입니다. 과금 계산의 입력 단가에 적용됩니다. |
| `data.usage.completion_tokens` integer | 출력(응답)에 사용한 토큰 수입니다. 과금 계산의 출력 단가에 적용됩니다. |
| `data.usage.total_tokens` integer | 입력과 출력 토큰을 합한 수입니다. 숫자로 오며, 단위·범위는 같은 응답의 다른 필드나 이 문서의 설명을 확인하세요. |
| `data.compacted_messages[].role` string | 압축된 이전 메시지의 작성자 역할입니다. |
| `data.compacted_messages[].content` string | 문맥 압축으로 요약된 이전 메시지 내용입니다. |

#### 입력 조건·전송 규칙

메시지는 오래된 것부터 `messages[0]`, `messages[1]`… 순서로 번호를 붙입니다. 마지막 메시지가 이번에 묻는 `user` 메시지입니다.

`system`, `temperature`, `max_tokens`, `speed` 등 나머지 항목은 [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat)와 같습니다.

### 사용 예시

#### 예시 1. 세 번째 메시지로 이어 묻기

앞선 질문·답변 뒤에 새 질문을 붙여 보냅니다.

- `data.compacted_messages`로 앱의 기록을 통째로 바꿉니다. 이번 답변이 끝에 붙어 있습니다.
- 기록 맨 앞의 `system` 메시지도 다음 요청에 그대로 보냅니다.

#### 예시 2. 최근 대화만 보내 비용 줄이기

최근 몇 턴만 중요하면 `sliding_window`로 최근 5쌍만 모델에 보냅니다.

- `data.usage.prompt_tokens`가 줄었는지 확인합니다.
- `data.compacted_messages`도 최근 5쌍으로 줄어 있으니 그대로 다음 요청에 씁니다.

#### 예시 3. 앞에서 말한 내용을 다시 찾는 긴 상담

이름·조건·숫자처럼 오래전에 말한 내용을 다시 물을 수 있는 대화는 `relevance`를 씁니다.

- 모델에는 최근 2쌍과 지금 질문에 필요한 이전 쌍만 보냅니다.
- `data.compacted_messages`에는 최근 50쌍까지 남으니 그대로 다음 요청에 보냅니다.

#### 예시 4. 첫 메시지에 지시문 넣기

`system` 메시지를 `messages[0]`에 직접 넣어 대화 전체의 말투를 정합니다.

- `data.compacted_messages[0]`에 보낸 `system` 메시지가 그대로 남아 있는지 확인합니다.

### 응답 처리

**응답 형식** stream=true의 SSE는 생성문을 정리한 뒤 choices[].delta.content를 전송합니다. event: done에는 model, usage, cost, pl_id, compacted_messages가 포함되고 실패는 event: error로 전달됩니다. 토큰별 즉시 전송을 보장하지 않습니다.

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": { "role": "assistant", "content": "네, 홍길동님이라고 하셨어요." },
    "usage": { "prompt_tokens": 98, "completion_tokens": 12, "total_tokens": 110 },
    "compacted_messages": [
      { "role": "system", "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다." },
      { "role": "user", "content": "내 이름은 홍길동이야." },
      { "role": "assistant", "content": "반가워요, 홍길동님." },
      { "role": "user", "content": "내 이름 기억해?" },
      { "role": "assistant", "content": "네, 홍길동님이라고 하셨어요." }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 5, "ms": 702, "pl_id": 12345 }
}
```

다음 질문을 보낼 때는 위 `compacted_messages` 5개를 `messages[0]`~`messages[4]`로, 새 질문을 `messages[5]`로 보냅니다.

### 요금·이용 조건

모델별 가격표 참고 · 요청당 기본 5P

### 관련 API

- [LLM(대규모 언어 모델) 서비스](https://apick.app/dev_guide/llm)
- [LLM 모델 카탈로그·가격·컨텍스트](https://apick.app/dev_guide/llm_models)
- [LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)
- [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)
- [LLM 챗봇 구축 가이드](https://apick.app/dev_guide/llm_build_chatbot)

---

<a id="llm_build_chatbot"></a>

## LLM 챗봇 구축 가이드

![LLM 챗봇 구축 가이드 엔드포인트·요금·요청 파라미터 정리](../images/api/llm_build_chatbot.png)

> 공식 페이지: https://apick.app/dev_guide/llm_build_chatbot · 분류: AI

역할과 말투가 정해진 챗봇을 만드는 방법입니다. 매 요청에 같은 system 지시문과 대화 기록을 보내고, 응답 속도·길이·비용을 조절합니다.

**POST** `https://apick.app/rest/llm/chat`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · SSE · 경로 1개 · 요금 모델별 가격표 참고 · 요청당 기본 5P

### 이 가이드가 다루는 것

| 요소 | 쓰는 값 |
|---|---|
| 역할·말투 고정 | `system` |
| 대화 이어 가기 | `messages[n][role]`·`messages[n][content]`, `compact[strategy]` |
| 빠른 응답·짧은 답변 | `speed=fast`, `max_tokens` |
| SSE로 받기 | `stream=true` |

여러 턴 대화의 기본은 [멀티챗 가이드](https://apick.app/dev_guide/llm_multichat), 회사 정책·출력 형식·거절 규칙까지 지키게 하려면 [에이전트 구축 가이드](https://apick.app/dev_guide/llm_build_agent)를 보세요.

### system 작성 기준

지시문은 남지 않습니다. 대화의 모든 요청에 같은 `system`을 보내세요. `messages`에 이미 `system` 메시지가 있으면 그것을 쓰므로, 이전 응답의 `compacted_messages`를 그대로 보낼 때는 `system`을 생략해도 됩니다.

| 요소 | 예시 |
|---|---|
| 역할 | 당신은 친절한 한국어 요리 도우미입니다. |
| 답변 형식 | 재료, 조리 순서, 예상 시간을 구분해 답하세요. |
| 길이 | 전체 6문장 이내로 답하세요. |
| 제약 | 확실하지 않은 내용은 추측하지 말고 확인이 필요하다고 안내하세요. |

### SSE로 받기 (선택)

`stream=true`면 `text/event-stream`으로 응답합니다. 첫 `data` 이벤트의 `choices[0].delta.content`에 답변 전체가 담기고, 이어서 `event: done` 이벤트에 `cost`·`pl_id`·`compacted_messages`가 옵니다. 실패하면 `event: error`의 `msg`로 사유를 알려 줍니다. 답변이 글자 단위로 나뉘어 오지는 않으므로, SSE 클라이언트를 이미 쓰는 환경이 아니라면 일반 JSON 응답을 권장합니다. 형식은 [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat)를 참고하세요.

### 운영 체크리스트

| 항목 | 권장 |
|---|---|
| 인증키 보호 | 브라우저·앱에서 직접 호출하지 말고 내 서버를 거쳐 호출합니다. 인증키는 서버 환경변수에만 둡니다. |
| 실패 안내 | 400(입력 오류)·402(잔액 부족)는 다시 보내지 말고 안내 문구를 보여 줍니다. 502는 `data.retryable`이 `true`일 때 1~2초 뒤 한 번만 다시 보냅니다. |
| 비용 관리 | 요청마다 `api.cost`를 사용자별로 합산해 하루 한도를 넘으면 안내합니다. `api.pl_id`로 포인트 사용 내역과 대조할 수 있습니다. |
| 답변 길이 | `max_tokens`와 `system`의 문장 수 제한을 함께 씁니다. |
| 긴 대화 | `compact[strategy]=sliding_window`, `compact[window_pairs]=10`. |
| 대화 초기화 | 앱이 보관한 기록을 비우면 새 대화가 됩니다. |

### 요청과 응답

#### API 요청

**POST** `/rest/llm/chat`

- Bearer 인증
- multipart/form-data
- JSON · SSE 응답

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string "model=${APICK_MODEL}" \
  --form-string 'system=당신은 친절한 한국어 요리 도우미입니다. 재료와 조리 순서를 구분해 6문장 이내로 답하세요.' \
  --form-string 'messages[0][role]=user' \
  --form-string 'messages[0][content]=집에 계란, 밥, 김치만 있어. 저녁 메뉴 추천해 줘.' \
  --form-string 'speed=fast' \
  --form-string 'max_tokens=512'
```

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": {
      "role": "assistant",
      "content": "김치볶음밥을 추천해요.\n재료: 밥 1공기, 김치 반 컵, 계란 1개\n순서: 김치를 볶다가 밥을 넣고 볶은 뒤 계란 프라이를 올리세요.\n예상 시간: 15분"
    },
    "usage": {
      "prompt_tokens": 71,
      "completion_tokens": 58,
      "total_tokens": 129
    },
    "compacted_messages": [
      {
        "role": "system",
        "content": "당신은 친절한 한국어 요리 도우미입니다. 재료와 조리 순서를 구분해 6문장 이내로 답하세요."
      },
      {
        "role": "user",
        "content": "집에 계란, 밥, 김치만 있어. 저녁 메뉴 추천해 줘."
      },
      {
        "role": "assistant",
        "content": "김치볶음밥을 추천해요.\n재료: 밥 1공기, 김치 반 컵, 계란 1개\n순서: 김치를 볶다가 밥을 넣고 볶은 뒤 계란 프라이를 올리세요.\n예상 시간: 15분"
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 5,
    "ms": 910,
    "pl_id": 12345
  }
}
```

##### 요청 파라미터 26개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `model` string 필수 | 모델 id (llm_models Tool로 조회 가능, 예: openai/gpt-oss-120b) 예시`모델_목록에서_선택한_ID` |
| `system` string 선택 | system 프롬프트 (역할·페르소나·정책·배경지식). 미지정 시 기본 한국어 어시스턴트 프롬프트가 적용됩니다 예시`당신은 친절한 한국어 요리 도우미입니다. 재료와 조리 순서를 구분해 6문장 이내로 답하세요.` |
| `messages[0][role]` string 조건부 | 각 메시지의 작성자. messages를 사용하면 각 항목에 필요합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` 예시`user` |
| `messages[0][content]` string 조건부 | 각 메시지의 본문. 0부터 연속된 인덱스로 대화 순서를 전달합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 예시`집에 계란, 밥, 김치만 있어. 저녁 메뉴 추천해 줘.` |
| `messages[1][role]` string 조건부 | 두 번째 메시지 역할. 대화가 길어지면 번호를 1씩 늘립니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[1][content]` string 조건부 | 두 번째 메시지 내용. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[2][role]` string 조건부 | 세 번째 메시지 역할. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[2][content]` string 조건부 | 세 번째 메시지 내용. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `compact[strategy]` string 선택 | 대화 유지 방식. none은 전체 유지, sliding_window는 최근 대화쌍을 유지, relevance는 최근 대화쌍과 마지막 질문에 필요한 이전 대화쌍만 모델에 보냅니다. 가능한 값은 3가지입니다. none = 해당 옵션을 적용하지 않는 값입니다. 생략했을 때의 기본 동작과 같습니다. sliding_window = 최근 대화쌍만 유지하는 압축 방식입니다. 오래된 대화는 모델에 전달되지 않습니다. relevance = 검색어와의 관련도가 높은 순서로 정렬하는 값입니다. 기본 정렬로 가장 많이 쓰입니다. 허용값`none` `sliding_window` `relevance` 기본값`none` |
| `compact[window_pairs]` integer 선택 | sliding_window·relevance에서 모델에 보낼 대화쌍 수. 최소 1, 기본 10입니다. 기본값`10` 최솟값1 |
| `max_tokens` integer 선택 | 응답 최대 토큰. 미지정 시 모델 컨텍스트 기반 안전 상한으로 자동 설정, 명시한 값은 클램프 없이 그대로 적용 예시`512` |
| `speed` string 선택 | 응답 속도/추론 깊이 — 'fast'(얕게, 빠름) \| 'medium' \| 'slow'(깊게, 느림). 한글 '빠름'\|'중간'\|'느림' 허용. 추론 특화 모델에서 효과가 큽니다 예시`fast` |
| `stream` boolean 선택 | true이면 SSE 응답을 받습니다. false이면 완성된 JSON 응답을 받습니다. 생성된 내용을 정리한 뒤 전송하며 토큰별 전송을 보장하지 않습니다. 기본값`false` |
| `messages` array 선택 | OpenAI 형식 [{role, content}] 배열. role 은 'system'\|'user'\|'assistant'. content 와 둘 중 하나는 필수, 동시 지정 시 messages 우선. 멀티턴 대화는 응답의 compacted_messages 를 다음 턴에 그대로 전송 |
| `content` string 선택 | 단발 입력 — 사용자 메시지 한 건만 보내는 간편 형태. messages 와 둘 중 하나는 필수 |
| `compact` object 선택 | 히스토리 압축 옵션 { strategy: 'none'(기본) \| 'sliding_window' \| 'relevance', window_pairs: 유지할 user/assistant 페어 수 (기본 10, 최소 1) }. relevance 는 최근 대화와 함께 최신 질문에 필요한 이전 대화를 골라 남긴다. 긴 대화의 input 토큰 누적 방지 |
| `temperature` number 선택 | 출력 다양성 0.0~2.0. 낮을수록 재현성, 높을수록 창의성 (미지정 시 모델 기본값) |
| `messages[0][name]` string 선택 | 메시지 작성자의 이름. 사용하는 모델의 지원 여부를 확인하세요. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][0][type]` string 조건부 | 여러 종류의 콘텐츠를 담을 때 항목의 종류. 같은 메시지의 content 문자열과 함께 보낼 수 없습니다. 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image_url = 이미지 주소를 담은 콘텐츠 조각입니다. 텍스트와 함께 보낼 수 있습니다. input_audio = 음성 입력을 담은 콘텐츠 조각입니다. 지원 모델에서만 사용할 수 있습니다. 허용값`text` `image_url` `input_audio` |
| `messages[0][content][0][text]` string 조건부 | 콘텐츠 항목이 text일 때 실제 텍스트입니다. 빈 문자열은 허용되지 않으며, 같은 메시지의 다른 콘텐츠와 순서대로 결합됩니다. |
| `messages[0][content][0][image_url][url]` string 조건부 | type=image_url일 때 이미지 URL 또는 data URL. 모델이 이미지 입력을 지원해야 합니다. |
| `messages[0][content][0][image_url][detail]` string 선택 | 이미지 입력을 분석할 때 사용할 해상도 힌트입니다. auto는 모델 기본값, low는 빠르고 저렴, high는 작은 글자·세부 묘사에 유리합니다. 모델이 지원하지 않으면 무시됩니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. 허용값`auto` `low` `high` |
| `messages[0][content][0][input_audio][data]` string 조건부 | type=input_audio일 때 음성 Base64 값. 음성 입력 지원 모델에서만 사용합니다. |
| `messages[0][content][0][input_audio][format]` string 조건부 | 음성 입력 형식. 모델에서 지원하는 형식을 사용합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `message[role]` string 선택 | 단일 메시지 객체의 역할. content 대신 객체로 보낼 때 사용합니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `message[content]` string 선택 | 단일 메시지 방식에서 사용하는 본문입니다. 문자열 또는 콘텐츠 배열을 받으며, messages 배열과 동시에 보내지 마세요. |

##### 응답 필드 21개

| 응답 필드 | 설명 |
|---|---|
| `data.model` string | 응답을 생성한 모델 ID입니다. 요청에서 지정한 모델과 같으며, 모델 목록 API의 id 값과 비교해 확인합니다. |
| `data.message` object | 모델이 생성한 응답 메시지 묶음입니다. 작성자 역할과 답변 본문이 들어 있습니다. |
| `data.usage` object | 이번 응답의 토큰 사용량 묶음입니다. 입력·출력·합계 토큰 수가 들어 있으며 과금 계산의 기준이 됩니다. |
| `data.compacted_messages` array | 문맥 압축으로 요약된 이전 메시지 목록입니다. 대화가 길어져 오래된 메시지를 압축했을 때 포함됩니다. |
| `data.ic_id` string | 이번 조회에 부여된 식별자입니다. 같은 요청의 결과를 추적하거나 문의할 때 사용하며, 값이 없으면 null입니다. null 허용. |
| `data.result` integer | 조회 결과 본문입니다. 서비스가 찾은 실제 데이터가 들어 있으며, 자료가 없거나 조회에 실패하면 null이거나 필드가 생략됩니다. |
| `data.msg` string | 처리 결과를 사람이 읽을 수 있는 문장으로 설명합니다. 성공·실패 사유가 담기며, 오류 코드는 별도 필드에서 확인합니다. |

**하위 필드 7개 더 보기**

| 응답 필드 | 설명 |
|---|---|
| `data.message.role` string | 메시지 작성자 역할입니다. 응답에서는 assistant입니다. |
| `data.message.content` string | 모델이 생성한 답변 텍스트입니다. |
| `data.usage.prompt_tokens` integer | 입력(프롬프트)에 사용한 토큰 수입니다. 과금 계산의 입력 단가에 적용됩니다. |
| `data.usage.completion_tokens` integer | 출력(응답)에 사용한 토큰 수입니다. 과금 계산의 출력 단가에 적용됩니다. |
| `data.usage.total_tokens` integer | 입력과 출력 토큰을 합한 수입니다. 숫자로 오며, 단위·범위는 같은 응답의 다른 필드나 이 문서의 설명을 확인하세요. |
| `data.compacted_messages[].role` string | 압축된 이전 메시지의 작성자 역할입니다. |
| `data.compacted_messages[].content` string | 문맥 압축으로 요약된 이전 메시지 내용입니다. |

#### 입력 조건·전송 규칙

`temperature` 등 나머지 항목은 [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat)와 같습니다.

### 사용 예시

#### 예시 1. 역할을 정한 첫 질문

요리 도우미 역할로 첫 질문을 보냅니다. 빠른 응답과 길이 상한을 함께 정합니다.

- 답변은 `data.message.content`, 다음 턴 기록은 `data.compacted_messages`입니다.

#### 예시 2. 이어지는 대화를 최근 10쌍으로 유지

두 번째 질문부터는 이전 기록을 보내고 `sliding_window`로 길이를 관리합니다.

- `system`은 저장되지 않으므로 매 요청에 같은 값을 보냅니다.
- `api.cost`를 사용자별로 합산해 하루 한도를 넘으면 안내합니다.

#### 예시 3. SSE로 받기

챗봇 화면이 SSE 클라이언트로 응답을 받는 경우 `stream=true`를 보냅니다.

- 첫 `data` 이벤트의 `choices[0].delta.content`를 화면에 표시합니다.
- `event: done`의 `compacted_messages`를 다음 턴 기록으로 저장합니다. `event: error`면 `msg`를 안내합니다.

#### 예시 4. 다른 역할의 챗봇

`system`만 바꾸면 고객센터·튜터·번역기 같은 다른 챗봇이 됩니다.

- 힌트 위주로 답하는지 `data.message.content`로 확인하고, 아니면 `system`에 규칙을 더 구체적으로 적습니다.

### 응답 처리

**응답 형식** stream=true의 SSE는 생성문을 정리한 뒤 choices[].delta.content를 전송합니다. event: done에는 model, usage, cost, pl_id, compacted_messages가 포함되고 실패는 event: error로 전달됩니다. 토큰별 즉시 전송을 보장하지 않습니다.

```json
{
  "data": {
    "model": "meta-llama/Meta-Llama-3.1-8B-Instruct-Turbo",
    "message": { "role": "assistant", "content": "김치볶음밥을 추천해요.\n재료: 밥 1공기, 김치 반 컵, 계란 1개\n순서: 김치를 볶다가 밥을 넣고 볶은 뒤 계란 프라이를 올리세요.\n예상 시간: 15분" },
    "usage": { "prompt_tokens": 71, "completion_tokens": 58, "total_tokens": 129 },
    "compacted_messages": [
      { "role": "system", "content": "당신은 친절한 한국어 요리 도우미입니다. 재료와 조리 순서를 구분해 6문장 이내로 답하세요." },
      { "role": "user", "content": "집에 계란, 밥, 김치만 있어. 저녁 메뉴 추천해 줘." },
      { "role": "assistant", "content": "김치볶음밥을 추천해요.\n재료: 밥 1공기, 김치 반 컵, 계란 1개\n순서: 김치를 볶다가 밥을 넣고 볶은 뒤 계란 프라이를 올리세요.\n예상 시간: 15분" }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 5, "ms": 910, "pl_id": 12345 }
}
```

다른 역할의 챗봇(튜터·번역기·고객센터)은 `system`만 바꾸면 됩니다. 회사 정책에 따라 답해야 하면 [에이전트 구축 가이드](https://apick.app/dev_guide/llm_build_agent)를 이어서 보세요.

### 요금·이용 조건

모델별 가격표 참고 · 요청당 기본 5P

### 관련 API

- [LLM(대규모 언어 모델) 서비스](https://apick.app/dev_guide/llm)
- [LLM 모델 카탈로그·가격·컨텍스트](https://apick.app/dev_guide/llm_models)
- [LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)
- [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)
- [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)

---

<a id="llm_build_agent"></a>

## AI 에이전트(비서) 구축 가이드

![AI 에이전트(비서) 구축 가이드 엔드포인트·요금·요청 파라미터 정리](../images/api/llm_build_agent.png)

> 공식 페이지: https://apick.app/dev_guide/llm_build_agent · 분류: AI

회사 정책·업무 규칙·출력 형식·거절 규칙을 지키며 답하는 AI 비서를 만드는 방법입니다. 결과는 대부분 system 지시문을 어떻게 쓰느냐에 달려 있으므로, 지시문 구성과 함께 보낼 값을 정리했습니다.

**POST** `https://apick.app/rest/llm/chat`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · SSE · 경로 1개 · 요금 모델별 가격표 참고 · 요청당 기본 5P

### 챗봇과 에이전트의 차이

| 관점 | 일반 챗봇 | 에이전트 |
|---|---|---|
| 목적 | 일반 대화·지식 질문 | 특정 업무 처리 |
| 배경지식 | 모델이 아는 범위 | 회사 정책·상품·FAQ를 `system`에 넣어 전달 |
| 출력 형식 | 자유 | JSON·마크다운 틀·문장 수를 고정 |
| 거절 | 모델 기본 동작 | 정책 밖·민감 주제를 정해진 문구로 거절 |
| 일관성 | 답이 매번 다름 | `temperature` 0.1~0.3으로 같은 질문에 같은 답 |

### system 지시문의 6요소

아래 순서로 조립합니다. 빠진 요소가 많을수록 모델이 임의로 답합니다.

| # | 요소 | 쓰는 법 |
|---|---|---|
| ① | **역할** | "당신은 ___의 ___입니다." 한 문장으로 정합니다. |
| ② | **배경지식** | 정책·상품 정보·FAQ·가격표를 원문 그대로 넣습니다. |
| ③ | **행동 규칙** | "반드시 ~하라 / 절대 ~하지 마라"를 5~10개 나열합니다. |
| ④ | **출력 형식** | JSON 틀, 마크다운 제목 구성, "최대 3문장" 등을 적습니다. |
| ⑤ | **거절 규칙** | "다음에 해당하면 답하지 말고 정해진 문구로 응답"과 경우별 문구를 적습니다. |
| ⑥ | **모범 문답** | 모범 질문·답변 1~2쌍을 `messages` 앞에 넣거나 지시문 안에 예시로 적습니다. |

### 모범 문답으로 답 모양 맞추기

"이렇게 답하라"고 설명하는 것보다 모범 질문·답변 한두 쌍을 보여 주는 편이 형식을 더 잘 지킵니다. 실제 질문 앞에 `messages[0]`(user)·`messages[1]`(assistant)로 모범 문답을 넣고, 실제 질문을 `messages[2]`로 보냅니다. 모범 문답도 입력 토큰으로 계산되므로 1~2쌍이 적당합니다.

응답의 `data.compacted_messages`는 `system` 메시지, 모범 문답, 실제 대화 순서로 담겨 옵니다. 다음 턴에 그대로 보내면 모범 문답도 함께 유지됩니다. 단, `compact[strategy]=sliding_window`를 쓰면 오래된 쌍부터 빠지므로 모범 문답이 먼저 사라집니다. 긴 대화에서는 모범 문답을 `system` 안에 '예시' 단락으로 넣으세요.

### JSON만 받기

앱에서 결과를 저장하거나 다음 동작을 정해야 하면 JSON만 출력하게 합니다. 세 가지를 함께 쓰면 형식이 거의 깨지지 않습니다.

1. `system`에 JSON 틀을 적고 "JSON만 출력. 설명·마크다운 없이."라고 지시합니다.
2. `temperature=0.1`로 보냅니다.
3. `data.message.content`에서 첫 `{`부터 마지막 `}`까지만 잘라 파싱합니다.

### speed·temperature 고르기

| 파라미터 | 값 | 언제 쓰는가 |
|---|---|---|
| `temperature` | 0.1 ~ 0.3 | FAQ·정책 안내·JSON 분류. 같은 질문에 같은 답이 필요할 때(에이전트 기본) |
| `temperature` | 0.4 ~ 0.6 | 일반 상담·요약 |
| `temperature` | 0.7 ~ 1.0 | 마케팅 문구·아이디어 |
| `speed` | `fast` | 단순 FAQ·분류·짧은 답 |
| `speed` | `slow` | 정책 해석·사례 분석. `tag: reasoning` 모델에서 차이가 가장 큼 |

### 답변이 마음에 들지 않을 때

| 증상 | 보강할 요소 |
|---|---|
| 답이 일반론에 그친다 | ② 배경지식에 정책 원문·상품 정보를 더 구체적으로 넣습니다. |
| 답변 형식이 매번 다르다 | ④ 출력 형식을 명시하고 ⑥ 모범 문답을 1~2쌍 넣습니다. |
| 없는 사실을 지어낸다 | "원문에 없으면 확인 후 안내" 규칙을 넣고 `temperature`를 0.2 이하로 낮춥니다. |
| 거절해야 할 질문에도 답한다 | ⑤ 거절 규칙에 경우별 문구를 적고, 거절 모범 문답 1쌍을 넣습니다. |
| 답이 너무 길거나 짧다 | ④에 "최대 N문장"을 적고 `max_tokens`를 조정합니다. |

실패한 질문을 모아 두고, 지시문을 고칠 때마다 같은 질문으로 다시 호출해 결과를 비교하세요. 정책 원문만 바꾸면 보험·요금제·병원 안내 등 다른 업무의 에이전트로 쓸 수 있습니다.

### 요청과 응답

#### API 요청

**POST** `/rest/llm/chat`

- Bearer 인증
- multipart/form-data
- JSON · SSE 응답

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string "model=${APICK_MODEL}" \
  --form-string 'system=당신은 신선식품 쇼핑몰 프레시마켓의 고객센터 상담원입니다. [정책] 주문 취소: 발송 전만 가능, 발송 후에는 수령 후 반품으로 안내. 일반 반품: 수령 후 7일 이내 무료. 정책에 없는 내용은 '\''상담원 확인 후 안내드리겠습니다'\''라고 답하세요.' \
  --form-string 'content=주문 취소하고 싶은데 이미 발송됐대요.' \
  --form-string 'temperature=0.2'
```

```json
{
  "data": {
    "model": "meta-llama/Llama-3.3-70B-Instruct-Turbo",
    "message": {
      "role": "assistant",
      "content": "발송이 완료된 주문은 취소할 수 없지만, 상품을 받으신 뒤 반품으로 환불받으실 수 있습니다. 일반 상품은 수령 후 7일 이내 무료 반품입니다."
    },
    "usage": {
      "prompt_tokens": 152,
      "completion_tokens": 48,
      "total_tokens": 200
    },
    "compacted_messages": [
      {
        "role": "system",
        "content": "당신은 신선식품 쇼핑몰 프레시마켓의 고객센터 상담원입니다. [정책] 주문 취소: 발송 전만 가능, 발송 후에는 수령 후 반품으로 안내. 일반 반품: 수령 후 7일 이내 무료. 정책에 없는 내용은 '상담원 확인 후 안내드리겠습니다'라고 답하세요."
      },
      {
        "role": "user",
        "content": "주문 취소하고 싶은데 이미 발송됐대요."
      },
      {
        "role": "assistant",
        "content": "발송이 완료된 주문은 취소할 수 없지만, 상품을 받으신 뒤 반품으로 환불받으실 수 있습니다. 일반 상품은 수령 후 7일 이내 무료 반품입니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 5,
    "ms": 1320,
    "pl_id": 12345
  }
}
```

##### 요청 파라미터 26개 · 필수 2

| 파라미터 | 설명 |
|---|---|
| `model` string 필수 | 모델 id (llm_models Tool로 조회 가능, 예: openai/gpt-oss-120b) 예시`모델_목록에서_선택한_ID` |
| `system` string 필수 | system 프롬프트 (역할·페르소나·정책·배경지식). 미지정 시 기본 한국어 어시스턴트 프롬프트가 적용됩니다 예시`당신은 신선식품 쇼핑몰 프레시마켓의 고객센터 상담원입니다. [정책] 주문 취소: 발송 전만 가능, 발송 후에는 수령 후 반품으로 안내. 일반 반품: 수령 후 7일 이내 무료. 정책에 없는 내용은 '상담원 확인 후 안내드리겠습니다'라고 답하세요.` |
| `content` string 조건부 | 단발 입력 — 사용자 메시지 한 건만 보내는 간편 형태. messages 와 둘 중 하나는 필수 예시`주문 취소하고 싶은데 이미 발송됐대요.` |
| `messages[0][role]` string 조건부 | 각 메시지의 작성자. messages를 사용하면 각 항목에 필요합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `messages[0][content]` string 조건부 | 각 메시지의 본문. 0부터 연속된 인덱스로 대화 순서를 전달합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[1][role]` string 조건부 | 모범 답변이면 assistant. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[1][content]` string 조건부 | 원하는 형식을 그대로 지킨 모범 답변. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[2][role]` string 조건부 | 실제 사용자 질문이면 user. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[2][content]` string 조건부 | 실제 사용자 질문. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `temperature` number 선택 | 출력 다양성 0.0~2.0. 낮을수록 재현성, 높을수록 창의성 (미지정 시 모델 기본값) 예시`0.2` |
| `max_tokens` integer 선택 | 응답 최대 토큰. 미지정 시 모델 컨텍스트 기반 안전 상한으로 자동 설정, 명시한 값은 클램프 없이 그대로 적용 |
| `speed` string 선택 | 응답 속도/추론 깊이 — 'fast'(얕게, 빠름) \| 'medium' \| 'slow'(깊게, 느림). 한글 '빠름'\|'중간'\|'느림' 허용. 추론 특화 모델에서 효과가 큽니다 |
| `messages` array 선택 | OpenAI 형식 [{role, content}] 배열. role 은 'system'\|'user'\|'assistant'. content 와 둘 중 하나는 필수, 동시 지정 시 messages 우선. 멀티턴 대화는 응답의 compacted_messages 를 다음 턴에 그대로 전송 |
| `compact` object 선택 | 히스토리 압축 옵션 { strategy: 'none'(기본) \| 'sliding_window' \| 'relevance', window_pairs: 유지할 user/assistant 페어 수 (기본 10, 최소 1) }. relevance 는 최근 대화와 함께 최신 질문에 필요한 이전 대화를 골라 남긴다. 긴 대화의 input 토큰 누적 방지 |
| `messages[0][name]` string 선택 | 메시지 작성자의 이름. 사용하는 모델의 지원 여부를 확인하세요. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][0][type]` string 조건부 | 여러 종류의 콘텐츠를 담을 때 항목의 종류. 같은 메시지의 content 문자열과 함께 보낼 수 없습니다. 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image_url = 이미지 주소를 담은 콘텐츠 조각입니다. 텍스트와 함께 보낼 수 있습니다. input_audio = 음성 입력을 담은 콘텐츠 조각입니다. 지원 모델에서만 사용할 수 있습니다. 허용값`text` `image_url` `input_audio` |
| `messages[0][content][0][text]` string 조건부 | 콘텐츠 항목이 text일 때 실제 텍스트입니다. 빈 문자열은 허용되지 않으며, 같은 메시지의 다른 콘텐츠와 순서대로 결합됩니다. |
| `messages[0][content][0][image_url][url]` string 조건부 | type=image_url일 때 이미지 URL 또는 data URL. 모델이 이미지 입력을 지원해야 합니다. |
| `messages[0][content][0][image_url][detail]` string 선택 | 이미지 입력을 분석할 때 사용할 해상도 힌트입니다. auto는 모델 기본값, low는 빠르고 저렴, high는 작은 글자·세부 묘사에 유리합니다. 모델이 지원하지 않으면 무시됩니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. 허용값`auto` `low` `high` |
| `messages[0][content][0][input_audio][data]` string 조건부 | type=input_audio일 때 음성 Base64 값. 음성 입력 지원 모델에서만 사용합니다. |
| `messages[0][content][0][input_audio][format]` string 조건부 | 음성 입력 형식. 모델에서 지원하는 형식을 사용합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `message[role]` string 선택 | 단일 메시지 객체의 역할. content 대신 객체로 보낼 때 사용합니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `message[content]` string 선택 | 단일 메시지 방식에서 사용하는 본문입니다. 문자열 또는 콘텐츠 배열을 받으며, messages 배열과 동시에 보내지 마세요. |
| `compact[strategy]` string 선택 | 대화 유지 방식. none은 전체 유지, sliding_window는 최근 대화쌍을 유지, relevance는 최근 대화쌍과 마지막 질문에 필요한 이전 대화쌍만 모델에 보냅니다. 가능한 값은 3가지입니다. none = 해당 옵션을 적용하지 않는 값입니다. 생략했을 때의 기본 동작과 같습니다. sliding_window = 최근 대화쌍만 유지하는 압축 방식입니다. 오래된 대화는 모델에 전달되지 않습니다. relevance = 검색어와의 관련도가 높은 순서로 정렬하는 값입니다. 기본 정렬로 가장 많이 쓰입니다. 허용값`none` `sliding_window` `relevance` 기본값`none` |
| `compact[window_pairs]` integer 선택 | sliding_window·relevance에서 모델에 보낼 대화쌍 수. 최소 1, 기본 10입니다. 기본값`10` 최솟값1 |
| `stream` boolean 선택 | true이면 SSE 응답을 받습니다. false이면 완성된 JSON 응답을 받습니다. 생성된 내용을 정리한 뒤 전송하며 토큰별 전송을 보장하지 않습니다. 기본값`false` |

##### 응답 필드 21개

| 응답 필드 | 설명 |
|---|---|
| `data.model` string | 응답을 생성한 모델 ID입니다. 요청에서 지정한 모델과 같으며, 모델 목록 API의 id 값과 비교해 확인합니다. |
| `data.message` object | 모델이 생성한 응답 메시지 묶음입니다. 작성자 역할과 답변 본문이 들어 있습니다. |
| `data.usage` object | 이번 응답의 토큰 사용량 묶음입니다. 입력·출력·합계 토큰 수가 들어 있으며 과금 계산의 기준이 됩니다. |
| `data.compacted_messages` array | 문맥 압축으로 요약된 이전 메시지 목록입니다. 대화가 길어져 오래된 메시지를 압축했을 때 포함됩니다. |
| `data.ic_id` string | 이번 조회에 부여된 식별자입니다. 같은 요청의 결과를 추적하거나 문의할 때 사용하며, 값이 없으면 null입니다. null 허용. |
| `data.result` integer | 조회 결과 본문입니다. 서비스가 찾은 실제 데이터가 들어 있으며, 자료가 없거나 조회에 실패하면 null이거나 필드가 생략됩니다. |
| `data.msg` string | 처리 결과를 사람이 읽을 수 있는 문장으로 설명합니다. 성공·실패 사유가 담기며, 오류 코드는 별도 필드에서 확인합니다. |

**하위 필드 7개 더 보기**

| 응답 필드 | 설명 |
|---|---|
| `data.message.role` string | 메시지 작성자 역할입니다. 응답에서는 assistant입니다. |
| `data.message.content` string | 모델이 생성한 답변 텍스트입니다. |
| `data.usage.prompt_tokens` integer | 입력(프롬프트)에 사용한 토큰 수입니다. 과금 계산의 입력 단가에 적용됩니다. |
| `data.usage.completion_tokens` integer | 출력(응답)에 사용한 토큰 수입니다. 과금 계산의 출력 단가에 적용됩니다. |
| `data.usage.total_tokens` integer | 입력과 출력 토큰을 합한 수입니다. 숫자로 오며, 단위·범위는 같은 응답의 다른 필드나 이 문서의 설명을 확인하세요. |
| `data.compacted_messages[].role` string | 압축된 이전 메시지의 작성자 역할입니다. |
| `data.compacted_messages[].content` string | 문맥 압축으로 요약된 이전 메시지 내용입니다. |

#### 입력 조건·전송 규칙

대화를 이어 가는 방법과 `compact` 옵션은 [멀티챗 가이드](https://apick.app/dev_guide/llm_multichat), 전체 항목은 [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat)를 보세요.

### 사용 예시

#### 예시 1. 정책 원문에 근거한 상담 답변

`system`에 역할과 정책 원문을 넣고, 같은 질문에 같은 답이 나오도록 `temperature`를 낮춥니다.

- 답변에 정책 숫자(일수·금액)가 원문 그대로 인용됐는지 확인합니다.
- 정책에 없는 질문에는 지정 문구로 답하는지 함께 시험합니다.

#### 예시 2. 모범 문답으로 답 형식 맞추기

모범 질문·답변 1쌍을 `messages[0]`·`messages[1]`에 넣고 실제 질문을 `messages[2]`로 보냅니다.

- 답변이 `### 공감` → `### 해결 방법` → `### 다음 단계` 순서를 지키는지 확인합니다.
- `data.compacted_messages`에는 `system`, 모범 문답, 실제 대화가 순서대로 들어 있습니다.

#### 예시 3. 문의를 JSON으로 분류

문의 유형·긴급도를 JSON으로 받아 상담 배정에 씁니다.

- `data.message.content`에서 첫 `{`부터 마지막 `}`까지 잘라 파싱합니다.
- `needs_human`이 `true`면 상담원에게 넘기는 식으로 판단 결과만 다음 단계에 씁니다.

#### 예시 4. 복잡한 정책 해석

여러 조건이 겹치는 문의는 추론 모델에 `speed=slow`로 보냅니다.

- 응답까지 시간이 걸리므로 클라이언트 시간 제한을 넉넉히 둡니다. 비용은 `api.cost`로 확인합니다.

### 응답 처리

**응답 형식** stream=true의 SSE는 생성문을 정리한 뒤 choices[].delta.content를 전송합니다. event: done에는 model, usage, cost, pl_id, compacted_messages가 포함되고 실패는 event: error로 전달됩니다. 토큰별 즉시 전송을 보장하지 않습니다.

```json
{
  "data": {
    "model": "meta-llama/Llama-3.3-70B-Instruct-Turbo",
    "message": { "role": "assistant", "content": "발송이 완료된 주문은 취소할 수 없지만, 상품을 받으신 뒤 반품으로 환불받으실 수 있습니다. 일반 상품은 수령 후 7일 이내 무료 반품입니다." },
    "usage": { "prompt_tokens": 152, "completion_tokens": 48, "total_tokens": 200 },
    "compacted_messages": [
      { "role": "system", "content": "당신은 신선식품 쇼핑몰 프레시마켓의 고객센터 상담원입니다. [정책] 주문 취소: 발송 전만 가능, 발송 후에는 수령 후 반품으로 안내. 일반 반품: 수령 후 7일 이내 무료. 정책에 없는 내용은 '상담원 확인 후 안내드리겠습니다'라고 답하세요." },
      { "role": "user", "content": "주문 취소하고 싶은데 이미 발송됐대요." },
      { "role": "assistant", "content": "발송이 완료된 주문은 취소할 수 없지만, 상품을 받으신 뒤 반품으로 환불받으실 수 있습니다. 일반 상품은 수령 후 7일 이내 무료 반품입니다." }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 5, "ms": 1320, "pl_id": 12345 }
}
```

### 요금·이용 조건

모델별 가격표 참고 · 요청당 기본 5P

### 관련 API

- [LLM(대규모 언어 모델) 서비스](https://apick.app/dev_guide/llm)
- [LLM 모델 카탈로그·가격·컨텍스트](https://apick.app/dev_guide/llm_models)
- [LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)
- [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)
- [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)

---

<a id="llm_deepseek"></a>

## DeepSeek Flash·Pro 대화 API

![DeepSeek Flash·Pro 대화 API 엔드포인트·요금·요청 파라미터 정리](../images/api/llm_deepseek.png)

> 공식 페이지: https://apick.app/dev_guide/llm_deepseek · 분류: AI

DeepSeek Flash·Pro 모델로 대화·추론·코딩·긴 문서 분석을 처리합니다. 대화 API의 model에 deepseek-flash 또는 deepseek-pro를 넣으면 되고, 생각 깊이 조절과 서버 보관 대화 세션을 함께 쓸 수 있습니다.

**POST** `https://apick.app/rest/llm/chat`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · SSE · 경로 1개 · 요금 모델별 가격표 참고 · 요청당 기본 5P

### 모델 고르기

| model | 잘 맞는 일 | 특징 |
|---|---|---|
| `deepseek-flash` | 상담·요약·분류·번역, 대량 처리, 이미지가 섞인 질문 | 빠르고 단가가 낮습니다. 이미지 입력을 받습니다. 최대 1M 토큰 컨텍스트. |
| `deepseek-pro` | 어려운 추론·수학·코드 작성과 리뷰, 긴 계약서·보고서 분석 | 더 깊고 정확한 답을 냅니다. 텍스트 전용. 최대 1M 토큰 컨텍스트. |

두 모델의 1M 토큰당 입력·출력 단가는 [모델 카탈로그](https://apick.app/dev_guide/llm_models)에서 `family=deepseek`로 조회합니다.

### 생각 모드(think)

| 설정 | 동작 | 쓰는 곳 |
|---|---|---|
| `thinking=false` · `speed=fast` | 생각 단계 없이 바로 답합니다. 가장 빠르고 출력 토큰이 적습니다. | 챗봇 응답, 분류·추출, 대량 처리 |
| `thinking_effort=low` · `speed=medium` | 짧게 생각한 뒤 답합니다. | 일반 질의응답, 간단한 계산·판단 |
| `thinking_effort=high` · `thinking=true` · `speed=slow` · 생략 | 충분히 생각한 뒤 답합니다. | 수학·코딩·정책 해석처럼 정확도가 중요한 일 |
| `thinking_effort=max` | 가장 깊게 생각합니다. 시간과 출력 토큰이 가장 많이 듭니다. | 어려운 증명·복잡한 설계 검토 |

`thinking`·`thinking_effort`를 보내면 `speed`보다 우선합니다. 기본은 최종 답변만 `data.message.content`로 돌려주고, `include_reasoning=true`면 생각 과정을 `data.message.reasoning_content`로 함께 줍니다. 생각에 쓴 토큰은 `data.usage.completion_tokens`에 포함되어 출력 단가로 계산되며, 그중 생각 몫은 `data.usage.reasoning_tokens`로 따로 보여 줍니다. 깊게 생각할수록 출력이 길어지니 `max_tokens`를 넉넉히 두세요.

### 요금

입력·출력 토큰 수 × 모델별 1M 토큰당 단가로 정산하고, 요청 합계를 포인트 단위로 올림합니다. 시간대·반복 입력과 관계없이 같은 단가입니다. 요청당 기본요금 5P가 최소액입니다. 대화 세션의 생성·조회·보관은 무료입니다. 모델별 단가는 [모델 카탈로그](https://apick.app/dev_guide/llm_models)의 `price`에서 확인합니다.

### 요청과 응답

#### API 요청

**POST** `/rest/llm/chat`

- Bearer 인증
- multipart/form-data
- JSON · SSE 응답

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string "model=${APICK_MODEL}" \
  --form-string 'speed=fast' \
  --form-string 'content=환불 규정을 세 줄로 요약해 줘.'
```

```json
{
  "data": {
    "model": "deepseek-flash",
    "message": {
      "role": "assistant",
      "content": "1. 구매 후 7일 안에 신청하면 전액 환불됩니다.\n2. 사용한 상품은 환불 없음.\n3. 배송비는 고객이 부담합니다."
    },
    "usage": {
      "prompt_tokens": 1240,
      "completion_tokens": 58,
      "total_tokens": 1298
    },
    "compacted_messages": [
      {
        "role": "system",
        "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다."
      },
      {
        "role": "user",
        "content": "환불 규정을 세 줄로 요약해 줘."
      },
      {
        "role": "assistant",
        "content": "1. 구매 후 7일 안에 신청하면 전액 환불됩니다.\n2. 사용한 상품은 환불 없음.\n3. 배송비는 고객이 부담합니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 5,
    "ms": 1830,
    "pl_id": 12345
  }
}
```

##### 요청 파라미터 26개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `model` string 필수 | 모델 id (llm_models Tool로 조회 가능, 예: openai/gpt-oss-120b) 예시`모델_목록에서_선택한_ID` |
| `content` string 조건부 | 단발 입력 — 사용자 메시지 한 건만 보내는 간편 형태. messages 와 둘 중 하나는 필수 예시`환불 규정을 세 줄로 요약해 줘.` |
| `messages[0][role]` string 조건부 | 각 메시지의 작성자. messages를 사용하면 각 항목에 필요합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `messages[0][content]` string 조건부 | 각 메시지의 본문. 0부터 연속된 인덱스로 대화 순서를 전달합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `system` string 선택 | system 프롬프트 (역할·페르소나·정책·배경지식). 미지정 시 기본 한국어 어시스턴트 프롬프트가 적용됩니다 |
| `speed` string 선택 | 응답 속도/추론 깊이 — 'fast'(얕게, 빠름) \| 'medium' \| 'slow'(깊게, 느림). 한글 '빠름'\|'중간'\|'느림' 허용. 추론 특화 모델에서 효과가 큽니다 예시`fast` |
| `thinking` boolean 선택 | 생각 모드 켜기·끄기. true면 생각한 뒤 답하고 false면 바로 답합니다. 보내면 speed보다 우선합니다. |
| `thinking_effort` string 선택 | 생각 깊이 low·high·max. 보내면 생각 모드가 켜집니다. max는 가장 오래 생각해 출력 토큰이 가장 많습니다. 가능한 값은 2가지입니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. |
| `include_reasoning` boolean 선택 | true면 생각 과정을 data.message.reasoning_content로 함께 돌려줍니다. 기본은 최종 답변만 줍니다. true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `session_id` string 선택 | 대화 세션 ID. 보내면 이번 턴의 새 메시지만 보내도 앞선 대화가 이어집니다. |
| `max_tokens` integer 선택 | 응답 최대 토큰. 미지정 시 모델 컨텍스트 기반 안전 상한으로 자동 설정, 명시한 값은 클램프 없이 그대로 적용 |
| `stream` boolean 선택 | true이면 SSE 응답을 받습니다. false이면 완성된 JSON 응답을 받습니다. 생성된 내용을 정리한 뒤 전송하며 토큰별 전송을 보장하지 않습니다. 기본값`false` |
| `messages` array 선택 | OpenAI 형식 [{role, content}] 배열. role 은 'system'\|'user'\|'assistant'. content 와 둘 중 하나는 필수, 동시 지정 시 messages 우선. 멀티턴 대화는 응답의 compacted_messages 를 다음 턴에 그대로 전송 |
| `compact` object 선택 | 히스토리 압축 옵션 { strategy: 'none'(기본) \| 'sliding_window' \| 'relevance', window_pairs: 유지할 user/assistant 페어 수 (기본 10, 최소 1) }. relevance 는 최근 대화와 함께 최신 질문에 필요한 이전 대화를 골라 남긴다. 긴 대화의 input 토큰 누적 방지 |
| `temperature` number 선택 | 출력 다양성 0.0~2.0. 낮을수록 재현성, 높을수록 창의성 (미지정 시 모델 기본값) |
| `messages[0][name]` string 선택 | 메시지 작성자의 이름. 사용하는 모델의 지원 여부를 확인하세요. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `messages[0][content][0][type]` string 조건부 | 여러 종류의 콘텐츠를 담을 때 항목의 종류. 같은 메시지의 content 문자열과 함께 보낼 수 없습니다. 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image_url = 이미지 주소를 담은 콘텐츠 조각입니다. 텍스트와 함께 보낼 수 있습니다. input_audio = 음성 입력을 담은 콘텐츠 조각입니다. 지원 모델에서만 사용할 수 있습니다. 허용값`text` `image_url` `input_audio` |
| `messages[0][content][0][text]` string 조건부 | 콘텐츠 항목이 text일 때 실제 텍스트입니다. 빈 문자열은 허용되지 않으며, 같은 메시지의 다른 콘텐츠와 순서대로 결합됩니다. |
| `messages[0][content][0][image_url][url]` string 조건부 | type=image_url일 때 이미지 URL 또는 data URL. 모델이 이미지 입력을 지원해야 합니다. |
| `messages[0][content][0][image_url][detail]` string 선택 | 이미지 입력을 분석할 때 사용할 해상도 힌트입니다. auto는 모델 기본값, low는 빠르고 저렴, high는 작은 글자·세부 묘사에 유리합니다. 모델이 지원하지 않으면 무시됩니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. low = 낮은 해상도·짧은 문맥처럼 비용과 속도를 우선하는 값입니다. high = 높은 해상도·긴 문맥처럼 정확도를 우선하는 값입니다. 토큰·처리 시간이 늘어납니다. 허용값`auto` `low` `high` |
| `messages[0][content][0][input_audio][data]` string 조건부 | type=input_audio일 때 음성 Base64 값. 음성 입력 지원 모델에서만 사용합니다. |
| `messages[0][content][0][input_audio][format]` string 조건부 | 음성 입력 형식. 모델에서 지원하는 형식을 사용합니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |
| `message[role]` string 선택 | 단일 메시지 객체의 역할. content 대신 객체로 보낼 때 사용합니다. 가능한 값은 3가지입니다. system = 대화의 규칙·역할을 지정하는 시스템 메시지입니다. 사용자 메시지보다 먼저 적용됩니다. user = 사용자가 보낸 질문·지시 메시지입니다. assistant = 모델이 이전에 답한 메시지입니다. 대화 맥락을 이어 갈 때 넣습니다. 허용값`system` `user` `assistant` |
| `message[content]` string 선택 | 단일 메시지 방식에서 사용하는 본문입니다. 문자열 또는 콘텐츠 배열을 받으며, messages 배열과 동시에 보내지 마세요. |
| `compact[strategy]` string 선택 | 대화 유지 방식. none은 전체 유지, sliding_window는 최근 대화쌍을 유지, relevance는 최근 대화쌍과 마지막 질문에 필요한 이전 대화쌍만 모델에 보냅니다. 가능한 값은 3가지입니다. none = 해당 옵션을 적용하지 않는 값입니다. 생략했을 때의 기본 동작과 같습니다. sliding_window = 최근 대화쌍만 유지하는 압축 방식입니다. 오래된 대화는 모델에 전달되지 않습니다. relevance = 검색어와의 관련도가 높은 순서로 정렬하는 값입니다. 기본 정렬로 가장 많이 쓰입니다. 허용값`none` `sliding_window` `relevance` 기본값`none` |
| `compact[window_pairs]` integer 선택 | sliding_window·relevance에서 모델에 보낼 대화쌍 수. 최소 1, 기본 10입니다. 기본값`10` 최솟값1 |

#### 입력 조건·전송 규칙

대화 API와 같은 경로입니다. 여기에는 DeepSeek 모델에서 자주 쓰는 항목만 적었습니다. 전체 항목은 [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat)를 보세요.

### 사용 예시

#### 예시 1. 빠른 답변(생각 없이)

챗봇 응답·분류처럼 빠른 답이 필요하면 `deepseek-flash`에 `speed=fast`를 보냅니다.

- 답변은 `data.message.content`에 있습니다.
- `data.usage.completion_tokens`가 작을수록 비용이 줄어듭니다.

#### 예시 2. 어려운 문제를 깊게 생각해서

수학·코드·정책 해석처럼 정확도가 중요하면 `deepseek-pro`에 `speed=slow`를 보냅니다.

- 생각에 쓴 토큰은 `data.usage.completion_tokens`에 포함됩니다. 넉넉한 `max_tokens`를 두세요.

#### 예시 3. 생각 모드를 켜고 생각 과정까지 받기

가장 깊게 생각해야 하는 문제는 `thinking_effort=max`로 보내고, 생각 과정이 필요하면 `include_reasoning=true`를 함께 보냅니다.

- 최종 답변은 `data.message.content`, 생각 과정은 `data.message.reasoning_content`에 있습니다.
- 생각에 쓴 토큰은 `data.usage.reasoning_tokens`로 보이고 `data.usage.completion_tokens`에 포함되어 계산됩니다.

#### 예시 4. 정해진 규칙으로 상담하기

상담 규칙을 `system`에 넣고 고객 질문을 `content`로 보냅니다.

- 답변이 `system`의 규칙(7일 이내·사용품 불가)을 따르는지 `data.message.content`로 확인합니다.

### 응답 처리

**응답 형식** stream=true의 SSE는 생성문을 정리한 뒤 choices[].delta.content를 전송합니다. event: done에는 model, usage, cost, pl_id, compacted_messages가 포함되고 실패는 event: error로 전달됩니다. 토큰별 즉시 전송을 보장하지 않습니다.

```json
{
  "data": {
    "model": "deepseek-flash",
    "message": { "role": "assistant", "content": "1. 구매 후 7일 안에 신청하면 전액 환불됩니다.\n2. 사용한 상품은 환불 없음.\n3. 배송비는 고객이 부담합니다." },
    "usage": { "prompt_tokens": 1240, "completion_tokens": 58, "total_tokens": 1298 },
    "compacted_messages": [
      { "role": "system", "content": "당신은 한국어 AI 어시스턴트입니다. 모든 답변은 한국어로 작성합니다. 사용자가 명시적으로 다른 언어를 요청한 경우에만 해당 언어로 응답합니다. 답변은 명확하고 간결하게, 필요한 경우 Markdown 서식(목록·코드 블록·굵은 글씨)을 활용합니다." },
      { "role": "user", "content": "환불 규정을 세 줄로 요약해 줘." },
      { "role": "assistant", "content": "1. 구매 후 7일 안에 신청하면 전액 환불됩니다.\n2. 사용한 상품은 환불 없음.\n3. 배송비는 고객이 부담합니다." }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 5, "ms": 1830, "pl_id": 12345 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.model | String | 요청한 모델 ID(`deepseek-flash`·`deepseek-pro`) |
| data.message.content | String | 최종 답변 |
| data.usage.prompt_tokens | Integer | 입력 토큰 수 |
| data.usage.completion_tokens | Integer | 출력 토큰 수(생각에 쓴 토큰 포함) |
| data.usage.reasoning_tokens | Integer | 그중 생각에 쓴 토큰 수 |
| data.message.reasoning_content | String | `include_reasoning=true`일 때 생각 과정 |
| data.compacted_messages | Array | 세션 없이 쓸 때 다음 요청의 `messages`로 보낼 대화 기록 |
| data.session | Object | `session_id`를 보냈을 때 세션 저장 결과(`session_id`·`saved`·`message_count`·`expires_at`) |
| api.cost | Integer | 이번 요청에서 차감된 포인트 |

### 오류 코드

| HTTP | data.msg | 대처 |
|---|---|---|
| 400 | unsupported model (text-generation 카탈로그 외) | `deepseek-flash`·`deepseek-pro` 철자를 확인하세요. |
| 400 | unsupported speed | `fast`·`medium`·`slow`(또는 한글 값)만 씁니다. |
| 400 | thinking_effort 는 'low' \| 'high' \| 'max' 만 허용 | `thinking`은 `true`·`false`, `thinking_effort`는 `low`·`high`·`max`만 씁니다. `thinking=false`와 `thinking_effort`는 함께 보낼 수 없습니다. |
| 402 | 잔액 부족 … | 포인트를 충전하거나 `max_tokens`를 낮추세요. 동시에 보낸 요청은 각 요청의 예상 최대 금액을 함께 잔액에서 확인합니다. |
| 404 | 세션을 찾을 수 없습니다. … | 만료·삭제된 세션입니다. 새 세션을 만드세요. |
| 409 | 이 세션은 다른 요청을 처리하는 중입니다. … | 같은 세션의 앞 요청이 끝난 뒤 보내세요. |
| 503 | 현재 이용 요금 확인이 어렵습니다. … | 잠시 후 다시 요청하세요. |
| 502 | 외부 처리 서비스 응답 오류 | `data.retryable`이 `true`면 잠시 뒤 한 번만 다시 보내세요. |

실패한 요청은 `api.cost`가 0이며 차감 없음.

### 요금·이용 조건

모델별 가격표 참고 · 요청당 기본 5P

### 관련 API

- [LLM(대규모 언어 모델) 서비스](https://apick.app/dev_guide/llm)
- [LLM 모델 카탈로그·가격·컨텍스트](https://apick.app/dev_guide/llm_models)
- [LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)
- [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)
- [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)

---

<a id="llm_sessions"></a>

## LLM 대화 세션 관리 API

![LLM 대화 세션 관리 API 엔드포인트·요금·요청 파라미터 정리](../images/api/llm_sessions.png)

> 공식 페이지: https://apick.app/dev_guide/llm_sessions · 분류: AI

대화 기록을 서버에 맡깁니다. 세션을 만든 뒤 대화 API에 session_id와 이번 질문만 보내면 앞선 대화가 이어집니다. 모든 대화 모델에서 쓸 수 있고 세션 생성·조회·보관은 무료입니다.

**POST** `https://apick.app/rest/llm/sessions/create`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · 경로 5개 · 요금 서비스별 요금 조건 확인

### 흐름

| 순서 | 요청 | 하는 일 |
|---|---|---|
| 1 | `POST /rest/llm/sessions/create` | 세션을 만들고 `data.session_id`를 받습니다. 지시문(`system`)을 함께 저장할 수 있습니다. |
| 2 | `POST /rest/llm/chat` | `session_id`와 이번 질문(`content`)만 보냅니다. 서버가 저장된 대화 뒤에 붙여 모델에 보내고 답변을 세션에 저장합니다. |
| 3 | `POST /rest/llm/sessions/get` | 지금까지의 대화를 확인합니다(화면 다시 그리기 등). |
| 4 | `POST /rest/llm/sessions/reset` · `delete` | 대화를 비우거나 세션을 지웁니다. |

### 대화 이어 가기

- 대화 요청에 `session_id`를 넣고 `content`(또는 이번 턴의 `messages`)에 새 질문만 담습니다. 이전 질문·답변을 다시 보내지 않습니다.
- `messages`에 `system` 메시지는 넣지 않습니다. 지시문을 바꾸려면 대화 요청의 `system` 항목으로 보냅니다. 바꾼 지시문은 세션에 저장됩니다.
- 응답에는 `compacted_messages` 대신 `data.session`이 옵니다. `data.session.saved`가 `false`면 답변은 정상이지만 이번 턴이 저장되지 않았으니, 다음 질문에 이번 내용을 함께 보내세요.
- 한 세션은 한 번에 한 요청만 처리합니다. 앞 요청이 끝나기 전에 같은 세션으로 보내면 409입니다. 동시에 여러 대화를 하려면 세션을 나눕니다.
- 실패한 요청(잔액 부족·처리 오류 등)은 세션에 남지 않습니다.
- `compact`는 모델에 보내는 대화에만 적용되고, 세션에는 줄이지 않은 대화가 남습니다.

대화 요청의 전체 항목과 응답은 [대화 API 레퍼런스](https://apick.app/dev_guide/llm_chat), DeepSeek 모델과 함께 쓰는 예는 [DeepSeek 대화 가이드](https://apick.app/dev_guide/llm_deepseek)를 보세요.

### 보관 기간과 한도

| 항목 | 기준 |
|---|---|
| 보관 기간 | 마지막 대화 후 7일. 대화할 때마다 다시 7일로 늘어나며, 조회만으로는 늘어나지 않습니다. 지나면 자동으로 지워집니다. |
| 세션 수 | 계정당 1,000개까지 보관합니다. 넘으면 만들 때 409입니다. |
| 세션 크기 | 메시지 1,000개 또는 약 4MB를 넘으면 오래된 메시지부터 지워집니다. 지시문(`system`)은 지워지지 않습니다. |
| 접근 | 세션을 만든 계정만 쓰고 볼 수 있습니다. 대화 내용은 암호화해 보관합니다. |
| 요금 | 세션 생성·목록·조회·초기화·삭제와 보관은 무료입니다. 대화 요청은 평소처럼 사용한 토큰만큼 과금됩니다. |

### 요청과 응답

#### 1 API 요청

**POST** `/rest/llm/sessions/create`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/sessions/create' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'title=반품 상담' \
  --form-string 'system=당신은 쇼핑몰 반품 상담원입니다. 존댓말로 짧게 답합니다.'
```

```json
{
  "data": {
    "session_id": "llms_0f1e2d3c4b5a69788796a5b4",
    "title": "반품 상담",
    "model": "deepseek-flash",
    "message_count": 2,
    "created_at": "2026-10-27T01:00:00.000Z",
    "updated_at": "2026-10-27T01:02:10.000Z",
    "expires_at": "2026-11-03T01:02:10.000Z",
    "system": "당신은 쇼핑몰 반품 상담원입니다. 존댓말로 짧게 답합니다.",
    "messages": [
      {
        "role": "user",
        "content": "어제 받은 상품을 반품하고 싶어요."
      },
      {
        "role": "assistant",
        "content": "불편을 드려 죄송합니다. 주문번호를 알려 주시면 반품 접수를 도와드리겠습니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 12,
    "pl_id": null
  }
}
```

##### 요청 파라미터 6개

| 파라미터 | 설명 |
|---|---|
| `session_id` string 조건부 | 세션 ID(llms_로 시작). get·reset·delete에서 필수입니다. |
| `system` string 선택 | 대화 전체에 적용할 지시문(최대 100,000자). create에서 저장하고, reset에서 보내면 바꿉니다. 비워 두면 한국어로 답하도록 하는 기본 지시문을 씁니다. 예시`당신은 쇼핑몰 반품 상담원입니다. 존댓말로 짧게 답합니다.` |
| `title` string 선택 | create에서 붙이는 세션 이름(최대 100자). 생략하면 첫 질문 앞부분으로 정해집니다. 예시`반품 상담` |
| `model` string 선택 | create에서 기록해 둘 모델 ID. 실제 대화의 모델은 대화 요청의 model이 정합니다. |
| `limit` integer 선택 | list에서 받을 개수. 기본 20, 최대 100. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `offset` integer 선택 | list에서 건너뛸 개수. 기본 0. 최근에 쓴 세션부터 정렬됩니다. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |

#### 2 API 요청

**POST** `/rest/llm/sessions/list`

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/llm/sessions/list' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

```json
{
  "data": {
    "session_id": "llms_0f1e2d3c4b5a69788796a5b4",
    "title": "반품 상담",
    "model": "deepseek-flash",
    "message_count": 2,
    "created_at": "2026-10-27T01:00:00.000Z",
    "updated_at": "2026-10-27T01:02:10.000Z",
    "expires_at": "2026-11-03T01:02:10.000Z",
    "system": "당신은 쇼핑몰 반품 상담원입니다. 존댓말로 짧게 답합니다.",
    "messages": [
      {
        "role": "user",
        "content": "어제 받은 상품을 반품하고 싶어요."
      },
      {
        "role": "assistant",
        "content": "불편을 드려 죄송합니다. 주문번호를 알려 주시면 반품 접수를 도와드리겠습니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 12,
    "pl_id": null
  }
}
```

##### 요청 파라미터 6개

| 파라미터 | 설명 |
|---|---|
| `session_id` string 조건부 | 세션 ID(llms_로 시작). get·reset·delete에서 필수입니다. |
| `system` string 선택 | 대화 전체에 적용할 지시문(최대 100,000자). create에서 저장하고, reset에서 보내면 바꿉니다. 비워 두면 한국어로 답하도록 하는 기본 지시문을 씁니다. |
| `title` string 선택 | create에서 붙이는 세션 이름(최대 100자). 생략하면 첫 질문 앞부분으로 정해집니다. |
| `model` string 선택 | create에서 기록해 둘 모델 ID. 실제 대화의 모델은 대화 요청의 model이 정합니다. |
| `limit` integer 선택 | list에서 받을 개수. 기본 20, 최대 100. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `offset` integer 선택 | list에서 건너뛸 개수. 기본 0. 최근에 쓴 세션부터 정렬됩니다. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |

#### 3 API 요청

**POST** `/rest/llm/sessions/get`

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/llm/sessions/get' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

```json
{
  "data": {
    "session_id": "llms_0f1e2d3c4b5a69788796a5b4",
    "title": "반품 상담",
    "model": "deepseek-flash",
    "message_count": 2,
    "created_at": "2026-10-27T01:00:00.000Z",
    "updated_at": "2026-10-27T01:02:10.000Z",
    "expires_at": "2026-11-03T01:02:10.000Z",
    "system": "당신은 쇼핑몰 반품 상담원입니다. 존댓말로 짧게 답합니다.",
    "messages": [
      {
        "role": "user",
        "content": "어제 받은 상품을 반품하고 싶어요."
      },
      {
        "role": "assistant",
        "content": "불편을 드려 죄송합니다. 주문번호를 알려 주시면 반품 접수를 도와드리겠습니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 12,
    "pl_id": null
  }
}
```

##### 요청 파라미터 6개

| 파라미터 | 설명 |
|---|---|
| `session_id` string 조건부 | 세션 ID(llms_로 시작). get·reset·delete에서 필수입니다. |
| `system` string 선택 | 대화 전체에 적용할 지시문(최대 100,000자). create에서 저장하고, reset에서 보내면 바꿉니다. 비워 두면 한국어로 답하도록 하는 기본 지시문을 씁니다. |
| `title` string 선택 | create에서 붙이는 세션 이름(최대 100자). 생략하면 첫 질문 앞부분으로 정해집니다. |
| `model` string 선택 | create에서 기록해 둘 모델 ID. 실제 대화의 모델은 대화 요청의 model이 정합니다. |
| `limit` integer 선택 | list에서 받을 개수. 기본 20, 최대 100. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `offset` integer 선택 | list에서 건너뛸 개수. 기본 0. 최근에 쓴 세션부터 정렬됩니다. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |

#### 4 API 요청

**POST** `/rest/llm/sessions/reset`

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/llm/sessions/reset' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

```json
{
  "data": {
    "session_id": "llms_0f1e2d3c4b5a69788796a5b4",
    "title": "반품 상담",
    "model": "deepseek-flash",
    "message_count": 2,
    "created_at": "2026-10-27T01:00:00.000Z",
    "updated_at": "2026-10-27T01:02:10.000Z",
    "expires_at": "2026-11-03T01:02:10.000Z",
    "system": "당신은 쇼핑몰 반품 상담원입니다. 존댓말로 짧게 답합니다.",
    "messages": [
      {
        "role": "user",
        "content": "어제 받은 상품을 반품하고 싶어요."
      },
      {
        "role": "assistant",
        "content": "불편을 드려 죄송합니다. 주문번호를 알려 주시면 반품 접수를 도와드리겠습니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 12,
    "pl_id": null
  }
}
```

##### 요청 파라미터 6개

| 파라미터 | 설명 |
|---|---|
| `session_id` string 조건부 | 세션 ID(llms_로 시작). get·reset·delete에서 필수입니다. |
| `system` string 선택 | 대화 전체에 적용할 지시문(최대 100,000자). create에서 저장하고, reset에서 보내면 바꿉니다. 비워 두면 한국어로 답하도록 하는 기본 지시문을 씁니다. |
| `title` string 선택 | create에서 붙이는 세션 이름(최대 100자). 생략하면 첫 질문 앞부분으로 정해집니다. |
| `model` string 선택 | create에서 기록해 둘 모델 ID. 실제 대화의 모델은 대화 요청의 model이 정합니다. |
| `limit` integer 선택 | list에서 받을 개수. 기본 20, 최대 100. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `offset` integer 선택 | list에서 건너뛸 개수. 기본 0. 최근에 쓴 세션부터 정렬됩니다. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |

#### 5 API 요청

**POST** `/rest/llm/sessions/delete`

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/llm/sessions/delete' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

```json
{
  "data": {
    "session_id": "llms_0f1e2d3c4b5a69788796a5b4",
    "title": "반품 상담",
    "model": "deepseek-flash",
    "message_count": 2,
    "created_at": "2026-10-27T01:00:00.000Z",
    "updated_at": "2026-10-27T01:02:10.000Z",
    "expires_at": "2026-11-03T01:02:10.000Z",
    "system": "당신은 쇼핑몰 반품 상담원입니다. 존댓말로 짧게 답합니다.",
    "messages": [
      {
        "role": "user",
        "content": "어제 받은 상품을 반품하고 싶어요."
      },
      {
        "role": "assistant",
        "content": "불편을 드려 죄송합니다. 주문번호를 알려 주시면 반품 접수를 도와드리겠습니다."
      }
    ],
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 12,
    "pl_id": null
  }
}
```

##### 요청 파라미터 6개

| 파라미터 | 설명 |
|---|---|
| `session_id` string 조건부 | 세션 ID(llms_로 시작). get·reset·delete에서 필수입니다. |
| `system` string 선택 | 대화 전체에 적용할 지시문(최대 100,000자). create에서 저장하고, reset에서 보내면 바꿉니다. 비워 두면 한국어로 답하도록 하는 기본 지시문을 씁니다. |
| `title` string 선택 | create에서 붙이는 세션 이름(최대 100자). 생략하면 첫 질문 앞부분으로 정해집니다. |
| `model` string 선택 | create에서 기록해 둘 모델 ID. 실제 대화의 모델은 대화 요청의 model이 정합니다. |
| `limit` integer 선택 | list에서 받을 개수. 기본 20, 최대 100. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `offset` integer 선택 | list에서 건너뛸 개수. 기본 0. 최근에 쓴 세션부터 정렬됩니다. 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |

### 사용 예시

#### 예시 1. 세션 만들기

대화를 시작할 때 지시문과 이름을 정해 세션을 만듭니다.

- `data.session_id`를 대화 요청의 `session_id`로 보냅니다.
- `data.expires_at`이 지나면 세션이 지워집니다. 대화할 때마다 7일 뒤로 늘어납니다.

#### 예시 2. 내 세션 목록

최근에 쓴 세션부터 20개씩 받아 대화 목록 화면을 만듭니다.

- `data.sessions[].title`·`updated_at`으로 목록을 그리고, `data.total`로 다음 페이지가 있는지 판단합니다.

#### 예시 3. 대화 내용 다시 불러오기

앱을 다시 열었을 때 지난 대화를 화면에 그립니다.

- `data.messages`에 질문·답변이 순서대로 있습니다.

#### 예시 4. 대화 지우고 새로 시작

지시문은 그대로 두고 대화만 비웁니다. 세션을 통째로 지우려면 `/rest/llm/sessions/delete`를 씁니다.

- `data.message_count`가 0이면 비워진 것입니다.

### 응답 처리

```json
{
  "data": {
    "session_id": "llms_0f1e2d3c4b5a69788796a5b4",
    "title": "반품 상담",
    "model": "deepseek-flash",
    "message_count": 2,
    "created_at": "2026-10-27T01:00:00.000Z",
    "updated_at": "2026-10-27T01:02:10.000Z",
    "expires_at": "2026-11-03T01:02:10.000Z",
    "system": "당신은 쇼핑몰 반품 상담원입니다. 존댓말로 짧게 답합니다.",
    "messages": [
      { "role": "user", "content": "어제 받은 상품을 반품하고 싶어요." },
      { "role": "assistant", "content": "불편을 드려 죄송합니다. 주문번호를 알려 주시면 반품 접수를 도와드리겠습니다." }
    ],
    "ic_id": null, "result": 1, "msg": "", "success": 1
  },
  "api": { "success": true, "cost": 0, "ms": 12, "pl_id": null }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.session_id | String | 세션 ID(`create`·`get`·`reset`·`delete`) |
| data.title | String | 세션 이름 |
| data.model | String/null | 마지막 대화에 쓴 모델 ID |
| data.message_count | Integer | 저장된 메시지 수(`system` 제외) |
| data.created_at | String | 만든 시각(ISO 8601) |
| data.updated_at | String | 마지막으로 대화한 시각 |
| data.expires_at | String | 자동으로 지워지는 시각 |
| data.system | String | 저장된 지시문(`get`·`reset`). 비어 있으면 기본 지시문을 씁니다. |
| data.messages | Array | 저장된 대화(`get`·`reset`). `role`·`content` 순서대로 들어 있습니다. |
| data.sessions | Array | `list`의 세션 목록. 항목마다 위의 `session_id`~`expires_at`가 있고 대화 내용은 없습니다. |
| data.total | Integer | `list`에서 보관 중인 전체 세션 수 |
| data.deleted | Boolean | `delete` 성공 시 `true` |
| api.cost | Integer | 항상 0 |

### 업무 실패 응답 형식

#### 업무 실패 응답 data.error

```json
{
  "data": {
    "error": "입력값을 확인해 주세요.",
    "success": 0
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 5
  }
}
```

### 오류 코드

| HTTP | data.code | 대처 |
|---|---|---|
| 400 | SESSION_ID_REQUIRED | `session_id`를 보내세요. |
| 400 | UNSUPPORTED_MODEL | `model`은 모델 카탈로그의 ID를 씁니다. |
| 400 | SESSION_SYSTEM_TOO_LONG | `system`을 100,000자 이하로 줄이세요. |
| 401 | - | 인증키를 확인하세요. |
| 404 | SESSION_NOT_FOUND | 만료(마지막 대화 후 7일)·삭제됐거나 다른 계정의 세션입니다. 새 세션을 만드세요. |
| 409 | SESSION_BUSY | 같은 세션의 대화가 진행 중입니다. 끝난 뒤 다시 보내세요. |
| 409 | SESSION_LIMIT | 보관 세션이 1,000개입니다. 쓰지 않는 세션을 지우세요. |
| 503 | SESSION_UNAVAILABLE | 잠시 후 다시 시도하세요. |

### 요금·이용 조건

서비스별 요금 조건 확인

### 관련 API

- [LLM(대규모 언어 모델) 서비스](https://apick.app/dev_guide/llm)
- [LLM 모델 카탈로그·가격·컨텍스트](https://apick.app/dev_guide/llm_models)
- [LLM 단발 호출 가이드](https://apick.app/dev_guide/llm_single)
- [LLM 채팅 API 레퍼런스](https://apick.app/dev_guide/llm_chat)
- [LLM 멀티챗 가이드](https://apick.app/dev_guide/llm_multichat)

---

<a id="text_summary"></a>

## 텍스트 요약 AI API

![텍스트 요약 AI API 엔드포인트·요금·요청 파라미터 정리](../images/api/text_summary.png)

> 공식 페이지: https://apick.app/dev_guide/text_summary · 분류: AI

최대 100,000자의 글을 보내면 핵심만 간결하게 정리한 한국어 요약문을 돌려줍니다. 모델이나 옵션을 고를 필요 없이 text 하나만 보냅니다.

**POST** `https://apick.app/rest/llm/text_summary`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · 경로 1개 · 요금 기본 단가 100P · 건당

### 이럴 때 씁니다

| 상황 | 보내는 글 |
|---|---|
| 기사·보도자료 요약 | 본문 전체 |
| 회의록·상담 기록 정리 | 녹취를 글로 옮긴 내용 |
| 긴 리뷰·문의 묶음 훑어보기 | 여러 건을 줄바꿈으로 이어 붙인 글 |
| 보고서 첫머리 요약 만들기 | 보고서 본문 |

요약 길이·말투·형식을 직접 정하고 싶다면 [대화 API 단발 호출](https://apick.app/dev_guide/llm_single)에 `system` 지시문을 넣어 쓰세요.

### 요금

요청 1건당 기본요금 100포인트입니다. 입력·출력 사용량으로 계산한 금액(모델별 단가 기준, 포인트 단위 올림)이 100포인트보다 크면 그 금액을 받습니다. 긴 글일수록 100포인트를 넘을 수 있으며, 실제 차감액은 `api.cost`로 확인합니다. 잔액이 100포인트 이상이어야 접수됩니다. 1포인트 = 1원(부가세 별도).

### 요청과 응답

#### API 요청

**POST** `/rest/llm/text_summary`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/text_summary' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'text=최근 국내 소비자 물가 상승률이 2개월 연속 2%대에 머물렀다. 정부는 신선식품 수급 불안이 여전하나 유가 하락 효과로 전반적 물가는 안정세를 찾고 있다고 평가했다.'
```

```json
{
  "data": {
    "text": "국내 소비자 물가 상승률이 2개월 연속 2%대를 유지했으며, 신선식품 수급 불안은 남아 있지만 유가 하락으로 전반적 물가는 안정세라는 정부 평가가 나왔다.",
    "input_length": 96,
    "output_length": 83,
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 100,
    "ms": 1832,
    "pl_id": 901234
  }
}
```

##### 요청 파라미터 2개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `text` string 필수 | 요약할 원문입니다. 공백 포함 최대 100,000자까지 보낼 수 있으며, 길이가 길수록 처리 시간과 토큰 사용량이 늘어납니다. 예시`최근 국내 소비자 물가 상승률이 2개월 연속 2%대에 머물렀다. 정부는 신선식품 수급 불안이 여전하나 유가 하락 효과로 전반적 물가는 안정세를 찾고 있다고 평가했다.` |
| `content` string 선택 | text와 같은 뜻의 다른 이름. text를 보내면 쓰지 않습니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |

#### 입력 조건·전송 규칙

`model`, `temperature`, `max_tokens` 같은 다른 값은 보내도 그대로입니다. 같은 글을 다시 보내도 매번 새로 요약하고 과금합니다.

### 사용 예시

#### 예시 1. 기사 요약

기사 본문을 그대로 보내 핵심 요약을 받습니다.

- 요약문은 `data.text`, 원문·요약 글자 수는 `data.input_length`·`data.output_length`입니다.
- `api.cost`는 최소 100이며 긴 글은 더 클 수 있습니다.

#### 예시 2. 회의록 정리

줄바꿈이 있는 회의 기록도 그대로 보낼 수 있습니다.

- 결정 사항과 담당자가 빠지지 않았는지 `data.text`를 확인합니다.

#### 예시 3. 100,000자가 넘는 글

한 번에 100,000자까지 보낼 수 있습니다. 더 긴 글은 장·절 단위로 나눠 요약한 뒤, 요약문들을 이어 붙여 한 번 더 요약합니다.

- 길이를 넘기면 400과 함께 `data.input_length`·`data.max_length`가 옵니다. 과금되지 않습니다.

### 응답 처리

```json
{
  "data": {
    "text": "국내 소비자 물가 상승률이 2개월 연속 2%대를 유지했으며, 신선식품 수급 불안은 남아 있지만 유가 하락으로 전반적 물가는 안정세라는 정부 평가가 나왔다.",
    "input_length": 96,
    "output_length": 83,
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": { "success": true, "cost": 100, "ms": 1832, "pl_id": 901234 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.text | String | 요약문 |
| data.input_length | Integer | 보낸 원문의 글자 수 |
| data.output_length | Integer | 요약문의 글자 수 |
| data.result | Integer | 1 성공, 0 실패 |
| data.msg | String | 실패 사유. 성공하면 빈 문자열 |
| api.cost | Integer | 차감된 포인트(최소 100). 실패하면 0 |
| api.pl_id | Integer/null | 포인트 사용 내역 번호 |

### 업무 실패 응답 형식

#### 업무 실패 응답 data.error

```json
{
  "data": {
    "error": "입력값을 확인해 주세요.",
    "success": 0
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 5
  }
}
```

### 오류 코드

| HTTP | data.msg | 대처 |
|---|---|---|
| 400 | text required | 비어 있지 않은 `text`를 보내세요. |
| 400 | 텍스트는 최대 100000자까지 입력 가능합니다. | 글을 나눠 여러 번 요약하세요. `data.input_length`·`data.max_length`로 길이를 확인할 수 있습니다. |
| 402 | 잔액 부족 (최소 100포인트 필요) | 포인트를 충전한 뒤 다시 요청하세요. |
| 500 | 서비스 설정 확인이 어렵습니다. | 잠시 후 다시 시도하고, 계속되면 문의하세요. |
| 502 | 외부 처리 서비스 응답 오류 | `data.retryable`이 `true`면 잠시 후 한 번 다시 보내세요. |

실패한 요청은 요금 차감 없음(`api.cost` 0).

### 요금·이용 조건

기본 단가 100P · 건당

### 관련 API

- [tts](https://apick.app/dev_guide/tts)
- [오디오 텍스트 변환(STT)](https://apick.app/dev_guide/stt)
- [음성 변조](https://apick.app/dev_guide/voice_change)
- [한글 표기 정규화 AI](https://apick.app/dev_guide/text_pronunciation)
- [텍스트 다듬기 AI](https://apick.app/dev_guide/text_polish)

---

<a id="text_polish"></a>

## 텍스트 다듬기 AI API

![텍스트 다듬기 AI API 엔드포인트·요금·요청 파라미터 정리](../images/api/text_polish.png)

> 공식 페이지: https://apick.app/dev_guide/text_polish · 분류: AI

최대 100,000자의 글에서 문법·맞춤법·띄어쓰기·어색한 표현·문장 순서를 의미는 그대로 둔 채 자연스럽게 다듬어 돌려줍니다. 설명 없이 다듬은 글만 받습니다.

**POST** `https://apick.app/rest/llm/text_polish`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · 경로 1개 · 요금 기본 단가 100P · 건당

### 어떤 교정을 해 주나요?

| 대상 | 내용 |
|---|---|
| 문법 | 주어·서술어 호응, 조사·어미 오용, 시제 불일치 |
| 맞춤법·오타 | 표기 오류, 띄어쓰기, 자주 틀리는 오타 |
| 어색한 표현 | 비문, 번역 투, 불필요한 반복, 모호한 표현 |
| 문장 순서 | 논리 흐름에 맞게 문장·구절 재배열 |

말투(반말·존댓말)나 분량을 정확히 지정해야 한다면 [대화 API 단발 호출](https://apick.app/dev_guide/llm_single)에 `system` 지시문을 넣어 쓰세요.

### 요금

요청 1건당 기본요금 100포인트입니다. 입력·출력 사용량으로 계산한 금액(모델별 단가 기준, 포인트 단위 올림)이 100포인트보다 크면 그 금액을 받습니다. 다듬기는 결과 글이 원문만큼 길어 긴 글일수록 100포인트를 넘기 쉽습니다. 실제 차감액은 `api.cost`로 확인합니다. 잔액이 100포인트 이상이어야 접수됩니다. 1포인트 = 1원(부가세 별도).

### 요청과 응답

#### API 요청

**POST** `/rest/llm/text_polish`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/text_polish' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'text=어제 회의에서 결정된 내용은 다음과 같다 첫째로는 마감일을 일주일 미루기로햇고 둘째로 각자 담당할 기능을 정하기로 햇음.'
```

```json
{
  "data": {
    "text": "어제 회의에서 결정된 내용은 다음과 같습니다. 첫째, 마감일을 일주일 연기하기로 했고, 둘째, 각자 담당할 기능을 정하기로 했습니다.",
    "input_length": 74,
    "output_length": 75,
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 100,
    "ms": 2451,
    "pl_id": 901235
  }
}
```

##### 요청 파라미터 2개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `text` string 필수 | 교정·윤문할 원문입니다. 공백 포함 최대 100,000자까지 보낼 수 있으며, 문단 구분을 유지하면 결과가 더 자연스럽습니다. 예시`어제 회의에서 결정된 내용은 다음과 같다 첫째로는 마감일을 일주일 미루기로햇고 둘째로 각자 담당할 기능을 정하기로 햇음.` |
| `content` string 선택 | text와 같은 뜻의 다른 이름. text를 보내면 쓰지 않습니다. 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. |

#### 입력 조건·전송 규칙

`model`, `temperature`, `max_tokens` 같은 다른 값은 보내도 그대로입니다. 같은 글을 다시 보내도 매번 새로 처리하고 과금합니다. 긴 글은 응답까지 수십 초가 걸릴 수 있으니 클라이언트 시간 제한을 2분 이상으로 두세요.

### 사용 예시

#### 예시 1. 맞춤법·띄어쓰기 교정

오타와 띄어쓰기가 섞인 메모를 정리된 문장으로 바꿉니다.

- 다듬은 글은 `data.text`입니다. 원문과 나란히 보여 주고 사용자가 고르게 하면 좋습니다.

#### 예시 2. 고객 안내문 다듬기

번역 투나 어색한 표현을 자연스럽게 고칩니다.

- 의미가 바뀌지 않았는지 확인한 뒤 `data.text`를 씁니다. `api.cost`는 최소 100입니다.

### 응답 처리

```json
{
  "data": {
    "text": "어제 회의에서 결정된 내용은 다음과 같습니다. 첫째, 마감일을 일주일 연기하기로 했고, 둘째, 각자 담당할 기능을 정하기로 했습니다.",
    "input_length": 74,
    "output_length": 75,
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": { "success": true, "cost": 100, "ms": 2451, "pl_id": 901235 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.text | String | 다듬은 글 |
| data.input_length | Integer | 보낸 원문의 글자 수 |
| data.output_length | Integer | 다듬은 글의 글자 수 |
| data.result | Integer | 1 성공, 0 실패 |
| data.msg | String | 실패 사유. 성공하면 빈 문자열 |
| api.cost | Integer | 차감된 포인트(최소 100). 실패하면 0 |
| api.pl_id | Integer/null | 포인트 사용 내역 번호 |

### 업무 실패 응답 형식

#### 업무 실패 응답 data.error

```json
{
  "data": {
    "error": "입력값을 확인해 주세요.",
    "success": 0
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 5
  }
}
```

### 오류 코드

| HTTP | data.msg | 대처 |
|---|---|---|
| 400 | text required | 비어 있지 않은 `text`를 보내세요. |
| 400 | 텍스트는 최대 100000자까지 입력 가능합니다. | 글을 나눠 여러 번 보내세요. `data.input_length`·`data.max_length`로 길이를 확인할 수 있습니다. |
| 402 | 잔액 부족 (최소 100포인트 필요) | 포인트를 충전한 뒤 다시 요청하세요. |
| 500 | 서비스 설정 확인이 어렵습니다. | 잠시 후 다시 시도하고, 계속되면 문의하세요. |
| 502 | 외부 처리 서비스 응답 오류 | `data.retryable`이 `true`면 잠시 후 한 번 다시 보내세요. |

실패한 요청은 요금 차감 없음(`api.cost` 0).

### 요금·이용 조건

기본 단가 100P · 건당

### 관련 API

- [tts](https://apick.app/dev_guide/tts)
- [오디오 텍스트 변환(STT)](https://apick.app/dev_guide/stt)
- [음성 변조](https://apick.app/dev_guide/voice_change)
- [한글 표기 정규화 AI](https://apick.app/dev_guide/text_pronunciation)
- [텍스트 요약 AI](https://apick.app/dev_guide/text_summary)

---

<a id="text_pronunciation"></a>

## 한글 표기 정규화 AI API

![한글 표기 정규화 AI API 엔드포인트·요금·요청 파라미터 정리](../images/api/text_pronunciation.png)

> 공식 페이지: https://apick.app/dev_guide/text_pronunciation · 분류: AI

숫자·단위·기호·영문처럼 읽는 법이 글자에 드러나지 않는 부분을 한글로 풀어 씁니다. 음성 합성(TTS)이나 낭독 원고를 만들기 전에 씁니다. 일반 낱말의 표기는 바꾸지 않습니다.

**POST** `https://apick.app/rest/llm/text_pronunciation`

- 인증 Bearer 키 · 요청 형식 form-data · 응답 JSON · 경로 1개 · 요금 100자까지 20P · 이후 100자당 10P

### 어떤 변환을 해 주나요?

같은 숫자라도 뒤에 오는 단위와 문맥에 따라 읽는 법을 정합니다. 읽는 법이 확실한 부분만 바꾸고, 나머지는 숫자·영문을 포함해 원문 그대로 둡니다. 문장부호와 줄바꿈은 유지됩니다.

| 대상 | 입력 | 결과 |
|---|---|---|
| 수량 | 오징어 5마리, 20명, 5세, 5살 | 오징어 다섯 마리, 스무 명, 오 세, 다섯 살 |
| 번호와 횟수 | 5번 버스 / 버튼을 5번 | 오 번 버스 / 버튼을 다섯 번 |
| 날짜·시각 | 2026년 10월 2일 오전 9시 30분 | 이천이십육 년 시월 이 일 오전 아홉 시 삼십 분 |
| 금액 | 12,500원, 3.5억원 | 만 이천오백 원, 삼억 오천만 원 |
| 단위 | 400km, 80km/h, -5℃, 32GB | 사백 킬로미터, 시속 팔십 킬로미터, 영하 오 도, 삼십이 기가바이트 |
| 소수·퍼센트·비율 | 12.5%, 16:9 | 십이 점 오 퍼센트, 십육 대 구 |
| 전화번호·숫자 코드 | 010-1234-5678, 인증번호 105028 | 공일공, 일이삼사, 오육칠팔 / 인증번호 일공오공이팔 |
| 영문 약어·기술 용어 | API, CPU, Node.js 22.22.3 | 에이피아이, 씨피유, 노드 제이에스 이십이 점 이십이 점 삼 |

[에이픽 TTS](https://apick.app/dev_guide/tts)는 접수한 문장에 같은 변환을 자동으로 적용합니다. TTS로 합성할 문장이라면 이 API를 따로 호출하지 않아도 됩니다.

### 요금

입력 글자 수(앞뒤 공백 제외)로 정합니다. **100자까지 20포인트**, 이후 **100자마다 10포인트**가 더해집니다. 변환 결과를 돌려준 요청만 과금하며, 잔액이 그 요청의 요금 이상이어야 접수됩니다. 1포인트 = 1원(부가세 별도).

| 입력 글자 수 | 요금 |
|---|---|
| 1~100자 | 20P |
| 101~200자 | 30P |
| 201~300자 | 40P |
| 901~1,000자 | 110P |
| 1,901~2,000자 | 210P |

계산식: `20 + 올림((글자 수 - 100) / 100) × 10` (100자 이하는 20P)

### 요청과 응답

#### API 요청

**POST** `/rest/llm/text_pronunciation`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/text_pronunciation' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'text=서울에서 부산까지는 5시간이 넘게 걸리고 거리는 400km쯤 된다. 5번 버스를 타고 가서 버튼을 5번 누르세요.'
```

```json
{
  "data": {
    "text": "서울에서 부산까지는 다섯 시간이 넘게 걸리고 거리는 사백 킬로미터쯤 된다. 오 번 버스를 타고 가서 버튼을 다섯 번 누르세요.",
    "input_length": 63,
    "output_length": 70,
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": {
    "success": true,
    "cost": 20,
    "ms": 2874,
    "pl_id": 901236
  }
}
```

##### 요청 파라미터 2개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `text` string 필수 | 변환할 원문. 앞뒤 공백을 뺀 길이 1자부터 최대 2,000자. 더 긴 글은 문단 단위로 나눠 보내세요. 예시`서울에서 부산까지는 5시간이 넘게 걸리고 거리는 400km쯤 된다. 5번 버스를 타고 가서 버튼을 5번 누르세요.` |
| `mode` string 선택 | 생략하세요. 보낸다면 normalize만 허용하며, 다른 값은 400(unsupported mode)입니다. |

#### 입력 조건·전송 규칙

같은 글을 다시 보내도 매번 새로 처리하고 과금합니다. 긴 글은 응답까지 수십 초가 걸릴 수 있습니다.

### 사용 예시

#### 예시 1. 안내 방송 문장

숫자·단위가 섞인 문장을 음성 합성 전에 읽는 법대로 바꿉니다.

- 변환된 문장은 `data.text`입니다. 바꾸지 못한 부분은 원문 그대로 남습니다.
- `api.cost`는 100자까지 20P입니다.

#### 예시 2. 전화번호와 인증번호

번호는 한 자리씩 읽도록 바뀝니다.

- `data.text`에서 번호가 한 자리씩 풀렸는지 확인합니다.

#### 예시 3. 영문 약어가 많은 기술 문장

영문 약어와 버전 번호를 한글 읽기로 바꿉니다.

- 2,000자를 넘는 원고는 문단 단위로 나눠 보냅니다. 넘으면 400이며 과금되지 않습니다.

### 응답 처리

```json
{
  "data": {
    "text": "서울에서 부산까지는 다섯 시간이 넘게 걸리고 거리는 사백 킬로미터쯤 된다. 오 번 버스를 타고 가서 버튼을 다섯 번 누르세요.",
    "input_length": 63,
    "output_length": 70,
    "ic_id": null,
    "result": 1,
    "msg": "",
    "success": 1
  },
  "api": { "success": true, "cost": 20, "ms": 2874, "pl_id": 901236 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.text | String | 변환된 문장 |
| data.input_length | Integer | 과금 기준 글자 수(앞뒤 공백 제외) |
| data.output_length | Integer | 변환된 문장의 글자 수 |
| data.result | Integer | 1 성공, 0 실패 |
| data.msg | String | 실패 사유. 성공하면 빈 문자열 |
| api.cost | Integer | 차감된 포인트. 실패하면 0 |
| api.pl_id | Integer/null | 포인트 사용 내역 번호 |

### 업무 실패 응답 형식

#### 업무 실패 응답 data.error

```json
{
  "data": {
    "error": "입력값을 확인해 주세요.",
    "success": 0
  },
  "api": {
    "success": true,
    "cost": 0,
    "ms": 5
  }
}
```

### 오류 코드

| HTTP | data.msg | 대처 |
|---|---|---|
| 400 | text required | 비어 있지 않은 `text`를 보내세요. |
| 400 | 텍스트는 최대 2000자까지 입력 가능합니다. | 2,000자 이하로 나눠 보내세요. |
| 400 | unsupported mode | `mode`를 빼고 보내세요. |
| 402 | 잔액 부족 (최소 N포인트 필요) | 이 요청의 요금 이상으로 충전한 뒤 다시 요청하세요. |
| 500 | 서비스 설정 확인이 어렵습니다. | 잠시 후 다시 시도하고, 계속되면 문의하세요. |
| 502 | 외부 처리 서비스 응답 오류 | 요금 차감 없음. 잠시 후 다시 요청하세요. |

### 요금·이용 조건

100자까지 20P · 이후 100자당 10P

### 관련 API

- [tts](https://apick.app/dev_guide/tts)
- [오디오 텍스트 변환(STT)](https://apick.app/dev_guide/stt)
- [음성 변조](https://apick.app/dev_guide/voice_change)
- [텍스트 다듬기 AI](https://apick.app/dev_guide/text_polish)
- [텍스트 요약 AI](https://apick.app/dev_guide/text_summary)

---

<a id="ai_image_generation"></a>

## 에이픽 이미지 AI API

![에이픽 이미지 AI API 엔드포인트·요금·요청 파라미터 정리](../images/api/ai_image_generation.png)

> 공식 페이지: https://apick.app/dev_guide/ai_image_generation · 분류: AI•LLM

텍스트만으로, 또는 참고 이미지와 설명을 함께 써서 새 이미지를 만듭니다. 원본 이미지 편집과 최대 50장의 대량 작업도 지원합니다. 요금은 품질별 장당 고정가(기본 40P · 고급 350P · 최고급 1,400P)이며 크기와 관계없이 같습니다.

**POST** `https://apick.app/rest/image-generation/generate`

- 인증 Bearer 키 · 요청 형식 form-data / GET · 응답 JSON · 파일 · 경로 7개 · 요금 기본 단가 40P · 성공 이미지 수

### 연동 순서

1. **1** **경로 고르기** 결과를 바로 받으면 동기 경로(1~4장), 많이 만들거나 기다리지 않으려면 작업형 경로(1~50장)를 씁니다.
2. **2** **요청 보내기** 프롬프트·장수·품질·크기·출력 형식을 정하고, 필요하면 참고 이미지나 편집 원본을 첨부합니다.
3. **3** **결과 받기** 동기 경로는 응답의 `images`를 저장합니다. 작업형은 `job_id`로 상태를 조회한 뒤 한 장씩 또는 ZIP으로 내려받습니다.

### 어떤 경로를 써야 하나요?

| 방식 | 경로 | 이미지 수 | 사용 시점 |
|---|---|---|---|
| POST | `/rest/image-generation/generate` | 1~4장 | 텍스트만, 또는 참고 이미지 + 텍스트로 새 이미지를 만들고 결과를 바로 받습니다. |
| POST | `/rest/image-generation/edit` | 1~4장 | 첨부한 원본의 색상·배경·요소·분위기를 바꾸고 결과를 바로 받습니다. |
| POST | `/rest/image-generation/jobs/generate` | 1~50장 | 여러 장을 작업으로 접수하고 완료된 이미지를 나중에 내려받습니다. |
| POST | `/rest/image-generation/jobs/edit` | 1~50장 | 원본 한 장에서 여러 편집 결과를 작업으로 만듭니다. |
| GET | `/rest/image-generation/jobs/:job_id` | - | 작업 상태, 완료·실패 장수, 환급·차감 포인트를 조회합니다. 무료. |
| GET | `/rest/image-generation/jobs/:job_id/images/:index` | 1장 | 완료된 결과 중 0부터 시작하는 `index`번 이미지를 파일로 받습니다. 무료. |
| GET | `/rest/image-generation/jobs/:job_id/result` | 전체 | 완료된 결과를 ZIP 파일 하나로 받습니다. 무료. |

### 차감·환급 규칙

접수된 요청은 취소 없이 끝까지 진행됩니다.

접수 응답을 받은 뒤에는 연결을 끊어도 처리가 계속됩니다. 보내기 전에 장수와 예상 포인트를 확인하세요.

| 상황 | 포인트 처리 |
|---|---|
| 입력 오류로 접수 전 거절 | 차감 없음. 예: 프롬프트 누락, 목록에 없는 크기, 포인트 부족. |
| 접수 | 품질별 장당 요금 × 장수를 먼저 차감합니다. |
| 일부 이미지 실패 | 성공한 장의 요금만 확정하고 실패한 장의 요금은 돌려줍니다. |
| 같은 요청을 다시 보냄 | 새 요청으로 만들고 다시 차감합니다. 응답을 받지 못했다면 다시 보내기 전에 포인트 사용 내역을 확인하세요. |

### size 고르기

| size 값 | 비율 | 추천 용도 |
|---|---|---|
| `1024x1024` | 1:1 정사각형 | 상품 이미지, SNS 피드, 아이콘, 정사각형 썸네일 |
| `1536x1024` | 3:2 가로형 | 아티클 커버, 광고 배너, 웹사이트 대표 이미지, 풍경 |
| `1024x1536` | 2:3 세로형 | 포스터, 전신 인물, 쇼츠·릴스 배경, 세로 광고 |
| `1152x864` | 4:3 가로형 | 문서 삽화, 프레젠테이션, 인테리어, 제품 설명 이미지 |
| `864x1152` | 3:4 세로형 | 문서 표지, 인물 사진, 카드 뉴스, 세로형 삽화 |

### 프롬프트 작성법

**무엇을 만들지 → 화면 구성 → 배경과 조명 → 색감과 표현 방식 → 반드시 유지하거나 제외할 조건 → 표시할 문구** 순서로 적으면 고치기 쉽습니다. 이미지 안에 넣을 문구는 작은따옴표로 감싸고 12단어 이내로 쓰세요. 작은 글자·긴 문장·정밀한 표는 틀릴 수 있으니 결과를 확인하고, 참고 이미지를 써도 인물·제품이 똑같이 유지된다고 가정하지 말고 결과를 확인하세요. 배치가 중요하면 피사체 위치·여백·카메라 각도·잘리면 안 되는 요소를 직접 적습니다.

| 용도 | 프롬프트 예시 |
|---|---|
| 상품 사진 | 투명 유리 향수병 하나를 중앙에 배치한 고급 제품 사진. 베이지 석재 받침, 따뜻한 측면 조명, 부드러운 그림자, 병 전체가 잘리지 않게, 로고나 글자 없음. |
| 한글 포스터 | 짙은 남색 배경의 현대적인 문화 행사 포스터. 중앙에 큰 달과 물결 실루엣, 금색과 아이보리만 사용. 제목은 정확히 `'밤의 발견'`, 아래에는 `'9월 20일 서울'`, 그 밖의 글자는 넣지 말 것. |
| 아티클 커버 | 비가 그친 뒤의 미래형 도서관 외관을 넓은 시야로 촬영한 장면. 사람이 없는 이른 아침, 젖은 바닥의 반사, 차분한 청회색, 제목을 넣을 수 있도록 왼쪽 위에 여백 확보, 글자 없음. |
| 투명 스티커 | 웃는 표정의 작은 우주비행사 고양이 3D 스티커. 둥근 형태, 흰색 테두리, 선명한 보라색 우주복, 물체 하나만, 그림자 없음, 배경은 완전히 투명. |
| 음식 사진 | 검은 도자기 접시에 담긴 트러플 파스타를 위에서 45도 각도로 촬영. 어두운 원목 테이블, 한쪽에서 들어오는 자연광, 김이 아주 약하게 보이게, 식기 전체가 프레임 안에 보이게. |
| 인테리어 | 콘크리트와 밝은 참나무로 꾸민 작은 거실. 낮은 소파, 둥근 테이블, 큰 창문, 흐린 날의 부드러운 자연광, 실제 건축 사진처럼, 과도하게 넓어 보이는 왜곡 없이. |
| 앱 삽화 | 온라인 결제 완료를 설명하는 단순한 3D 아이소메트릭 삽화. 스마트폰, 체크 표시, 작은 영수증만 사용, 파랑과 흰색 중심, UI 주변에 충분한 여백, 글자 없음. |
| 책 표지 | 안개 낀 새벽 숲과 멀리 보이는 작은 오두막을 그린 문학 소설 표지. 상단 25%는 제목용으로 단순하게 비우고, 인물 없음, 절제된 청록과 회색, 세로 2:3. |
| 여행 배너 | 초여름 해안도로를 달리는 작은 흰색 자동차, 높은 시점의 넓은 가로 구도, 오른쪽은 문구를 넣을 수 있게 하늘과 바다 여백 확보, 선명하지만 자연스러운 색. |
| 참고 제품 활용 | 참고 이미지의 신발 디자인과 재질은 유지하고, 비 온 뒤의 도시 횡단보도 위를 달리는 광고 장면으로 새로 만들어줘. 낮은 카메라 위치, 물방울과 네온 반사, 신발 전체가 선명하게. |
| 원본 편집 | 인물의 얼굴, 자세, 의상은 그대로 유지하고 배경만 늦가을 은행나무 길로 변경해줘. 따뜻한 오후 햇빛, 자연스러운 피사계 심도, 피부색은 바꾸지 말 것. |

### SDK와 MCP

`apick-api` 패키지에서는 `generateImages`의 `referenceImage` 옵션으로 참고 이미지를 함께 보내고, `imageCount`로 장수를 정합니다.

```
const result = await client.generateImages(
  "참고 제품의 형태는 유지하고 숲속 캠페인 사진으로 새로 구성해줘",
  {
    referenceImage: "./product.webp",
    imageCount: 2,
    size: "1536x1024",
    outputFormat: "webp"
  }
);
```

MCP에서는 `image_generate`(참고 이미지 주소 `reference_image_url`, `quality` 지원)와 `image_edit`로 한 장씩 만들고, 대량 작업은 `image_batch_create`로 접수한 뒤 `image_batch_status`·`image_batch_result`로 확인합니다. 취소 도구는 없습니다.

### 요청과 응답

#### 1 API 요청

**POST** `/rest/image-generation/generate`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/image-generation/generate' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=오프화이트 스튜디오 배경, 무광 세라믹 화병 하나, 창문으로 들어오는 부드러운 오전 햇빛, 자연스러운 그림자, 고급 제품 사진, 이미지 안에 글자 없음' \
  --form-string 'image_count=2' \
  --form-string 'size=1024x1024' \
  --form-string 'output_format=webp' \
  --form-string 'background=opaque' \
  --form-string 'quality=advanced'
```

```json
{
  "data": {
    "request_id": "3f2a9c0d8e7b4a61b5c4d3e2f1a09b8c",
    "image_count": 1,
    "images": [
      {
        "index": 0,
        "b64_json": "iVBORw0KGgo...",
        "mime_type": "image/png",
        "width": 1024,
        "height": 1024
      }
    ]
  },
  "api": {
    "success": true,
    "cost": 40,
    "pl_id": 1234
  }
}
```

##### 요청 파라미터 7개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `prompt` string 필수 | 생성·편집할 이미지에 대한 설명입니다. 최대 28,000자까지 보낼 수 있으며, 피사체·배경·구도·화풍을 구체적으로 적을수록 결과가 안정적입니다. 최대 길이28000자 예시`오프화이트 스튜디오 배경, 무광 세라믹 화병 하나, 창문으로 들어오는 부드러운 오전 햇빛, 자연스러운 그림자, 고급 제품 사진, 이미지 안에 글자 없음` |
| `image_count` integer 선택 | 생성할 이미지 수. 동기 생성·편집은 1~4, 작업형 생성·편집은 1~50입니다. 기본값`1` 예시`2` |
| `quality` string 선택 | 이미지 품질. basic(기본) 40P, advanced(고급) 350P, premium(최고급) 1,400P(장당). 기본 basic 가능한 값은 3가지입니다. basic = 가장 낮은 품질·가장 빠른 처리 등급입니다. 초안·대량 생성에 적합하고 단가가 가장 낮습니다. advanced = 중간 품질 등급입니다. 기본과 프리미엄의 중간 속도·품질·단가를 가집니다. premium = 가장 높은 품질 등급입니다. 해상도·디테일이 좋은 대신 처리 시간과 단가가 가장 높습니다. 허용값`basic` `advanced` `premium` 예시`advanced` |
| `size` string 선택 | 출력 이미지의 크기입니다. 1024x1024 같은 WxH 형식으로 보내며, 생략하면 1024x1024입니다. 모델별 지원 크기가 다르므로 견적·모델 설명을 확인하세요. 가능한 값은 5가지입니다. 1024x1024 = 가로·세로가 같은 1:1 정사각 이미지입니다. 프로필·썸네일처럼 정방형이 필요할 때 사용합니다. 1536x1024 = 가로 1536·세로 1024의 3:2 가로 이미지입니다. 풍경·배너에 적합합니다. 1024x1536 = 가로 1024·세로 1536의 2:3 세로 이미지입니다. 인물 전신·모바일 화면에 적합합니다. 1152x864 = 가로 1152·세로 864의 4:3 가로 이미지입니다. 일반 사진 비율입니다. 864x1152 = 가로 864·세로 1152의 3:4 세로 이미지입니다. 인쇄 비율에 가깝습니다. 허용값`1024x1024` `1536x1024` `1024x1536` `1152x864` `864x1152` 예시`1024x1024` |
| `output_format` string 선택 | 생성 결과의 파일 형식입니다. png·jpeg·webp 중 선택하며, 생략하면 서비스 기본값(png)을 사용합니다. 투명 배경이 필요하면 png를 선택하세요. 가능한 값은 3가지입니다. png = 무손실 PNG 형식입니다. 투명 배경이 필요할 때 사용합니다. jpeg = 압축률이 높은 JPG 형식입니다. 사진·배경이 있는 이미지에 적합합니다. webp = 용량이 작은 WEBP 형식입니다. 웹 표시에 적합하며 일부 구형 뷰어는 지원하지 않습니다. 허용값`png` `jpeg` `webp` 예시`webp` |
| `background` string 선택 | 이미지 배경을 투명·불투명 중 어떻게 처리할지 정합니다. transparent는 배경 제거, opaque는 원본 배경 유지이며, 지원 여부는 모델·출력 형식에 따라 다릅니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. opaque = 배경을 불투명하게 채우는 값입니다. JPG처럼 알파 채널이 없는 형식과 호환됩니다. transparent = 배경을 투명하게 남기는 값입니다. PNG처럼 알파 채널을 지원하는 형식과 함께 써야 합니다. 허용값`auto` `opaque` `transparent` 예시`opaque` |
| `reference_image` file 선택 | 생성 경로 전용. 제품·인물·색감·구도를 참고할 이미지 1장. 원본을 고치지 않고 프롬프트에 맞는 새 장면을 만듭니다. |

#### 2 API 요청

**POST** `/rest/image-generation/edit`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/image-generation/edit' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=잔잔한 바닷가를 표현해 주세요.' \
  --form 'image=@/path/to/input.file'
```

```json
{
  "data": {
    "request_id": "3f2a9c0d8e7b4a61b5c4d3e2f1a09b8c",
    "image_count": 1,
    "images": [
      {
        "index": 0,
        "b64_json": "iVBORw0KGgo...",
        "mime_type": "image/png",
        "width": 1024,
        "height": 1024
      }
    ]
  },
  "api": {
    "success": true,
    "cost": 40,
    "pl_id": 1234
  }
}
```

##### 요청 파라미터 7개 · 필수 2

| 파라미터 | 설명 |
|---|---|
| `prompt` string 필수 | 생성·편집할 이미지에 대한 설명입니다. 최대 28,000자까지 보낼 수 있으며, 피사체·배경·구도·화풍을 구체적으로 적을수록 결과가 안정적입니다. 최대 길이28000자 예시`잔잔한 바닷가를 표현해 주세요.` |
| `image_count` integer 선택 | 생성할 이미지 수. 동기 생성·편집은 1~4, 작업형 생성·편집은 1~50입니다. 기본값`1` |
| `quality` string 선택 | 이미지 품질. basic(기본) 40P, advanced(고급) 350P, premium(최고급) 1,400P(장당). 기본 basic 가능한 값은 3가지입니다. basic = 가장 낮은 품질·가장 빠른 처리 등급입니다. 초안·대량 생성에 적합하고 단가가 가장 낮습니다. advanced = 중간 품질 등급입니다. 기본과 프리미엄의 중간 속도·품질·단가를 가집니다. premium = 가장 높은 품질 등급입니다. 해상도·디테일이 좋은 대신 처리 시간과 단가가 가장 높습니다. 허용값`basic` `advanced` `premium` |
| `size` string 선택 | 출력 이미지의 크기입니다. 1024x1024 같은 WxH 형식으로 보내며, 생략하면 1024x1024입니다. 모델별 지원 크기가 다르므로 견적·모델 설명을 확인하세요. 가능한 값은 5가지입니다. 1024x1024 = 가로·세로가 같은 1:1 정사각 이미지입니다. 프로필·썸네일처럼 정방형이 필요할 때 사용합니다. 1536x1024 = 가로 1536·세로 1024의 3:2 가로 이미지입니다. 풍경·배너에 적합합니다. 1024x1536 = 가로 1024·세로 1536의 2:3 세로 이미지입니다. 인물 전신·모바일 화면에 적합합니다. 1152x864 = 가로 1152·세로 864의 4:3 가로 이미지입니다. 일반 사진 비율입니다. 864x1152 = 가로 864·세로 1152의 3:4 세로 이미지입니다. 인쇄 비율에 가깝습니다. 허용값`1024x1024` `1536x1024` `1024x1536` `1152x864` `864x1152` |
| `output_format` string 선택 | 생성 결과의 파일 형식입니다. png·jpeg·webp 중 선택하며, 생략하면 서비스 기본값(png)을 사용합니다. 투명 배경이 필요하면 png를 선택하세요. 가능한 값은 3가지입니다. png = 무손실 PNG 형식입니다. 투명 배경이 필요할 때 사용합니다. jpeg = 압축률이 높은 JPG 형식입니다. 사진·배경이 있는 이미지에 적합합니다. webp = 용량이 작은 WEBP 형식입니다. 웹 표시에 적합하며 일부 구형 뷰어는 지원하지 않습니다. 허용값`png` `jpeg` `webp` |
| `background` string 선택 | 이미지 배경을 투명·불투명 중 어떻게 처리할지 정합니다. transparent는 배경 제거, opaque는 원본 배경 유지이며, 지원 여부는 모델·출력 형식에 따라 다릅니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. opaque = 배경을 불투명하게 채우는 값입니다. JPG처럼 알파 채널이 없는 형식과 호환됩니다. transparent = 배경을 투명하게 남기는 값입니다. PNG처럼 알파 채널을 지원하는 형식과 함께 써야 합니다. 허용값`auto` `opaque` `transparent` |
| `image` file 필수 | 편집 경로 전용이며 필수. 바꿀 원본 이미지 1장. 유지할 부분과 바꿀 부분을 프롬프트에 함께 적으세요. |

#### 3 API 요청

**POST** `/rest/image-generation/jobs/generate`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/image-generation/jobs/generate' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=잔잔한 바닷가를 표현해 주세요.'
```

```json
{
  "data": {
    "job_id": "7c1e0a9b8d6f4e3a2b1c0d9e8f7a6b5c",
    "status": "waiting",
    "requested_count": 20,
    "cost_per_image": 40,
    "prepaid_point": 800,
    "idempotent_replay": false
  },
  "api": {
    "success": true,
    "cost": 800
  }
}
```

##### 요청 파라미터 7개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `prompt` string 필수 | 생성·편집할 이미지에 대한 설명입니다. 최대 28,000자까지 보낼 수 있으며, 피사체·배경·구도·화풍을 구체적으로 적을수록 결과가 안정적입니다. 최대 길이28000자 예시`잔잔한 바닷가를 표현해 주세요.` |
| `image_count` integer 선택 | 생성할 이미지 수. 동기 생성·편집은 1~4, 작업형 생성·편집은 1~50입니다. 기본값`1` |
| `quality` string 선택 | 이미지 품질. basic(기본) 40P, advanced(고급) 350P, premium(최고급) 1,400P(장당). 기본 basic 가능한 값은 3가지입니다. basic = 가장 낮은 품질·가장 빠른 처리 등급입니다. 초안·대량 생성에 적합하고 단가가 가장 낮습니다. advanced = 중간 품질 등급입니다. 기본과 프리미엄의 중간 속도·품질·단가를 가집니다. premium = 가장 높은 품질 등급입니다. 해상도·디테일이 좋은 대신 처리 시간과 단가가 가장 높습니다. 허용값`basic` `advanced` `premium` |
| `size` string 선택 | 출력 이미지의 크기입니다. 1024x1024 같은 WxH 형식으로 보내며, 생략하면 1024x1024입니다. 모델별 지원 크기가 다르므로 견적·모델 설명을 확인하세요. 가능한 값은 5가지입니다. 1024x1024 = 가로·세로가 같은 1:1 정사각 이미지입니다. 프로필·썸네일처럼 정방형이 필요할 때 사용합니다. 1536x1024 = 가로 1536·세로 1024의 3:2 가로 이미지입니다. 풍경·배너에 적합합니다. 1024x1536 = 가로 1024·세로 1536의 2:3 세로 이미지입니다. 인물 전신·모바일 화면에 적합합니다. 1152x864 = 가로 1152·세로 864의 4:3 가로 이미지입니다. 일반 사진 비율입니다. 864x1152 = 가로 864·세로 1152의 3:4 세로 이미지입니다. 인쇄 비율에 가깝습니다. 허용값`1024x1024` `1536x1024` `1024x1536` `1152x864` `864x1152` |
| `output_format` string 선택 | 생성 결과의 파일 형식입니다. png·jpeg·webp 중 선택하며, 생략하면 서비스 기본값(png)을 사용합니다. 투명 배경이 필요하면 png를 선택하세요. 가능한 값은 3가지입니다. png = 무손실 PNG 형식입니다. 투명 배경이 필요할 때 사용합니다. jpeg = 압축률이 높은 JPG 형식입니다. 사진·배경이 있는 이미지에 적합합니다. webp = 용량이 작은 WEBP 형식입니다. 웹 표시에 적합하며 일부 구형 뷰어는 지원하지 않습니다. 허용값`png` `jpeg` `webp` |
| `background` string 선택 | 이미지 배경을 투명·불투명 중 어떻게 처리할지 정합니다. transparent는 배경 제거, opaque는 원본 배경 유지이며, 지원 여부는 모델·출력 형식에 따라 다릅니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. opaque = 배경을 불투명하게 채우는 값입니다. JPG처럼 알파 채널이 없는 형식과 호환됩니다. transparent = 배경을 투명하게 남기는 값입니다. PNG처럼 알파 채널을 지원하는 형식과 함께 써야 합니다. 허용값`auto` `opaque` `transparent` |
| `reference_image` file 선택 | 생성 경로 전용. 제품·인물·색감·구도를 참고할 이미지 1장. 원본을 고치지 않고 프롬프트에 맞는 새 장면을 만듭니다. |

#### 4 API 요청

**POST** `/rest/image-generation/jobs/edit`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/image-generation/jobs/edit' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=잔잔한 바닷가를 표현해 주세요.' \
  --form 'image=@/path/to/input.file'
```

```json
{
  "data": {
    "job_id": "7c1e0a9b8d6f4e3a2b1c0d9e8f7a6b5c",
    "status": "waiting",
    "requested_count": 20,
    "cost_per_image": 40,
    "prepaid_point": 800,
    "idempotent_replay": false
  },
  "api": {
    "success": true,
    "cost": 800
  }
}
```

##### 요청 파라미터 7개 · 필수 2

| 파라미터 | 설명 |
|---|---|
| `prompt` string 필수 | 생성·편집할 이미지에 대한 설명입니다. 최대 28,000자까지 보낼 수 있으며, 피사체·배경·구도·화풍을 구체적으로 적을수록 결과가 안정적입니다. 최대 길이28000자 예시`잔잔한 바닷가를 표현해 주세요.` |
| `image_count` integer 선택 | 생성할 이미지 수. 동기 생성·편집은 1~4, 작업형 생성·편집은 1~50입니다. 기본값`1` |
| `quality` string 선택 | 이미지 품질. basic(기본) 40P, advanced(고급) 350P, premium(최고급) 1,400P(장당). 기본 basic 가능한 값은 3가지입니다. basic = 가장 낮은 품질·가장 빠른 처리 등급입니다. 초안·대량 생성에 적합하고 단가가 가장 낮습니다. advanced = 중간 품질 등급입니다. 기본과 프리미엄의 중간 속도·품질·단가를 가집니다. premium = 가장 높은 품질 등급입니다. 해상도·디테일이 좋은 대신 처리 시간과 단가가 가장 높습니다. 허용값`basic` `advanced` `premium` |
| `size` string 선택 | 출력 이미지의 크기입니다. 1024x1024 같은 WxH 형식으로 보내며, 생략하면 1024x1024입니다. 모델별 지원 크기가 다르므로 견적·모델 설명을 확인하세요. 가능한 값은 5가지입니다. 1024x1024 = 가로·세로가 같은 1:1 정사각 이미지입니다. 프로필·썸네일처럼 정방형이 필요할 때 사용합니다. 1536x1024 = 가로 1536·세로 1024의 3:2 가로 이미지입니다. 풍경·배너에 적합합니다. 1024x1536 = 가로 1024·세로 1536의 2:3 세로 이미지입니다. 인물 전신·모바일 화면에 적합합니다. 1152x864 = 가로 1152·세로 864의 4:3 가로 이미지입니다. 일반 사진 비율입니다. 864x1152 = 가로 864·세로 1152의 3:4 세로 이미지입니다. 인쇄 비율에 가깝습니다. 허용값`1024x1024` `1536x1024` `1024x1536` `1152x864` `864x1152` |
| `output_format` string 선택 | 생성 결과의 파일 형식입니다. png·jpeg·webp 중 선택하며, 생략하면 서비스 기본값(png)을 사용합니다. 투명 배경이 필요하면 png를 선택하세요. 가능한 값은 3가지입니다. png = 무손실 PNG 형식입니다. 투명 배경이 필요할 때 사용합니다. jpeg = 압축률이 높은 JPG 형식입니다. 사진·배경이 있는 이미지에 적합합니다. webp = 용량이 작은 WEBP 형식입니다. 웹 표시에 적합하며 일부 구형 뷰어는 지원하지 않습니다. 허용값`png` `jpeg` `webp` |
| `background` string 선택 | 이미지 배경을 투명·불투명 중 어떻게 처리할지 정합니다. transparent는 배경 제거, opaque는 원본 배경 유지이며, 지원 여부는 모델·출력 형식에 따라 다릅니다. 가능한 값은 3가지입니다. auto = 서버·모델이 상황에 맞춰 자동으로 정하는 값입니다. 별도 지정이 필요 없습니다. opaque = 배경을 불투명하게 채우는 값입니다. JPG처럼 알파 채널이 없는 형식과 호환됩니다. transparent = 배경을 투명하게 남기는 값입니다. PNG처럼 알파 채널을 지원하는 형식과 함께 써야 합니다. 허용값`auto` `opaque` `transparent` |
| `image` file 필수 | 편집 경로 전용이며 필수. 바꿀 원본 이미지 1장. 유지할 부분과 바꿀 부분을 프롬프트에 함께 적으세요. |

#### 5 상태·목록 조회

**GET** `/rest/image-generation/jobs/:job_id`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/image-generation/jobs/${APICK_JOB_ID}" \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "job_id": "7c1e0a9b8d6f4e3a2b1c0d9e8f7a6b5c",
    "status": "completed_partial",
    "requested_count": 20,
    "completed_count": 18,
    "failed_count": 2,
    "prepaid_point": 800,
    "refunded_point": 80,
    "charged_point": 720,
    "result_available": true,
    "expires_at": "2026-10-21T09:00:00.000Z",
    "error_code": null
  },
  "api": {
    "success": true,
    "cost": 0
  }
}
```

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 6 결과 받기

**GET** `/rest/image-generation/jobs/:job_id/images/:index`

- Bearer 인증
- 요청 본문 없음
- 파일 응답

경로의 `job_id`, `index`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID`, `APICK_INDEX` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/image-generation/jobs/${APICK_JOB_ID}/images/${APICK_INDEX}" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.png
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

**파일 직접 응답** · `image/png`

정상 응답의 본문을 파일로 저장하세요. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

정상 응답은 파일 본문입니다. 실패 시 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

#### 7 결과 받기

**GET** `/rest/image-generation/jobs/:job_id/result`

- Bearer 인증
- 요청 본문 없음
- 파일 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/image-generation/jobs/${APICK_JOB_ID}/result" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.zip
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

**파일 직접 응답** · `application/zip`

정상 응답의 본문을 파일로 저장하세요. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

정상 응답은 파일 본문입니다. 실패 시 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

#### 입력 조건·전송 규칙

생성·편집 요청은 form-data로 보내며, 파일은 같은 요청에 첨부합니다. 아래에 없는 조정 옵션을 보내면 `APICK_IMAGE_OPTION_NOT_SUPPORTED`로 중단됩니다.

첨부 파일은 50MB 이하 PNG·JPEG·WebP 한 장입니다. 마스크 파일은 받지 않습니다. 같은 내용을 다시 보내면 재사용 없이 새로 만들어 다시 차감합니다.

### 사용 예시

#### 예시 1. 텍스트로 2장 바로 만들기

제품 사진 시안 2장을 동기 경로로 만들고 응답에서 바로 저장합니다.

- `data.images[].b64_json`을 Base64 디코딩해 `mime_type`에 맞는 확장자로 저장합니다.
- `api.cost`는 품질별 장당 요금 × 장수입니다(고급 350P × 2).

#### 예시 2. 참고 이미지로 새 장면 만들기

제품 사진을 참고해 배경과 구도가 다른 광고 이미지를 만듭니다.

- 참고 이미지는 50MB 이하 PNG·JPEG·WebP 한 장입니다. 다르면 `data.error_code`가 `APICK_IMAGE_SOURCE_INVALID`입니다.

#### 예시 3. 원본 일부만 바꾸기

원본을 편집 경로에 첨부하고 바꿀 부분과 유지할 부분을 함께 적습니다.

- 편집 결과도 `data.images[]`로 받습니다. `api.cost`는 최고급 1,400P × 장수입니다.

#### 예시 4. 배경이 투명한 스티커

배경 없는 에셋이 필요하면 `background=transparent`와 PNG 또는 WebP를 함께 보냅니다.

- `output_format=jpeg`와 함께 보내면 `APICK_IMAGE_BACKGROUND_INVALID`로 거절되고 과금되지 않습니다.

#### 예시 5. 20장을 작업으로 접수

여러 장은 작업형 경로로 접수하고 진행 상황을 조회합니다.

- HTTP 202와 `data.job_id`를 받고, `data.prepaid_point`(40P × 20장 = 800P)가 먼저 차감됩니다.
- 접수 후에는 취소할 수 없으니 장수와 품질을 보내기 전에 확인합니다.

#### 예시 6. 작업 진행 조회

접수한 `job_id`로 2~5초 간격으로 조회합니다. 무료입니다.

- `data.status`가 `completed`·`completed_partial`·`failed`가 되면 멈춥니다.
- `data.refunded_point`가 실패한 장의 환급액, 끝난 상태의 `data.charged_point`가 최종 요금입니다.
- `data.result_available`이 `true`면 `/result`(ZIP)나 `/images/:index`로 내려받습니다.

### 응답 처리

**응답 형식** 오류코드는 data.error_code입니다. 작업 상태조회는 HTTP 200이어도 실패한 작업의 error_code를 포함할 수 있으므로 data.status를 함께 확인하세요.

### 응답 — 동기 생성·편집

`data.images[]`의 `b64_json`을 Base64 디코딩해 `mime_type`에 맞는 확장자로 저장합니다. `api.cost`는 확정된 차감 포인트입니다.

```json
{
  "data": {
    "request_id": "3f2a9c0d8e7b4a61b5c4d3e2f1a09b8c",
    "image_count": 1,
    "images": [
      { "index": 0, "b64_json": "iVBORw0KGgo...", "mime_type": "image/png", "width": 1024, "height": 1024 }
    ]
  },
  "api": { "success": true, "cost": 40, "pl_id": 1234 }
}
```

드물게 동기 요청이 HTTP 202와 `data.job_id`, `data.status: "processing"`을 돌려줄 수 있습니다. 이때는 같은 `job_id`로 작업 상태를 조회하고 결과를 내려받으세요.

### 응답 — 작업형 접수와 진행 조회

작업형 경로는 접수 즉시 HTTP 202와 `job_id`를 돌려주고, 품질별 장당 요금 × 장수를 먼저 차감합니다(`api.cost`). 이후 `GET /rest/image-generation/jobs/:job_id`를 2~5초 간격으로 조회해 `status`가 `completed`·`completed_partial`·`failed` 중 하나가 되면 멈춥니다.

```json
{
  "data": {
    "job_id": "7c1e0a9b8d6f4e3a2b1c0d9e8f7a6b5c",
    "status": "waiting",
    "requested_count": 20,
    "cost_per_image": 40,
    "prepaid_point": 800,
    "idempotent_replay": false
  },
  "api": { "success": true, "cost": 800 }
}
```

```json
{
  "data": {
    "job_id": "7c1e0a9b8d6f4e3a2b1c0d9e8f7a6b5c",
    "status": "completed_partial",
    "requested_count": 20,
    "completed_count": 18,
    "failed_count": 2,
    "prepaid_point": 800,
    "refunded_point": 80,
    "charged_point": 720,
    "result_available": true,
    "expires_at": "2026-10-21T09:00:00.000Z",
    "error_code": null
  },
  "api": { "success": true, "cost": 0 }
}
```

결과는 `/images/:index`로 한 장씩(실패한 번호는 받을 수 없음) 또는 `/result`로 ZIP 한 번에 받습니다. 성공한 이미지가 없는 작업이나 처리 중인 작업은 `APICK_IMAGE_JOB_CONFLICT`(409), 보관 기간이 지나면 `APICK_IMAGE_RESULT_EXPIRED`(410)입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| data.request_id | String | 요청 ID. 문의할 때 함께 알려 주세요. |
| data.image_count | Integer | 받은 이미지 수 |
| data.images[].index | Integer | 0부터 시작하는 번호 |
| data.images[].b64_json | String | 이미지 파일의 Base64 문자열 |
| data.images[].mime_type | String | `image/png`·`image/jpeg`·`image/webp` |
| data.images[].width | Integer | 이미지 너비(픽셀) |
| data.images[].height | Integer | 이미지 높이(픽셀) |
| data.error_code | String | 실패했을 때의 오류 코드. 사유는 `data.error` |

| 필드 | 타입 | 설명 |
|---|---|---|
| data.status | String | `waiting`(대기)·`processing`(처리 중)·`completed`(전부 성공)·`completed_partial`(일부 성공)·`failed`(전부 실패) |
| data.completed_count | Integer | 완료한 장수 |
| data.failed_count | Integer | 실패한 장수 |
| data.prepaid_point | Number | 접수 때 먼저 차감한 포인트 |
| data.refunded_point | Number | 실패한 장에 대해 돌려준 포인트 |
| data.charged_point | Number | 현재 차감 포인트. 처리 중에는 아직 확정되지 않은 예약분이 포함되므로, 끝난 상태에서 최종 요금으로 확인합니다. |
| data.result_available | Boolean | 내려받을 수 있는 결과가 있으면 `true` |
| data.expires_at | String/null | 결과 보관 만료 시각. 완료 후 24시간 동안 반복해서 내려받을 수 있습니다. |
| data.error_code | String/null | 작업이 실패했을 때의 오류 코드 |

### 오류 코드

#### 이 API의 오류 코드 23개

| 코드 | HTTP | 의미·조치 |
|---|---|---|
| `APICK_IMAGE_INVALID_REQUEST` | 400 | 프롬프트에 사용할 수 없는 문자를 제거하세요. |
| `APICK_IMAGE_PROMPT_REQUIRED` | 400 | 비어 있지 않은 prompt를 입력하세요. |
| `APICK_IMAGE_PROMPT_TOO_LONG` | 400 | 프롬프트를 28,000자 이하로 줄이세요. |
| `APICK_IMAGE_SIZE_INVALID` | 400 | 지원하는 표준 크기를 선택하세요. |
| `APICK_IMAGE_QUALITY_INVALID` | 400 | quality는 basic, advanced, premium 중 하나로 보내세요. |
| `APICK_IMAGE_OPTION_NOT_SUPPORTED` | 400 | 지원하지 않는 조정 옵션 또는 파일 필드를 제거하세요. |
| `APICK_IMAGE_COUNT_INVALID` | 400 | 동기는 1~4장, 작업형은 1~50장의 정수를 입력하세요. |
| `APICK_IMAGE_FORMAT_INVALID` | 400 | png, jpeg, webp 중 하나를 선택하세요. |
| `APICK_IMAGE_BACKGROUND_INVALID` | 400 | auto, opaque, transparent 중 선택하세요. 투명 배경에는 PNG·WebP를 사용하세요. |
| `APICK_IMAGE_SOURCE_REQUIRED` | 400 | 올바른 필드에 단일 이미지 파일을 첨부하세요. |
| `APICK_IMAGE_SOURCE_INVALID` | 400·413 | 비어 있지 않은 50MB 이하 PNG·JPEG·WebP를 첨부하세요. |
| `APICK_IMAGE_AUTH_FAILED` | 401 | 인증키와 계정을 확인하세요. |
| `APICK_IMAGE_POINTS_INSUFFICIENT` | 402 | 필요한 포인트를 충전하세요. |
| `APICK_IMAGE_CONTENT_REJECTED` | 422 | 프롬프트 또는 입력 이미지를 변경하세요. |
| `APICK_IMAGE_RATE_LIMITED` | 429 | 요청 간격을 늘린 뒤 다시 시도하세요. |
| `APICK_IMAGE_TIMEOUT` | 408 | 처리 시간이 초과됐습니다. 작업 상태를 확인하세요. |
| `APICK_IMAGE_TEMPORARILY_UNAVAILABLE` | 503 | 잠시 후 다시 시도하세요. |
| `APICK_IMAGE_RESULT_INVALID` | 502 | 실패 상태와 환급 내역을 확인하세요. |
| `APICK_IMAGE_BILLING_FAILED` | 424 | 결제 처리를 완료하지 못했습니다. 작업과 포인트 상태를 확인하세요. |
| `APICK_IMAGE_JOB_NOT_FOUND` | 404 | 작업 소유권·작업 ID·이미지 번호를 확인하세요. |
| `APICK_IMAGE_JOB_CONFLICT` | 409 | 다운로드할 이미지의 생성 완료 여부를 확인하세요. |
| `APICK_IMAGE_RESULT_EXPIRED` | 410 | 보관 기간이 만료됐거나 결과 파일이 없습니다. |
| `APICK_IMAGE_INTERNAL_ERROR` | 500 | 잠시 후 다시 시도하세요. |

### 요금·이용 조건

기본 단가 40P · 성공 이미지 수

### 관련 API

- [Seedance 영상 생성 AI](https://apick.app/dev_guide/seedancejobs)
- [Veo 영상 생성 AI](https://apick.app/dev_guide/veojobs)
- [Kling 영상 생성 AI](https://apick.app/dev_guide/klingjobs)
- [동영상 미리보기 이미지 추출](https://apick.app/dev_guide/extract_video_thumbnail)
- [동영상 MP3 추출](https://apick.app/dev_guide/video_to_mp3)

---

<a id="seedancejobs"></a>

## Seedance 영상 생성 AI API

![Seedance 영상 생성 AI API 엔드포인트·요금·요청 파라미터 정리](../images/api/seedancejobs.png)

> 공식 페이지: https://apick.app/dev_guide/seedancejobs · 분류: AI•LLM

1.0·2.0·2.5 버전과 텍스트·이미지·참조 영상 입력으로 최대 30초 영상을 만드는 생성 API

**POST** `https://apick.app/rest/seedance/jobs`

- 인증 Bearer 키 · 요청 형식 form-data / GET · 응답 JSON · 파일 · 경로 3개 · 요금 초당 480p 560P·720p 1,250P·1080p 2,810P

### 지원 버전 한눈에 보기

| 버전 | 지원 생성 방식과 최대 길이 |
|---|---|
| `2.5` · 기본 버전 | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 · 참조 영상+텍스트→영상 · 이미지+텍스트+참조 영상→영상 · 참조 오디오+텍스트→영상 **최대 30초** |
| `2.0` | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 · 참조 영상+텍스트→영상 · 이미지+텍스트+참조 영상→영상 · 참조 오디오+텍스트→영상 **최대 15초** |
| `1.0` | 텍스트→영상 · 이미지+텍스트→영상 **최대 12초** |

### 연동 흐름

작업을 접수하고, 진행 상황을 조회하다가, 완료되면 MP4 파일을 내려받습니다. 접수하면 취소 없이 끝까지 진행되며, 실패하거나 처리 시간이 초과되면 예약된 포인트가 자동으로 전액 환불됩니다.

| Method | URL | 기능 | 성공 결과 |
|---|---|---|---|
| POST | /rest/seedance/jobs | 영상 작업 접수 | HTTP 202와 `job_id` |
| GET | /rest/seedance/jobs/{job_id} | 진행 조회(무료) | HTTP 200과 현재 `status` |
| GET | /rest/seedance/jobs/{job_id}/result | MP4 다운로드(무료, Range 지원) | `<job_id>.mp4` |

### 결과 다운로드

`result_available`이 `true`일 때 `GET /rest/seedance/jobs/{job_id}/result`를 인증 헤더와 함께 호출하면 `video/mp4` 파일을 받습니다. 완료 후 7일 동안 반복해서 내려받을 수 있고, `Range` 헤더로 일부 구간만 받을 수 있습니다(HTTP 206). 기간이 지나면 `APICK_VIDEO_RESULT_EXPIRED`(410)입니다.

### 요금

| 등급·해상도 | 초당 포인트 | 5초 예시 |
|---|---|---|
| 480p | 560P | 2,800P |
| 720p | 1,250P | 6,250P |
| 1080p | 2,810P | 14,050P |

접수 시 `duration × 초당 포인트`를 예약 차감합니다(해상도에 따라 초당 포인트가 다릅니다). 완료되면 그대로 확정되고, 실패하거나 처리 시간이 초과되면 전액 환불됩니다. 진행 조회와 다운로드는 무료입니다.

### MCP

`seedance_jobs_create`로 작업을 접수하고 `seedance_jobs_status`로 진행 상황을 조회합니다. 영상 파일은 MCP 응답으로 직접 받지 않고, 진행 조회 응답의 `result_url`로 REST 다운로드합니다. 자세한 내용은 [MCP 연동 가이드](https://apick.app/dev_guide/mcp)와 `/mcp/ai`를 확인하세요.

- **업로드 용량 제한: 100MB** multipart/form-data 요청에 포함된 입력 이미지·참조 영상·참조 오디오의 합계는 최대 100MB입니다. 이미지는 PNG·JPEG·WebP, 영상은 MP4·MOV·WebM, 오디오는 MP3·WAV를 지원하며 모델별 개수·해상도·종횡비 제약은 가이드의 파라미터 표를 따릅니다. 제한을 초과하면 HTTP 413과 `REQUEST_TOO_LARGE` 오류가 반환되며 요금 차감 없음.

### 요청과 응답

#### 1 작업 접수

**POST** `/rest/seedance/jobs`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/seedance/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=해 질 녘 해안 도로를 달리는 오픈카, 부드러운 카메라 팬' \
  --form-string 'duration=5' \
  --form-string 'aspect_ratio=16:9'
```

```json
{
  "data": {
    "job_id": "7f7e43f578cd459db04696416435c789",
    "status": "waiting",
    "model": "seedance",
    "mode": "text",
    "version": "2.5",
    "tier": "standard",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "audio": true,
    "point_per_second": 1250,
    "charged_point": 6250,
    "price_source": "live"
  },
  "api": {
    "success": true,
    "cost": 6250
  }
}
```

##### 요청 파라미터 15개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `prompt` string 필수 | 생성할 영상의 장면·동작·카메라 움직임을 설명합니다. 최대 2,000자이며, 구체적인 피사체와 배경을 적을수록 의도에 가까운 결과가 나옵니다. 최대 길이2000자 예시`해 질 녘 해안 도로를 달리는 오픈카, 부드러운 카메라 팬` |
| `version` string 선택 | 영상 모델 버전. 생략 시 2.5. 등급·해상도·길이·오디오·파일 제약과 요금은 선택 버전별 개발가이드 표를 확인하세요. 가능한 값은 3가지입니다. 2.5 = 2.5 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. 2.0 = 2.0 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. 1.0 = 1.0 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. 허용값`2.5` `2.0` `1.0` |
| `mode` string 선택 | 입력 방식 — 'text'(텍스트만) \| 'image'(첫 프레임 이미지 지정) \| 'reference'(참조 이미지·영상으로 주체 지정). 기본 text 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image = 이미지 1장을 첫 프레임·기준 이미지로 쓰는 값입니다. 이미지와 프롬프트를 함께 보냅니다. reference = 참조 이미지·영상을 스타일 기준으로 쓰는 값입니다. 여러 장을 보낼 수 있고, 제품별 최대 장수가 다릅니다. 허용값`text` `image` `reference` |
| `tier` string 선택 | 품질·속도 등급. 지원 등급과 생략 시 기본값은 version과 mode에 따라 다릅니다. 가능한 값은 4가지입니다. standard = 표준 품질·속도 등급입니다. 대부분 제품의 기본값이며 품질과 처리 시간의 균형을 맞춘 등급입니다. fast = 빠른 생성 등급입니다. 표준보다 처리 시간이 짧고 화질은 다소 낮거나 같은 수준입니다. mini = 경량 등급입니다. 짧은 영상·낮은 해상도에 맞춘 저비용 등급입니다. pro = 상위 품질 등급입니다. 표준보다 화질·디테일이 좋고 처리 시간과 요금이 더 큽니다. 허용값`standard` `fast` `mini` `pro` |
| `duration` integer 선택 | 영상 길이(초), 전체 버전 범위 2~30. 허용 값과 기본값은 버전·등급별로 다릅니다. 범위2 ~ 30 예시`5` |
| `aspect_ratio` string 선택 | 출력 영상의 가로:세로 비율입니다. 예: 16:9, 9:16, 1:1. 선택한 버전·등급·모드에서 허용하는 값만 사용할 수 있으며, 다른 값은 접수 전에 거부됩니다. 가능한 값은 7가지입니다. 16:9 = 가로가 긴 와이드 비율입니다. 유튜브·TV처럼 가로 화면에 맞습니다. 4:3 = 가로가 약간 긴 전통적인 화면 비율입니다. 일반 사진·강의 영상에 맞습니다. 1:1 = 가로·세로가 같은 정사각 비율입니다. 피드·프로필 이미지에 맞습니다. 3:4 = 세로가 약간 긴 비율입니다. 인쇄·세로 사진에 맞습니다. 9:16 = 세로로 긴 비율입니다. 숏폼·모바일 세로 화면에 맞습니다. 21:9 = 매우 넓은 시네마 비율입니다. 영화 같은 와이드 화면에 맞습니다. adaptive = 입력 이미지·영상의 비율을 그대로 따라가는 값입니다. 원본 비율을 유지해야 할 때 쓰며, 지원 제품과 버전이 제한됩니다. 허용값`16:9` `4:3` `1:1` `3:4` `9:16` `21:9` `adaptive` 예시`16:9` |
| `resolution` string 선택 | 출력 해상도. 전체 버전의 값 목록이며 허용 조합·기본값·요금은 버전별 개발가이드를 따릅니다. 가능한 값은 3가지입니다. 480p = 가로 854픽셀급의 낮은 해상도입니다. 용량과 속도를 우선할 때 사용합니다. 720p = 가로 1280픽셀급의 HD 해상도입니다. 일반적인 웹 재생에 적합합니다. 1080p = 가로 1920픽셀급의 Full HD 해상도입니다. 화질을 우선할 때 사용하며 단가가 더 높습니다. 허용값`480p` `720p` `1080p` |
| `audio` boolean 선택 | 오디오 생성 여부. 선택 가능한 버전은 기본 true, 무음 전용 버전은 false, 오디오 필수 버전은 true만 허용합니다. true = 오디오가 포함된 영상을 만든 경우, false = 무음 영상인 경우입니다. 제품이 오디오 생성을 지원하지 않으면 항상 false입니다. |
| `seed` integer 선택 | 같은 결과를 다시 만들기 위한 시드입니다. 같은 프롬프트·설정에서 시드가 같으면 비슷한 결과가 나오며, 생략하면 매번 달라집니다. 범위0 ~ 2147483647 |
| `idempotency_key` string 선택 | 같은 요청을 다시 보낼 때 중복 접수·과금을 막는 고유 키입니다. 요청 내용이 같으면 같은 키를 유지하고, 내용이 바뀌면 새 키를 만드세요. 최대 길이128자 형식`^[A-Za-z0-9_-]+$` |
| `image` file 조건부 | 분석할 이미지 파일입니다. JPG·PNG·WEBP를 지원하며, 파일 크기·해상도 제한은 요청 표를 확인하세요. |
| `last_image` file 선택 | image 모드에서 마지막 프레임 이미지 1장. multipart/form-data로 전송하며, 파일 경로가 아니라 파일 본문을 첨부합니다. |
| `reference_image` file 조건부 | reference 모드에서 주체·스타일을 참조할 이미지. 기본 버전 0~30장. |
| `reference_video` file 조건부 | reference 모드에서 동작을 참조할 영상. 기본 버전 0~10개. MP4·MOV·WebM. |
| `reference_audio` file 조건부 | reference 모드에서 음악·목소리·효과음을 참조할 오디오. 기본 버전 0~10개. MP3·WAV. |

#### 2 상태·목록 조회

**GET** `/rest/seedance/jobs/:job_id`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/seedance/jobs/${APICK_JOB_ID}" \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "job_id": "7f7e43f578cd459db04696416435c789",
    "model": "seedance",
    "version": "2.5",
    "mode": "text",
    "tier": "standard",
    "status": "completed",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "audio": true,
    "point_per_second": 1250,
    "charged_point": 6250,
    "result_available": true,
    "result_expires_at": "2026-10-28T12:00:00.000Z",
    "result_url": "https://apick.app/rest/seedance/jobs/7f7e43f578cd459db04696416435c789/result",
    "created_at": "2026-10-21T11:55:00.000Z",
    "completed_at": "2026-10-21T12:00:00.000Z"
  },
  "api": {
    "success": true,
    "cost": 0
  }
}
```

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 3 결과 받기

**GET** `/rest/seedance/jobs/:job_id/result`

- Bearer 인증
- 요청 본문 없음
- 파일 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/seedance/jobs/${APICK_JOB_ID}/result" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.mp4
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

**파일 직접 응답** · `video/mp4`

정상 응답의 본문을 파일로 저장하세요. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

정상 응답은 파일 본문입니다. 실패 시 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

#### 입력 조건·전송 규칙

**입력 조건 전체 펼쳐 보기**

### 입력 방식부터 고르기

같은 제품이라도 버전에 따라 받을 수 있는 소재가 다릅니다. 여기서 ‘영상 참조’는 기존 영상을 그대로 편집하는 기능이 아니라, 업로드한 영상의 동작과 흐름을 참고해 새 영상을 만드는 기능입니다.

| 원하는 작업 | 선택할 모드와 입력 |
|---|---|
| 텍스트로 영상 생성 | `mode=text` · `prompt`만 입력 |
| 이미지로 영상 생성 | `mode=image` · 첫 프레임 이미지와 텍스트 입력, 지원 버전은 마지막 프레임도 선택 가능 |
| 영상으로 영상 생성 | `mode=reference` · 참조 영상을 받아 새 영상을 만드는 버전만 가능 |
| 여러 소재로 영상 생성 | `mode=reference` · 지원 버전에서 참조 이미지·영상·오디오를 조합해 입력 |

### 버전별 세부 옵션과 요금

`version`은 선택 입력입니다. 생략하면 **2.5**을 사용하며 다른 버전으로 자동 변경하지 않습니다. 아래 표의 모드·등급 조합만 사용할 수 있습니다. 기존 요청 설명은 기본 버전 기준이며 다른 버전은 이 표를 따릅니다.

요금은 접수 시점에 실시간으로 확정됩니다. 표의 금액은 기준 단가이며, 실제 차감 포인트는 접수 응답의 `charged_point`·`point_per_second`로 확인할 수 있습니다.

| 버전 · 모드 · 등급 | 지원 옵션과 초당 포인트 |
|---|---|
| `2.5` · 텍스트→영상 (`text`) · standard | 길이 **4~30초** 기본 5초 해상도·요금 480p **560P/초** 720p **1,250P/초** 1080p **2,810P/초** 화면 비율 16:9 · 4:3 · 1:1 · 3:4 · 9:16 · 21:9 · adaptive 오디오 선택 가능 (기본 true) 추가 옵션 없음 |
| `2.5` · 이미지+텍스트→영상 (`image`) · standard | 길이 **4~30초** 기본 5초 해상도·요금 480p **560P/초** 720p **1,250P/초** 1080p **2,810P/초** 화면 비율 16:9 · 4:3 · 1:1 · 3:4 · 9:16 · 21:9 · adaptive 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 없음 |
| `2.5` · 참조 소재→영상 (`reference`) · standard | 길이 **4~30초** 기본 5초 해상도·요금 480p **560P/초** 720p **1,250P/초** 1080p **2,810P/초** 화면 비율 16:9 · 4:3 · 1:1 · 3:4 · 9:16 · 21:9 · adaptive 오디오 선택 가능 (기본 true) 참조 이미지 0~30개 참조 영상 최대 10개 참조 오디오 최대 10개 · MP3·WAV 추가 옵션 없음 |
| `2.0` · 텍스트→영상 (`text`) · standard | 길이 **4~15초** 기본 5초 해상도·요금 480p **490P/초** 720p **1,090P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 추가 옵션 없음 |
| `2.0` · 텍스트→영상 (`text`) · fast | 길이 **4~15초** 기본 5초 해상도·요금 480p **400P/초** 720p **880P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 추가 옵션 없음 |
| `2.0` · 텍스트→영상 (`text`) · mini | 길이 **4~15초** 기본 5초 해상도·요금 480p **260P/초** 720p **260P/초** 화면 비율 21:9 · 16:9 · 4:3 · 1:1 · 3:4 · 9:16 · adaptive 오디오 선택 가능 (기본 true) 추가 옵션 없음 |
| `2.0` · 이미지+텍스트→영상 (`image`) · standard | 길이 **4~15초** 기본 5초 해상도·요금 480p **490P/초** 720p **1,090P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 없음 |
| `2.0` · 이미지+텍스트→영상 (`image`) · fast | 길이 **4~15초** 기본 5초 해상도·요금 480p **400P/초** 720p **880P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 없음 |
| `2.0` · 이미지+텍스트→영상 (`image`) · mini | 길이 **4~15초** 기본 5초 해상도·요금 480p **260P/초** 720p **260P/초** 화면 비율 21:9 · 16:9 · 4:3 · 1:1 · 3:4 · 9:16 · adaptive 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 없음 |
| `2.0` · 참조 소재→영상 (`reference`) · standard | 길이 **4~15초** 기본 5초 해상도·요금 480p **490P/초** 720p **1,090P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 참조 이미지 0~9개 참조 영상 최대 3개 참조 오디오 최대 3개 · MP3·WAV 추가 옵션 없음 |
| `2.0` · 참조 소재→영상 (`reference`) · fast | 길이 **4~15초** 기본 5초 해상도·요금 480p **400P/초** 720p **880P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 참조 이미지 0~9개 참조 영상 최대 3개 참조 오디오 최대 3개 · MP3·WAV 추가 옵션 없음 |
| `2.0` · 참조 소재→영상 (`reference`) · mini | 길이 **4~15초** 기본 5초 해상도·요금 480p **260P/초** 720p **260P/초** 화면 비율 21:9 · 16:9 · 4:3 · 1:1 · 3:4 · 9:16 · adaptive 오디오 선택 가능 (기본 true) 참조 이미지 0~9개 참조 영상 최대 3개 참조 오디오 최대 3개 · MP3·WAV 추가 옵션 없음 |
| `1.0` · 텍스트→영상 (`text`) · pro | 길이 **2~12초** 기본 5초 해상도·요금 480p **100P/초** 720p **220P/초** 1080p **500P/초** 화면 비율 21:9 · 16:9 · 4:3 · 1:1 · 3:4 · 9:16 오디오 미지원 (audio=false) 추가 옵션 seed |
| `1.0` · 텍스트→영상 (`text`) · fast | 길이 **2~12초** 기본 5초 해상도·요금 480p **50P/초** 화면 비율 21:9 · 16:9 · 4:3 · 1:1 · 3:4 · 9:16 오디오 미지원 (audio=false) 추가 옵션 seed |
| `1.0` · 이미지+텍스트→영상 (`image`) · pro | 길이 **2~12초** 기본 5초 해상도·요금 480p **100P/초** 720p **220P/초** 1080p **500P/초** 화면 비율 21:9 · 16:9 · 4:3 · 1:1 · 3:4 · 9:16 오디오 미지원 (audio=false) 마지막 프레임 선택 가능 추가 옵션 seed |
| `1.0` · 이미지+텍스트→영상 (`image`) · fast | 길이 **2~12초** 기본 5초 해상도·요금 480p **50P/초** 화면 비율 21:9 · 16:9 · 4:3 · 1:1 · 3:4 · 9:16 오디오 미지원 (audio=false) 추가 옵션 seed |

요청 예: `{"version":"2.5","mode":"text","prompt":"바닷가를 달리는 자전거"}`. 생성·상태 응답의 `version`에서 실제 선택 버전을 확인할 수 있습니다. 미지원 버전은 `APICK_VIDEO_VERSION_INVALID`, 미지원 옵션 조합은 해당 옵션 오류로 과금 전에 중단됩니다.

### 요청 — 작업 접수

form-data로 보냅니다. 파일은 같은 요청에 첨부하며, 같은 항목 이름을 반복하면 여러 파일이 됩니다(예: `reference_image` 3번). 표의 범위는 기본 버전 기준이며 다른 버전은 위 버전별 표를 따릅니다. 목록에 없는 옵션·조합은 과금 전에 중단됩니다.

이미지는 PNG·JPEG·WebP·BMP·TIFF·GIF, 가로·세로 300~6,000px, 종횡비 0.4~2.5, 30MB 이하입니다. 2.0 Standard·Fast·Mini는 이미지 9개·영상 3개·오디오 3개까지이며, 오디오를 쓸 때 이미지나 영상도 1개 이상 있어야 합니다.

### 사용 예시

#### 예시 1. 세로형 숏폼 영상

텍스트만으로 9:16 세로 영상을 만듭니다.

- HTTP 202와 `data.job_id`를 받고, `data.charged_point`(5초 × 초당 포인트)가 예약 차감됩니다.

#### 예시 2. 첫 프레임 이미지로 영상 만들기

가진 이미지에서 시작하는 영상을 만듭니다. 화면 비율은 입력 이미지를 따릅니다.

- 이미지가 300~6,000px, 종횡비 0.4~2.5, 30MB 이하가 아니면 `APICK_VIDEO_SOURCE_INVALID`로 접수 전에 거절됩니다.

#### 예시 3. 참조 이미지·영상으로 주체와 동작 지정

등장인물 이미지와 동작 참고 영상을 함께 첨부합니다.

- 버전마다 첨부 개수 한도가 다르니 위 버전별 표의 참조 이미지·영상 개수를 확인합니다.

#### 예시 4. 1080p 무음 영상, 재전송 대비

배경음을 따로 넣을 영상은 `audio=false`로 만들고, 네트워크 재전송에 대비해 `idempotency_key`를 붙입니다.

- 응답을 못 받았으면 같은 키·같은 내용으로 다시 보내세요. `data.idempotent_replay`가 `true`이고 `api.cost`는 0입니다.
- 1080p는 초당 포인트가 더 큽니다. `data.point_per_second`로 확인합니다.

#### 예시 5. 진행 조회

접수한 `job_id`로 진행 상황을 조회합니다.

- `data.status`가 `completed`면 `data.result_url`로 MP4를 내려받고, `failed`면 `data.error.code`를 확인합니다(포인트는 환불됨).
- `waiting`·`processing`이면 5초 뒤 다시 조회합니다. 조회는 무료입니다.

### 응답 — 접수와 진행 조회

접수 응답과 진행 조회 응답은 같은 필드를 씁니다. 진행 조회는 5초 간격을 권장하며, `status`가 `completed`나 `failed`가 되면 멈춥니다.

```json
{
  "data": {
    "job_id": "7f7e43f578cd459db04696416435c789",
    "status": "waiting",
    "model": "seedance",
    "mode": "text",
    "version": "2.5",
    "tier": "standard",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "audio": true,
    "point_per_second": 1250,
    "charged_point": 6250,
    "price_source": "live"
  },
  "api": { "success": true, "cost": 6250 }
}
```

```json
{
  "data": {
    "job_id": "7f7e43f578cd459db04696416435c789",
    "model": "seedance",
    "version": "2.5",
    "mode": "text",
    "tier": "standard",
    "status": "completed",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "audio": true,
    "point_per_second": 1250,
    "charged_point": 6250,
    "result_available": true,
    "result_expires_at": "2026-10-28T12:00:00.000Z",
    "result_url": "https://apick.app/rest/seedance/jobs/7f7e43f578cd459db04696416435c789/result",
    "created_at": "2026-10-21T11:55:00.000Z",
    "completed_at": "2026-10-21T12:00:00.000Z"
  },
  "api": { "success": true, "cost": 0 }
}
```

```json
{
  "data": {
    "job_id": "7f7e43f578cd459db04696416435c789",
    "status": "failed",
    "result_available": false,
    "result_expires_at": null,
    "error": { "code": "APICK_VIDEO_GENERATION_FAILED", "message": "영상 생성에 실패했습니다. 포인트는 환불되었습니다." }
  },
  "api": { "success": true, "cost": 0 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.job_id | String | 작업 ID. 진행 조회·다운로드 경로에 넣습니다. |
| data.status | String | `waiting`(대기)·`processing`(제작 중)·`completed`(완료)·`failed`(실패, 환불됨) |
| data.version | String | 실제로 쓴 버전 |
| data.point_per_second | Number | 적용된 초당 포인트 |
| data.charged_point | Number | 접수 때 예약 차감한 전체 포인트(`duration` × 초당 포인트) |
| data.result_available | Boolean | `true`면 지금 내려받을 수 있습니다. |
| data.result_url | String | 완료 후 다운로드 주소. 인증 헤더를 붙여 요청합니다. |
| data.result_expires_at | String/null | 다운로드 만료 시각(완료 후 7일) |
| data.error.code | String | 실패 시 오류 코드. 사유는 `data.error.message` |
| data.idempotent_replay | Boolean | 같은 `idempotency_key`로 이미 접수된 작업을 돌려준 경우 `true`(이때 `api.cost`는 0) |

### 오류 코드

#### 이 API의 오류 코드 31개

| 코드 | HTTP | 의미·조치 |
|---|---|---|
| `APICK_VIDEO_AUTH_FAILED` | 401 | 인증에 실패했습니다. |
| `APICK_VIDEO_ACCESS_DISABLED` | 403 | API 이용이 제한된 계정입니다. |
| `APICK_VIDEO_PAYMENT_REQUIRED` | 403 | 최소 1회 결제 후 이용할 수 있습니다. |
| `APICK_VIDEO_POINTS_INSUFFICIENT` | 402 | 사용 가능한 포인트가 부족합니다. |
| `APICK_VIDEO_INVALID_REQUEST` | 400 | 요청 내용을 확인해 주세요. |
| `APICK_VIDEO_PROMPT_REQUIRED` | 400 | prompt를 입력해 주세요. |
| `APICK_VIDEO_PROMPT_TOO_LONG` | 400 | prompt는 최대 2,000자입니다. |
| `APICK_VIDEO_MODE_INVALID` | 400 | mode는 text, image, reference 중 하나여야 합니다. |
| `APICK_VIDEO_MODE_NOT_SUPPORTED` | 400 | 이 모델에서는 지원하지 않는 mode입니다. |
| `APICK_VIDEO_DURATION_INVALID` | 400 | duration 값이 허용 범위를 벗어났습니다. |
| `APICK_VIDEO_ASPECT_RATIO_INVALID` | 400 | aspect_ratio 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_RESOLUTION_INVALID` | 400 | resolution 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_TIER_INVALID` | 400 | tier 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_VERSION_INVALID` | 400 | 지원하지 않는 영상 모델 버전입니다. |
| `APICK_VIDEO_OPTION_NOT_SUPPORTED` | 400 | 이 모델·mode에서는 지원하지 않는 옵션입니다. |
| `APICK_VIDEO_SOURCE_REQUIRED` | 400 | 이 mode에는 입력 파일이 필요합니다. |
| `APICK_VIDEO_SOURCE_TOO_MANY` | 400 | 입력 파일 개수가 허용 범위를 초과했습니다. |
| `APICK_VIDEO_SOURCE_INVALID` | 400 | 입력 파일 형식이나 크기를 확인해 주세요. |
| `APICK_VIDEO_IDEMPOTENCY_CONFLICT` | 409 | 같은 idempotency_key에 다른 요청을 사용할 수 없습니다. |
| `APICK_VIDEO_TOO_MANY_ACTIVE_JOBS` | 429 | 동시에 진행할 수 있는 작업 수를 초과했습니다. |
| `APICK_VIDEO_CONTENT_REJECTED` | 422 | 요청한 영상을 생성할 수 없습니다. 프롬프트나 입력 파일을 확인해 주세요. |
| `APICK_VIDEO_RATE_LIMITED` | 429 | 현재 요청이 많습니다. 잠시 후 다시 시도해 주세요. |
| `APICK_VIDEO_TEMPORARILY_UNAVAILABLE` | 503 | 현재 영상 서비스를 이용할 수 없습니다. 잠시 후 다시 시도해 주세요. |
| `APICK_VIDEO_TIMEOUT` | 408 | 처리 시간이 초과됐습니다. 포인트는 환불되었습니다. |
| `APICK_VIDEO_GENERATION_FAILED` | 500 | 영상 생성에 실패했습니다. 포인트는 환불되었습니다. |
| `APICK_VIDEO_JOB_NOT_FOUND` | 404 | 작업을 찾을 수 없습니다. |
| `APICK_VIDEO_JOB_CONFLICT` | 409 | 현재 작업 상태에서는 요청을 처리할 수 없습니다. |
| `APICK_VIDEO_RESULT_EXPIRED` | 410 | 결과 보관 기간이 만료되었습니다. |
| `APICK_VIDEO_RESULT_INVALID` | 502 | 생성 결과를 확인할 수 없습니다. |
| `APICK_VIDEO_BILLING_FAILED` | 424 | 결제 원장을 완료하지 못했습니다. |
| `APICK_VIDEO_INTERNAL_ERROR` | 500 | 영상 서비스 내부 오류가 발생했습니다. |

### 오류 대처

| 코드 | 대처 |
|---|---|
| `APICK_VIDEO_CONTENT_REJECTED` | 프롬프트·입력 파일·생성된 오디오가 정책(저작권·안전) 검수에서 거부됐습니다. 예약 포인트는 환불됩니다. 표현을 바꾸거나, 오디오 때문이라면 `audio=false`로 다시 접수하세요. |
| `APICK_VIDEO_TOO_MANY_ACTIVE_JOBS` | 동시에 진행할 수 있는 작업 수를 넘었습니다. 진행 중인 작업이 끝난 뒤 접수하세요. |
| `APICK_VIDEO_OPTION_NOT_SUPPORTED` | 선택한 버전·모드의 옵션 목록을 확인해 주세요. 위 버전별 표의 '추가 옵션'을 확인하세요. |
| `APICK_VIDEO_IDEMPOTENCY_CONFLICT` | 같은 `idempotency_key`로 다른 내용을 보냈습니다. 새 작업에는 새 키를 쓰세요. |
| `APICK_VIDEO_TIMEOUT` · `APICK_VIDEO_GENERATION_FAILED` | 포인트는 환불됐습니다. 같은 내용으로 다시 접수할 수 있으며, 새 접수는 다시 예약 차감됩니다. |
| `APICK_VIDEO_RATE_LIMITED` · `APICK_VIDEO_TEMPORARILY_UNAVAILABLE` | 접수가 멈췄습니다. `Retry-After` 헤더가 있으면 그 시간 뒤에 다시 보내세요. |

### 요금·이용 조건

초당 480p 560P·720p 1,250P·1080p 2,810P

### 관련 API

- [에이픽 이미지 AI](https://apick.app/dev_guide/ai_image_generation)
- [Veo 영상 생성 AI](https://apick.app/dev_guide/veojobs)
- [Kling 영상 생성 AI](https://apick.app/dev_guide/klingjobs)
- [동영상 미리보기 이미지 추출](https://apick.app/dev_guide/extract_video_thumbnail)
- [동영상 MP3 추출](https://apick.app/dev_guide/video_to_mp3)

---

<a id="veojobs"></a>

## Veo 영상 생성 AI API

![Veo 영상 생성 AI API 엔드포인트·요금·요청 파라미터 정리](../images/api/veojobs.png)

> 공식 페이지: https://apick.app/dev_guide/veojobs · 분류: AI•LLM

3.1 standard·fast·lite와 텍스트·이미지·참조 이미지 입력으로 4·6·8초 영상을 만드는 생성 API

**POST** `https://apick.app/rest/veo/jobs`

- 인증 Bearer 키 · 요청 형식 form-data / GET · 응답 JSON · 파일 · 경로 3개 · 요금 초당 standard 900P·fast 360P

### 지원 버전 한눈에 보기

| 버전 | 지원 생성 방식과 최대 길이 |
|---|---|
| `3.1` · 기본 버전 | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 **최대 8초** |

### 연동 흐름

작업을 접수하고, 진행 상황을 조회하다가, 완료되면 MP4 파일을 내려받습니다. 접수하면 취소 없이 끝까지 진행되며, 실패하거나 처리 시간이 초과되면 예약된 포인트가 자동으로 전액 환불됩니다.

| Method | URL | 기능 | 성공 결과 |
|---|---|---|---|
| POST | /rest/veo/jobs | 영상 작업 접수 | HTTP 202와 `job_id` |
| GET | /rest/veo/jobs/{job_id} | 진행 조회(무료) | HTTP 200과 현재 `status` |
| GET | /rest/veo/jobs/{job_id}/result | MP4 다운로드(무료, Range 지원) | `<job_id>.mp4` |

### 결과 다운로드

`result_available`이 `true`일 때 `GET /rest/veo/jobs/{job_id}/result`를 인증 헤더와 함께 호출하면 `video/mp4` 파일을 받습니다. 완료 후 7일 동안 반복해서 내려받을 수 있고, `Range` 헤더로 일부 구간만 받을 수 있습니다(HTTP 206). 기간이 지나면 `APICK_VIDEO_RESULT_EXPIRED`(410)입니다.

### 요금

| 등급 | 초당 포인트 | 5초 예시 |
|---|---|---|
| standard | 900P | 4,500P |
| fast | 360P | 1,800P |

접수 시 `duration × 초당 포인트`를 예약 차감합니다. 완료되면 그대로 확정되고, 실패하거나 처리 시간이 초과되면 전액 환불됩니다. 진행 조회와 다운로드는 무료입니다.

### MCP

`veo_jobs_create`로 작업을 접수하고 `veo_jobs_status`로 진행 상황을 조회합니다. 영상 파일은 MCP 응답으로 직접 받지 않고, 진행 조회 응답의 `result_url`로 REST 다운로드합니다. 자세한 내용은 [MCP 연동 가이드](https://apick.app/dev_guide/mcp)와 `/mcp/ai`를 확인하세요.

- **업로드 용량 제한: 100MB** multipart/form-data 요청에 포함된 입력 이미지·참조 영상·참조 오디오의 합계는 최대 100MB입니다. 이미지는 PNG·JPEG·WebP, 영상은 MP4·MOV·WebM, 오디오는 MP3·WAV를 지원하며 모델별 개수·해상도·종횡비 제약은 가이드의 파라미터 표를 따릅니다. 제한을 초과하면 HTTP 413과 `REQUEST_TOO_LARGE` 오류가 반환되며 요금 차감 없음.

### 요청과 응답

#### 1 작업 접수

**POST** `/rest/veo/jobs`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/veo/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=안개 낀 새벽 숲을 가로지르는 드론 샷, 시네마틱 조명' \
  --form-string 'duration=8' \
  --form-string 'resolution=1080p'
```

```json
{
  "data": {
    "job_id": "a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6",
    "status": "waiting",
    "model": "veo",
    "mode": "text",
    "version": "3.1",
    "tier": "standard",
    "duration": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "audio": true,
    "point_per_second": 900,
    "charged_point": 7200,
    "price_source": "live"
  },
  "api": {
    "success": true,
    "cost": 7200
  }
}
```

##### 요청 파라미터 14개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `prompt` string 필수 | 생성할 영상의 장면·동작·카메라 움직임을 설명합니다. 최대 2,000자이며, 구체적인 피사체와 배경을 적을수록 의도에 가까운 결과가 나옵니다. 최대 길이2000자 예시`안개 낀 새벽 숲을 가로지르는 드론 샷, 시네마틱 조명` |
| `version` string 선택 | 영상 모델 버전. 생략 시 3.1. 등급·해상도·길이·오디오·파일 제약과 요금은 선택 버전별 개발가이드 표를 확인하세요. 이 경로에서는 항상 "3.1" 하나만 오는 고정값입니다. 허용값`3.1` |
| `mode` string 선택 | 입력 방식 — 'text'(텍스트만) \| 'image'(첫 프레임 이미지 지정) \| 'reference'(참조 이미지·영상으로 주체 지정). 기본 text 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image = 이미지 1장을 첫 프레임·기준 이미지로 쓰는 값입니다. 이미지와 프롬프트를 함께 보냅니다. reference = 참조 이미지·영상을 스타일 기준으로 쓰는 값입니다. 여러 장을 보낼 수 있고, 제품별 최대 장수가 다릅니다. 허용값`text` `image` `reference` |
| `tier` string 선택 | 품질·속도 등급. 지원 등급과 생략 시 기본값은 version과 mode에 따라 다릅니다. 가능한 값은 3가지입니다. standard = 표준 품질·속도 등급입니다. 대부분 제품의 기본값이며 품질과 처리 시간의 균형을 맞춘 등급입니다. fast = 빠른 생성 등급입니다. 표준보다 처리 시간이 짧고 화질은 다소 낮거나 같은 수준입니다. lite = 가장 가벼운 등급입니다. 해상도·길이 등 지원 범위가 좁고 단가가 가장 낮습니다. 허용값`standard` `fast` `lite` |
| `duration` integer 선택 | 영상 길이(초), 전체 버전 범위 4~8. 허용 값과 기본값은 버전·등급별로 다릅니다. 범위4 ~ 8 예시`8` |
| `aspect_ratio` string 선택 | 출력 영상의 가로:세로 비율입니다. 예: 16:9, 9:16, 1:1. 선택한 버전·등급·모드에서 허용하는 값만 사용할 수 있으며, 다른 값은 접수 전에 거부됩니다. 가능한 값은 2가지입니다. 16:9 = 가로가 긴 와이드 비율입니다. 유튜브·TV처럼 가로 화면에 맞습니다. 9:16 = 세로로 긴 비율입니다. 숏폼·모바일 세로 화면에 맞습니다. 허용값`16:9` `9:16` |
| `resolution` string 선택 | 출력 해상도. 전체 버전의 값 목록이며 허용 조합·기본값·요금은 버전별 개발가이드를 따릅니다. 가능한 값은 3가지입니다. 720p = 가로 1280픽셀급의 HD 해상도입니다. 일반적인 웹 재생에 적합합니다. 1080p = 가로 1920픽셀급의 Full HD 해상도입니다. 화질을 우선할 때 사용하며 단가가 더 높습니다. 4k = 가로 3840픽셀급의 4K UHD 해상도입니다. 가장 선명하지만 파일 용량과 단가가 가장 큽니다. 허용값`720p` `1080p` `4k` 예시`1080p` |
| `audio` boolean 선택 | 오디오 생성 여부. 선택 가능한 버전은 기본 true, 무음 전용 버전은 false, 오디오 필수 버전은 true만 허용합니다. true = 오디오가 포함된 영상을 만든 경우, false = 무음 영상인 경우입니다. 제품이 오디오 생성을 지원하지 않으면 항상 false입니다. |
| `negative_prompt` string 선택 | 결과에서 빼고 싶은 요소를 적습니다. 예: text, watermark, blurry. negative_prompt를 지원하지 않는 제품에서는 무시됩니다. 최대 길이1000자 |
| `seed` integer 선택 | 같은 결과를 다시 만들기 위한 시드입니다. 같은 프롬프트·설정에서 시드가 같으면 비슷한 결과가 나오며, 생략하면 매번 달라집니다. 범위0 ~ 2147483647 |
| `idempotency_key` string 선택 | 같은 요청을 다시 보낼 때 중복 접수·과금을 막는 고유 키입니다. 요청 내용이 같으면 같은 키를 유지하고, 내용이 바뀌면 새 키를 만드세요. 최대 길이128자 형식`^[A-Za-z0-9_-]+$` |
| `image` file 조건부 | 분석할 이미지 파일입니다. JPG·PNG·WEBP를 지원하며, 파일 크기·해상도 제한은 요청 표를 확인하세요. |
| `last_image` file 선택 | image 모드에서 마지막 프레임 이미지 1장. multipart/form-data로 전송하며, 파일 경로가 아니라 파일 본문을 첨부합니다. |
| `reference_image` file 조건부 | reference 모드 필수. 주체를 참조할 이미지 1~3장. multipart/form-data로 전송하며, 파일 경로가 아니라 파일 본문을 첨부합니다. |

#### 2 상태·목록 조회

**GET** `/rest/veo/jobs/:job_id`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/veo/jobs/${APICK_JOB_ID}" \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "job_id": "a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6",
    "model": "veo",
    "version": "3.1",
    "mode": "text",
    "tier": "standard",
    "status": "completed",
    "duration": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "audio": true,
    "point_per_second": 900,
    "charged_point": 7200,
    "result_available": true,
    "result_expires_at": "2026-10-28T12:00:00.000Z",
    "result_url": "https://apick.app/rest/veo/jobs/a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6/result",
    "created_at": "2026-10-21T11:56:00.000Z",
    "completed_at": "2026-10-21T12:00:00.000Z"
  },
  "api": {
    "success": true,
    "cost": 0
  }
}
```

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 3 결과 받기

**GET** `/rest/veo/jobs/:job_id/result`

- Bearer 인증
- 요청 본문 없음
- 파일 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/veo/jobs/${APICK_JOB_ID}/result" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.mp4
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

**파일 직접 응답** · `video/mp4`

정상 응답의 본문을 파일로 저장하세요. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

정상 응답은 파일 본문입니다. 실패 시 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

### 입력 방식부터 고르기

같은 제품이라도 버전에 따라 받을 수 있는 소재가 다릅니다. 여기서 ‘영상 참조’는 기존 영상을 그대로 편집하는 기능이 아니라, 업로드한 영상의 동작과 흐름을 참고해 새 영상을 만드는 기능입니다.

| 원하는 작업 | 선택할 모드와 입력 |
|---|---|
| 텍스트로 영상 생성 | `mode=text` · `prompt`만 입력 |
| 이미지로 영상 생성 | `mode=image` · 첫 프레임 이미지와 텍스트 입력, 지원 버전은 마지막 프레임도 선택 가능 |
| 영상으로 영상 생성 | `mode=reference` · 참조 영상을 받아 새 영상을 만드는 버전만 가능 |
| 여러 소재로 영상 생성 | `mode=reference` · 지원 버전에서 참조 이미지·영상·오디오를 조합해 입력 |

### 버전별 세부 옵션과 요금

`version`은 선택 입력입니다. 생략하면 **3.1**을 사용하며 다른 버전으로 자동 변경하지 않습니다. 아래 표의 모드·등급 조합만 사용할 수 있습니다. 기존 요청 설명은 기본 버전 기준이며 다른 버전은 이 표를 따릅니다.

요금은 접수 시점에 실시간으로 확정됩니다. 표의 금액은 기준 단가이며, 실제 차감 포인트는 접수 응답의 `charged_point`·`point_per_second`로 확인할 수 있습니다.

| 버전 · 모드 · 등급 | 지원 옵션과 초당 포인트 |
|---|---|
| `3.1` · 텍스트→영상 (`text`) · standard | 길이 **4초 · 6초 · 8초** 기본 8초 해상도·요금 720p **900P/초** 1080p **900P/초** 4k **900P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 길이 제한 1080p · 4k 해상도는 8초만 허용 추가 옵션 negative_prompt, seed |
| `3.1` · 텍스트→영상 (`text`) · fast | 길이 **4초 · 6초 · 8초** 기본 8초 해상도·요금 720p **360P/초** 1080p **360P/초** 4k **360P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 길이 제한 1080p · 4k 해상도는 8초만 허용 추가 옵션 negative_prompt, seed |
| `3.1` · 텍스트→영상 (`text`) · lite | 길이 **4초 · 6초 · 8초** 기본 8초 해상도·요금 720p **230P/초** 1080p **230P/초** 화면 비율 16:9 · 9:16 오디오 항상 포함 (audio=true) 길이 제한 1080p · 4k 해상도는 8초만 허용 추가 옵션 seed |
| `3.1` · 이미지+텍스트→영상 (`image`) · standard | 길이 **4초 · 6초 · 8초** 기본 8초 해상도·요금 720p **900P/초** 1080p **900P/초** 4k **900P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 길이 제한 1080p · 4k 해상도는 8초만 허용 추가 옵션 negative_prompt, seed |
| `3.1` · 이미지+텍스트→영상 (`image`) · fast | 길이 **4초 · 6초 · 8초** 기본 8초 해상도·요금 720p **360P/초** 1080p **360P/초** 4k **360P/초** 화면 비율 16:9 · 9:16 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 길이 제한 1080p · 4k 해상도는 8초만 허용 추가 옵션 negative_prompt, seed |
| `3.1` · 이미지+텍스트→영상 (`image`) · lite | 길이 **4초 · 6초 · 8초** 기본 8초 해상도·요금 720p **230P/초** 1080p **230P/초** 화면 비율 16:9 · 9:16 오디오 항상 포함 (audio=true) 마지막 프레임 선택 가능 길이 제한 1080p · 4k 해상도는 8초만 허용 추가 옵션 seed |
| `3.1` · 참조 소재→영상 (`reference`) · standard | 길이 **4초 · 6초 · 8초** 기본 8초 해상도·요금 720p **900P/초** 1080p **900P/초** 4k **900P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 선택 가능 (기본 true) 참조 이미지 1~3개 길이 제한 720p · 1080p · 4k 해상도는 8초만 허용 추가 옵션 negative_prompt, seed |

요청 예: `{"version":"3.1","mode":"text","prompt":"바닷가를 달리는 자전거"}`. 생성·상태 응답의 `version`에서 실제 선택 버전을 확인할 수 있습니다. 미지원 버전은 `APICK_VIDEO_VERSION_INVALID`, 미지원 옵션 조합은 해당 옵션 오류로 과금 전에 중단됩니다.

### 요청 — 작업 접수

form-data로 보냅니다. 파일은 같은 요청에 첨부하며, 같은 항목 이름을 반복하면 여러 파일이 됩니다(예: `reference_image` 3번). 표의 범위는 기본 버전 기준이며 다른 버전은 위 버전별 표를 따릅니다. 목록에 없는 옵션·조합은 과금 전에 중단됩니다.

이미지는 PNG·JPEG·WebP, 가로·세로 128~8,192px, 종횡비 0.25~4, 50MB 이하입니다. 참조 영상·오디오는 받지 않습니다. `cfg_scale`을 보내면 `APICK_VIDEO_OPTION_NOT_SUPPORTED`로 중단됩니다.

### 사용 예시

#### 예시 1. 8초 1080p 영상

텍스트만으로 고해상도 영상을 만듭니다. 1080p·4k는 8초만 됩니다.

- HTTP 202와 `data.job_id`를 받고, `data.charged_point`(8초 × 초당 포인트)가 예약 차감됩니다.

#### 예시 2. 첫 프레임 이미지로 6초 영상

이미지에서 시작해 카메라가 움직이는 영상을 만듭니다.

- 이미지는 PNG·JPEG·WebP, 128~8,192px, 종횡비 0.25~4, 50MB 이하여야 합니다.

#### 예시 3. 참조 이미지 2장으로 주체 지정

제품이나 인물 이미지를 1~3장 첨부해 같은 주체가 나오게 합니다. 참조 모드는 8초만 됩니다.

- `reference` 모드는 `standard` 등급만 됩니다. `aspect_ratio`는 보내도 반영되지 않습니다.

#### 예시 4. 빠른 시안: fast 등급 4초

시안을 빠르게 여러 개 볼 때 짧은 길이와 `fast` 등급을 쓰고, 원하지 않는 요소는 `negative_prompt`로 뺍니다.

- 같은 `seed`와 입력으로 다시 접수하면 비슷한 결과를 얻기 쉽습니다. 새 접수는 다시 예약 차감됩니다.

#### 예시 5. 진행 조회

접수한 `job_id`로 진행 상황을 조회합니다.

- `data.status`가 `completed`면 `data.result_url`로 MP4를 내려받고, `failed`면 `data.error.code`를 확인합니다(포인트는 환불됨).
- `waiting`·`processing`이면 5초 뒤 다시 조회합니다. 조회는 무료입니다.

### 응답 — 접수와 진행 조회

접수 응답과 진행 조회 응답은 같은 필드를 씁니다. 진행 조회는 5초 간격을 권장하며, `status`가 `completed`나 `failed`가 되면 멈춥니다.

```json
{
  "data": {
    "job_id": "a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6",
    "status": "waiting",
    "model": "veo",
    "mode": "text",
    "version": "3.1",
    "tier": "standard",
    "duration": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "audio": true,
    "point_per_second": 900,
    "charged_point": 7200,
    "price_source": "live"
  },
  "api": { "success": true, "cost": 7200 }
}
```

```json
{
  "data": {
    "job_id": "a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6",
    "model": "veo",
    "version": "3.1",
    "mode": "text",
    "tier": "standard",
    "status": "completed",
    "duration": 8,
    "aspect_ratio": "16:9",
    "resolution": "1080p",
    "audio": true,
    "point_per_second": 900,
    "charged_point": 7200,
    "result_available": true,
    "result_expires_at": "2026-10-28T12:00:00.000Z",
    "result_url": "https://apick.app/rest/veo/jobs/a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6/result",
    "created_at": "2026-10-21T11:56:00.000Z",
    "completed_at": "2026-10-21T12:00:00.000Z"
  },
  "api": { "success": true, "cost": 0 }
}
```

```json
{
  "data": {
    "job_id": "a1b2c3d4e5f647a8b9c0d1e2f3a4b5c6",
    "status": "failed",
    "result_available": false,
    "result_expires_at": null,
    "error": { "code": "APICK_VIDEO_GENERATION_FAILED", "message": "영상 생성에 실패했습니다. 포인트는 환불되었습니다." }
  },
  "api": { "success": true, "cost": 0 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.job_id | String | 작업 ID. 진행 조회·다운로드 경로에 넣습니다. |
| data.status | String | `waiting`(대기)·`processing`(제작 중)·`completed`(완료)·`failed`(실패, 환불됨) |
| data.version | String | 실제로 쓴 버전 |
| data.point_per_second | Number | 적용된 초당 포인트 |
| data.charged_point | Number | 접수 때 예약 차감한 전체 포인트(`duration` × 초당 포인트) |
| data.result_available | Boolean | `true`면 지금 내려받을 수 있습니다. |
| data.result_url | String | 완료 후 다운로드 주소. 인증 헤더를 붙여 요청합니다. |
| data.result_expires_at | String/null | 다운로드 만료 시각(완료 후 7일) |
| data.error.code | String | 실패 시 오류 코드. 사유는 `data.error.message` |
| data.idempotent_replay | Boolean | 같은 `idempotency_key`로 이미 접수된 작업을 돌려준 경우 `true`(이때 `api.cost`는 0) |

### 오류 코드

#### 이 API의 오류 코드 31개

| 코드 | HTTP | 의미·조치 |
|---|---|---|
| `APICK_VIDEO_AUTH_FAILED` | 401 | 인증에 실패했습니다. |
| `APICK_VIDEO_ACCESS_DISABLED` | 403 | API 이용이 제한된 계정입니다. |
| `APICK_VIDEO_PAYMENT_REQUIRED` | 403 | 최소 1회 결제 후 이용할 수 있습니다. |
| `APICK_VIDEO_POINTS_INSUFFICIENT` | 402 | 사용 가능한 포인트가 부족합니다. |
| `APICK_VIDEO_INVALID_REQUEST` | 400 | 요청 내용을 확인해 주세요. |
| `APICK_VIDEO_PROMPT_REQUIRED` | 400 | prompt를 입력해 주세요. |
| `APICK_VIDEO_PROMPT_TOO_LONG` | 400 | prompt는 최대 2,000자입니다. |
| `APICK_VIDEO_MODE_INVALID` | 400 | mode는 text, image, reference 중 하나여야 합니다. |
| `APICK_VIDEO_MODE_NOT_SUPPORTED` | 400 | 이 모델에서는 지원하지 않는 mode입니다. |
| `APICK_VIDEO_DURATION_INVALID` | 400 | duration 값이 허용 범위를 벗어났습니다. |
| `APICK_VIDEO_ASPECT_RATIO_INVALID` | 400 | aspect_ratio 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_RESOLUTION_INVALID` | 400 | resolution 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_TIER_INVALID` | 400 | tier 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_VERSION_INVALID` | 400 | 지원하지 않는 영상 모델 버전입니다. |
| `APICK_VIDEO_OPTION_NOT_SUPPORTED` | 400 | 이 모델·mode에서는 지원하지 않는 옵션입니다. |
| `APICK_VIDEO_SOURCE_REQUIRED` | 400 | 이 mode에는 입력 파일이 필요합니다. |
| `APICK_VIDEO_SOURCE_TOO_MANY` | 400 | 입력 파일 개수가 허용 범위를 초과했습니다. |
| `APICK_VIDEO_SOURCE_INVALID` | 400 | 입력 파일 형식이나 크기를 확인해 주세요. |
| `APICK_VIDEO_IDEMPOTENCY_CONFLICT` | 409 | 같은 idempotency_key에 다른 요청을 사용할 수 없습니다. |
| `APICK_VIDEO_TOO_MANY_ACTIVE_JOBS` | 429 | 동시에 진행할 수 있는 작업 수를 초과했습니다. |
| `APICK_VIDEO_CONTENT_REJECTED` | 422 | 요청한 영상을 생성할 수 없습니다. 프롬프트나 입력 파일을 확인해 주세요. |
| `APICK_VIDEO_RATE_LIMITED` | 429 | 현재 요청이 많습니다. 잠시 후 다시 시도해 주세요. |
| `APICK_VIDEO_TEMPORARILY_UNAVAILABLE` | 503 | 현재 영상 서비스를 이용할 수 없습니다. 잠시 후 다시 시도해 주세요. |
| `APICK_VIDEO_TIMEOUT` | 408 | 처리 시간이 초과됐습니다. 포인트는 환불되었습니다. |
| `APICK_VIDEO_GENERATION_FAILED` | 500 | 영상 생성에 실패했습니다. 포인트는 환불되었습니다. |
| `APICK_VIDEO_JOB_NOT_FOUND` | 404 | 작업을 찾을 수 없습니다. |
| `APICK_VIDEO_JOB_CONFLICT` | 409 | 현재 작업 상태에서는 요청을 처리할 수 없습니다. |
| `APICK_VIDEO_RESULT_EXPIRED` | 410 | 결과 보관 기간이 만료되었습니다. |
| `APICK_VIDEO_RESULT_INVALID` | 502 | 생성 결과를 확인할 수 없습니다. |
| `APICK_VIDEO_BILLING_FAILED` | 424 | 결제 원장을 완료하지 못했습니다. |
| `APICK_VIDEO_INTERNAL_ERROR` | 500 | 영상 서비스 내부 오류가 발생했습니다. |

### 오류 대처

| 코드 | 대처 |
|---|---|
| `APICK_VIDEO_DURATION_INVALID` | `duration`은 4·6·8만 됩니다. `reference` 모드나 `1080p`·`4k`이면 8로 보내세요. |
| `APICK_VIDEO_CONTENT_REJECTED` | 프롬프트·입력 파일·생성된 오디오가 정책(저작권·안전) 검수에서 거부됐습니다. 예약 포인트는 환불됩니다. 표현을 바꾸거나, 오디오 때문이라면 `audio=false`로 다시 접수하세요(지원 버전). |
| `APICK_VIDEO_TOO_MANY_ACTIVE_JOBS` | 동시에 진행할 수 있는 작업 수를 넘었습니다. 진행 중인 작업이 끝난 뒤 접수하세요. |
| `APICK_VIDEO_OPTION_NOT_SUPPORTED` | 선택한 버전·모드의 옵션 목록을 확인해 주세요(예: `cfg_scale`). 위 버전별 표의 '추가 옵션'을 확인하세요. |
| `APICK_VIDEO_IDEMPOTENCY_CONFLICT` | 같은 `idempotency_key`로 다른 내용을 보냈습니다. 새 작업에는 새 키를 쓰세요. |
| `APICK_VIDEO_TIMEOUT` · `APICK_VIDEO_GENERATION_FAILED` | 포인트는 환불됐습니다. 같은 내용으로 다시 접수할 수 있으며, 새 접수는 다시 예약 차감됩니다. |
| `APICK_VIDEO_RATE_LIMITED` · `APICK_VIDEO_TEMPORARILY_UNAVAILABLE` | 접수가 멈췄습니다. `Retry-After` 헤더가 있으면 그 시간 뒤에 다시 보내세요. |

### 요금·이용 조건

초당 standard 900P·fast 360P

### 관련 API

- [에이픽 이미지 AI](https://apick.app/dev_guide/ai_image_generation)
- [Seedance 영상 생성 AI](https://apick.app/dev_guide/seedancejobs)
- [Kling 영상 생성 AI](https://apick.app/dev_guide/klingjobs)
- [동영상 미리보기 이미지 추출](https://apick.app/dev_guide/extract_video_thumbnail)
- [동영상 MP3 추출](https://apick.app/dev_guide/video_to_mp3)

---

<a id="geminijobs"></a>

## Gemini Omni 영상 생성 AI API

![Gemini Omni 영상 생성 AI API 엔드포인트·요금·요청 파라미터 정리](../images/api/geminijobs.png)

> 공식 페이지: https://apick.app/dev_guide/geminijobs · 분류: AI•LLM

Gemini Omni 영상 생성 AI

**POST** `https://apick.app/rest/gemini/jobs`

- 인증 Bearer 키 · 요청 형식 form-data / GET · 응답 JSON · 파일 · 경로 3개 · 요금 초당 570P (예: 5초 2,850P)

### 지원 버전 한눈에 보기

| 버전 | 지원 생성 방식과 최대 길이 |
|---|---|
| `flash` · 기본 버전 | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 **최대 10초** |
| `1.1` | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 **최대 10초** |
| `1.2` | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 **최대 10초** |

### 연동 흐름

작업을 접수하고, 진행 상황을 조회하다가, 완료되면 MP4 파일을 내려받습니다. 접수하면 취소 없이 끝까지 진행되며, 실패하거나 처리 시간이 초과되면 예약된 포인트가 자동으로 전액 환불됩니다.

| Method | URL | 기능 | 성공 결과 |
|---|---|---|---|
| POST | /rest/gemini/jobs | 영상 작업 접수 | HTTP 202와 `job_id` |
| GET | /rest/gemini/jobs/{job_id} | 진행 조회(무료) | HTTP 200과 현재 `status` |
| GET | /rest/gemini/jobs/{job_id}/result | MP4 다운로드(무료, Range 지원) | `<job_id>.mp4` |

### 결과 다운로드

`result_available`이 `true`일 때 `GET /rest/gemini/jobs/{job_id}/result`를 인증 헤더와 함께 호출하면 `video/mp4` 파일을 받습니다. 완료 후 7일 동안 반복해서 내려받을 수 있고, `Range` 헤더로 일부 구간만 받을 수 있습니다(HTTP 206). 기간이 지나면 `APICK_VIDEO_RESULT_EXPIRED`(410)입니다.

### 요금

| 등급·해상도 | 초당 포인트 | 10초 예시 |
|---|---|---|
| standard | 570P | 2,850P |

접수 시 `duration × 초당 포인트`를 예약 차감합니다. 완료되면 그대로 확정되고, 실패하거나 처리 시간이 초과되면 전액 환불됩니다. 진행 조회와 다운로드는 무료입니다.

### MCP

`gemini_jobs_create`로 작업을 접수하고 `gemini_jobs_status`로 진행 상황을 조회합니다. 영상 파일은 MCP 응답으로 직접 받지 않고, 진행 조회 응답의 `result_url`로 REST 다운로드합니다. 자세한 내용은 [MCP 연동 가이드](https://apick.app/dev_guide/mcp)와 `/mcp/ai`를 확인하세요.

### 요청과 응답

#### 1 작업 접수

**POST** `/rest/gemini/jobs`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/gemini/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=비 오는 밤 골목을 걷는 인물, 반사된 네온 간판' \
  --form-string 'duration=10'
```

```json
{
  "data": {
    "job_id": "7f6e5d4c3b2a1908f7e6d5c4b3a29100",
    "status": "waiting",
    "model": "gemini",
    "mode": "text",
    "version": "flash",
    "tier": "standard",
    "duration": 10,
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "point_per_second": 570,
    "charged_point": 5700,
    "price_source": "live"
  },
  "api": {
    "success": true,
    "cost": 5700
  }
}
```

##### 요청 파라미터 11개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `prompt` string 필수 | 생성할 영상의 장면·동작·카메라 움직임을 설명합니다. 최대 2,000자이며, 구체적인 피사체와 배경을 적을수록 의도에 가까운 결과가 나옵니다. 최대 길이2000자 예시`비 오는 밤 골목을 걷는 인물, 반사된 네온 간판` |
| `version` string 선택 | 영상 모델 버전. 생략 시 flash. 등급·해상도·길이·오디오·파일 제약과 요금은 선택 버전별 개발가이드 표를 확인하세요. 가능한 값은 3가지입니다. flash = flash 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. 1.1 = 1.1 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. 1.2 = 1.2 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. 허용값`flash` `1.1` `1.2` |
| `mode` string 선택 | 입력 방식 — 'text'(텍스트만) \| 'image'(첫 프레임 이미지 지정) \| 'reference'(참조 이미지·영상으로 주체 지정). 기본 text 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image = 이미지 1장을 첫 프레임·기준 이미지로 쓰는 값입니다. 이미지와 프롬프트를 함께 보냅니다. reference = 참조 이미지·영상을 스타일 기준으로 쓰는 값입니다. 여러 장을 보낼 수 있고, 제품별 최대 장수가 다릅니다. 허용값`text` `image` `reference` |
| `duration` integer 선택 | 영상 길이(초), 전체 버전 범위 10~10. 허용 값과 기본값은 버전·등급별로 다릅니다. 범위10 ~ 10 예시`10` |
| `aspect_ratio` string 선택 | 출력 영상의 가로:세로 비율입니다. 예: 16:9, 9:16, 1:1. 선택한 버전·등급·모드에서 허용하는 값만 사용할 수 있으며, 다른 값은 접수 전에 거부됩니다. 가능한 값은 2가지입니다. 16:9 = 가로가 긴 와이드 비율입니다. 유튜브·TV처럼 가로 화면에 맞습니다. 9:16 = 세로로 긴 비율입니다. 숏폼·모바일 세로 화면에 맞습니다. 허용값`16:9` `9:16` |
| `resolution` string 선택 | 출력 해상도. 전체 버전의 값 목록이며 허용 조합·기본값·요금은 버전별 개발가이드를 따릅니다. 이 경로에서는 항상 "720p" 하나만 오는 고정값입니다. 허용값`720p` |
| `idempotency_key` string 선택 | 같은 요청을 다시 보낼 때 중복 접수·과금을 막는 고유 키입니다. 요청 내용이 같으면 같은 키를 유지하고, 내용이 바뀌면 새 키를 만드세요. 최대 길이128자 형식`^[A-Za-z0-9_-]+$` |
| `image` file 조건부 | 분석할 이미지 파일입니다. JPG·PNG·WEBP를 지원하며, 파일 크기·해상도 제한은 요청 표를 확인하세요. |
| `reference_image` file 조건부 | reference 모드에서 주체를 참조할 이미지 0~3장. multipart/form-data로 전송하며, 파일 경로가 아니라 파일 본문을 첨부합니다. |
| `audio` boolean 선택 | 오디오 생성 여부. 선택 가능한 버전은 기본 true, 무음 전용 버전은 false, 오디오 필수 버전은 true만 허용합니다. true = 오디오가 포함된 영상을 만든 경우, false = 무음 영상인 경우입니다. 제품이 오디오 생성을 지원하지 않으면 항상 false입니다. |
| `last_image` file 조건부 | 첨부 파일. image/png, image/jpeg, image/webp. 최대 50MB. 같은 항목을 반복하면 파일 목록으로 전달됩니다. |

#### 2 상태·목록 조회

**GET** `/rest/gemini/jobs/:job_id`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/gemini/jobs/${APICK_JOB_ID}" \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "job_id": "7f6e5d4c3b2a1908f7e6d5c4b3a29100",
    "status": "waiting",
    "model": "gemini",
    "mode": "text",
    "version": "flash",
    "tier": "standard",
    "duration": 10,
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "point_per_second": 570,
    "charged_point": 5700,
    "price_source": "live"
  },
  "api": {
    "success": true,
    "cost": 5700
  }
}
```

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 3 결과 받기

**GET** `/rest/gemini/jobs/:job_id/result`

- Bearer 인증
- 요청 본문 없음
- 파일 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/gemini/jobs/${APICK_JOB_ID}/result" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.bin
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

**파일 직접 응답** · `application/octet-stream`

정상 응답의 본문을 파일로 저장하세요. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

정상 응답은 파일 본문입니다. 실패 시 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

### 입력 방식부터 고르기

같은 제품이라도 버전에 따라 받을 수 있는 소재가 다릅니다. 여기서 ‘영상 참조’는 기존 영상을 그대로 편집하는 기능이 아니라, 업로드한 영상의 동작과 흐름을 참고해 새 영상을 만드는 기능입니다.

| 원하는 작업 | 선택할 모드와 입력 |
|---|---|
| 텍스트로 영상 생성 | `mode=text` · `prompt`만 입력 |
| 이미지로 영상 생성 | `mode=image` · 첫 프레임 이미지와 텍스트 입력, 지원 버전은 마지막 프레임도 선택 가능 |
| 영상으로 영상 생성 | `mode=reference` · 참조 영상을 받아 새 영상을 만드는 버전만 가능 |
| 여러 소재로 영상 생성 | `mode=reference` · 지원 버전에서 참조 이미지·영상·오디오를 조합해 입력 |

### 버전별 세부 옵션과 요금

`version`은 선택 입력입니다. 생략하면 **flash**을 사용하며 다른 버전으로 자동 변경하지 않습니다. 아래 표의 모드·등급 조합만 사용할 수 있습니다. 기존 요청 설명은 기본 버전 기준이며 다른 버전은 이 표를 따릅니다.

요금은 접수 시점에 실시간으로 확정됩니다. 표의 금액은 기준 단가이며, 실제 차감 포인트는 접수 응답의 `charged_point`·`point_per_second`로 확인할 수 있습니다.

| 버전 · 모드 · 등급 | 지원 옵션과 초당 포인트 |
|---|---|
| `flash` · 텍스트→영상 (`text`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 16:9 · 9:16 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `flash` · 이미지+텍스트→영상 (`image`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `flash` · 참조 소재→영상 (`reference`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 참조 이미지 1~3개 추가 옵션 없음 |
| `1.1` · 텍스트→영상 (`text`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 16:9 · 9:16 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `1.1` · 이미지+텍스트→영상 (`image`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `1.1` · 참조 소재→영상 (`reference`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 참조 이미지 1~3개 추가 옵션 없음 |
| `1.2` · 텍스트→영상 (`text`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 16:9 · 9:16 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `1.2` · 이미지+텍스트→영상 (`image`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `1.2` · 참조 소재→영상 (`reference`) · standard | 길이 **10초** 기본 10초 해상도·요금 720p **570P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 참조 이미지 1~3개 추가 옵션 없음 |

요청 예: `{"version":"flash","mode":"text","prompt":"바닷가를 달리는 자전거"}`. 생성·상태 응답의 `version`에서 실제 선택 버전을 확인할 수 있습니다. 미지원 버전은 `APICK_VIDEO_VERSION_INVALID`, 미지원 옵션 조합은 해당 옵션 오류로 과금 전에 중단됩니다.

### 요청 — 작업 접수

form-data로 보냅니다. 파일은 같은 요청에 첨부하며, 같은 항목 이름을 반복하면 여러 파일이 됩니다(예: `reference_image` 3번). 길이(10초)와 해상도(720p)는 고정이라 따로 고르지 않습니다. 목록에 없는 옵션·조합은 과금 전에 중단됩니다.

이미지는 PNG·JPEG·WebP, 가로·세로 300~8,192px, 종횡비 0.4~2.5, **30MB 이하**입니다.

### 응답 — 접수와 진행 조회

접수 응답과 진행 조회 응답은 같은 필드를 씁니다. 진행 조회는 5초 간격을 권장하며, `status`가 `completed`나 `failed`가 되면 멈춥니다.

```json
{
  "data": {
    "job_id": "7f6e5d4c3b2a1908f7e6d5c4b3a29100",
    "status": "waiting",
    "model": "gemini",
    "mode": "text",
    "version": "flash",
    "tier": "standard",
    "duration": 10,
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "point_per_second": 570,
    "charged_point": 5700,
    "price_source": "live"
  },
  "api": { "success": true, "cost": 5700 }
}
```

```json
{
  "data": {
    "job_id": "7f6e5d4c3b2a1908f7e6d5c4b3a29100",
    "model": "gemini",
    "version": "flash",
    "mode": "text",
    "tier": "standard",
    "status": "completed",
    "duration": 10,
    "aspect_ratio": "16:9",
    "resolution": "720p",
    "point_per_second": 570,
    "charged_point": 5700,
    "result_available": true,
    "result_expires_at": "2026-12-04T12:00:00.000Z",
    "result_url": "https://apick.app/rest/gemini/jobs/7f6e5d4c3b2a1908f7e6d5c4b3a29100/result",
    "created_at": "2026-11-27T11:57:00.000Z",
    "completed_at": "2026-11-27T12:00:00.000Z"
  },
  "api": { "success": true, "cost": 0 }
}
```

```json
{
  "data": {
    "job_id": "7f6e5d4c3b2a1908f7e6d5c4b3a29100",
    "status": "failed",
    "result_available": false,
    "result_expires_at": null,
    "error": { "code": "APICK_VIDEO_GENERATION_FAILED", "message": "영상 생성에 실패했습니다. 포인트는 환불되었습니다." }
  },
  "api": { "success": true, "cost": 0 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.job_id | String | 작업 ID. 진행 조회·다운로드 경로에 넣습니다. |
| data.status | String | `waiting`(대기)·`processing`(제작 중)·`completed`(완료)·`failed`(실패, 환불됨) |
| data.version | String | 실제로 쓴 버전 |
| data.point_per_second | Number | 적용된 초당 포인트 |
| data.charged_point | Number | 접수 때 예약 차감한 전체 포인트(`duration` × 초당 포인트) |
| data.result_available | Boolean | `true`면 지금 내려받을 수 있습니다. |
| data.result_url | String | 완료 후 다운로드 주소. 인증 헤더를 붙여 요청합니다. |
| data.result_expires_at | String/null | 다운로드 만료 시각(완료 후 7일) |
| data.error.code | String | 실패 시 오류 코드. 사유는 `data.error.message` |
| data.idempotent_replay | Boolean | 같은 `idempotency_key`로 이미 접수된 작업을 돌려준 경우 `true`(이때 `api.cost`는 0) |

### 오류 대처

| 코드 | 대처 |
|---|---|
| `APICK_VIDEO_SOURCE_INVALID` | 이미지가 PNG·JPEG·WebP, 30MB 이하, 300~8,192px, 종횡비 0.4~2.5인지 확인하세요. |
| `APICK_VIDEO_RESOLUTION_INVALID` | 해상도는 `720p`만 지원합니다. |
| `APICK_VIDEO_OPTION_NOT_SUPPORTED` | 길이는 `10`초만 허용합니다. 버전·모드의 옵션 목록을 확인해 주세요. |
| `APICK_VIDEO_CONTENT_REJECTED` | 프롬프트·입력 파일이 정책(저작권·안전) 검수에서 거부됐습니다. 예약 포인트는 환불됩니다. 표현을 바꿔 다시 접수하세요. |
| `APICK_VIDEO_TOO_MANY_ACTIVE_JOBS` | 동시에 진행할 수 있는 작업 수를 넘었습니다. 진행 중인 작업이 끝난 뒤 접수하세요. |
| `APICK_VIDEO_IDEMPOTENCY_CONFLICT` | 같은 `idempotency_key`로 다른 내용을 보냈습니다. 새 작업에는 새 키를 쓰세요. |
| `APICK_VIDEO_TIMEOUT` · `APICK_VIDEO_GENERATION_FAILED` | 포인트는 환불됐습니다. 같은 내용으로 다시 접수할 수 있으며, 새 접수는 다시 예약 차감됩니다. |
| `APICK_VIDEO_RATE_LIMITED` · `APICK_VIDEO_TEMPORARILY_UNAVAILABLE` | 접수가 멈췄습니다. `Retry-After` 헤더가 있으면 그 시간 뒤에 다시 보내세요. |

### 요금·이용 조건

초당 570P (예: 5초 2,850P)

---

<a id="klingjobs"></a>

## Kling 영상 생성 AI API

![Kling 영상 생성 AI API 엔드포인트·요금·요청 파라미터 정리](../images/api/klingjobs.png)

> 공식 페이지: https://apick.app/dev_guide/klingjobs · 분류: AI•LLM

3.0·o1·o3·2.6·2.5·4.0 flash 버전과 텍스트·이미지·참조 소재 입력으로 5·10초 영상을 만드는 생성 API

**POST** `https://apick.app/rest/kling/jobs`

- 인증 Bearer 키 · 요청 형식 form-data / GET · 응답 JSON · 파일 · 경로 3개 · 요금 초당 std 410P·pro 550P

### 지원 버전 한눈에 보기

| 버전 | 지원 생성 방식과 최대 길이 |
|---|---|
| `4.0` | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 · 이미지+텍스트+참조 영상→영상 **최대 30초** · 참조 영상만 단독 입력할 수 없으며 참조 이미지가 함께 필요합니다. |
| `3.0` · 기본 버전 | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 · 이미지+텍스트+참조 영상→영상 **최대 15초** · 참조 영상만 단독 입력할 수 없으며 참조 이미지가 함께 필요합니다. |
| `o3` | 텍스트→영상 · 이미지+텍스트→영상 · 참조 이미지+텍스트→영상 **최대 15초** |
| `o1` | 텍스트→영상 **최대 10초** |

### 연동 흐름

작업을 접수하고, 진행 상황을 조회하다가, 완료되면 MP4 파일을 내려받습니다. 접수하면 취소 없이 끝까지 진행되며, 실패하거나 처리 시간이 초과되면 예약된 포인트가 자동으로 전액 환불됩니다.

| Method | URL | 기능 | 성공 결과 |
|---|---|---|---|
| POST | /rest/kling/jobs | 영상 작업 접수 | HTTP 202와 `job_id` |
| GET | /rest/kling/jobs/{job_id} | 진행 조회(무료) | HTTP 200과 현재 `status` |
| GET | /rest/kling/jobs/{job_id}/result | MP4 다운로드(무료, Range 지원) | `<job_id>.mp4` |

### 결과 다운로드

`result_available`이 `true`일 때 `GET /rest/kling/jobs/{job_id}/result`를 인증 헤더와 함께 호출하면 `video/mp4` 파일을 받습니다. 완료 후 7일 동안 반복해서 내려받을 수 있고, `Range` 헤더로 일부 구간만 받을 수 있습니다(HTTP 206). 기간이 지나면 `APICK_VIDEO_RESULT_EXPIRED`(410)입니다.

### 요금

| 등급·해상도 | 초당 포인트 | 5초 예시 |
|---|---|---|
| std | 410P | 2,050P |
| pro | 550P | 2,750P |

접수 시 `duration × 초당 포인트`를 예약 차감합니다. 완료되면 그대로 확정되고, 실패하거나 처리 시간이 초과되면 전액 환불됩니다. 진행 조회와 다운로드는 무료입니다.

### MCP

`kling_jobs_create`로 작업을 접수하고 `kling_jobs_status`로 진행 상황을 조회합니다. 영상 파일은 MCP 응답으로 직접 받지 않고, 진행 조회 응답의 `result_url`로 REST 다운로드합니다. 자세한 내용은 [MCP 연동 가이드](https://apick.app/dev_guide/mcp)와 `/mcp/ai`를 확인하세요.

- **업로드 용량 제한: 100MB** multipart/form-data 요청에 포함된 입력 이미지·참조 영상·참조 오디오의 합계는 최대 100MB입니다. 이미지는 PNG·JPEG·WebP, 영상은 MP4·MOV·WebM, 오디오는 MP3·WAV를 지원하며 모델별 개수·해상도·종횡비 제약은 가이드의 파라미터 표를 따릅니다. 제한을 초과하면 HTTP 413과 `REQUEST_TOO_LARGE` 오류가 반환되며 요금 차감 없음.

### 요청과 응답

#### 1 작업 접수

**POST** `/rest/kling/jobs`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/kling/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=도심 야경 속을 걷는 인물의 뒷모습, 네온 반사' \
  --form-string 'duration=5' \
  --form-string 'tier=std'
```

```json
{
  "data": {
    "job_id": "9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a4f",
    "status": "waiting",
    "model": "kling",
    "mode": "image",
    "version": "3.0",
    "tier": "std",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720P",
    "audio": true,
    "point_per_second": 410,
    "charged_point": 2050,
    "price_source": "live"
  },
  "api": {
    "success": true,
    "cost": 2050
  }
}
```

##### 요청 파라미터 15개 · 필수 1

| 파라미터 | 설명 |
|---|---|
| `prompt` string 필수 | 생성할 영상의 장면·동작·카메라 움직임을 설명합니다. 최대 2,000자이며, 구체적인 피사체와 배경을 적을수록 의도에 가까운 결과가 나옵니다. 최대 길이2000자 예시`도심 야경 속을 걷는 인물의 뒷모습, 네온 반사` |
| `version` string 선택 | 영상 모델 버전. 생략 시 3.0. 등급·해상도·길이·오디오·파일 제약과 요금은 선택 버전별 개발가이드 표를 확인하세요. 가능한 값은 4가지입니다. 4.0 = 4.0 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. 3.0 = 3.0 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. o3 = o3 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. o1 = o1 버전을 선택한 값입니다. 같은 제품이라도 버전별 지원 등급·길이·해상도·오디오·요금이 다르므로 이 문서의 버전 표와 대조하세요. 허용값`4.0` `3.0` `o3` `o1` |
| `mode` string 선택 | 입력 방식 — 'text'(텍스트만) \| 'image'(첫 프레임 이미지 지정) \| 'reference'(참조 이미지·영상으로 주체 지정). 기본 text 가능한 값은 3가지입니다. text = 텍스트 프롬프트만으로 결과를 만드는 값입니다. 이미지 입력 없이 문장 묘사만 사용합니다. image = 이미지 1장을 첫 프레임·기준 이미지로 쓰는 값입니다. 이미지와 프롬프트를 함께 보냅니다. reference = 참조 이미지·영상을 스타일 기준으로 쓰는 값입니다. 여러 장을 보낼 수 있고, 제품별 최대 장수가 다릅니다. 허용값`text` `image` `reference` |
| `tier` string 선택 | 품질·속도 등급. 지원 등급과 생략 시 기본값은 version과 mode에 따라 다릅니다. 가능한 값은 5가지입니다. standard = 표준 품질·속도 등급입니다. 대부분 제품의 기본값이며 품질과 처리 시간의 균형을 맞춘 등급입니다. std = 표준 품질 등급입니다. 표기만 std이며 standard와 같은 뜻으로 쓰는 제품이 많습니다. pro = 상위 품질 등급입니다. 표준보다 화질·디테일이 좋고 처리 시간과 요금이 더 큽니다. turbo = 가장 빠른 생성 등급입니다. 짧은 대기 시간을 우선할 때 쓰며 화질은 표준보다 낮을 수 있습니다. 4k = 4K 해상도 출력을 전제로 한 고화질 등급입니다. 지원 버전이 제한되고 단가가 가장 높습니다. 허용값`standard` `std` `pro` `turbo` `4k` 예시`std` |
| `duration` integer 선택 | 영상 길이(초), 전체 버전 범위 3~30. 허용 값과 기본값은 버전·등급별로 다릅니다. 범위3 ~ 30 예시`5` |
| `aspect_ratio` string 선택 | 출력 영상의 가로:세로 비율입니다. 예: 16:9, 9:16, 1:1. 선택한 버전·등급·모드에서 허용하는 값만 사용할 수 있으며, 다른 값은 접수 전에 거부됩니다. 가능한 값은 4가지입니다. 16:9 = 가로가 긴 와이드 비율입니다. 유튜브·TV처럼 가로 화면에 맞습니다. 9:16 = 세로로 긴 비율입니다. 숏폼·모바일 세로 화면에 맞습니다. 1:1 = 가로·세로가 같은 정사각 비율입니다. 피드·프로필 이미지에 맞습니다. 21:9 = 매우 넓은 시네마 비율입니다. 영화 같은 와이드 화면에 맞습니다. 허용값`16:9` `9:16` `1:1` `21:9` |
| `resolution` string 선택 | 출력 해상도. 전체 버전의 값 목록이며 허용 조합·기본값·요금은 버전별 개발가이드를 따릅니다. 가능한 값은 6가지입니다. 720p = 가로 1280픽셀급의 HD 해상도입니다. 일반적인 웹 재생에 적합합니다. 1080p = 가로 1920픽셀급의 Full HD 해상도입니다. 화질을 우선할 때 사용하며 단가가 더 높습니다. 720P = 가로 1280픽셀급의 HD 해상도입니다. 표기만 대문자이며 720p와 같은 뜻입니다. 1080P-SR = Full HD(1080p) 입력을 초해상도(SR)로 확대한 해상도입니다. 원본보다 선명하지만 단가가 더 높습니다. 1440P-SR = QHD(1440p)급으로 초해상도(SR) 처리한 해상도입니다. Full HD보다 큰 화면에 맞고 단가가 가장 높습니다. 1080P = 가로 1920픽셀급의 Full HD 해상도입니다. 표기만 대문자이며 1080p와 같은 뜻입니다. 허용값`720p` `1080p` `720P` `1080P-SR` `1440P-SR` `1080P` |
| `audio` boolean 선택 | 오디오 생성 여부. 선택 가능한 버전은 기본 true, 무음 전용 버전은 false, 오디오 필수 버전은 true만 허용합니다. true = 오디오가 포함된 영상을 만든 경우, false = 무음 영상인 경우입니다. 제품이 오디오 생성을 지원하지 않으면 항상 false입니다. |
| `negative_prompt` string 선택 | 결과에서 빼고 싶은 요소를 적습니다. 예: text, watermark, blurry. negative_prompt를 지원하지 않는 제품에서는 무시됩니다. 최대 길이1000자 |
| `cfg_scale` number 선택 | 프롬프트를 얼마나 강하게 반영할지 정합니다. 0~1 범위이며, 생략하면 0.5입니다. 값이 높을수록 지시에 가깝지만 과하면 부자연스러울 수 있습니다. 범위0 ~ 1 |
| `idempotency_key` string 선택 | 같은 요청을 다시 보낼 때 중복 접수·과금을 막는 고유 키입니다. 요청 내용이 같으면 같은 키를 유지하고, 내용이 바뀌면 새 키를 만드세요. 최대 길이128자 형식`^[A-Za-z0-9_-]+$` |
| `image` file 조건부 | 분석할 이미지 파일입니다. JPG·PNG·WEBP를 지원하며, 파일 크기·해상도 제한은 요청 표를 확인하세요. |
| `last_image` file 선택 | image 모드에서 마지막 프레임 이미지 1장. multipart/form-data로 전송하며, 파일 경로가 아니라 파일 본문을 첨부합니다. |
| `reference_image` file 조건부 | reference 모드 필수. 주체를 참조할 이미지 1~6장. multipart/form-data로 전송하며, 파일 경로가 아니라 파일 본문을 첨부합니다. |
| `reference_video` file 선택 | reference 모드에서 동작을 참조할 영상 0~4개. MP4·MOV·WebM, 50MB 이하. |

#### 2 상태·목록 조회

**GET** `/rest/kling/jobs/:job_id`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/kling/jobs/${APICK_JOB_ID}" \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "job_id": "9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a4f",
    "model": "kling",
    "version": "3.0",
    "mode": "image",
    "tier": "std",
    "status": "completed",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720P",
    "audio": true,
    "point_per_second": 410,
    "charged_point": 2050,
    "result_available": true,
    "result_expires_at": "2026-10-28T12:00:00.000Z",
    "result_url": "https://apick.app/rest/kling/jobs/9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a4f/result",
    "created_at": "2026-10-21T11:57:00.000Z",
    "completed_at": "2026-10-21T12:00:00.000Z"
  },
  "api": {
    "success": true,
    "cost": 0
  }
}
```

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 3 결과 받기

**GET** `/rest/kling/jobs/:job_id/result`

- Bearer 인증
- 요청 본문 없음
- 파일 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/kling/jobs/${APICK_JOB_ID}/result" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.mp4
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

**파일 직접 응답** · `video/mp4`

정상 응답의 본문을 파일로 저장하세요. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

정상 응답은 파일 본문입니다. 실패 시 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

#### 입력 조건·전송 규칙

**입력 조건 전체 펼쳐 보기**

### 입력 방식부터 고르기

같은 제품이라도 버전에 따라 받을 수 있는 소재가 다릅니다. 여기서 ‘영상 참조’는 기존 영상을 그대로 편집하는 기능이 아니라, 업로드한 영상의 동작과 흐름을 참고해 새 영상을 만드는 기능입니다.

| 원하는 작업 | 선택할 모드와 입력 |
|---|---|
| 텍스트로 영상 생성 | `mode=text` · `prompt`만 입력 |
| 이미지로 영상 생성 | `mode=image` · 첫 프레임 이미지와 텍스트 입력, 지원 버전은 마지막 프레임도 선택 가능 |
| 영상으로 영상 생성 | `mode=reference` · 참조 영상을 받아 새 영상을 만드는 버전만 가능 |
| 여러 소재로 영상 생성 | `mode=reference` · 지원 버전에서 참조 이미지·영상·오디오를 조합해 입력 |

### 버전별 세부 옵션과 요금

`version`은 선택 입력입니다. 생략하면 **3.0**을 사용하며 다른 버전으로 자동 변경하지 않습니다. 아래 표의 모드·등급 조합만 사용할 수 있습니다. 기존 요청 설명은 기본 버전 기준이며 다른 버전은 이 표를 따릅니다.

요금은 접수 시점에 실시간으로 확정됩니다. 표의 금액은 기준 단가이며, 실제 차감 포인트는 접수 응답의 `charged_point`·`point_per_second`로 확인할 수 있습니다.

| 버전 · 모드 · 등급 | 지원 옵션과 초당 포인트 |
|---|---|
| `4.0` · 텍스트→영상 (`text`) · standard | 길이 **3~30초** 기본 5초 해상도·요금 720p **500P/초** 1080p **500P/초** 화면 비율 16:9 · 9:16 · 1:1 · 21:9 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `4.0` · 이미지+텍스트→영상 (`image`) · standard | 길이 **3~30초** 기본 5초 해상도·요금 720p **500P/초** 1080p **500P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 마지막 프레임 선택 가능 추가 옵션 없음 |
| `4.0` · 참조 소재→영상 (`reference`) · standard | 길이 **3~30초** 기본 5초 해상도·요금 720p **500P/초** 1080p **500P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 참조 이미지 1~10개 참조 영상 최대 5개 추가 옵션 없음 |
| `3.0` · 텍스트→영상 (`text`) · std | 길이 **3~15초** 기본 5초 해상도·요금 자동 **410P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 추가 옵션 negative_prompt, cfg_scale |
| `3.0` · 텍스트→영상 (`text`) · pro | 길이 **3~15초** 기본 5초 해상도·요금 자동 **550P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 추가 옵션 negative_prompt, cfg_scale |
| `3.0` · 텍스트→영상 (`text`) · turbo | 길이 **3~15초** 기본 5초 해상도·요금 720p **430P/초** 1080p **430P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `3.0` · 텍스트→영상 (`text`) · 4k | 길이 **3~15초** 기본 5초 해상도·요금 자동 **1,610P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 추가 옵션 negative_prompt, cfg_scale |
| `3.0` · 이미지+텍스트→영상 (`image`) · std | 길이 **3~15초** 기본 5초 해상도·요금 720P **410P/초** 1080P-SR **410P/초** 1440P-SR **410P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 negative_prompt, cfg_scale |
| `3.0` · 이미지+텍스트→영상 (`image`) · pro | 길이 **3~15초** 기본 5초 해상도·요금 1080P **550P/초** 1440P-SR **550P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 negative_prompt, cfg_scale |
| `3.0` · 이미지+텍스트→영상 (`image`) · turbo | 길이 **3~15초** 기본 5초 해상도·요금 720p **430P/초** 1080p **430P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 미지원 (audio=false) 추가 옵션 없음 |
| `3.0` · 이미지+텍스트→영상 (`image`) · 4k | 길이 **3~15초** 기본 5초 해상도·요금 자동 **1,610P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 negative_prompt, cfg_scale |
| `3.0` · 참조 소재→영상 (`reference`) · std | 길이 **3~15초** 기본 5초 해상도·요금 자동 **410P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 참조 이미지 1~6개 참조 영상 최대 4개 추가 옵션 negative_prompt, cfg_scale |
| `3.0` · 참조 소재→영상 (`reference`) · pro | 길이 **3~15초** 기본 5초 해상도·요금 자동 **550P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 참조 이미지 1~6개 참조 영상 최대 4개 추가 옵션 negative_prompt, cfg_scale |
| `o3` · 텍스트→영상 (`text`) · std | 길이 **3~15초** 기본 5초 해상도·요금 자동 **320P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 추가 옵션 없음 |
| `o3` · 텍스트→영상 (`text`) · pro | 길이 **3~15초** 기본 5초 해상도·요금 자동 **430P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 추가 옵션 없음 |
| `o3` · 텍스트→영상 (`text`) · 4k | 길이 **3~15초** 기본 5초 해상도·요금 자동 **1,610P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 추가 옵션 없음 |
| `o3` · 이미지+텍스트→영상 (`image`) · std | 길이 **3~15초** 기본 5초 해상도·요금 자동 **320P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 없음 |
| `o3` · 이미지+텍스트→영상 (`image`) · pro | 길이 **3~15초** 기본 5초 해상도·요금 자동 **430P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 없음 |
| `o3` · 이미지+텍스트→영상 (`image`) · 4k | 길이 **3~15초** 기본 5초 해상도·요금 자동 **1,610P/초** 화면 비율 입력 이미지 기준, 지정값 무시 오디오 선택 가능 (기본 true) 마지막 프레임 선택 가능 추가 옵션 없음 |
| `o3` · 참조 소재→영상 (`reference`) · std | 길이 **3~15초** 기본 5초 해상도·요금 자동 **320P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 참조 이미지 1~7개 추가 옵션 없음 |
| `o3` · 참조 소재→영상 (`reference`) · pro | 길이 **3~15초** 기본 5초 해상도·요금 자동 **430P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 선택 가능 (기본 true) 참조 이미지 1~7개 추가 옵션 없음 |
| `o1` · 텍스트→영상 (`text`) · standard | 길이 **5초 · 10초** 기본 5초 해상도·요금 자동 **430P/초** 화면 비율 16:9 · 9:16 · 1:1 오디오 미지원 (audio=false) 추가 옵션 없음 |

요청 예: `{"version":"3.0","mode":"text","prompt":"바닷가를 달리는 자전거"}`. 생성·상태 응답의 `version`에서 실제 선택 버전을 확인할 수 있습니다. 미지원 버전은 `APICK_VIDEO_VERSION_INVALID`, 미지원 옵션 조합은 해당 옵션 오류로 과금 전에 중단됩니다.

### 요청 — 작업 접수

form-data로 보냅니다. 파일은 같은 요청에 첨부하며, 같은 항목 이름을 반복하면 여러 파일이 됩니다(예: `reference_image` 3번). 표의 범위는 기본 버전 기준이며 다른 버전은 위 버전별 표를 따릅니다. 목록에 없는 옵션·조합은 과금 전에 중단됩니다.

이미지는 PNG·JPEG, 가로·세로 300~8,192px, 종횡비 0.4~2.5, **10MB 이하**입니다(다른 영상 제품보다 한도가 낮습니다).

### 사용 예시

#### 예시 1. 텍스트로 5초 영상

기본 버전 `std` 등급으로 텍스트만 보내 영상을 만듭니다.

- HTTP 202와 `data.job_id`를 받고, `data.charged_point`가 예약 차감됩니다.

#### 예시 2. 이미지로 영상 만들고 해상도 지정

해상도는 `image` 모드에서만 고를 수 있습니다.

- 이미지는 PNG·JPEG, 10MB 이하입니다. 넘으면 `APICK_VIDEO_SOURCE_INVALID`로 접수 전에 거절됩니다.
- `text`·`reference` 모드에서 `resolution`을 보내면 `APICK_VIDEO_OPTION_NOT_SUPPORTED`입니다.

#### 예시 3. 참조 이미지와 동작 영상

주체 이미지(1~6장)와 동작 참고 영상(0~4개)을 함께 첨부합니다.

- 참조 영상은 MP4·MOV·WebM, 50MB 이하입니다.

#### 예시 4. pro 등급 10초, 프롬프트 반영 강도 조절

프롬프트를 더 엄격히 따르게 하려면 `cfg_scale`을 높이고, 빼고 싶은 요소는 `negative_prompt`에 적습니다.

- `data.point_per_second`가 등급에 따라 다릅니다. 실제 예약액은 `data.charged_point`로 확인합니다.

#### 예시 5. 진행 조회

접수한 `job_id`로 진행 상황을 조회합니다.

- `data.status`가 `completed`면 `data.result_url`로 MP4를 내려받고, `failed`면 `data.error.code`를 확인합니다(포인트는 환불됨).
- `waiting`·`processing`이면 5초 뒤 다시 조회합니다. 조회는 무료입니다.

### 응답 — 접수와 진행 조회

접수 응답과 진행 조회 응답은 같은 필드를 씁니다. 진행 조회는 5초 간격을 권장하며, `status`가 `completed`나 `failed`가 되면 멈춥니다. `image` 모드가 아니면 `resolution`은 `null`입니다.

```json
{
  "data": {
    "job_id": "9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a4f",
    "status": "waiting",
    "model": "kling",
    "mode": "image",
    "version": "3.0",
    "tier": "std",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720P",
    "audio": true,
    "point_per_second": 410,
    "charged_point": 2050,
    "price_source": "live"
  },
  "api": { "success": true, "cost": 2050 }
}
```

```json
{
  "data": {
    "job_id": "9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a4f",
    "model": "kling",
    "version": "3.0",
    "mode": "image",
    "tier": "std",
    "status": "completed",
    "duration": 5,
    "aspect_ratio": "16:9",
    "resolution": "720P",
    "audio": true,
    "point_per_second": 410,
    "charged_point": 2050,
    "result_available": true,
    "result_expires_at": "2026-10-28T12:00:00.000Z",
    "result_url": "https://apick.app/rest/kling/jobs/9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a4f/result",
    "created_at": "2026-10-21T11:57:00.000Z",
    "completed_at": "2026-10-21T12:00:00.000Z"
  },
  "api": { "success": true, "cost": 0 }
}
```

```json
{
  "data": {
    "job_id": "9c8b7a6f5e4d3c2b1a0f9e8d7c6b5a4f",
    "status": "failed",
    "result_available": false,
    "result_expires_at": null,
    "error": { "code": "APICK_VIDEO_GENERATION_FAILED", "message": "영상 생성에 실패했습니다. 포인트는 환불되었습니다." }
  },
  "api": { "success": true, "cost": 0 }
}
```

| 필드 | 타입 | 설명 |
|---|---|---|
| data.job_id | String | 작업 ID. 진행 조회·다운로드 경로에 넣습니다. |
| data.status | String | `waiting`(대기)·`processing`(제작 중)·`completed`(완료)·`failed`(실패, 환불됨) |
| data.version | String | 실제로 쓴 버전 |
| data.point_per_second | Number | 적용된 초당 포인트 |
| data.charged_point | Number | 접수 때 예약 차감한 전체 포인트(`duration` × 초당 포인트) |
| data.result_available | Boolean | `true`면 지금 내려받을 수 있습니다. |
| data.result_url | String | 완료 후 다운로드 주소. 인증 헤더를 붙여 요청합니다. |
| data.result_expires_at | String/null | 다운로드 만료 시각(완료 후 7일) |
| data.error.code | String | 실패 시 오류 코드. 사유는 `data.error.message` |
| data.idempotent_replay | Boolean | 같은 `idempotency_key`로 이미 접수된 작업을 돌려준 경우 `true`(이때 `api.cost`는 0) |

### 오류 코드

#### 이 API의 오류 코드 31개

| 코드 | HTTP | 의미·조치 |
|---|---|---|
| `APICK_VIDEO_AUTH_FAILED` | 401 | 인증에 실패했습니다. |
| `APICK_VIDEO_ACCESS_DISABLED` | 403 | API 이용이 제한된 계정입니다. |
| `APICK_VIDEO_PAYMENT_REQUIRED` | 403 | 최소 1회 결제 후 이용할 수 있습니다. |
| `APICK_VIDEO_POINTS_INSUFFICIENT` | 402 | 사용 가능한 포인트가 부족합니다. |
| `APICK_VIDEO_INVALID_REQUEST` | 400 | 요청 내용을 확인해 주세요. |
| `APICK_VIDEO_PROMPT_REQUIRED` | 400 | prompt를 입력해 주세요. |
| `APICK_VIDEO_PROMPT_TOO_LONG` | 400 | prompt는 최대 2,000자입니다. |
| `APICK_VIDEO_MODE_INVALID` | 400 | mode는 text, image, reference 중 하나여야 합니다. |
| `APICK_VIDEO_MODE_NOT_SUPPORTED` | 400 | 이 모델에서는 지원하지 않는 mode입니다. |
| `APICK_VIDEO_DURATION_INVALID` | 400 | duration 값이 허용 범위를 벗어났습니다. |
| `APICK_VIDEO_ASPECT_RATIO_INVALID` | 400 | aspect_ratio 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_RESOLUTION_INVALID` | 400 | resolution 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_TIER_INVALID` | 400 | tier 값이 허용 목록에 없습니다. |
| `APICK_VIDEO_VERSION_INVALID` | 400 | 지원하지 않는 영상 모델 버전입니다. |
| `APICK_VIDEO_OPTION_NOT_SUPPORTED` | 400 | 이 모델·mode에서는 지원하지 않는 옵션입니다. |
| `APICK_VIDEO_SOURCE_REQUIRED` | 400 | 이 mode에는 입력 파일이 필요합니다. |
| `APICK_VIDEO_SOURCE_TOO_MANY` | 400 | 입력 파일 개수가 허용 범위를 초과했습니다. |
| `APICK_VIDEO_SOURCE_INVALID` | 400 | 입력 파일 형식이나 크기를 확인해 주세요. |
| `APICK_VIDEO_IDEMPOTENCY_CONFLICT` | 409 | 같은 idempotency_key에 다른 요청을 사용할 수 없습니다. |
| `APICK_VIDEO_TOO_MANY_ACTIVE_JOBS` | 429 | 동시에 진행할 수 있는 작업 수를 초과했습니다. |
| `APICK_VIDEO_CONTENT_REJECTED` | 422 | 요청한 영상을 생성할 수 없습니다. 프롬프트나 입력 파일을 확인해 주세요. |
| `APICK_VIDEO_RATE_LIMITED` | 429 | 현재 요청이 많습니다. 잠시 후 다시 시도해 주세요. |
| `APICK_VIDEO_TEMPORARILY_UNAVAILABLE` | 503 | 현재 영상 서비스를 이용할 수 없습니다. 잠시 후 다시 시도해 주세요. |
| `APICK_VIDEO_TIMEOUT` | 408 | 처리 시간이 초과됐습니다. 포인트는 환불되었습니다. |
| `APICK_VIDEO_GENERATION_FAILED` | 500 | 영상 생성에 실패했습니다. 포인트는 환불되었습니다. |
| `APICK_VIDEO_JOB_NOT_FOUND` | 404 | 작업을 찾을 수 없습니다. |
| `APICK_VIDEO_JOB_CONFLICT` | 409 | 현재 작업 상태에서는 요청을 처리할 수 없습니다. |
| `APICK_VIDEO_RESULT_EXPIRED` | 410 | 결과 보관 기간이 만료되었습니다. |
| `APICK_VIDEO_RESULT_INVALID` | 502 | 생성 결과를 확인할 수 없습니다. |
| `APICK_VIDEO_BILLING_FAILED` | 424 | 결제 원장을 완료하지 못했습니다. |
| `APICK_VIDEO_INTERNAL_ERROR` | 500 | 영상 서비스 내부 오류가 발생했습니다. |

### 오류 대처

| 코드 | 대처 |
|---|---|
| `APICK_VIDEO_SOURCE_INVALID` | 이미지가 PNG·JPEG, 10MB 이하, 300~8,192px, 종횡비 0.4~2.5인지 확인하세요. |
| `APICK_VIDEO_OPTION_NOT_SUPPORTED` | `image` 모드가 아닌데 `resolution`을 보냈거나, 선택한 버전·모드의 옵션 목록을 확인해 주세요. |
| `APICK_VIDEO_CONTENT_REJECTED` | 프롬프트·입력 파일·생성된 오디오가 정책(저작권·안전) 검수에서 거부됐습니다. 예약 포인트는 환불됩니다. 표현을 바꾸거나, 오디오 때문이라면 `audio=false`로 다시 접수하세요(지원 버전). |
| `APICK_VIDEO_TOO_MANY_ACTIVE_JOBS` | 동시에 진행할 수 있는 작업 수를 넘었습니다. 진행 중인 작업이 끝난 뒤 접수하세요. |
| `APICK_VIDEO_IDEMPOTENCY_CONFLICT` | 같은 `idempotency_key`로 다른 내용을 보냈습니다. 새 작업에는 새 키를 쓰세요. |
| `APICK_VIDEO_TIMEOUT` · `APICK_VIDEO_GENERATION_FAILED` | 포인트는 환불됐습니다. 같은 내용으로 다시 접수할 수 있으며, 새 접수는 다시 예약 차감됩니다. |
| `APICK_VIDEO_RATE_LIMITED` · `APICK_VIDEO_TEMPORARILY_UNAVAILABLE` | 접수가 멈췄습니다. `Retry-After` 헤더가 있으면 그 시간 뒤에 다시 보내세요. |

### 요금·이용 조건

초당 std 410P·pro 550P

### 관련 API

- [에이픽 이미지 AI](https://apick.app/dev_guide/ai_image_generation)
- [Seedance 영상 생성 AI](https://apick.app/dev_guide/seedancejobs)
- [Veo 영상 생성 AI](https://apick.app/dev_guide/veojobs)
- [동영상 미리보기 이미지 추출](https://apick.app/dev_guide/extract_video_thumbnail)
- [동영상 MP3 추출](https://apick.app/dev_guide/video_to_mp3)

---

<a id="tts"></a>

## 한국어 AI 내레이션 TTS API

![한국어 AI 내레이션 TTS API 엔드포인트·요금·요청 파라미터 정리](../images/api/tts.png)

> 공식 페이지: https://apick.app/dev_guide/tts · 분류: 기타 공통

한국어 대본을 보내면 음성(MP3)과 발화 시각이 맞춰진 ASS 자막을 함께 만들어 줍니다. 작업을 접수한 뒤 상태를 확인하고, 완료되면 두 파일을 내려받는 방식입니다.

**POST** `https://apick.app/rest/tts/jobs`

- 인증 Bearer 키 · 요청 형식 form-data / GET · 응답 JSON · 파일 · 경로 11개 · 요금 사용량 기준(작업당 기본요금 5P) + 정규화 스킬 요금

### 알아둘 점

**기능·제공 범위 전체 펼쳐 보기**

### 이용 전 확인

| 항목 | 조건 |
|---|---|
| 흐름 | ① `POST /rest/tts/jobs`로 접수 → ② `GET /rest/tts/jobs/{job_id}`를 2~5초 간격으로 조회 → ③ `completed`가 되면 `/result`(MP3)와 `/subtitles`(ASS)를 각각 내려받기 |
| 엔진 | 두 가지 음성 엔진 중 하나를 고릅니다. `/rest/tts/jobs`와 `/rest/tts/gemini/jobs`는 Gemini 음성(기본 목소리 `Kore`), `/rest/tts/openai/jobs`는 ChatGPT 음성(기본 목소리 `alloy`)입니다. 조회·다운로드 API와 결과 파일 규격은 같습니다. |
| 대본 길이 | 모든 `text`의 글자 수 합계(공백·문장부호·줄바꿈 포함)가 정규화 사용 시 2,000자, 정규화 끔(`normalize_text: false`) 시 8,000자 이하. 발화는 최대 100개 |
| 언어 | 한국어 |
| 결과 규격 | MP3 24kHz·모노·48kbps, ASS 자막(입력한 원문 표기를 실제 음성 시각에 맞춰 표시) |
| 보관 | 완료 후 24시간. MP3와 ASS는 각각 한 번만 내려받을 수 있습니다. 내려받다 끊긴 경우는 다시 시도할 수 있습니다. |

### 지원 API 요약

| Method | API entry point | 기능 | 성공 결과 |
|---|---|---|---|
| POST | /rest/tts/jobs | 음성 작업 접수(Gemini) | HTTP 202와 `job_id` |
| POST | /rest/tts/gemini/jobs | 음성 작업 접수(Gemini, 위와 같음) | HTTP 202와 `job_id` |
| POST | /rest/tts/openai/jobs | 음성 작업 접수(ChatGPT) | HTTP 202와 `job_id` |
| GET | /rest/tts/jobs/{job_id} | 작업 상태 조회 | HTTP 200과 현재 상태 |
| POST | /rest/tts/jobs/{job_id}/cancel | `waiting`·`processing` 작업 취소 요청 | HTTP 200과 현재 상태, 정산 후 `cancelled` |
| GET | /rest/tts/jobs/{job_id}/result | MP3 음성 다운로드 | `audio/mpeg` 파일 `<job_id>.mp3` |
| GET | /rest/tts/jobs/{job_id}/subtitles | ASS 자막 다운로드 | `text/plain; charset=utf-8` 파일 `<job_id>.ass` |
| GET | /rest/tts/gemini/voices | Gemini 목소리 목록(무료) | `voices`, 확인 시각 `checked_at`, 전체 목록 여부 `complete` |
| GET | /rest/tts/openai/voices | ChatGPT 목소리 목록(무료) | 목소리 ID와 음색 특성 |
| GET | /rest/tts/options | 엔진별 표현 옵션 범위(무료) | `engines.gemini`·`engines.openai` |
| POST | /rest/tts/quote | 예상 요금 조회(무료, 제작하지 않음) | 합성·정규화 예상 금액과 최대 예약금 |

목소리: Gemini는 Kore, Puck, Charon, Zephyr 등 기본 30종과 확장 목소리가 있으며 현재 ID·성별·음색은 목소리 목록 API에서 확인하세요. ChatGPT는 alloy, ash, ballad, coral, echo, fable, onyx, nova, sage, shimmer, verse입니다. 예상 요금 조회는 접수와 같은 입력에 `engine`(`gemini` 또는 `openai`, 기본 `gemini`)을 더해 보냅니다.

### 요금

합성 요금은 선택한 엔진의 실제 사용량으로 정산합니다(작업당 기본요금 5P). 기본으로 켜진 정규화 요금은 별도 합산되며, 발화를 나눠도 정규화 기본요금은 한 번만 부과됩니다. 정확한 예상 금액은 `POST /rest/tts/quote`로 확인하세요.

접수 때 최대 금액을 예약하고 완료 후 실제 사용량으로 정산합니다. 정규화가 실패하거나 서비스 측 원인으로 음성을 만들지 못해 `failed`로 끝나면 정규화 요금까지 전액 환불합니다. 발화를 일부만 만들고 실패한 작업도 결과를 받을 수 없으므로 과금하지 않습니다. 음성은 만들었지만 자막만 만들지 못하면 작업은 `completed`로 끝나고 MP3만 제공되며(`subtitles_failed: true`), 자막에는 별도 요금이 없어 음성 합성과 정규화 요금만 정산됩니다. 연결을 끊어도 제작과 정상 과금은 계속되며, 멈추려면 취소 API를 호출하세요. 취소하면 이미 처리한 분량만 정산하고 나머지 예약금은 풀립니다.

### 대본 작성 가이드

#### 1. 문장부호로 쉼과 억양 정하기

마침표·물음표·느낌표·말줄임표·쉼표가 억양과 짧은 쉼에 반영됩니다. 쉬어 읽을 곳에는 쉼표를 직접 넣으세요.

```bash
--form-string 'text=하지만… 기록은 그 사실을 분명히 말하고 있었습니다. 정말 아무도 몰랐던 걸까요?'
```

#### 2. 숫자·날짜·단위

`normalize_text: true`(기본)이면 숫자·날짜·단위를 문맥에 맞게 읽습니다. 끄면 입력한 표기 그대로 읽으므로 읽는 법을 한글로 풀어 쓰세요.

```bash
--form-string 'text=2003년 7월 14일, 오전 2시 30분에 신고가 접수됐습니다.'
```

#### 3. 발화 나누기와 글자 수

문장마다 다른 목소리를 쓰려면 `utterances`로 나눕니다. 글자 수 한도는 발화 하나가 아니라 모든 `text`의 합계에 적용되며, 키 이름과 옵션 값은 세지 않습니다.

```bash
--form-string 'voice_id=Kore' \
--form-string 'utterances[0][text]=그날 밤, 마을에는 이상할 만큼 고요한 정적이 내려앉았습니다.' \
--form-string 'utterances[1][voice_id]=Charon' \
--form-string 'utterances[1][text]=하지만 한 집의 불빛만은 꺼지지 않았습니다.'
```

#### 4. 감정·톤·속도·음높이

감정과 용도는 이름으로, 속도·음높이·음량은 숫자로 지정합니다. 값을 생략하면 기본 낭독입니다.

```bash
--form-string 'voice_id=Kore' \
--form-string 'style=문장 끝을 부드럽게 마무리' \
--form-string 'emotion=empathetic' \
--form-string 'tone=audiobook' \
--form-string 'accent=standard' \
--form-string 'pace=0.9' \
--form-string 'pitch=-1' \
--form-string 'volume_gain_db=1.5' \
--form-string 'text=오늘은 천천히, 다정하게 읽어 드립니다.'
```

발화마다 다른 감정·속도·스타일을 주려면 form-data 본문으로 보냅니다. 발화 값이 없으면 화자 설정, 그다음 최상위 값을 씁니다.

```
// Content-Type: application/json 본문
{
  "voice_id": "Kore",
  "utterances": [
    { "text": "먼저 결론부터 말씀드립니다.", "emotion": "confident", "tone": "news", "pace": 1.05 },
    { "text": "그리고 마지막으로 한 가지 더.", "emotion": "calm", "pace": 0.92, "style": "조금 더 천천히" }
  ]
}
```

#### 5. 여러 화자의 대화

`speakers`에 화자 이름과 목소리·옵션을 적고, 발화의 `speaker`로 연결합니다. `multi_speaker: true`이면 화자가 2명 이상이어야 하고, Gemini 엔진에서는 화자 2명까지이며 모든 발화에 `speaker`가 있어야 합니다. 화자 이름은 80자 이하입니다.

```
// Content-Type: application/json 본문
{
  "multi_speaker": true,
  "speakers": {
    "진행자": { "voice_id": "Kore", "emotion": "friendly", "tone": "conversation" },
    "게스트": { "voice_id": "Charon", "emotion": "confident", "pace": 0.95 }
  },
  "utterances": [
    { "speaker": "진행자", "text": "오늘 이야기 나눠 볼까요?" },
    { "speaker": "게스트", "text": "네, 좋습니다." }
  ]
}
```

### 요청과 응답

#### 1 작업 접수

**POST** `/rest/tts/jobs`

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/tts/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'voice_id=Kore' \
  --form-string 'style=따뜻하고 또렷하게' \
  --form-string 'text=오늘 기온은 5℃입니다.' \
  --form-string 'normalize_text=true'
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 15개

| 파라미터 | 설명 |
|---|---|
| `text` string 조건부 | 합성할 한국어 본문. text와 utterances 중 하나만 사용합니다. 정규화(normalize_text)를 쓰면 1~2,000자, 끄면 8,000자까지입니다(공백·줄바꿈 포함). 예시`오늘 기온은 5℃입니다.` |
| `voice_id` string 선택 | 사용할 목소리의 ID입니다. 목소리 목록에서 고른 값을 넣으며, 생략하면 엔진 기본 목소리로 합성됩니다. 목소리별로 억양·속도·성별이 다릅니다. 예시`Kore` |
| `style` string 선택 | 자유 서술 낭독 스타일 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 최대 길이1000자 예시`따뜻하고 또렷하게` |
| `emotion` string 선택 | 감정 표현. 생략 시 기본 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 12가지입니다. neutral = 감정을 넣지 않은 담담한 표현입니다. 안내·낭독의 기본값으로 쓰기 좋습니다. calm = 차분하고 낮은 감정입니다. 안정감이 필요한 안내에 적합합니다. cheerful = 밝고 경쾌한 감정입니다. 광고·환영 문구에 적합합니다. excited = 들뜨고 활기찬 감정입니다. 이벤트·강조 문장에 적합합니다. sad = 슬프고 가라앉은 감정입니다. 서사·추모 문구에 적합합니다. serious = 진지하고 단호한 감정입니다. 공지·경고 문구에 적합합니다. friendly = 친근하고 부드러운 감정입니다. 고객 응대에 적합합니다. empathetic = 공감하고 위로하는 감정입니다. 상담·안내에 적합합니다. confident = 확신에 찬 감정입니다. 발표·제안에 적합합니다. gentle = 조용하고 온화한 감정입니다. 수면·명상 콘텐츠에 적합합니다. whisper = 속삭이듯 작은 목소리입니다. ASMR·몰입형 콘텐츠에 적합합니다. narration = 낭독·해설에 맞춘 톤입니다. 문장 사이 쉼이 자연스럽습니다. 허용값`neutral` `calm` `cheerful` `excited` `sad` `serious` `friendly` `empathetic` `confident` `gentle` `whisper` `narration` |
| `tone` string 선택 | 용도·톤. 생략 시 기본 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 9가지입니다. narration = 낭독·해설에 맞춘 톤입니다. 문장 사이 쉼이 자연스럽습니다. news = 뉴스 앵커처럼 또렷하고 일정한 톤입니다. audiobook = 오디오북 낭독 톤입니다. 긴 문장을 안정적으로 읽습니다. documentary = 다큐멘터리 해설 톤입니다. 차분하고 설명적입니다. ad = 광고 카피에 맞춘 톤입니다. 짧고 리듬감 있게 읽습니다. conversation = 대화하듯 자연스러운 톤입니다. announcement = 안내 방송 톤입니다. 또렷하고 전달력이 좋습니다. tutorial = 설명·강의 톤입니다. 단계 설명에 적합합니다. storytelling = 이야기 들려주는 톤입니다. 감정 변화를 살립니다. 허용값`narration` `news` `audiobook` `documentary` `ad` `conversation` `announcement` `tutorial` `storytelling` |
| `accent` string 선택 | 억양. 생략 시 표준어 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 5가지입니다. standard = 지역색이 없는 표준어 억양입니다. seoul = 서울·수도권 억양입니다. gyeongsang = 경상도 억양입니다. jeolla = 전라도 억양입니다. chungcheong = 충청도 억양입니다. 허용값`standard` `seoul` `gyeongsang` `jeolla` `chungcheong` |
| `pace` number 선택 | 말 속도 배율 0.5~2.0. 1이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `pitch` number 선택 | 음높이 -12~12 반음. 0이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `volume_gain_db` number 선택 | 음량 보정 -12~12 dB. 0이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `normalize_text` boolean 선택 | 기본 true true/false로 보내며, 생략하면 서버 기본값이 적용됩니다. true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. 예시`true` |
| `multi_speaker` boolean 선택 | 멀티화자. Gemini는 화자 2명까지 한 호출, ChatGPT는 발화별 목소리 대화 true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `speakers` object 선택 | 화자 이름 → {voice_id, style, emotion, tone, accent, pace, pitch, volume_gain_db} |
| `utterances` array 조건부 | 합성할 발화(문단) 목록입니다. 각 항목은 text·speaker·speed 등을 가지며, 전체 글자 수 제한을 함께 확인하세요. |
| `utterances[0][text]` string 조건부 | 발화 본문. text와 utterances 중 하나만 사용합니다. 최대 100개 발화입니다. 본문 합계는 정규화(normalize_text)를 쓰면 2,000자, 끄면 8,000자까지입니다. |
| `utterances[0][voice_id]` string 선택 | 이 발화에만 쓸 목소리 ID입니다. 생략하면 화자 설정, 그다음 최상위 voice_id를 씁니다. |

#### 2 작업 접수

**POST** `/rest/tts/gemini/jobs`

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/tts/gemini/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 15개

| 파라미터 | 설명 |
|---|---|
| `text` string 조건부 | 합성할 한국어 본문. text와 utterances 중 하나만 사용합니다. 정규화(normalize_text)를 쓰면 1~2,000자, 끄면 8,000자까지입니다(공백·줄바꿈 포함). |
| `voice_id` string 선택 | 사용할 목소리의 ID입니다. 목소리 목록에서 고른 값을 넣으며, 생략하면 엔진 기본 목소리로 합성됩니다. 목소리별로 억양·속도·성별이 다릅니다. |
| `style` string 선택 | 자유 서술 낭독 스타일 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 최대 길이1000자 |
| `emotion` string 선택 | 감정 표현. 생략 시 기본 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 12가지입니다. neutral = 감정을 넣지 않은 담담한 표현입니다. 안내·낭독의 기본값으로 쓰기 좋습니다. calm = 차분하고 낮은 감정입니다. 안정감이 필요한 안내에 적합합니다. cheerful = 밝고 경쾌한 감정입니다. 광고·환영 문구에 적합합니다. excited = 들뜨고 활기찬 감정입니다. 이벤트·강조 문장에 적합합니다. sad = 슬프고 가라앉은 감정입니다. 서사·추모 문구에 적합합니다. serious = 진지하고 단호한 감정입니다. 공지·경고 문구에 적합합니다. friendly = 친근하고 부드러운 감정입니다. 고객 응대에 적합합니다. empathetic = 공감하고 위로하는 감정입니다. 상담·안내에 적합합니다. confident = 확신에 찬 감정입니다. 발표·제안에 적합합니다. gentle = 조용하고 온화한 감정입니다. 수면·명상 콘텐츠에 적합합니다. whisper = 속삭이듯 작은 목소리입니다. ASMR·몰입형 콘텐츠에 적합합니다. narration = 낭독·해설에 맞춘 톤입니다. 문장 사이 쉼이 자연스럽습니다. 허용값`neutral` `calm` `cheerful` `excited` `sad` `serious` `friendly` `empathetic` `confident` `gentle` `whisper` `narration` |
| `tone` string 선택 | 용도·톤. 생략 시 기본 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 9가지입니다. narration = 낭독·해설에 맞춘 톤입니다. 문장 사이 쉼이 자연스럽습니다. news = 뉴스 앵커처럼 또렷하고 일정한 톤입니다. audiobook = 오디오북 낭독 톤입니다. 긴 문장을 안정적으로 읽습니다. documentary = 다큐멘터리 해설 톤입니다. 차분하고 설명적입니다. ad = 광고 카피에 맞춘 톤입니다. 짧고 리듬감 있게 읽습니다. conversation = 대화하듯 자연스러운 톤입니다. announcement = 안내 방송 톤입니다. 또렷하고 전달력이 좋습니다. tutorial = 설명·강의 톤입니다. 단계 설명에 적합합니다. storytelling = 이야기 들려주는 톤입니다. 감정 변화를 살립니다. 허용값`narration` `news` `audiobook` `documentary` `ad` `conversation` `announcement` `tutorial` `storytelling` |
| `accent` string 선택 | 억양. 생략 시 표준어 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 5가지입니다. standard = 지역색이 없는 표준어 억양입니다. seoul = 서울·수도권 억양입니다. gyeongsang = 경상도 억양입니다. jeolla = 전라도 억양입니다. chungcheong = 충청도 억양입니다. 허용값`standard` `seoul` `gyeongsang` `jeolla` `chungcheong` |
| `pace` number 선택 | 말 속도 배율 0.5~2.0. 1이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `pitch` number 선택 | 음높이 -12~12 반음. 0이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `volume_gain_db` number 선택 | 음량 보정 -12~12 dB. 0이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `normalize_text` boolean 선택 | 기본 true true/false로 보내며, 생략하면 서버 기본값이 적용됩니다. true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `multi_speaker` boolean 선택 | 멀티화자. Gemini는 화자 2명까지 한 호출, ChatGPT는 발화별 목소리 대화 true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `speakers` object 선택 | 화자 이름 → {voice_id, style, emotion, tone, accent, pace, pitch, volume_gain_db} |
| `utterances` array 조건부 | 합성할 발화(문단) 목록입니다. 각 항목은 text·speaker·speed 등을 가지며, 전체 글자 수 제한을 함께 확인하세요. |
| `utterances[0][text]` string 조건부 | 발화 본문. text와 utterances 중 하나만 사용합니다. 최대 100개 발화입니다. 본문 합계는 정규화(normalize_text)를 쓰면 2,000자, 끄면 8,000자까지입니다. |
| `utterances[0][voice_id]` string 선택 | 이 발화에만 쓸 목소리 ID입니다. 생략하면 화자 설정, 그다음 최상위 voice_id를 씁니다. |

#### 3 작업 접수

**POST** `/rest/tts/openai/jobs`

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/tts/openai/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 15개

| 파라미터 | 설명 |
|---|---|
| `text` string 조건부 | 합성할 한국어 본문. text와 utterances 중 하나만 사용합니다. 정규화(normalize_text)를 쓰면 1~2,000자, 끄면 8,000자까지입니다(공백·줄바꿈 포함). |
| `voice_id` string 선택 | 사용할 목소리의 ID입니다. 목소리 목록에서 고른 값을 넣으며, 생략하면 엔진 기본 목소리로 합성됩니다. 목소리별로 억양·속도·성별이 다릅니다. |
| `style` string 선택 | 자유 서술 낭독 스타일 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 최대 길이1000자 |
| `emotion` string 선택 | 감정 표현. 생략 시 기본 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 12가지입니다. neutral = 감정을 넣지 않은 담담한 표현입니다. 안내·낭독의 기본값으로 쓰기 좋습니다. calm = 차분하고 낮은 감정입니다. 안정감이 필요한 안내에 적합합니다. cheerful = 밝고 경쾌한 감정입니다. 광고·환영 문구에 적합합니다. excited = 들뜨고 활기찬 감정입니다. 이벤트·강조 문장에 적합합니다. sad = 슬프고 가라앉은 감정입니다. 서사·추모 문구에 적합합니다. serious = 진지하고 단호한 감정입니다. 공지·경고 문구에 적합합니다. friendly = 친근하고 부드러운 감정입니다. 고객 응대에 적합합니다. empathetic = 공감하고 위로하는 감정입니다. 상담·안내에 적합합니다. confident = 확신에 찬 감정입니다. 발표·제안에 적합합니다. gentle = 조용하고 온화한 감정입니다. 수면·명상 콘텐츠에 적합합니다. whisper = 속삭이듯 작은 목소리입니다. ASMR·몰입형 콘텐츠에 적합합니다. narration = 낭독·해설에 맞춘 톤입니다. 문장 사이 쉼이 자연스럽습니다. 허용값`neutral` `calm` `cheerful` `excited` `sad` `serious` `friendly` `empathetic` `confident` `gentle` `whisper` `narration` |
| `tone` string 선택 | 용도·톤. 생략 시 기본 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 9가지입니다. narration = 낭독·해설에 맞춘 톤입니다. 문장 사이 쉼이 자연스럽습니다. news = 뉴스 앵커처럼 또렷하고 일정한 톤입니다. audiobook = 오디오북 낭독 톤입니다. 긴 문장을 안정적으로 읽습니다. documentary = 다큐멘터리 해설 톤입니다. 차분하고 설명적입니다. ad = 광고 카피에 맞춘 톤입니다. 짧고 리듬감 있게 읽습니다. conversation = 대화하듯 자연스러운 톤입니다. announcement = 안내 방송 톤입니다. 또렷하고 전달력이 좋습니다. tutorial = 설명·강의 톤입니다. 단계 설명에 적합합니다. storytelling = 이야기 들려주는 톤입니다. 감정 변화를 살립니다. 허용값`narration` `news` `audiobook` `documentary` `ad` `conversation` `announcement` `tutorial` `storytelling` |
| `accent` string 선택 | 억양. 생략 시 표준어 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 5가지입니다. standard = 지역색이 없는 표준어 억양입니다. seoul = 서울·수도권 억양입니다. gyeongsang = 경상도 억양입니다. jeolla = 전라도 억양입니다. chungcheong = 충청도 억양입니다. 허용값`standard` `seoul` `gyeongsang` `jeolla` `chungcheong` |
| `pace` number 선택 | 말 속도 배율 0.5~2.0. 1이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `pitch` number 선택 | 음높이 -12~12 반음. 0이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `volume_gain_db` number 선택 | 음량 보정 -12~12 dB. 0이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `normalize_text` boolean 선택 | 기본 true true/false로 보내며, 생략하면 서버 기본값이 적용됩니다. true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `multi_speaker` boolean 선택 | 멀티화자. Gemini는 화자 2명까지 한 호출, ChatGPT는 발화별 목소리 대화 true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `speakers` object 선택 | 화자 이름 → {voice_id, style, emotion, tone, accent, pace, pitch, volume_gain_db} |
| `utterances` array 조건부 | 합성할 발화(문단) 목록입니다. 각 항목은 text·speaker·speed 등을 가지며, 전체 글자 수 제한을 함께 확인하세요. |
| `utterances[0][text]` string 조건부 | 발화 본문. text와 utterances 중 하나만 사용합니다. 최대 100개 발화입니다. 본문 합계는 정규화(normalize_text)를 쓰면 2,000자, 끄면 8,000자까지입니다. |
| `utterances[0][voice_id]` string 선택 | 이 발화에만 쓸 목소리 ID입니다. 생략하면 화자 설정, 그다음 최상위 voice_id를 씁니다. |

#### 4 상태·목록 조회

**GET** `/rest/tts/jobs/:job_id`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/tts/jobs/${APICK_JOB_ID}" \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 5 작업 취소

**POST** `/rest/tts/jobs/:job_id/cancel`

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST "https://apick.app/rest/tts/jobs/${APICK_JOB_ID}/cancel" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 6 결과 받기

**GET** `/rest/tts/jobs/:job_id/result`

- Bearer 인증
- 요청 본문 없음
- 파일 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/tts/jobs/${APICK_JOB_ID}/result" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.mp3
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

**파일 직접 응답** · `audio/mpeg`

정상 응답의 본문을 파일로 저장하세요. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

정상 응답은 파일 본문입니다. 실패 시 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

#### 7 결과 받기

**GET** `/rest/tts/jobs/:job_id/subtitles`

- Bearer 인증
- 요청 본문 없음
- 파일 응답

경로의 `job_id`는 앞 단계에서 받은 값으로 바꾸세요. 예제는 `APICK_JOB_ID` 환경변수에서 읽습니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/tts/jobs/${APICK_JOB_ID}/subtitles" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.bin
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

**파일 직접 응답** · `text/plain`

정상 응답의 본문을 파일로 저장하세요. 실패하면 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

정상 응답은 파일 본문입니다. 실패 시 JSON 오류가 올 수 있으므로 HTTP 상태와 Content-Type을 먼저 확인하세요.

#### 8 상태·목록 조회

**GET** `/rest/tts/gemini/voices`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

```bash
curl --fail-with-body --request GET 'https://apick.app/rest/tts/gemini/voices' \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 9 상태·목록 조회

**GET** `/rest/tts/openai/voices`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

```bash
curl --fail-with-body --request GET 'https://apick.app/rest/tts/openai/voices' \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 10 상태·목록 조회

**GET** `/rest/tts/options`

- Bearer 인증
- 요청 본문 없음
- JSON 응답

```bash
curl --fail-with-body --request GET 'https://apick.app/rest/tts/options' \
  --header "Authorization: Bearer $APICK_API_KEY"
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 없음

추가 폼 항목이 없습니다. 인증 헤더만 보내면 됩니다.

#### 11 API 요청

**POST** `/rest/tts/quote`

```bash
printf '%s\r\n' '--apick-empty--' | curl --fail-with-body --request POST 'https://apick.app/rest/tts/quote' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header 'Content-Type: multipart/form-data; boundary=apick-empty' \
  --data-binary @-
```

```json
{
  "data": {
    "error": "목소리·문자 수·발화 구조·입력 크기를 확인하세요.",
    "success": 0
  },
  "api": {
    "success": false,
    "cost": 0,
    "ms": 3
  }
}
```

실제 호출 없이 응답 형식만 보여 주는 예시입니다. 업무 실패는 과금되지 않습니다.

##### 요청 파라미터 15개

| 파라미터 | 설명 |
|---|---|
| `text` string 조건부 | 합성할 한국어 본문. text와 utterances 중 하나만 사용합니다. 정규화(normalize_text)를 쓰면 1~2,000자, 끄면 8,000자까지입니다(공백·줄바꿈 포함). |
| `voice_id` string 선택 | 사용할 목소리의 ID입니다. 목소리 목록에서 고른 값을 넣으며, 생략하면 엔진 기본 목소리로 합성됩니다. 목소리별로 억양·속도·성별이 다릅니다. |
| `style` string 선택 | 자유 서술 낭독 스타일 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 최대 길이1000자 |
| `emotion` string 선택 | 감정 표현. 생략 시 기본 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 12가지입니다. neutral = 감정을 넣지 않은 담담한 표현입니다. 안내·낭독의 기본값으로 쓰기 좋습니다. calm = 차분하고 낮은 감정입니다. 안정감이 필요한 안내에 적합합니다. cheerful = 밝고 경쾌한 감정입니다. 광고·환영 문구에 적합합니다. excited = 들뜨고 활기찬 감정입니다. 이벤트·강조 문장에 적합합니다. sad = 슬프고 가라앉은 감정입니다. 서사·추모 문구에 적합합니다. serious = 진지하고 단호한 감정입니다. 공지·경고 문구에 적합합니다. friendly = 친근하고 부드러운 감정입니다. 고객 응대에 적합합니다. empathetic = 공감하고 위로하는 감정입니다. 상담·안내에 적합합니다. confident = 확신에 찬 감정입니다. 발표·제안에 적합합니다. gentle = 조용하고 온화한 감정입니다. 수면·명상 콘텐츠에 적합합니다. whisper = 속삭이듯 작은 목소리입니다. ASMR·몰입형 콘텐츠에 적합합니다. narration = 낭독·해설에 맞춘 톤입니다. 문장 사이 쉼이 자연스럽습니다. 허용값`neutral` `calm` `cheerful` `excited` `sad` `serious` `friendly` `empathetic` `confident` `gentle` `whisper` `narration` |
| `tone` string 선택 | 용도·톤. 생략 시 기본 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 9가지입니다. narration = 낭독·해설에 맞춘 톤입니다. 문장 사이 쉼이 자연스럽습니다. news = 뉴스 앵커처럼 또렷하고 일정한 톤입니다. audiobook = 오디오북 낭독 톤입니다. 긴 문장을 안정적으로 읽습니다. documentary = 다큐멘터리 해설 톤입니다. 차분하고 설명적입니다. ad = 광고 카피에 맞춘 톤입니다. 짧고 리듬감 있게 읽습니다. conversation = 대화하듯 자연스러운 톤입니다. announcement = 안내 방송 톤입니다. 또렷하고 전달력이 좋습니다. tutorial = 설명·강의 톤입니다. 단계 설명에 적합합니다. storytelling = 이야기 들려주는 톤입니다. 감정 변화를 살립니다. 허용값`narration` `news` `audiobook` `documentary` `ad` `conversation` `announcement` `tutorial` `storytelling` |
| `accent` string 선택 | 억양. 생략 시 표준어 문자열로 보내며, 생략하면 서버 기본값이 적용되거나 해당 조건이 해제됩니다. 가능한 값은 5가지입니다. standard = 지역색이 없는 표준어 억양입니다. seoul = 서울·수도권 억양입니다. gyeongsang = 경상도 억양입니다. jeolla = 전라도 억양입니다. chungcheong = 충청도 억양입니다. 허용값`standard` `seoul` `gyeongsang` `jeolla` `chungcheong` |
| `pace` number 선택 | 말 속도 배율 0.5~2.0. 1이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `pitch` number 선택 | 음높이 -12~12 반음. 0이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `volume_gain_db` number 선택 | 음량 보정 -12~12 dB. 0이 기본 숫자로 보내며, 허용 범위를 벗어나면 요청이 거부됩니다. |
| `normalize_text` boolean 선택 | 기본 true true/false로 보내며, 생략하면 서버 기본값이 적용됩니다. true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `multi_speaker` boolean 선택 | 멀티화자. Gemini는 화자 2명까지 한 호출, ChatGPT는 발화별 목소리 대화 true = 이 필드가 나타내는 조건이 성립한 경우, false = 성립하지 않은 경우입니다. 두 값 모두 정상 응답에 올 수 있으며, 값이 없으면 필드가 생략되거나 null일 수 있습니다. |
| `speakers` object 선택 | 화자 이름 → {voice_id, style, emotion, tone, accent, pace, pitch, volume_gain_db} |
| `utterances` array 조건부 | 합성할 발화(문단) 목록입니다. 각 항목은 text·speaker·speed 등을 가지며, 전체 글자 수 제한을 함께 확인하세요. |
| `utterances[0][text]` string 조건부 | 발화 본문. text와 utterances 중 하나만 사용합니다. 최대 100개 발화입니다. 본문 합계는 정규화(normalize_text)를 쓰면 2,000자, 끄면 8,000자까지입니다. |
| `utterances[0][voice_id]` string 선택 | 이 발화에만 쓸 목소리 ID입니다. 생략하면 화자 설정, 그다음 최상위 voice_id를 씁니다. |

### 목소리·표현 옵션

| 요청 옵션 | 동작 |
|---|---|
| `voice_id` | 엔진별 목소리 목록의 ID입니다. Gemini 기본값은 `Kore`, ChatGPT 기본값은 `alloy`입니다. 대소문자는 구분하지 않습니다. |
| `style` | 낭독 스타일을 문장으로 지정합니다(최대 1,000자). 예: `차분한 뉴스 낭독`, `낮고 천천히`. 생략하면 기본 낭독입니다. |
| `emotion` | 감정 표현. `neutral`, `calm`, `cheerful`, `excited`, `sad`, `serious`, `friendly`, `empathetic`, `confident`, `gentle`, `whisper`, `narration` 중 하나입니다. |
| `tone` | 용도·톤. `narration`, `news`, `audiobook`, `documentary`, `ad`, `conversation`, `announcement`, `tutorial`, `storytelling` 중 하나입니다. |
| `accent` | 억양. `standard`(기본), `seoul`, `gyeongsang`, `jeolla`, `chungcheong` 중 하나입니다. |
| `pace` | 말 속도 배율 0.5~2.0입니다. 1이 기본이며 작을수록 느립니다. |
| `pitch` | 음높이를 반음 단위 -12~12로 조정합니다. 0이 기본입니다. |
| `volume_gain_db` | 음량 보정을 dB 단위 -12~12로 지정합니다. 0이 기본입니다. |
| `speakers`·`multi_speaker` | 화자 이름별로 목소리·옵션을 묶어 대화를 만듭니다(최대 8명). Gemini는 화자 2명의 대화를 한 번에, ChatGPT는 발화마다 목소리를 바꿔 읽습니다. 결과는 둘 다 MP3 하나와 ASS 하나입니다. |
| `normalize_text: true` | 기본값. 한글 표기 정규화로 숫자·단위·기호·영문 약어를 문맥에 맞는 읽기로 바꿉니다(예: `5번 버스` → 오 번 버스, `버튼을 5번` → 다섯 번, `-5℃` → 영하 오 도). 정규화 요금이 합산되며 합계 2,000자까지입니다. 자막에는 원문 표기가 그대로 나옵니다. |
| `normalize_text: false` | 정규화와 그 요금을 생략합니다. 숫자·영문은 원하는 읽기대로 한글로 풀어 써서 보내세요. 합계 8,000자까지입니다. |

표현 옵션은 낭독 지시이므로 목소리마다 효과가 다릅니다. ChatGPT 엔진에서 `pace`·`pitch`·`volume_gain_db`는 느리게·높게·크게 같은 방향으로 반영되며 정확한 배율·반음·dB를 보장하지 않습니다. 엔진별로 쓸 수 있는 값은 `GET /rest/tts/options`에서 확인하세요.

목소리 목록의 `age_verified`가 `false`인 목소리는 연령대가 확인되지 않은 것입니다. 연령대 표시는 목소리 설정이며 실제 화자의 나이를 뜻하지 않습니다.

| 항목 | 설정 |
|---|---|
| 메서드·주소 | `POST https://apick.app/rest/tts/jobs` (ChatGPT 엔진은 `/rest/tts/openai/jobs`) |
| 인증 헤더 | `Authorization: Bearer` 내 계정의 API 인증키 |
| 본문 형식 | `application/json` 또는 `multipart/form-data` |
| 재접수 키(선택) | `X-Idempotency-Key` 헤더. 영문·숫자·`_ . : -` 1~128자. 접수 응답을 받지 못했을 때 같은 키·같은 입력으로 다시 보내면 새로 만들지 않고 처음 작업을 돌려줍니다. 같은 키로 입력을 바꾸면 409입니다. |

발화별 `style`·`speaker`·`emotion`·`tone`·`accent`·`pace`·`pitch`·`volume_gain_db`와 `speakers`는 form-data 본문에서만 받습니다. form-data로 보낼 때는 최상위 옵션과 `utterances[n][text]`·`utterances[n][voice_id]`만 쓰세요. 위에 없는 이름의 옵션·SSML·문장 중간 무음 지시는 목록에 없습니다.

### 사용 예시

#### 예시 1. 대본 한 편을 기본 목소리로 접수

가장 간단한 접수입니다. 숫자·단위는 표기 정규화로 문맥에 맞게 읽습니다.

- HTTP 202와 `data.job_id`, `data.status` `waiting`이 오면 접수된 것입니다. 이때 `api.cost`는 0입니다.
- `data.job_id`를 저장하고 상태 조회로 넘어갑니다.

#### 예시 2. 정규화를 끄고 읽는 법을 직접 정하기

숫자·영문을 원하는 대로 읽히고 싶거나 2,000자보다 긴 대본(최대 8,000자)을 보낼 때 씁니다.

- 완료 후 `data.normalization.status`가 `skipped`이고 `data.billing.skill`이 0입니다.
- 읽기 결과가 표기 그대로이므로 숫자는 한글로 풀어 써서 보내세요.

#### 예시 3. 문장마다 다른 목소리로 읽기

해설과 대사처럼 문장별로 목소리를 바꿀 때 발화 목록으로 보냅니다. 두 번째 문장은 `utterances[1][text]`처럼 번호를 이어 붙입니다.

- `text`와 `utterances`를 함께 보내면 `TTS_INPUT_CONFLICT`로 거절됩니다.
- 발화별 감정·속도·화자 지정은 JSON 본문으로 보내야 합니다.

#### 예시 4. ChatGPT 음성으로 접수

ChatGPT 엔진의 목소리(`alloy`, `nova` 등)를 쓰려면 이 주소로 접수합니다. 조회·다운로드 주소는 같습니다.

- 완료 후 `data.synthesis.engine`이 `openai`입니다.
- 목소리 ID가 ChatGPT 목록에 없으면 `TTS_VOICE_INVALID`입니다.

#### 예시 5. 접수 전에 예상 요금 확인

제작하지 않고 금액만 확인합니다. 무료이며 접수와 같은 입력을 보냅니다.

- 응답의 예상 금액과 최대 예약금을 보고 포인트가 충분한지 확인한 뒤 접수하세요.

#### 예시 6. 상태 확인 후 MP3 내려받기

접수 응답의 `job_id`로 2~5초마다 상태를 조회하다가 완료되면 결과 주소를 호출합니다.

- `data.status`가 `completed`이고 `data.result_available`이 true이면 `GET /rest/tts/jobs/{job_id}/result`로 MP3를 받습니다.
- `data.subtitles_available`이 true이면 `/subtitles`로 ASS 자막을 받습니다. 두 파일은 24시간 안에 각각 한 번만 받을 수 있습니다.
- `data.status`가 `failed`이면 `data.failure_code`를 기록하고 새 작업을 접수합니다.

### 응답 처리

**응답 형식** 오류코드는 data.code에 표시됩니다. api.success만으로 업무 성공을 판단하지 말고 HTTP 상태와 data.success를 함께 확인하세요. 음성·자막 파일은 각 다운로드 경로의 보관·재다운로드 조건을 따릅니다.

### 응답과 정산

접수·조회·취소 응답은 같은 구조이며 `api.cost`는 항상 0입니다. 실제 요금은 작업이 끝난 뒤 `data.billing`으로 확인합니다.

#### 응답 예시 (완료된 작업 조회)

```json
{
  "data": {
    "job_id": "7f7e43f578cd459db04696416435c789",
    "status": "completed",
    "voice_id": "Kore",
    "character_count": 14,
    "synthesis": {"engine": "gemini", "voice_id": "Kore", "age_verified": false},
    "normalization": {"enabled": true, "run_id": "run_example", "status": "succeeded", "skill_id": "korean-text-normalize"},
    "billing": {"status": "captured", "synthesis": 3, "skill": 22, "total": 25, "reserved": 0, "refunded": 0, "released": 100, "currency": "POINT"},
    "result_available": true,
    "subtitles_available": true,
    "subtitles_failed": false,
    "expires_at": "2026-10-06T00:00:00.000Z"
  },
  "api": {"success": true, "cost": 0}
}
```

위 금액은 구조 설명용 예시입니다. 접수 직후 응답은 `status: "waiting"`이며 `result_available`·`subtitles_available`은 `false`입니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| data | object | 작업 정보 |
| job_id | string | 32자리 작업 ID입니다. 조회·취소·다운로드 주소에 넣습니다. |
| status | string | `waiting`, `processing`, `completed`, `cancelled`, `failed` 중 하나입니다. |
| voice_id | string | 요청한 기본 목소리 ID입니다. |
| character_count | integer | 과금 기준 글자 수입니다. |
| synthesis | object | 합성 정보입니다. `engine`(`gemini`·`openai`), 실제 사용한 `voice_id`, 연령대 확인 여부 `age_verified`가 담깁니다. |
| normalization | object | 표기 정규화 정보입니다. `enabled`, `status`(정규화를 끄면 `skipped`)가 담깁니다. |
| billing | object | 정산 정보입니다. `synthesis`(합성) + `skill`(정규화) = `total`. `reserved`는 아직 확정하지 않은 예약금, `released`는 쓰지 않아 풀린 예약금, `refunded`는 확정 후 환불액입니다. 사용량 확인이 끝나지 않으면 `status`가 `pending`입니다. |
| result_available | boolean | MP3를 내려받을 수 있으면 `true`입니다. |
| subtitles_available | boolean | ASS 자막을 내려받을 수 있으면 `true`입니다. |
| subtitles_failed | boolean | 음성은 만들었지만 자막을 만들지 못해 MP3만 제공하고 완료했으면 `true`입니다. 이때 자막 다운로드는 `TTS_SUBTITLES_UNAVAILABLE`로 중단됩니다. |
| subtitles_failure_code | string | `subtitles_failed`가 `true`일 때만 담기며 값은 `TTS_SUBTITLES_UNAVAILABLE`입니다. |
| expires_at | string | 결과 보관 만료 시각(UTC)입니다. |
| failure_code | string | `failed`일 때만 담기는 실패 코드입니다. |

### 업무 실패 응답 형식

#### 이 API의 오류 코드 12개

| 코드 | HTTP | 의미·조치 |
|---|---|---|
| `TTS_REQUEST_INVALID` | 400·413·422 | 목소리·문자 수·발화 구조·입력 크기를 확인하세요. |
| `TTS_AUTH_FAILED` | 401 | 인증키를 확인하세요. |
| `TTS_ACCESS_DISABLED` | 403 | 계정의 API 이용 제한 상태를 확인하세요. |
| `TTS_PAYMENT_REQUIRED` | 403 | 최초 결제를 완료한 뒤 이용하세요. |
| `TTS_INSUFFICIENT_POINTS` | 402 | 필요한 포인트를 충전하세요. |
| `TTS_NOT_FOUND` | 404 | 작업·후보 ID와 소유 계정을 확인하세요. |
| `TTS_JOB_CONFLICT` | 409 | 작업 상태·재시도 회차·같은 멱등 키의 요청 내용을 확인하세요. |
| `TTS_GENERATION_FAILED` | 409 | 실패 상태를 확인하고 입력을 수정하거나 새 작업을 접수하세요. |
| `TTS_RESULT_UNAVAILABLE` | 410 | 파일이 이미 다운로드됐거나 보관 기간이 만료됐습니다. |
| `TTS_TEMPORARILY_UNAVAILABLE` | 429·503 | Retry-After 이후 다시 시도하세요. 재시도 요청에는 같은 멱등 키를 사용하세요. |
| `TTS_BILLING_FAILED` | 424 | 결제를 완료하지 못했습니다. Retry-After 이후 다시 시도하세요. |
| `TTS_INTERNAL_ERROR` | 500 | 잠시 후 다시 시도하세요. |

### 작업 상태

| status | 의미와 다음 행동 |
|---|---|
| `waiting` | 접수되어 처리 시작을 기다리는 중입니다. 2~5초 뒤 다시 조회하세요. |
| `processing` | 음성을 만드는 중입니다. 2~5초 뒤 다시 조회하세요. |
| `completed` | 완료입니다. MP3·ASS를 24시간 안에 각각 한 번 내려받으세요. `subtitles_failed`가 `true`이면 자막 없이 MP3만 제공됩니다. |
| `cancelled` | 취소가 끝났습니다. `billing`에서 정산액을 확인하세요. |
| `failed` | 제작에 실패했습니다. `failure_code`를 기록하고 입력을 확인한 뒤 새 작업을 접수하세요. |

### 오류 코드

오류 응답은 `data.code`에 아래 코드, `data.error`에 짧은 안내를 담고 `api.cost`는 0입니다. 입력 오류는 제작 전에 거절되므로 요금 차감 없음.

| 코드 | HTTP | 원인 | 해결책 |
|---|---|---|---|
| `TTS_REQUEST_INVALID` | 400·413·422 | 요청 형식이 올바르지 않음(`normalize_text`·`multi_speaker`가 true/false가 아님 등) | 입력 형식과 지원 조건 확인 |
| `TTS_INPUT_CONFLICT` | 400 | `text`와 `utterances`를 함께 보냄 | 둘 중 하나만 보내기 |
| `TTS_TEXT_REQUIRED` | 400 | 비어 있는 대본 또는 발화 | 모든 발화에 `text` 넣기 |
| `TTS_TEXT_TOO_LONG`·`TTS_NORMALIZATION_TEXT_TOO_LONG` | 400 | 글자 수 합계 초과(정규화 2,000자 / 끔 8,000자) | 작업을 나누거나 `normalize_text: false`로 보내기 |
| `TTS_UTTERANCES_INVALID` | 400 | 발화가 0개이거나 100개 초과 | 1~100개로 나누기 |
| `TTS_VOICE_INVALID` | 400 | 선택한 엔진에 없는 목소리 ID | 목소리 목록 API에서 ID 확인 |
| `TTS_STYLE_INVALID` | 400 | `style`이 문자열이 아니거나 1,000자 초과 | 스타일 문장을 1,000자 이하로 줄이기 |
| `TTS_EMOTION_INVALID`·`TTS_TONE_INVALID`·`TTS_ACCENT_INVALID` | 400 | 허용 목록에 없는 감정·톤·억양 값 | 위 옵션 표의 값 중 하나로 보내기 |
| `TTS_PACE_INVALID`·`TTS_PITCH_INVALID`·`TTS_VOLUME_INVALID` | 400 | 속도·음높이·음량이 범위를 벗어남 | `GET /rest/tts/options`로 범위 확인 |
| `TTS_SPEAKERS_REQUIRED`·`TTS_SPEAKERS_INVALID` | 400 | `multi_speaker`인데 화자가 2명 미만이거나 화자 설정이 잘못됨 | `speakers` 수와 각 화자 설정 확인 |
| `TTS_SPEAKER_REQUIRED`·`TTS_SPEAKER_INVALID` | 400 | 발화의 `speaker`가 없거나 80자 초과 | 모든 발화에 `speakers`의 이름 넣기 |
| `TTS_LANGUAGE_NOT_SUPPORTED` | 400 | 한국어가 아닌 언어 지정 | 언어 지정을 빼거나 `ko`로 보내기 |
| `TTS_IDEMPOTENCY_KEY_INVALID` | 400 | 재접수 키 형식 오류 | 영문·숫자·`_ . : -` 1~128자로 보내기 |
| `TTS_IDEMPOTENCY_CONFLICT` | 409 | 같은 재접수 키로 다른 입력을 보냄 | 새 키를 쓰거나 처음 입력 그대로 보내기 |
| `TTS_INSUFFICIENT_POINTS` | 402 | 예약할 포인트 부족 | 포인트 충전 후 다시 접수 |
| `TTS_AUTH_FAILED` | 401·403 | 인증 실패 | 인증키 확인 |
| `TTS_NOT_FOUND` | 404 | 작업을 찾을 수 없음 | 접수 응답의 작업 ID 확인 |
| `TTS_JOB_CONFLICT` | 409 | 현재 상태에서 요청을 처리할 수 없음 | 최신 상태 확인 후 다시 요청 |
| `TTS_GENERATION_FAILED` | 409 | 음성 생성 실패(자막만 실패하면 실패로 끝나지 않고 MP3만 제공) | 입력 확인 후 새 작업 접수 |
| `TTS_RESULT_UNAVAILABLE` | 410 | 해당 파일을 이미 내려받았거나 24시간이 지남 | 새 작업 접수 |
| `TTS_SUBTITLES_UNAVAILABLE` | 410 | 자막을 만들지 못해 MP3만 제공한 작업(`subtitles_failed: true`)의 자막 다운로드 | MP3를 내려받아 쓰고, 자막이 필요하면 새 작업 접수 |
| `TTS_TEMPORARILY_UNAVAILABLE` | 429·503 | 일시적으로 접수 불가 | `Retry-After` 이후 다시 시도 |
| `TTS_INTERNAL_ERROR` | 500 | 분류되지 않은 오류 | 잠시 후 다시 시도 |

정상 취소 요청은 HTTP 200과 현재 상태를 돌려줍니다. 이미 처리한 분량의 정산이 끝나면 `cancelled`가 됩니다.

### 요금·이용 조건

사용량 기준(작업당 기본요금 5P) + 정규화 스킬 요금

가입 포인트로 1회(300자 이하) 체험할 수 있고, 그 뒤에는 최소 1회 결제 후 이용할 수 있습니다.


#에이픽 #APICK #API개발가이드 #REST_API #개발가이드 #API연동 #한국API #multipart_form_data
