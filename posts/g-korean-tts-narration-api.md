---
id: apick-20261130-g-korean-tts-narration-api
title: 한국어 TTS API 사용법, MP3와 ASS 자막 한 번에 받기 #에이픽 #한국어TTS #AI내레이션
labels: [한국어 TTS API, AI 내레이션 API, 에이픽, 텍스트 음성 변환, 한국어 TTS API 사용법, 텍스트 음성 변환 API, TTS 자막 ASS, 대본 음성 변환, TTS API, apick]
status: ready
---
대본을 보내면 내레이션 음성과 자막이 함께 나오는 한국어 TTS API를 찾는 영상 제작자와 개발자를 위해, 이 글은 에이픽 한국어 AI 내레이션 TTS API의 호출 순서를 정리합니다. 한국어 TTS API 사용법의 핵심은 한 번에 결과를 받는 방식이 아니라 작업을 접수하고, 상태를 확인하고, 완료되면 MP3와 ASS 자막 두 파일을 내려받는 작업형 흐름이라는 점입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![한국어 TTS API 사용법을 안내하는 에이픽 AI 내레이션 개발가이드 화면](images/g-korean-tts-narration-api/01.png)

*개발가이드 상단에 API 이름과 접수 주소, 인증·요금 요약이 보이는 공개 화면입니다.*

## 한국어 TTS API 사용법 한눈에 보기

개발가이드는 이 API를 한국어 대본을 보내면 음성(MP3)과 발화 시각이 맞춰진 ASS 자막을 함께 만들어 주는 서비스로 소개합니다. 접수·조회·취소·다운로드가 모두 별도 경로이며, 전체 11개 경로가 있습니다.

| 번호 | 메서드 | 경로 | 용도 |
|---|---|---|---|
| 1 | POST | /rest/tts/jobs | 작업 접수 |
| 2 | POST | /rest/tts/gemini/jobs | 작업 접수 (Gemini 엔진 경로) |
| 3 | POST | /rest/tts/openai/jobs | 작업 접수 (ChatGPT 엔진 경로) |
| 4 | GET | /rest/tts/jobs/:job_id | 상태 조회 |
| 5 | POST | /rest/tts/jobs/:job_id/cancel | 작업 취소 |
| 6 | GET | /rest/tts/jobs/:job_id/result | MP3 내려받기 |
| 7 | GET | /rest/tts/jobs/:job_id/subtitles | ASS 자막 내려받기 |
| 8 | GET | /rest/tts/gemini/voices | Gemini 목소리 목록 |
| 9 | GET | /rest/tts/openai/voices | ChatGPT 목소리 목록 |
| 10 | GET | /rest/tts/options | 엔진별 옵션 값 확인 |
| 11 | POST | /rest/tts/quote | 접수 전 예상 요금 확인 |

![한국어 TTS API 접수 상태조회 결과 수령 흐름 도해](images/g-korean-tts-narration-api/02.png)

*작업형 TTS API의 단계별 호출 순서를 정리한 도해입니다.*

인증은 모든 경로가 `Authorization: Bearer` 헤더이고, 접수 경로는 form-data 또는 JSON 본문, 조회 경로는 GET 입니다. 문서가 쓰임새로 꼽는 곳은 숏폼·영상 채널 내레이션, 이러닝 강의, 사내 교육 영상, 오디오북 샘플입니다.

![한국어 TTS API 11개 경로 목록 공식 화면](images/g-korean-tts-narration-api/03.png)

*작업 접수·상태 조회·결과 받기 등 11개 경로가 목록으로 보이는 공개 화면입니다.*

## 작업 접수 요청과 입력 제한

가장 단순한 접수는 목소리 ID, 스타일 문장, 본문, 정규화 여부를 form-data 로 보내는 것입니다. 아래는 문서의 최소 요청 예제입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/tts/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'voice_id=Kore' \
  --form-string 'style=따뜻하고 또렷하게' \
  --form-string 'text=오늘 기온은 5℃입니다.' \
  --form-string 'normalize_text=true'
