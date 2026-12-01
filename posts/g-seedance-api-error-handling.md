---
id: apick-20261130-g-seedance-api-error-handling
title: Seedance API 오류 처리, 멱등 키·환불·재시도 설계 가이드 #에이픽 #Seedance오류처리 #영상생성API재시도
labels: [Seedance API 오류 처리, Seedance 영상 생성 API, 영상 생성 API 재시도, 에이픽, Seedance idempotency_key, 영상 생성 API 오류 코드, 영상 생성 포인트 환불, seedance/jobs, AI 영상 생성 API 연동, apick]
status: ready
---
Seedance API 오류 처리는 영상 생성 API를 서비스에 붙일 때 가장 먼저 설계해야 하는 부분입니다. 에이픽의 Seedance 영상 생성 API는 작업을 접수하면 포인트를 먼저 예약 차감하고, 진행 조회로 상태를 확인한 뒤 완료되면 MP4를 내려받는 비동기 구조라서, 네트워크가 끊기거나 생성이 실패했을 때 중복 접수와 이중 과금을 어떻게 막을지가 핵심입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며, 기본 사용법보다 오류 코드 31개, idempotency_key, 환불, 재시도를 중심으로 씁니다.

![Seedance API 오류 처리 전에 보는 영상 생성 API 개발가이드 소개 화면](images/g-seedance-api-error-handling/01.png)

*개발가이드 위쪽에서 POST 주소, 전체 3개 경로, 초당 해상도별 요금을 확인한 화면입니다.*

## Seedance API 오류 처리가 갈리는 지점: 비동기 구조

문서가 설명하는 연동 흐름은 "작업을 접수하고, 진행 상황을 조회하다가, 완료되면 MP4 파일을 내려받습니다. 접수하면 취소 없이 끝까지 진행되며, 실패하거나 처리 시간이 초과되면 예약된 포인트가 자동으로 전액 환불됩니다"입니다. 경로는 세 개입니다.

| 단계 | 메서드·경로 | 성공 결과 | 비용 |
|---|---|---|---|
| 작업 접수 | POST /rest/seedance/jobs | HTTP 202와 job_id | 예약 차감 |
| 진행 조회 | GET /rest/seedance/jobs/{job_id} | HTTP 200과 현재 status | 무료 |
| 결과 다운로드 | GET /rest/seedance/jobs/{job_id}/result | MP4 파일(Range 지원) | 무료 |

오류가 생기는 지점도 이 세 단계에 맞춰 갈립니다. 접수 전에 요청 자체가 거절되는 경우, 접수는 됐지만 생성이 실패하거나 시간이 초과되는 경우, 완료 후 보관 기간이 지나 내려받지 못하는 경우입니다. 문서의 status 값은 waiting(접수만 되고 처리 시작 전), processing(처리 중), completed(정상 완료), failed(실패) 네 가지입니다. 문서는 waiting과 processing에서는 5초 간격으로 다시 조회하고 completed나 failed가 되면 멈추라고 권합니다.

## 접수 전에 거절되는 요청: 검증 오류 14개

오류 코드 31개 중 14개는 HTTP 400으로 접수 전에 거절되는 요청 검증 오류입니다. 요금은 차감되지 않습니다.

| 코드 | 의미 |
|---|---|
| APICK_VIDEO_INVALID_REQUEST | 요청 내용 확인 |
| APICK_VIDEO_PROMPT_REQUIRED | prompt 미입력 |
| APICK_VIDEO_PROMPT_TOO_LONG | prompt는 최대 2,000자 |
| APICK_VIDEO_MODE_INVALID | mode는 text, image, reference 중 하나 |
| APICK_VIDEO_MODE_NOT_SUPPORTED | 이 모델에서 지원하지 않는 mode |
| APICK_VIDEO_DURATION_INVALID | duration 값이 허용 범위 밖 |
| APICK_VIDEO_ASPECT_RATIO_INVALID | aspect_ratio가 허용 목록에 없음 |
| APICK_VIDEO_RESOLUTION_INVALID | resolution이 허용 목록에 없음 |
| APICK_VIDEO_TIER_INVALID | tier가 허용 목록에 없음 |
| APICK_VIDEO_VERSION_INVALID | 지원하지 않는 모델 버전 |
| APICK_VIDEO_OPTION_NOT_SUPPORTED | 이 모델·mode에서 지원하지 않는 옵션 |
| APICK_VIDEO_SOURCE_REQUIRED | 이 mode에는 입력 파일 필요 |
| APICK_VIDEO_SOURCE_TOO_MANY | 입력 파일 개수 초과 |
| APICK_VIDEO_SOURCE_INVALID | 입력 파일 형식이나 크기 문제 |

