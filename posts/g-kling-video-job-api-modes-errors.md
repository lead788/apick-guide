---
id: apick-20261130-g-kling-video-job-api-modes-errors
title: Kling 영상 생성 API, 모드별 입력과 오류 코드 31개 정리 #에이픽 #Kling영상생성API #클링API
labels: [Kling 영상 생성 API, 클링 영상 생성, AI 영상 생성 API, 에이픽, 클링 영상 생성 API, Kling API 오류 코드, 이미지 영상 변환 API, 참조 이미지 영상 생성, AI 영상 생성 API 요금, kling jobs]
status: ready
---
Kling 영상 생성 API는 텍스트, 첫 프레임 이미지, 참조 이미지·영상을 넣어 5초나 10초짜리 짧은 영상을 만드는 비동기 작업형 API입니다. 접수 후 완료까지 시간이 걸리기 때문에 작업 접수, 진행 조회, MP4 다운로드로 나뉘어 있고, 입력 방식과 등급에 따라 허용 옵션이 달라 오류 코드도 많습니다. 이 글은 에이픽 개발가이드의 'Kling 영상 생성 AI' 문서를 모드별 입력 규칙과 오류 코드 중심으로 정리합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서이며, 영상을 실제로 만들어 본 후기가 아닙니다. 생성 영상의 품질에 대한 평가는 담지 않았고 문서에 없는 값은 없다고 밝혔습니다. 원문은 [에이픽 Kling 개발가이드](https://apick.app/dev_guide/klingjobs)에 있습니다.

![Kling 영상 생성 API 개발가이드 첫 화면](images/g-kling-video-job-api-modes-errors/01.png)

*개발가이드 첫 화면에서 접수 주소와 초당 요금 요약을 볼 수 있어요.*

## Kling 영상 생성 API 한눈에 보기

| 항목 | 값 |
|---|---|
| 접수 주소 | POST https://apick.app/rest/kling/jobs |
| 경로 수 | 3개 (접수, 조회, 결과) |
| 인증 | Authorization: Bearer 키 |
| 요청 형식 | 접수는 multipart/form-data, 조회·다운로드는 GET |
| 응답 | JSON 또는 MP4 파일 |
| 요금 | 초당 std 410P, pro 550P |
| 이용 조건 | 최소 1회 결제 후 충전 포인트로 이용(무료 포인트 제외) |

문서 상단의 설명 문구에는 "3.0·o1·o3·2.6·2.5·4.0 flash 버전"이라는 표현이 있습니다. 그런데 파라미터 표의 version 허용값은 4.0, 3.0, o3, o1 네 가지이고 생략하면 3.0입니다. 소개 문구와 허용값 표가 일치하지 않으므로, 호출 전에 허용값 표를 기준으로 하고 미지원 버전은 `APICK_VIDEO_VERSION_INVALID`(400)가 난다는 점을 염두에 두면 됩니다.

### 버전별 지원 생성 방식

문서의 '지원 버전 한눈에 보기' 표입니다.

| 버전 | 지원 생성 방식 | 최대 길이 |
|---|---|---|
| 4.0 | 텍스트, 이미지+텍스트, 참조 이미지+텍스트, 이미지+텍스트+참조 영상 | 30초 |
| 3.0 (기본) | 4.0과 같은 4가지 | 15초 |
| o3 | 텍스트, 이미지+텍스트, 참조 이미지+텍스트 | 15초 |
| o1 | 텍스트 | 10초 |

4.0과 3.0은 참조 영상만 단독 입력할 수 없고 참조 이미지가 함께 필요하다고 적혀 있습니다. 파라미터 표의 duration 전체 범위는 3~30초이지만 허용 값과 기본값은 버전·등급별로 다릅니다. 버전별 세부 옵션 표는 문서에서 '입력 조건 전체 펼쳐 보기' 안에 접혀 있어 이 글에서는 옮기지 않았습니다. 실제로는 원문의 해당 표를 확인하세요.

## 연동 흐름: 접수, 조회, 다운로드

접수한 작업은 취소 없이 끝까지 진행되고, 실패하거나 처리 시간이 초과되면 예약된 포인트가 전액 환불됩니다.

| 순서 | 메서드 | 경로 | 기능 | 성공 결과 |
|---|---|---|---|---|
| 1 | POST | /rest/kling/jobs | 영상 작업 접수 | HTTP 202와 job_id |
| 2 | GET | /rest/kling/jobs/{job_id} | 진행 조회(무료) | HTTP 200과 현재 status |
| 3 | GET | /rest/kling/jobs/{job_id}/result | MP4 다운로드(무료, Range 지원) | job_id.mp4 |

진행 조회는 5초 간격을 권장하고 waiting·processing이면 5초 뒤 다시 조회합니다. completed가 되면 `data.result_url`로 MP4를 받고, failed면 `data.error.code`를 확인합니다(포인트는 환불). 완료 후 7일 동안 반복해서 내려받을 수 있고, Range 헤더로 일부 구간만 받으면 HTTP 206입니다. 기간이 지나면 `APICK_VIDEO_RESULT_EXPIRED`(410)입니다.

![Kling 영상 생성 API 모드별 입력 비교](images/g-kling-video-job-api-modes-errors/02.png)

*모드마다 보낼 파일과 주의할 옵션을 나란히 비교했어요.*

## 모드별 입력 규칙

파라미터는 15개이고 필수는 prompt 하나입니다. 모드는 text(기본), image, reference 세 가지입니다.

| 모드 | 보내는 것 | 문서의 규칙 |
|---|---|---|
| text | prompt | resolution을 보내면 APICK_VIDEO_OPTION_NOT_SUPPORTED |
| image | image(첫 프레임), prompt, 선택으로 last_image | resolution은 image 모드에서만 선택. 이미지는 PNG·JPEG, 10MB 이하 |
| reference | reference_image 1~6장, 선택으로 reference_video 0~4개, prompt | 참조 영상은 MP4·MOV·WebM, 50MB 이하. resolution을 보내면 오류 |

image 모드가 아니면 응답의 resolution은 null입니다. 입력 이미지는 300~8,192px, 종횡비 0.4~2.5 범위여야 하며 어긋나면 `APICK_VIDEO_SOURCE_INVALID`로 접수 전에 거절됩니다. 한 요청에 포함된 입력 이미지·참조 영상·참조 오디오의 합계는 최대 100MB이며, 초과하면 HTTP 413과 `REQUEST_TOO_LARGE`가 반환되고 요금 차감은 없습니다. 지원 형식은 이미지 PNG·JPEG·WebP, 영상 MP4·MOV·WebM, 오디오 MP3·WAV입니다.

### 선택 파라미터 정리

| 이름 | 값(문서 기준) |
|---|---|
| tier | standard, std, pro, turbo, 4k. 지원 등급과 기본값은 version·mode에 따라 다름 |
| duration | 3~30(정수). 버전·등급별로 허용 값이 다름 |
| aspect_ratio | 16:9, 9:16, 1:1, 21:9. 버전·등급·모드에서 허용하는 값만 |
| resolution | 720p, 1080p, 720P, 1080P-SR, 1440P-SR, 1080P |
| audio | true/false. 지원 안 하는 제품은 항상 false |
| negative_prompt | 빼고 싶은 요소, 최대 1,000자. 미지원 제품에서는 무시 |
| cfg_scale | 0~1, 생략 시 0.5. 높을수록 지시에 가깝지만 과하면 부자연스러울 수 있음 |
| idempotency_key | 최대 128자, 영문·숫자·밑줄·하이픈. 중복 접수·과금 방지 |

![Kling 영상 생성 API 요청 예제와 파라미터 화면](images/g-kling-video-job-api-modes-errors/03.png)

*스크롤한 아래쪽 화면에서 요청 예제와 파라미터 영역이 이어져요.*

## 요금 계산

접수 시 duration × 초당 포인트를 예약 차감하고, 완료되면 확정, 실패나 시간 초과에는 전액 환불합니다. 문서의 5초 예시는 std 2,050P, pro 2,750P입니다.

| 등급 | 초당 포인트 | 5초 | 10초(계산) |
|---|---|---|---|
| std | 410P | 2,050P | 4,100P |
| pro | 550P | 2,750P | 5,500P |

10초 열은 문서의 초당 단가에 10을 곱한 산수이며, 접수 응답의 `charged_point`와 `point_per_second`가 실제 값입니다. 문서도 실제 예약액은 `data.charged_point`로 확인하라고 안내합니다. `price_source`가 live면 접수 시점 실시간 견적이고 table이면 기본 단가표입니다. 버전과 모드에 따라 단가가 달라질 수 있는지는 접힌 표에 있어 이 글에서는 확인하지 못했습니다.

![Kling 영상 생성 API 요금 핵심 수치](images/g-kling-video-job-api-modes-errors/04.png)

*문서에 나온 단가와 보관 기간을 한 장에 모았어요.*

## 호출 예시

키는 `YOUR_API_KEY`로 표기했습니다. 아래는 문서 예시의 파라미터입니다.

```bash
 # 텍스트로 5초 영상 접수
curl --fail-with-body --request POST 'https://apick.app/rest/kling/jobs' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'prompt=도심 야경 속을 걷는 인물의 뒷모습, 네온 반사' \
  --form-string 'duration=5' \
  --form-string 'tier=std'

 # 이미지로 영상 만들고 해상도 지정
curl --fail-with-body --request POST 'https://apick.app/rest/kling/jobs' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'duration=5' \
  --form-string 'mode=image' \
  --form 'image=@./first_frame.png' \
  --form-string 'prompt=바람에 머리카락이 흩날리는 장면' \
  --form-string 'resolution=720P'

 # 참조 이미지와 동작 영상
curl --fail-with-body --request POST 'https://apick.app/rest/kling/jobs' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'mode=reference' \
  --form 'reference_image=@./character.png' \
  --form 'reference_video=@./walk.mp4' \
  --form-string 'prompt=참조 이미지의 인물이 참조 영상처럼 걸으며 공원을 지나가는 장면' \
  --form-string 'duration=5'
```

pro 등급으로 10초를 만들며 프롬프트 반영 강도를 조절하는 문서 예시는 `tier=pro`, `duration=10`, `cfg_scale=0.7`, `negative_prompt=흐림, 글자, 워터마크`를 함께 보냅니다. 접수 응답은 HTTP 202와 `data.job_id`를 돌려주고 `data.charged_point`가 예약 차감됩니다.

## 오류 코드 31개 묶어 보기

문서의 오류 코드 표에는 31개가 있습니다. 상황별로 묶으면 다음과 같습니다.

| 묶음 | 코드(HTTP) |
|---|---|
| 인증·결제 | AUTH_FAILED(401), ACCESS_DISABLED(403), PAYMENT_REQUIRED(403), POINTS_INSUFFICIENT(402) |
| 입력 값 | INVALID_REQUEST·PROMPT_REQUIRED·PROMPT_TOO_LONG·MODE_INVALID·MODE_NOT_SUPPORTED·DURATION_INVALID·ASPECT_RATIO_INVALID·RESOLUTION_INVALID·TIER_INVALID·VERSION_INVALID·OPTION_NOT_SUPPORTED(모두 400) |
| 입력 파일 | SOURCE_REQUIRED·SOURCE_TOO_MANY·SOURCE_INVALID(400) |
| 중복·동시성 | IDEMPOTENCY_CONFLICT(409), TOO_MANY_ACTIVE_JOBS(429), JOB_CONFLICT(409) |
| 검수·제한 | CONTENT_REJECTED(422), RATE_LIMITED(429), TEMPORARILY_UNAVAILABLE(503) |
| 처리 결과 | TIMEOUT(408), GENERATION_FAILED(500), RESULT_EXPIRED(410), RESULT_INVALID(502), JOB_NOT_FOUND(404) |
| 내부 | BILLING_FAILED(424), INTERNAL_ERROR(500) |

코드 앞에는 모두 `APICK_VIDEO_`가 붙습니다. 문서가 따로 대처 방법을 적은 항목은 다음과 같습니다.

| 코드 | 대처(문서) |
|---|---|
| SOURCE_INVALID | 이미지가 PNG·JPEG, 10MB 이하, 300~8,192px, 종횡비 0.4~2.5인지 확인 |
| OPTION_NOT_SUPPORTED | image 모드가 아닌데 resolution을 보냈는지, 버전·모드 옵션 목록 확인 |
| CONTENT_REJECTED | 프롬프트·입력 파일·생성된 오디오가 저작권·안전 검수에서 거부. 예약 포인트 환불, 표현을 바꾸거나 오디오가 원인이면 audio=false로 재접수(지원 버전) |
| TOO_MANY_ACTIVE_JOBS | 진행 중인 작업이 끝난 뒤 접수 |
| IDEMPOTENCY_CONFLICT | 같은 키에 다른 내용. 새 작업에는 새 키 |
| TIMEOUT, GENERATION_FAILED | 포인트 환불. 같은 내용으로 재접수 가능하며 새 접수는 다시 예약 차감 |
| RATE_LIMITED, TEMPORARILY_UNAVAILABLE | Retry-After 헤더가 있으면 그 시간 뒤 재전송 |

동시에 진행할 수 있는 작업 수의 숫자는 문서에 적혀 있지 않습니다.

![Kling 영상 생성 API 오류 코드 분류](images/g-kling-video-job-api-modes-errors/05.png)

*31개 코드를 네 묶음으로 나눠 기억하기 쉽게 정리했어요.*

## MCP로 접수하기

`kling_jobs_create`로 작업을 접수하고 `kling_jobs_status`로 진행을 조회합니다. 영상 파일은 MCP 응답으로 직접 받지 않고 진행 조회 응답의 `result_url`로 REST 다운로드합니다.

## 활용 장면(기획 예시)

문서가 쓰임새로 든 항목은 패션몰 룩북 사진 영상화, 캐릭터·웹툰 홍보 영상, 이벤트 페이지 움직이는 배너, 숏폼 소재 제작입니다. 아래는 이를 바탕으로 한 기획 예시이며 실제 사례가 아닙니다.

- 룩북 영상화: 모델 컷을 mode=image 첫 프레임으로 넣고 5초 std로 접수합니다. 5초 한 건은 문서 단가로 2,050P이므로 20컷이면 41,000P가 예약됩니다.
- 캐릭터 일관성: 캐릭터 이미지를 reference_image로 넣고, 걷는 동작이 담긴 참조 영상을 reference_video로 붙입니다.
- 검수 대응: CONTENT_REJECTED가 나면 문구를 바꿔 다시 접수하되, 새 접수는 다시 포인트가 예약됩니다.

## 자주 묻는 질문

**Q. 접수한 작업을 취소할 수 있나요?**
A. 문서에는 접수하면 취소 없이 끝까지 진행되고, 실패나 시간 초과 때는 전액 환불된다고 적혀 있습니다.

**Q. 해상도를 항상 고를 수 있나요?**
A. 아닙니다. 문서의 예시 2에는 해상도를 image 모드에서만 고를 수 있고 text·reference 모드에서 보내면 오류라고 적혀 있습니다.

**Q. 결과 파일은 얼마나 받을 수 있나요?**
A. 2026-11-30 공개 화면 기준 완료 후 7일입니다. 이후에는 410이 옵니다.

**Q. 같은 요청을 재전송해도 이중 과금되나요?**
A. 같은 idempotency_key와 같은 내용이면 기존 작업을 돌려주고 추가 차감이 없다고 문서의 응답 설명에 적혀 있습니다. 내용이 다르면 409 충돌입니다.

## 마무리

Kling 영상 생성 API는 모드에 따라 보낼 파일과 허용 옵션이 갈리므로, 먼저 모드를 고르고 허용되지 않는 옵션을 보내지 않는 것이 오류를 줄이는 출발점입니다. 요금은 접수 응답의 charged_point로 확인하고, 접힌 버전별 표는 [에이픽 개발가이드](https://apick.app/dev_guide/klingjobs) 원문에서 확인하세요.

#에이픽 #apick #Kling영상생성API #클링영상생성 #AI영상생성API #이미지영상변환 #영상API오류코드 #개발가이드