```

접수가 성공하면 HTTP 202 와 함께 `data.job_id`, `data.status` 가 waiting 으로 옵니다. 이때 `api.cost` 는 0 이고, 응답에는 합성 글자 수 `data.character_count` 와 사용한 `data.voice_id` 가 들어 있습니다. 다음 단계에서 job_id 가 필요하니 반드시 저장하세요.

입력 제한은 아래와 같습니다. 문서의 숫자를 그대로 옮겼습니다.

| 항목 | 제한 |
|---|---|
| text | 정규화를 켜면 1~2,000자, 끄면 8,000자까지 (공백·줄바꿈 포함) |
| utterances | 최대 100개 발화. 본문 합계는 정규화 시 2,000자, 끄면 8,000자 |
| style | 자유 서술 낭독 스타일, 최대 1,000자 |
| speakers | 화자 이름별 설정, 최대 8명 |
| text 와 utterances | 둘 중 하나만 사용. 함께 보내면 TTS_INPUT_CONFLICT |
| 언어 | 한국어만. 다른 언어를 지정하면 TTS_LANGUAGE_NOT_SUPPORTED |

## 목소리와 표현 옵션 표

목소리는 엔진별 목록의 ID로 고릅니다. 문서에 따르면 Gemini 기본값은 Kore, ChatGPT 기본값은 alloy 이며 대소문자는 구분하지 않습니다. 목소리 ID 목록은 `GET /rest/tts/gemini/voices`, `GET /rest/tts/openai/voices` 로 확인합니다. 표현 옵션은 낭독 지시에 해당하는 값들입니다.

| 옵션 | 값 범위 |
|---|---|
| emotion | neutral, calm, cheerful, excited, sad, serious, friendly, empathetic, confident, gentle, whisper, narration (12가지) |
| tone | narration, news, audiobook, documentary, ad, conversation, announcement, tutorial, storytelling (9가지) |
| accent | standard(기본), seoul, gyeongsang, jeolla, chungcheong (5가지) |
| pace | 말 속도 배율 0.5~2.0, 기본 1 |
| pitch | 음높이 -12~12 반음, 기본 0 |
| volume_gain_db | 음량 보정 -12~12 dB, 기본 0 |

문서는 표현 옵션이 낭독 지시이므로 목소리마다 효과가 다르고, ChatGPT 엔진에서 pace·pitch·volume_gain_db 는 느리게·높게·크게 같은 방향으로 반영될 뿐 정확한 배율·반음·dB 값을 맞춰 주는 것은 아니라고 밝힙니다. 엔진별로 쓸 수 있는 값은 `GET /rest/tts/options` 에서 확인하라고 안내합니다. 또 목소리 목록의 `age_verified` 가 false 인 목소리는 연령대가 확인되지 않은 것이며, 연령대 표시는 목소리 설정일 뿐 실제 화자의 나이가 아니라고 적혀 있습니다.

## 숫자 읽기 정규화와 멀티 화자

`normalize_text` 의 기본값은 true 입니다. 켜져 있으면 숫자·단위·기호·영문 약어를 문맥에 맞는 읽기로 바꿉니다. 문서의 예는 5번 버스가 오 번 버스로, 버튼을 5번이 다섯 번으로, -5℃가 영하 오 도로 읽히는 것입니다. 자막에는 원문 표기가 그대로 나옵니다. 정규화 요금이 합산되고 본문은 합계 2,000자까지입니다.

false 로 보내면 정규화와 그 요금을 생략하며 합계 8,000자까지 받습니다. 이 경우 숫자나 영문은 읽히고 싶은 대로 한글로 풀어 써서 보내야 합니다. 문서의 예제는 `영하 오 도`, `에이피아이` 처럼 한글로 풀어 쓴 문장을 보냅니다.

여러 목소리가 필요하면 두 방법이 있습니다. 문장마다 목소리를 바꾸려면 발화 목록을 보냅니다. form-data 에서는 `utterances[0][text]`, `utterances[0][voice_id]` 처럼 인덱스를 0부터 연속으로 씁니다. 화자별 설정이 필요하면 `speakers` 와 `multi_speaker` 를 쓰며, Gemini 는 화자 2명의 대화를 한 번에, ChatGPT 는 발화마다 목소리를 바꿔 읽습니다. 결과는 둘 다 MP3 하나와 ASS 하나입니다. 다만 발화별 style·speaker·emotion·tone·accent·pace·pitch·volume_gain_db 와 speakers 는 JSON 본문으로 보내야 하고, form-data 에서는 최상위 옵션과 `utterances[n][text]`·`utterances[n][voice_id]` 만 쓸 수 있다고 문서가 못박습니다. SSML이나 문장 중간 무음 지시는 목록에 없습니다.

## 상태 조회와 결과 내려받기

접수 뒤에는 `GET /rest/tts/jobs/:job_id` 로 상태를 확인합니다. 문서는 2~5초 간격 조회를 예로 듭니다.

| status | 의미와 다음 행동 |
|---|---|
| waiting | 처리 시작을 기다리는 중. 2~5초 뒤 다시 조회 |
| processing | 음성을 만드는 중. 2~5초 뒤 다시 조회 |
| completed | 완료. MP3·ASS 를 24시간 안에 각각 한 번 내려받기 |
| cancelled | 취소 완료. billing 에서 정산액 확인 |
| failed | 제작 실패. failure_code 를 기록하고 입력 확인 후 새 작업 접수 |

완료되어 `result_available` 이 true 이면 `/result` 로 MP3(audio/mpeg)를, `subtitles_available` 이 true 이면 `/subtitles` 로 ASS 자막(text/plain)을 받습니다. 두 파일은 24시간 안에 각각 한 번만 받을 수 있으므로 내려받은 즉시 저장소에 보관해야 합니다. 이미 받았거나 24시간이 지나면 TTS_RESULT_UNAVAILABLE(410)이 옵니다. 음성은 만들었지만 자막만 실패한 경우에는 `subtitles_failed` 가 true 가 되고 MP3 만 제공되며, 이때 `/subtitles` 는 TTS_SUBTITLES_UNAVAILABLE(410)입니다.

```bash
curl --fail-with-body --request GET "https://apick.app/rest/tts/jobs/${APICK_JOB_ID}/result" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --dump-header response.headers --output result.mp3
```

완료 전에 작업을 멈추려면 `POST /rest/tts/jobs/:job_id/cancel` 을 보냅니다. 이미 처리한 분량의 정산이 끝나면 cancelled 가 됩니다.

![한국어 TTS API 글자 수 발화 수 입력 한도 도해](images/g-korean-tts-narration-api/04.png)

*정규화 여부에 따른 글자 수 한도와 발화·화자 수 제한을 모은 도해입니다.*

## 요금과 예상 금액 확인

요금 표기는 사용량 기준이며 작업당 기본요금 5P 에 정규화 스킬 요금이 더해집니다. 가입 포인트로는 300자 이하 1회를 체험할 수 있고, 그 뒤에는 최소 1회 결제 후 이용하는 구조라고 문서에 적혀 있습니다. 접수·조회·취소 응답의 `api.cost` 는 항상 0 이고, 실제 요금은 작업이 끝난 뒤 `data.billing` 으로 확인합니다.

문서의 완료 응답 예시에서 billing 은 synthesis 3, skill 22, total 25 로 표시되지만, 문서가 직접 구조 설명용 예시라고 밝히므로 실제 요금으로 읽으면 안 됩니다. 접수 전에 비용이 궁금하면 `POST /rest/tts/quote` 에 접수와 같은 입력을 보내세요. 제작 없이 금액만 확인하는 무료 호출이며, 응답의 예상 금액과 최대 예약금으로 포인트가 충분한지 확인할 수 있습니다.

![한국어 TTS API 요금 구성 작업당 5P 정규화 quote 도해](images/g-korean-tts-narration-api/05.png)

*기본요금, 정규화 요금, 무료 예상 금액 확인 경로를 카드로 정리했습니다.*

재접수 키도 알아 두세요. `X-Idempotency-Key` 헤더에 영문·숫자·`_ . : -` 1~128자를 넣고 접수하면, 응답을 받지 못해 같은 키·같은 입력으로 다시 보내도 새 작업을 만들지 않고 처음 작업을 돌려줍니다. 같은 키로 입력을 바꾸면 409(TTS_IDEMPOTENCY_CONFLICT)입니다.

## 오류 코드 읽는 법

오류 응답은 `data.code` 에 코드, `data.error` 에 짧은 안내를 담고 `api.cost` 는 0 입니다. 입력 오류는 제작 전에 거절되므로 요금이 차감되지 않습니다.

| 코드 | HTTP | 조치 |
|---|---|---|
| TTS_REQUEST_INVALID | 400·413·422 | 목소리·문자 수·발화 구조·입력 크기 확인 |
| TTS_TEXT_TOO_LONG | 400 | 정규화 2,000자 / 끔 8,000자 초과. 작업을 나누거나 normalize_text false |
| TTS_UTTERANCES_INVALID | 400 | 발화가 0개이거나 100개 초과. 1~100개로 나누기 |
| TTS_VOICE_INVALID | 400 | 선택한 엔진에 없는 목소리 ID. 목소리 목록에서 확인 |
| TTS_INSUFFICIENT_POINTS | 402 | 포인트 충전 후 다시 접수 |
| TTS_PAYMENT_REQUIRED | 403 | 최초 결제를 완료한 뒤 이용 |
| TTS_NOT_FOUND | 404 | job_id 와 소유 계정 확인 |
| TTS_TEMPORARILY_UNAVAILABLE | 429·503 | Retry-After 이후 같은 재접수 키로 다시 시도 |

이 밖에 TTS_STYLE_INVALID, TTS_EMOTION_INVALID, TTS_PACE_INVALID 같은 옵션별 코드, 화자 관련 TTS_SPEAKERS_INVALID, form-data 형식 오류 FORM_DATA_INVALID 등이 문서에 나열되어 있습니다.

## 문서에서 확인되지 않는 부분

처리 시간이 몇 초 걸리는지, 목소리별 음질, 지원하는 최대 음성 길이는 이 문서에 수치로 나와 있지 않습니다. 목소리 ID 전체 목록도 공개 화면에서는 보이지 않으므로 목록 API를 호출해 확인해야 합니다. 이 글에 없는 값은 쓸 수 있다고 가정하지 마세요.

## 활용 장면 (기획 예시)

아래는 문서의 사용처를 바탕으로 만든 기획 예시이며 실제 고객 사례가 아닙니다.

- 교육 영상 팀이 대본을 문단별 발화로 나누어 접수하고, 완료되면 MP3 와 ASS 를 함께 받아 영상 편집 도구에 넣는다.
- 안내 방송용으로 tone 을 announcement, accent 를 standard 로 고정해 같은 톤의 공지를 반복 접수한다.
- 대본이 길면 normalize_text 를 끄고 8,000자 한도 안에서 읽기 문장을 직접 정리해 보낸다.

## 자주 묻는 질문

**접수하면 바로 MP3 가 오나요?**
아닙니다. 접수 응답은 job_id 와 waiting 상태이고, 완료 후 별도 경로로 받습니다.

**자막은 어떤 형식인가요?**
문서는 발화 시각이 맞춰진 ASS 자막이라고 적고, 다운로드 응답은 text/plain 입니다.

**파일은 얼마나 보관되나요?**
완료 후 24시간 안에 MP3 와 ASS 를 각각 한 번씩만 받을 수 있습니다.

**영어 대본도 되나요?**
문서는 한국어 대본용이며, 한국어가 아닌 언어를 지정하면 TTS_LANGUAGE_NOT_SUPPORTED 로 거절된다고 적고 있습니다.

**요금을 미리 알 수 있나요?**
`/rest/tts/quote` 가 무료이며 예상 금액과 최대 예약금을 알려 줍니다.

## 마무리와 공식 링크

한국어 TTS API는 접수, 상태 확인, 파일 수령 세 단계를 지키면 구조가 단순합니다. 호출 전에는 quote 로 금액을, 호출 후에는 job_id 와 24시간 보관 조건을 챙기세요. 가격과 조건은 바뀔 수 있으니 이용 직전에 공식 화면을 다시 확인하세요.

- [에이픽 바로가기](https://apick.app)
- [한국어 AI 내레이션 TTS 개발가이드](https://apick.app/dev_guide/tts)

#에이픽 #apick #한국어TTS #TTSAPI #AI내레이션 #ASS자막 #텍스트음성변환 #영상제작