이 중 서비스 쪽에서 미리 막을 수 있는 것은 prompt 길이(2,000자)와 duration 범위(전체 버전 기준 2~30초), mode 값, 파일 개수·형식·크기입니다. 허용 조합은 버전·등급·모드에 따라 다르다고 문서가 반복해서 말합니다. 같은 duration이라도 2.5 버전은 최대 30초, 2.0은 15초, 1.0은 12초라는 지원 표가 있으니, 사용자가 고른 version에 맞춰 입력 상한을 바꿔 주는 것이 좋습니다. 허용값 표에 없는 조합이 정확히 무엇인지는 "선택한 버전·모드의 옵션 목록을 확인해 주세요"라는 안내 외에 이 글에서 확인된 상세표가 없습니다.

![Seedance API 오류 처리를 위한 오류 코드 갈래](images/g-seedance-api-error-handling/02.png)

*오류 코드 31개를 계정, 요청 검증, 한도, 서비스 갈래로 나눈 도해입니다.*

## 입력 파일 규격과 413

이미지·영상·오디오를 함께 보내는 mode(image, reference)에서는 파일 때문에 접수 전 거절이 가장 자주 날 것입니다. 문서에 적힌 규격은 다음과 같습니다.

| 항목 | 문서 내용 |
|---|---|
| 합계 용량 | 입력 이미지·참조 영상·참조 오디오 합계 최대 100MB. 초과하면 HTTP 413과 REQUEST_TOO_LARGE, 요금 차감 없음 |
| 이미지 형식 | PNG·JPEG·WebP |
| 영상 형식 | MP4·MOV·WebM |
| 오디오 형식 | MP3·WAV |
| 첫 프레임 이미지(image 모드) | 300~6,000px, 종횡비 0.4~2.5, 30MB 이하가 아니면 APICK_VIDEO_SOURCE_INVALID로 접수 전 거절 |
| reference_image | 기본 버전 0~30장 |
| reference_video | 기본 버전 0~10개 |
| reference_audio | 기본 버전 0~10개 |

이미지 항목에는 공용 문구가 섞여 있어 읽을 때 주의가 필요합니다. image 파라미터 설명은 "분석할 이미지 파일입니다. JPG·PNG·WEBP를 지원하며"라고 되어 있어 영상 생성의 첫 프레임이라는 용도와는 어색하고, 상단 안내의 PNG·JPEG·WebP와 표기가 다릅니다. 같은 형식을 가리키는 것으로 보이지만, 확신하지 말고 처음에는 PNG나 JPEG로 시험하세요. 또 413은 합계 용량이어서 파일 하나가 작아도 여러 개를 합치면 걸릴 수 있습니다. 클라이언트에서 합계를 먼저 계산해 업로드 전에 막으세요.

## idempotency_key: 재전송 때문에 두 번 접수하지 않으려면

접수 응답을 못 받았을 때가 가장 위험합니다. 요청은 서버에 도착해 포인트가 예약됐는데 응답만 유실되었다면, 같은 요청을 그냥 다시 보냈을 때 두 번 접수될 수 있습니다. 문서가 제공하는 장치가 idempotency_key입니다.

