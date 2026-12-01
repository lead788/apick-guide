---
id: apick-20261130-g-gemini-omni-video-job-api
title: Gemini Omni 영상 생성 API, 작업 접수부터 MP4 다운로드까지 #에이픽 #GeminiOmni영상생성API #AI영상생성
labels: [Gemini Omni 영상 생성 API, AI 영상 생성 API, 이미지 영상 변환, 에이픽, Gemini Omni API, 텍스트 영상 변환 API, 이미지 영상 변환 API, 영상 생성 API 요금, idempotency_key, apick]
status: ready
---
Gemini Omni 영상 생성 API는 텍스트나 이미지를 보내 10초 길이의 영상을 만드는 비동기 작업형 API입니다. 호출 한 번으로 영상이 바로 돌아오는 방식이 아니라 작업을 접수하고, 진행 상태를 조회하고, 완료되면 MP4 파일을 내려받는 세 단계로 쓰기 때문에, 처음 연동하는 개발자는 경로와 상태 값부터 확인해야 합니다. 이 글은 에이픽 개발가이드의 'Gemini Omni 영상 생성 AI' 문서를 정리해 접수·조회·다운로드 흐름, 파라미터, 요금 계산을 설명합니다.

이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리한 설명서입니다. 영상을 실제로 생성한 후기가 아니며, 결과물의 품질은 이 글에서 다루지 않습니다. 문서에 없는 내용은 없다고 밝혔습니다. 원문은 [에이픽 Gemini Omni 개발가이드](https://apick.app/dev_guide/geminijobs)에 있습니다.

![Gemini Omni 영상 생성 API 개발가이드 첫 화면](images/g-gemini-omni-video-job-api/01.png)

*개발가이드 첫 화면에서 접수 주소와 초당 요금 요약을 볼 수 있어요.*

## Gemini Omni 영상 생성 API 한눈에 보기

문서는 이 API를 "한 번의 요청으로 10초 영상까지" 만드는 도구로 소개합니다. 텍스트·이미지·참조 이미지를 넣고 원하는 버전을 고르면 10초 영상이 만들어지며, 도입 효과로 이미지 자산의 영상 소재 전환, 참조 이미지로 화면 분위기 유지, 고정 길이라 편집이 간단하다는 점을 듭니다. 쓰임새로는 매장·서비스 홍보 영상, 블로그·릴스 이미지 영상화, 신제품 소개 클립, 상세페이지 동영상 소재가 적혀 있습니다.

| 항목 | 값 |
|---|---|
| 접수 주소 | POST https://apick.app/rest/gemini/jobs |
| 경로 수 | 3개 |
| 인증 | Authorization: Bearer 키 |
| 요청 형식 | 접수는 multipart/form-data, 조회·다운로드는 GET |
| 응답 | JSON 또는 MP4 파일 |
| 요금 | 초당 570P |
| 이용 조건 | 최소 1회 결제 후 충전 포인트로 이용(무료 포인트 제외) |

## 연동 흐름: 접수, 조회, 다운로드 3경로

문서의 연동 흐름은 작업을 접수하고 진행을 조회하다가 완료되면 MP4를 내려받는 순서입니다. 접수한 작업은 취소 없이 끝까지 진행되며, 실패하거나 처리 시간이 초과되면 예약된 포인트가 자동으로 전액 환불됩니다.

| 순서 | 메서드 | 경로 | 기능 | 성공 결과 |
|---|---|---|---|---|
| 1 | POST | /rest/gemini/jobs | 영상 작업 접수 | HTTP 202와 job_id |
| 2 | GET | /rest/gemini/jobs/{job_id} | 진행 조회(무료) | HTTP 200과 현재 status |
| 3 | GET | /rest/gemini/jobs/{job_id}/result | MP4 다운로드(무료, Range 지원) | job_id.mp4 |

진행 조회는 5초 간격을 권장하며 status가 completed나 failed가 되면 멈춥니다. 문서에 나온 상태 값은 waiting, completed, failed 세 가지입니다. 다운로드는 `result_available`이 true일 때 인증 헤더와 함께 호출하며, 완료 후 7일 동안 반복해서 받을 수 있고 Range 헤더로 일부 구간만 받을 수도 있습니다(HTTP 206). 기간이 지나면 `APICK_VIDEO_RESULT_EXPIRED`(410)가 옵니다.

![Gemini Omni 영상 생성 API 접수 조회 다운로드 흐름](images/g-gemini-omni-video-job-api/02.png)

*접수에서 다운로드까지 세 경로를 순서대로 정리했어요.*

## 작업 접수 요청 파라미터

접수 요청의 파라미터는 11개이고 필수는 prompt 하나입니다.

| 이름 | 필수 | 설명(문서 기준) |
|---|---|---|
| prompt | 필수 | 장면·동작·카메라 움직임 설명. 최대 2,000자 |
| version | 선택 | flash(기본), 1.1, 1.2. 생략하면 flash를 쓰며 다른 버전으로 자동 변경하지 않음 |
| mode | 선택 | text(기본), image(첫 프레임 이미지), reference(참조 이미지·영상) |
| duration | 선택 | 영상 길이(초). 전체 범위 10~10, 즉 10초 고정 |
| aspect_ratio | 선택 | 16:9 또는 9:16 |
| resolution | 선택 | 720p 하나만 허용 |
| idempotency_key | 선택 | 중복 접수·과금 방지 키. 최대 128자, 영문·숫자·밑줄·하이픈 |
| image | 조건부 | mode=image일 때의 이미지 파일. JPG·PNG·WEBP |
| reference_image | 조건부 | reference 모드의 참조 이미지 0~3장. 파일 본문을 첨부 |
| audio | 선택 | 오디오 생성 여부. 이 문서의 표에서는 모든 조합이 오디오 미지원(audio=false) |

입력 이미지 조건은 PNG·JPEG·WebP, 가로·세로 300~8,192px, 종횡비 0.4~2.5, 30MB 이하입니다. 같은 항목 이름을 반복하면 여러 파일이 되며 예로 reference_image를 3번 보내는 방식이 적혀 있습니다.

### 입력 방식 고르기

| 원하는 작업 | 선택할 모드와 입력 |
|---|---|
| 텍스트로 영상 생성 | mode=text, prompt만 입력 |
| 이미지로 영상 생성 | mode=image, 첫 프레임 이미지와 텍스트 |
| 영상으로 영상 생성 | mode=reference, 참조 영상을 받는 버전만 가능 |
| 여러 소재로 영상 생성 | mode=reference, 지원 버전에서 참조 이미지·영상·오디오 조합 |

문서는 '영상 참조'가 기존 영상을 그대로 편집하는 기능이 아니라 업로드한 영상의 동작과 흐름을 참고해 새 영상을 만드는 기능이라고 못박습니다. 다만 flash·1.1·1.2 버전 표에는 참조 이미지 1~3개만 적혀 있어, 이 세 버전에서 영상 참조가 가능한지는 문서에 나와 있지 않습니다.

## 버전별 지원 옵션과 요금 표

문서의 버전 표에서 flash, 1.1, 1.2 세 버전 모두 standard 등급이고 세부 값이 같습니다.

| 모드 | 길이 | 해상도·요금 | 화면 비율 | 오디오 | 참조 이미지 |
|---|---|---|---|---|---|
| text | 10초 | 720p, 570P/초 | 16:9 · 9:16 | 미지원 | 해당 없음 |
| image | 10초 | 720p, 570P/초 | 입력 이미지 기준, 지정값 무시 | 미지원 | 해당 없음 |
| reference | 10초 | 720p, 570P/초 | 입력 이미지 기준, 지정값 무시 | 미지원 | 1~3개 |

![Gemini Omni 영상 생성 API 버전별 옵션과 요금 표 화면](images/g-gemini-omni-video-job-api/03.png)

*스크롤한 아래쪽 화면에서 버전별 옵션 표 영역이 이어져요.*

미지원 버전은 `APICK_VIDEO_VERSION_INVALID`, 미지원 옵션 조합은 해당 옵션 오류로 과금 전에 중단된다고 합니다. 문서의 요청 예는 `{"version":"flash","mode":"text","prompt":"바닷가를 달리는 자전거"}`입니다.

## 요금 계산과 예약 차감

문서는 접수할 때 duration × 초당 포인트를 예약 차감하고, 완료되면 그대로 확정, 실패하거나 시간이 초과되면 전액 환불한다고 설명합니다. 진행 조회와 다운로드는 무료입니다.

계산해 보면 길이가 10초로 고정이고 단가가 570P/초이므로 한 건은 570 × 10 = 5,700P입니다. 문서의 접수 응답 예시에서도 point_per_second 570, charged_point 5,700, api.cost 5,700이 적혀 있습니다. 이 글에서 짚어 둘 점은 문서 안의 다른 숫자입니다. 상단 요금 요약에는 "예: 5초 2,850P"가 있고 요금 표의 '10초 예시' 칸에는 2,850P가 적혀 있는데, 10초 기준으로는 5,700P가 맞는 계산입니다. 길이가 10초로 고정된 API라서 5초 예시는 실제 선택지가 아니므로, 실제 차감액은 접수 응답의 `charged_point`와 `point_per_second`, `api.cost`로 확인하라는 문서의 안내를 기준으로 삼는 것이 안전합니다. `price_source`가 live면 접수 시점 실시간 견적, table이면 견적 실패로 기본 단가표를 적용한 경우입니다.

아래는 문서 값으로 계산한 기획 예시이며 실제 사례가 아닙니다. 상품 소개 클립 12건을 만든다면 12 × 5,700 = 68,400P가 예약됩니다.

## 호출 예시

키는 `YOUR_API_KEY`로 표기했습니다.

```bash
 # 1) 작업 접수
curl --fail-with-body --request POST 'https://apick.app/rest/gemini/jobs' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form-string 'prompt=비 오는 밤 골목을 걷는 인물, 반사된 네온 간판' \
  --form-string 'duration=10' \
  --form-string 'idempotency_key=clip-0001'

 # 2) 진행 조회 (5초 간격 권장)
curl --fail-with-body --request GET "https://apick.app/rest/gemini/jobs/${APICK_JOB_ID}" \
  --header "Authorization: Bearer YOUR_API_KEY"

 # 3) 완료 후 MP4 받기
curl --fail-with-body --request GET "https://apick.app/rest/gemini/jobs/${APICK_JOB_ID}/result" \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --dump-header response.headers --output result.bin
```

문서는 다운로드 응답을 받으면 먼저 Content-Type을 확인하라고 안내합니다. 정상은 파일 본문이고 실패하면 JSON 오류가 올 수 있기 때문입니다. 완료 응답에는 `result_expires_at`(완료 후 7일), `result_url`, `created_at`, `completed_at`이 담기고, 실패 응답에는 `error.code`와 `error.message`가 담깁니다.

## 오류 코드와 대처

| 코드 | 대처(문서 기준) |
|---|---|
| APICK_VIDEO_SOURCE_INVALID | 이미지 형식·크기·해상도·종횡비 확인 |
| APICK_VIDEO_RESOLUTION_INVALID | 해상도는 720p만 지원 |
| APICK_VIDEO_OPTION_NOT_SUPPORTED | 길이는 10초만 허용, 버전·모드 옵션 확인 |
| APICK_VIDEO_CONTENT_REJECTED | 저작권·안전 검수에서 거부. 예약 포인트 환불, 표현을 바꿔 재접수 |
| APICK_VIDEO_TOO_MANY_ACTIVE_JOBS | 동시 진행 작업 수 초과. 끝난 뒤 접수 |
| APICK_VIDEO_IDEMPOTENCY_CONFLICT | 같은 키로 다른 내용을 보냄. 새 작업에는 새 키 |
| APICK_VIDEO_TIMEOUT, APICK_VIDEO_GENERATION_FAILED | 포인트 환불. 같은 내용으로 재접수 가능하며 새 접수는 다시 예약 차감 |
| APICK_VIDEO_RATE_LIMITED, APICK_VIDEO_TEMPORARILY_UNAVAILABLE | Retry-After 헤더가 있으면 그 시간 뒤 재전송 |

동시 진행 가능한 작업 수의 구체적인 숫자는 문서에 적혀 있지 않습니다. 인증·포인트 오류는 다른 에이픽 API와 같이 401(키·허용 IP·비활성 계정), HTTP 200의 포인트 부족, 424 등이 안내되며, 무료 포인트로는 이 서비스를 쓸 수 없다는 문구(최소 1회 결제)도 있습니다.

![Gemini Omni 영상 생성 API 길이 해상도 요금 수치](images/g-gemini-omni-video-job-api/04.png)

*문서의 고정값과 10초 한 건 계산값을 한 장에 모았어요.*

## MCP로 접수하기

문서에는 MCP 항목도 있습니다. `gemini_jobs_create`로 작업을 접수하고 `gemini_jobs_status`로 진행 상황을 조회하며, 영상 파일은 MCP 응답으로 직접 받지 않고 진행 조회 응답의 `result_url`로 REST 다운로드합니다. 자세한 내용은 MCP 연동 가이드와 /mcp/ai 안내를 보라고 되어 있습니다.

![Gemini Omni 영상 생성 API 연동 체크리스트](images/g-gemini-omni-video-job-api/05.png)

*문서 내용에서 서버가 챙길 항목만 추렸어요.*

## 자주 묻는 질문

**Q. 영상 길이를 5초로 만들 수 있나요?**
A. 문서의 duration 범위는 10~10이고 오류 코드 설명에도 길이는 10초만 허용한다고 적혀 있습니다.

**Q. 오디오가 들어간 영상을 만들 수 있나요?**
A. audio 파라미터는 있지만 이 문서의 버전 표에서는 flash·1.1·1.2 모두 오디오 미지원(audio=false)입니다.

**Q. 접수한 작업을 중간에 취소할 수 있나요?**
A. 문서에는 접수하면 취소 없이 끝까지 진행된다고 적혀 있습니다. 실패나 시간 초과 때는 전액 환불됩니다.

**Q. 같은 요청을 실수로 두 번 보내면요?**
A. 같은 idempotency_key로 같은 내용을 다시 보내면 기존 작업을 돌려주고(idempotent_replay true) api.cost는 0입니다. 내용이 다른데 같은 키를 쓰면 충돌 오류가 납니다.

**Q. 생성된 영상은 얼마나 보관되나요?**
A. 완료 후 7일 동안 다운로드할 수 있습니다. 2026-11-30 공개 화면 기준이며, 만료되면 410이 옵니다.

## 마무리

Gemini Omni 영상 생성 API는 접수·조회·다운로드 세 경로와 10초·720p 고정, 570P/초라는 숫자만 먼저 기억하면 설계가 단순해집니다. 중복 접수를 막는 idempotency_key와 5초 간격 조회, 7일 안의 다운로드를 서버 코드에 넣고, 저작권·안전 검수에서 거부될 수 있다는 점도 고려하세요. 공식 원문은 [에이픽 개발가이드](https://apick.app/dev_guide/geminijobs)에서 확인할 수 있습니다.

#에이픽 #apick #GeminiOmni #AI영상생성API #영상생성API #이미지영상변환 #비동기작업API #개발가이드
