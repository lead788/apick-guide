---
id: apick-20261130-g-llm-session-api-lifecycle
title: LLM 대화 세션 API, 생성·조회·초기화·삭제 5개 경로 정리 #에이픽 #LLM세션API #대화세션
labels: [LLM 대화 세션 API, 대화 세션 관리, 챗봇 대화 기록, 에이픽, 대화 세션 관리 API, session_id, LLM 대화 기록 서버 보관, sessions/create, 세션 초기화 삭제, 챗봇 대화 이어가기]
status: ready
---
LLM 대화 세션 API는 대화 기록을 앱이 직접 들고 다니는 대신 서버에 맡기고 싶은 개발자를 위한 기능입니다. 에이픽 개발가이드의 'LLM 대화 세션 관리 API'는 세션을 만든 뒤 대화 API에 session_id와 이번 질문만 보내면 앞선 대화가 이어지고, 세션 생성·조회·보관은 무료라고 설명합니다. 이 글은 그 문서에서 5개 경로의 역할, 세션 한 개의 생애(생성에서 만료·삭제까지), 보관 한도, 오류 코드를 순서대로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서입니다. 직접 구현해 본 후기가 아니며, 문서에 없는 동작은 "적혀 있지 않다"고 밝혔습니다. 원문은 [LLM 대화 세션 관리 API 개발가이드](https://apick.app/dev_guide/llm_sessions)입니다.

![LLM 대화 세션 API 개발가이드 첫 화면](images/g-llm-session-api-lifecycle/01.png)

*대화 세션 관리 API 개발가이드 첫 화면에서 5개 경로와 흐름 표를 볼 수 있어요.*

## LLM 대화 세션 API 호출 흐름 4단계

문서는 흐름을 아래 네 단계로 보여 줍니다.

| 순서 | 요청 | 하는 일 |
|---|---|---|
| 1 | POST /rest/llm/sessions/create | 세션을 만들고 data.session_id를 받음. 지시문(system)을 함께 저장 가능 |
| 2 | POST /rest/llm/chat | session_id와 이번 질문(content)만 보냄. 서버가 저장된 대화 뒤에 붙여 모델에 보내고 답변을 세션에 저장 |
| 3 | POST /rest/llm/sessions/get | 지금까지의 대화를 확인(화면 다시 그리기 등) |
| 4 | POST /rest/llm/sessions/reset · delete | 대화를 비우거나 세션을 지움 |

대화 자체는 기존 대화 API(/rest/llm/chat)가 맡고, 세션 API는 보관함을 관리하는 5개 경로입니다. 문서 상단 요약은 인증 Bearer 키, 요청 형식 form-data, 응답 JSON, 경로 5개, 요금 "서비스별 요금 조건 확인"입니다.

## 5개 경로 정리

| 경로 | 용도 | 필요한 값 |
|---|---|---|
| /rest/llm/sessions/create | 세션 생성 | system, title, model(모두 선택) |
| /rest/llm/sessions/list | 내 세션 목록 | limit, offset(선택) |
| /rest/llm/sessions/get | 대화 내용 불러오기 | session_id(필수) |
| /rest/llm/sessions/reset | 대화 비우기(지시문 유지, 보내면 변경) | session_id(필수), system(선택) |
| /rest/llm/sessions/delete | 세션 삭제 | session_id(필수) |

모든 경로가 POST이고 multipart/form-data입니다. 파라미터가 없는 list 요청 예시는 빈 multipart 본문을 직접 만들어 보내는 형태(printf로 경계선만 보냄)로 문서에 나와 있습니다. 모델 목록 경로를 다루는 LLM 문서에는 추가 폼 항목이 없으면 인증 헤더만 보내면 된다고 적혀 있는데, 이 문서의 list·get 최소 요청 예시는 빈 multipart 본문 방식을 씁니다. 사용하는 HTTP 클라이언트가 빈 form-data를 어떻게 보내는지 확인하세요.

![LLM 대화 세션 API 호출 흐름](images/g-llm-session-api-lifecycle/02.png)

*세션 생성부터 초기화·삭제까지 네 단계로 정리했어요.*

## 요청 파라미터 6개

| 파라미터 | 필수 | 설명 |
|---|---|---|
| session_id | 조건부 | 세션 ID(llms_로 시작). get·reset·delete에서 필수 |
| system | 선택 | 대화 전체에 적용할 지시문(최대 100,000자). create에서 저장하고, reset에서 보내면 바꿈. 비우면 한국어로 답하는 기본 지시문 |
| title | 선택 | create에서 붙이는 세션 이름(최대 100자). 생략하면 첫 질문 앞부분으로 정해짐 |
| model | 선택 | create에서 기록해 둘 모델 ID. 실제 대화의 모델은 대화 요청의 model이 정함 |
| limit | 선택 | list에서 받을 개수. 기본 20, 최대 100. 범위를 벗어나면 거부 |
| offset | 선택 | list에서 건너뛸 개수. 기본 0. 최근에 쓴 세션부터 정렬 |

모델이 세션에 고정되지 않는다는 점이 중요합니다. create의 model은 기록용이고, 대화할 때마다 chat 요청의 model로 바꿀 수 있는 구조로 읽힙니다.

## 응답 필드

| 필드 | 설명 |
|---|---|
| data.session_id | 세션 ID(create·get·reset·delete) |
| data.title | 세션 이름 |
| data.model | 기록해 둔 모델 ID(null 허용) |
| data.message_count | 저장된 메시지 수(system 제외) |
| data.created_at / updated_at | 만든 시각 / 마지막으로 대화한 시각 |
| data.expires_at | 자동으로 지워지는 시각 |
| data.system | 저장된 지시문(get·reset). 비어 있으면 기본 지시문 |
| data.messages | 저장된 대화(get·reset). role·content 순서대로 |
| data.sessions | list의 세션 목록. 대화 내용은 없음 |
| data.total | list에서 보관 중인 전체 세션 수 |
| data.deleted | delete 성공 시 true |
| api.cost | 문서 예시에서 0 |

list의 항목에는 session_id부터 expires_at까지만 있고 대화 내용은 없습니다. 목록 화면을 그릴 때는 data.sessions[].title과 updated_at을, 다음 페이지 판단에는 data.total을 쓴다고 합니다.

## 대화 요청에서 session_id를 쓰는 규칙

문서가 "대화 이어 가기"에 정리한 규칙은 아래와 같습니다.

1. 대화 요청에 session_id를 넣고 content(또는 이번 턴의 messages)에 새 질문만 담습니다. 이전 질문·답변은 다시 보내지 않습니다.
2. messages에는 system 메시지를 넣지 않습니다. 지시문을 바꾸려면 대화 요청의 system 항목으로 보내며, 바꾼 지시문은 세션에 저장됩니다.
3. 응답에는 compacted_messages 대신 data.session이 옵니다.
4. data.session.saved가 false면 답변은 정상이지만 이번 턴이 저장되지 않은 것이니, 다음 질문에 이번 내용을 함께 보내야 합니다.
5. 한 세션은 한 번에 한 요청만 처리합니다. 앞 요청이 끝나기 전에 같은 세션으로 보내면 409입니다. 동시에 여러 대화를 하려면 세션을 나눕니다.
6. 실패한 요청(잔액 부족·처리 오류 등)은 세션에 남지 않습니다.
7. compact는 모델에 보내는 대화에만 적용되고, 세션에는 줄이지 않은 대화가 남습니다.

아래는 문서의 파라미터로 만든 대화 요청 예시이며 에이픽 제공 코드가 아닙니다. session_id 값은 문서 예시 값입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/llm/chat' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'model=deepseek-flash' \
  --form-string 'session_id=llms_0f1e2d3c4b5a69788796a5b4' \
  --form-string 'content=주문번호는 아직 못 찾았어요. 어디서 확인하죠?'
```

문서에 이 요청의 응답 예시는 없으므로 data.session의 구체적 모양은 대화 API 레퍼런스와 DeepSeek 대화 가이드를 참고하라고 합니다. DeepSeek 가이드의 필드 표에는 data.session이 session_id·saved·message_count·expires_at를 담는다고 적혀 있습니다.

## 보관 기간과 한도

| 항목 | 기준 |
|---|---|
| 보관 기간 | 마지막 대화 후 7일. 대화할 때마다 다시 7일로 늘어나며, 조회만으로는 늘어나지 않음. 지나면 자동으로 지워짐 |
| 세션 수 | 계정당 1,000개까지. 넘으면 만들 때 409 |
| 세션 크기 | 메시지 1,000개 또는 약 4MB를 넘으면 오래된 메시지부터 지워짐. 지시문(system)은 지워지지 않음 |
| 접근 | 세션을 만든 계정만 쓰고 볼 수 있음. 대화 내용은 암호화해 보관 |
| 요금 | 세션 생성·목록·조회·초기화·삭제와 보관은 무료. 대화 요청은 사용한 토큰만큼 과금 |

"조회만으로는 만료일이 늘어나지 않는다"는 부분은 화면 복원 기능을 만들 때 중요합니다. 사용자가 7일 뒤에 앱을 열어 get을 호출하면 이미 세션이 지워져 404가 나올 수 있습니다. 메시지가 1,000개를 넘으면 앞부분부터 지워진다는 점도 장기 상담형 서비스는 미리 알고 있어야 합니다. 개인정보가 들어갈 수 있는 대화를 맡길 때는 문서가 밝힌 암호화 보관과 접근 범위를 확인한 뒤 서비스 개인정보 처리방침에 맞춰 안내하세요.

![LLM 대화 세션 API 보관 한도](images/g-llm-session-api-lifecycle/03.png)

*보관 기간, 세션 수, 크기 한도, 요금을 네 칸으로 줄였어요.*

## 세션 하나의 생애 (기획 예시)

문서 내용만으로 세션 하나가 지나는 경로를 시간순으로 그려 보면 이렇습니다. 아래는 문서의 규칙을 순서대로 이은 기획 예시입니다.

| 시점 | 사건 | 문서의 규칙 |
|---|---|---|
| 1일차 | create로 세션 생성(title=반품 상담, system 저장) | 생성은 무료 |
| 1일차 | chat에 session_id와 질문 전송 | 토큰 사용량만큼 과금, 만료는 마지막 대화 7일 뒤로 갱신 |
| 3일차 | 앱을 다시 열고 get으로 대화 복원 | 조회는 무료, 만료일은 늘지 않음 |
| 3일차 | 같은 세션으로 후속 질문 | 만료일이 다시 7일 뒤로 늘어남 |
| 사용자가 새 상담 시작 | reset(지시문 유지) 또는 delete | message_count가 0이면 비워진 것 |
| 마지막 대화 7일 후 | 자동 삭제 | 이후 chat·get은 404 |

문서의 reset 설명에는 "지시문은 그대로 두고 대화만 비운다"는 사용 예시와 "reset에서 system을 보내면 바꾼다"는 파라미터 설명이 함께 있습니다. 두 설명은 system을 보내지 않으면 유지, 보내면 변경으로 이어 읽으면 맞습니다.

## 오류 코드와 대처

세션 API의 업무 실패는 data.error(사유 문구)와 data.success=0으로 오고, HTTP 상태는 사유에 따라 400·404·408·424 중 하나라고 문서가 안내합니다. 이때 api.cost는 0입니다. 서비스 코드는 data.code로 옵니다.

| HTTP | data.code | 대처 |
|---|---|---|
| 400 | SESSION_ID_REQUIRED | session_id를 보냄 |
| 400 | UNSUPPORTED_MODEL | model은 모델 카탈로그의 ID |
| 400 | SESSION_SYSTEM_TOO_LONG | system을 100,000자 이하로 줄임 |
| 401 | - | 인증키 확인 |
| 404 | SESSION_NOT_FOUND | 만료(마지막 대화 후 7일)·삭제됐거나 다른 계정의 세션이므로 새 세션 생성 |
| 409 | SESSION_BUSY | 같은 세션의 대화가 진행 중이므로 끝난 뒤 다시 보냄 |
| 409 | SESSION_LIMIT | 보관 세션이 1,000개이므로 쓰지 않는 세션을 지움 |
| 503 | SESSION_UNAVAILABLE | 잠시 후 다시 시도 |

입력 오류(400)는 값을 고친 뒤 다시 요청하고, 408·424는 잠시 후 한 번 다시 시도하되 같은 입력의 짧은 간격 자동 반복은 하지 말라고 합니다. 인증·포인트 오류와 폼 입력 오류 표는 다른 LLM 문서와 같습니다. 포인트 부족은 HTTP 200에 result.error가 담겨 올 수 있으며 이 응답은 과금되지 않습니다.

![LLM 대화 세션 API 요청 예제 화면](images/g-llm-session-api-lifecycle/04.png)

*스크롤한 아래쪽 화면에서 경로별 요청 예제가 이어져요.*

## 문서에서 어긋나 보이는 부분

- create·list·get 세 경로의 응답 예시가 모두 같은 세션 객체(반품 상담, message_count 2, messages 포함)로 보입니다. 필드 표는 list가 data.sessions와 data.total을 돌려준다고 설명하므로, 예시는 정적 연동 예시라고 이해하고 실제 응답은 직접 확인하세요.
- 새로 만든 세션의 응답 예시에 message_count 2와 대화 두 줄이 들어 있어 생성 직후 값처럼 읽히지 않습니다.
- 오류 코드 표에는 delete 경로 전용 오류가 따로 없습니다.
- 상단 요금 칸은 "서비스별 요금 조건 확인"뿐이며, 본문 요금 설명(세션 관리 무료, 대화는 토큰 과금)이 실제 기준입니다.

![LLM 대화 세션 API 연동 점검표](images/g-llm-session-api-lifecycle/05.png)

*세션을 붙일 때 놓치기 쉬운 규칙을 다섯 가지로 모았어요.*

## 활용 장면 (기획 예시)

- 상담 챗봇: 세션 생성 시 system에 상담 규칙을 저장해 두고, 앱은 session_id만 들고 다닙니다.
- 학습 앱: list의 title과 updated_at으로 "이전 대화" 목록을 그리고, 선택하면 get으로 대화를 불러옵니다.
- 새 대화 시작 버튼: reset으로 대화만 비우거나, 아예 delete 후 create합니다.
- 운영 정리: 세션이 1,000개에 가까워지면 오래 쓰지 않은 세션을 지우도록 스케줄을 둡니다(SESSION_LIMIT 예방).

실제 성과를 말하는 것이 아니라 문서 기능을 장면에 맞춰 본 기획 예시입니다.

## 자주 묻는 질문

**Q. 세션을 만들 때 요금이 드나요?**
A. 세션 생성·목록·조회·초기화·삭제와 보관은 무료이고, 대화 요청만 사용한 토큰만큼 과금됩니다.

**Q. 세션은 언제까지 남나요?**
A. 마지막 대화 후 7일이며 대화할 때마다 연장됩니다. 조회만으로는 연장되지 않습니다.

**Q. 대화 중에 system을 바꾸려면?**
A. messages에 system을 넣지 말고 대화 요청의 system 항목으로 보냅니다. 바꾼 지시문이 세션에 저장됩니다.

**Q. saved가 false면?**
A. 답변은 정상이지만 이번 턴이 저장되지 않은 것이므로 다음 질문에 이번 내용을 함께 보냅니다.

**Q. 다른 사람의 세션 ID를 알면 볼 수 있나요?**
A. 문서는 세션을 만든 계정만 쓰고 볼 수 있다고 적습니다. 다른 계정의 세션은 404로 안내합니다. 2026-11-30 공개 화면 기준 내용입니다.

## 마무리

LLM 대화 세션 API의 핵심은 create로 session_id를 받고, chat에는 새 질문만 보내며, 만료(7일)와 한도(1,000개·1,000메시지·약 4MB)를 앱 설계에 반영하는 것입니다. 세션 관리 경로는 모두 무료이므로 복원·목록 기능을 부담 없이 만들 수 있지만, 한 세션에는 한 번에 한 요청만 보내야 합니다. 원문은 [에이픽 LLM 대화 세션 관리 API](https://apick.app/dev_guide/llm_sessions)에서 확인하세요.

#에이픽 #apick #LLM대화세션API #sessionid #대화세션관리 #챗봇개발 #대화기록보관 #개발가이드