| 항목 | 문서 내용 |
|---|---|
| 파라미터 | idempotency_key (선택) |
| 형식 | 영문·숫자·밑줄·하이픈(`^[A-Za-z0-9_-]+$`), 최대 128자 |
| 같은 키·같은 내용 재전송 | 기존 작업을 돌려줌. data.idempotent_replay가 true, api.cost는 0 |
| 같은 키·다른 내용 | APICK_VIDEO_IDEMPOTENCY_CONFLICT (HTTP 409) |
| 새 작업 | 새 키를 쓴다 |

문서의 네 번째 사용 예시가 `promo-20261021-0001` 같은 키를 쓰는 요청을 보여 주고, "응답을 못 받았으면 같은 키·같은 내용으로 다시 보내세요"라고 안내합니다. 설계 방법을 정리하면 다음과 같습니다. 작업을 만들기 전에 서비스 쪽에서 작업 번호를 먼저 발급해 DB에 저장하고, 그 번호에서 키를 만듭니다. 접수가 실패하면 같은 번호의 키로 재전송합니다. 사용자가 prompt나 duration을 바꿔 다시 만들 때는 새 작업 번호, 즉 새 키를 씁니다. 키를 재사용하면서 내용을 바꾸는 실수가 409를 부릅니다.

![Seedance API 오류 처리와 연동 흐름, 접수·조회·다운로드 경로 화면](images/g-seedance-api-error-handling/03.png)

*스크롤 화면에서 지원 버전 표와 연동 흐름, 요금 표를 확인한 화면입니다.*

## 접수 이후의 오류와 환불

접수 뒤에 마주치는 오류의 대처는 문서의 "오류 대처" 표에 정리되어 있습니다.

| 코드(HTTP) | 문서의 대처 |
|---|---|
| APICK_VIDEO_CONTENT_REJECTED (422) | 프롬프트·입력 파일·생성된 오디오가 정책(저작권·안전) 검수에서 거부. 예약 포인트는 환불. 표현을 바꾸거나 오디오가 원인이면 audio=false로 다시 접수 |
| APICK_VIDEO_TOO_MANY_ACTIVE_JOBS (429) | 동시 진행 작업 수 초과. 진행 중인 작업이 끝난 뒤 접수 |
| APICK_VIDEO_RATE_LIMITED (429), APICK_VIDEO_TEMPORARILY_UNAVAILABLE (503) | 접수가 멈춤. Retry-After 헤더가 있으면 그 시간 뒤에 다시 전송 |
| APICK_VIDEO_TIMEOUT (408), APICK_VIDEO_GENERATION_FAILED (500) | 포인트 환불. 같은 내용으로 다시 접수 가능하나 새 접수는 다시 예약 차감 |
| APICK_VIDEO_RESULT_EXPIRED (410) | 결과 보관 기간 만료 |

그 밖에 표에 이름만 있고 별도 대처 설명이 없는 코드가 있습니다. APICK_VIDEO_JOB_NOT_FOUND(404, 작업을 찾을 수 없음), APICK_VIDEO_JOB_CONFLICT(409, 현재 작업 상태에서는 요청을 처리할 수 없음), APICK_VIDEO_RESULT_INVALID(502, 생성 결과를 확인할 수 없음), APICK_VIDEO_BILLING_FAILED(424, 결제 원장을 완료하지 못했음), APICK_VIDEO_INTERNAL_ERROR(500)입니다. 인증·계정 쪽에는 APICK_VIDEO_AUTH_FAILED(401), APICK_VIDEO_ACCESS_DISABLED(403, 이용이 제한된 계정), APICK_VIDEO_PAYMENT_REQUIRED(403, 최소 1회 결제 후 이용), APICK_VIDEO_POINTS_INSUFFICIENT(402)가 있습니다. 결제 이력 조건은 요금 안내에도 "최소 1회 결제 후 충전 포인트로 이용할 수 있습니다(무료 포인트 제외)"로 적혀 있으므로, 무료 포인트만 가진 계정에서 403이 나는 것은 정상 동작일 수 있습니다.

환불의 핵심은 실패한 작업은 예약된 포인트가 전액 환불된다는 점입니다. failed 상태의 응답 예시에는 오류 코드 APICK_VIDEO_GENERATION_FAILED와 "포인트는 환불되었습니다" 문구, result_available false가 있습니다. 반면 완료된 작업은 그대로 확정되며, 완료 뒤에는 7일 동안 반복해서 내려받을 수 있고 기간이 지나면 410입니다. 운영 측면에서는 completed를 확인하는 즉시 결과를 자체 저장소로 옮기는 작업이 필요합니다.

## 접수·폴링·다운로드 예시

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/seedance/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'aspect_ratio=16:9' \
  --form-string 'prompt=해 질 녘 해안 도로를 달리는 오픈카, 부드러운 카메라 팬' \
  --form-string 'duration=5' \
  --form-string 'resolution=1080p' \
  --form-string 'audio=false' \
  --form-string 'idempotency_key=promo-20261021-0001'
```

아래 Python은 문서의 경로와 상태 값으로 만든 예시이며 에이픽 제공 코드가 아닙니다.

```python
import os
import time
import requests

BASE = "https://apick.app/rest/seedance/jobs"
HEAD = {"Authorization": "Bearer " + os.environ.get("APICK_API_KEY", "YOUR_API_KEY")}

def submit(prompt: str, key: str):
    r = requests.post(BASE, headers=HEAD, timeout=30, files={
        "prompt": (None, prompt), "duration": (None, "5"),
        "idempotency_key": (None, key),   # 작업 번호에서 만든 키. 재전송 때 같은 값을 쓴다
    })
    if r.status_code in (429, 503):       # RATE_LIMITED, TEMPORARILY_UNAVAILABLE
        return None, int(r.headers.get("Retry-After", "30"))
    r.raise_for_status()                  # 문서: 접수 성공은 HTTP 202
    return r.json()["data"]["job_id"], 0

def wait_and_download(job_id: str, out_path: str):
    while True:
        d = requests.get(f"{BASE}/{job_id}", headers=HEAD, timeout=30).json()["data"]
        if d["status"] == "completed":
            break
        if d["status"] == "failed":
            return d.get("error")         # 포인트는 환불됨
        time.sleep(5)                     # 문서 권장: 5초 간격
    r = requests.get(f"{BASE}/{job_id}/result", headers=HEAD, timeout=120)
    if r.status_code == 200 and r.headers.get("Content-Type", "").startswith("video/mp4"):
        open(out_path, "wb").write(r.content)
        return None
    return {"status": r.status_code}      # 410 이면 보관 기간 만료
```

![Seedance API 오류 처리, 멱등 키 재전송 순서](images/g-seedance-api-error-handling/04.png)

*작업 번호에서 키를 만들고 같은 키로 재전송하는 순서 도해입니다.*

## 요금: 예약 차감과 실제 차감액

초당 요금은 480p 560P, 720p 1,250P, 1080p 2,810P입니다. 접수 시 duration × 초당 포인트를 예약 차감하며 5초 예시는 각각 2,800P, 6,250P, 14,050P로 문서 표와 일치합니다. 여기서 오류 처리와 관련해 세 가지를 확인하세요.

- 접수 응답에는 point_per_second, charged_point, price_source가 있고, price_source가 live면 접수 시점의 실시간 견적, table이면 기본 단가표로 계산했다는 뜻입니다. 같은 요청이라도 견적이 바뀌면 단가가 달라질 수 있다고 문서가 설명하므로 실제 차감액은 api.cost로 확인합니다.
- 표에는 해상도별 초당 단가만 있고 standard, fast, mini, pro 등급별 단가는 적혀 있지 않습니다. 등급을 바꿨을 때의 비용은 접수 응답의 값으로 확인해야 합니다.
- 진행 조회와 다운로드는 무료입니다. 폴링을 많이 해도 포인트가 줄지 않지만, 문서가 5초 간격을 권하는 점은 지키세요.

시험용 호출 비용은 단순 산식으로 계산해 두는 것이 좋습니다. 480p 5초를 20번 시험하면 2,800P × 20 = 56,000P입니다. 실패한 작업은 환불되고 완료된 작업은 확정되므로, 시험 때는 짧은 duration과 낮은 해상도로 오류 경로를 먼저 확인하는 구성을 권합니다.

## 문서에서 확인되지 않거나 어긋나는 점

- 생성에 걸리는 평균 시간이나 최대 대기 시간은 이 문서에 적혀 있지 않습니다. 폴링 한도는 서비스 쪽에서 정하고, 시간 초과는 APICK_VIDEO_TIMEOUT으로 환불된다는 안내에 의존하세요.
- 응답 필드 설명의 data.model 허용값에 seedance, veo, kling이 함께 나옵니다. 여러 영상 생성 API가 공유하는 설명으로 보이며, 이 API의 요청 파라미터에는 모델을 고르는 항목이 없습니다.
- 접수는 취소 없이 끝까지 진행된다고 하므로 사용자 화면에 "취소" 버튼을 만들 수 없습니다.
- 접수 응답의 api.cost는 예약 차감액(예시 6,250)이고, 완료 조회 응답의 api.cost는 0입니다. 두 값을 합산하지 마세요.

## 활용 장면 (기획 예시)

아래는 문서를 바탕으로 한 기획 예시이며 실제 이용 사례가 아닙니다. 숏폼 소재 제작 서비스가 사용자 요청마다 작업 번호를 만들고, 번호에서 idempotency_key를 만들어 접수합니다. 응답 유실 시 같은 키로 재전송하고, 429가 오면 Retry-After만큼 쉽니다. failed가 오면 사용자에게 "포인트가 환불되었습니다"를 보여 주고, completed가 오면 즉시 MP4를 자체 저장소에 복사합니다. 문서는 생성된 영상의 이용 범위나 저작권 처리를 설명하지 않으므로, 서비스 약관과 이용 정책을 별도로 확인해야 합니다.

![Seedance API 오류 처리에 쓰는 오류 코드 수와 보관 기간](images/g-seedance-api-error-handling/05.png)

*오류 코드 수, 키 길이, 결과 보관 기간을 정리한 도해입니다.*

## 자주 묻는 질문

**접수 후 취소할 수 있나요?**
문서는 접수하면 취소 없이 끝까지 진행된다고 설명합니다.

**응답을 못 받았는데 다시 보내도 되나요?**
같은 idempotency_key와 같은 내용이면 기존 작업이 돌아오고 api.cost는 0입니다. 키 없이 다시 보내면 중복 접수될 수 있습니다.

**생성이 실패하면 포인트는 어떻게 되나요?**
failed나 timeout은 예약 포인트가 전액 환불된다고 문서에 적혀 있습니다.

**콘텐츠 정책으로 거부되면요?**
APICK_VIDEO_CONTENT_REJECTED(422)이며 예약 포인트는 환불됩니다. 표현을 바꾸거나 audio=false로 다시 접수하라는 안내가 있습니다.

**결과는 얼마나 보관되나요?**
완료 후 7일 동안 반복 다운로드할 수 있습니다.

## 정리와 공식 문서 링크

Seedance 영상 생성 API는 접수, 진행 조회, 다운로드 세 단계의 비동기 구조이고, 오류 처리는 접수 전 검증(14개 코드), 재전송을 위한 idempotency_key, 접수 후의 환불·재시도 안내, 7일 보관 기간으로 나눠 설계하면 됩니다. 단가와 규칙은 2026-11-30 공개 문서 기준이며 실제 차감액은 api.cost로 확인하세요.

- [Seedance 영상 생성 API 개발가이드](https://apick.app/dev_guide/seedancejobs)
- [API 시작하기·인증](https://apick.app/dev_guide/start)
- [테스트 API 안내](https://apick.app/dev_guide/test_api)
- [에이픽 바로가기](https://apick.app)

#에이픽 #apick #SeedanceAPI오류처리 #Seedance영상생성API #멱등키 #영상생성API재시도 #오류코드 #idempotency_key
