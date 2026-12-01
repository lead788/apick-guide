---
id: apick-20261130-g-veo-video-api-price-calc
title: Veo 영상 생성 API 사용법, 3.1 standard·fast·lite 초당 요금 계산 #에이픽 #Veo영상생성API #AI영상생성
labels: [Veo 영상 생성 API, AI 영상 생성 API, Veo 3.1, 에이픽, Veo 3.1 API, 텍스트 영상 변환 API, 이미지 영상 변환 API, 영상 생성 API 요금, veo jobs, apick]
status: ready
---
짧은 영상 컷 하나를 시험해 보려고 촬영 일정을 잡는 대신, 장면 설명과 길이만 정해서 보내고 MP4를 받는 방식이 Veo 영상 생성 API입니다. 에이픽의 Veo 영상 생성 API는 3.1 버전의 standard·fast·lite 세 등급으로 텍스트, 첫 프레임 이미지, 참조 이미지를 입력받아 4·6·8초 영상을 만드는 작업형 API입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 요금이 초당 포인트로 계산되기 때문에 등급·길이·해상도 조합별 비용표를 직접 계산해 보여 드리고, 접수·조회·다운로드 순서와 오류 코드, 문서 안에서 어긋나 보이는 부분까지 정리합니다.

![Veo 영상 생성 API 개발가이드, POST 주소와 초당 요금](images/g-veo-video-api-price-calc/01.png)

*개발가이드 위쪽에서 3.1 standard·fast·lite 영상 생성 소개와 POST 주소, 초당 요금을 확인한 화면입니다.*

## Veo 영상 생성 API 호출 개요

영상 생성은 시간이 걸리므로 한 번의 호출로 끝나지 않고 세 단계로 나뉩니다. 작업을 접수하고, 진행 상황을 조회하다가, 완료되면 MP4를 내려받습니다. 접수하면 취소 없이 끝까지 진행되고, 실패하거나 처리 시간이 초과되면 예약된 포인트가 자동으로 전액 환불됩니다.

| 단계 | 메서드·경로 | 응답 | 요금 |
|---|---|---|---|
| 1. 작업 접수 | POST `/rest/veo/jobs` | HTTP 202와 `job_id` | duration × 초당 포인트를 예약 차감 |
| 2. 진행 조회 | GET `/rest/veo/jobs/{job_id}` | HTTP 200과 현재 `status` | 무료 |
| 3. 결과 다운로드 | GET `/rest/veo/jobs/{job_id}/result` | `video/mp4` 파일 (`<job_id>.mp4`) | 무료, Range 지원 |

모든 요청은 Bearer 인증을 쓰며 접수는 multipart/form-data입니다. 결과는 완료 후 7일 동안 반복해서 내려받을 수 있고, Range 헤더로 일부 구간만 받을 수도 있습니다(HTTP 206). 기간이 지나면 `APICK_VIDEO_RESULT_EXPIRED`(410)입니다. 문서가 소개하는 쓰임은 퍼포먼스 소재 비교 테스트, SNS 숏폼 오프닝 컷, 상품 상세 페이지의 움직이는 장면, 발표 자료용 장면 영상입니다.

## 입력 방식 세 가지: text, image, reference

`mode` 파라미터가 입력 방식을 정합니다. 문서는 같은 제품이라도 버전에 따라 받을 수 있는 소재가 다르다고 알리고, "영상 참조"는 기존 영상을 그대로 편집하는 기능이 아니라 업로드한 영상의 동작과 흐름을 참고해 새 영상을 만드는 기능이라고 선을 긋습니다.

| 원하는 작업 | 선택할 mode와 입력 | 3.1에서의 제약 |
|---|---|---|
| 텍스트로 영상 생성 | `mode=text`, `prompt`만 입력 | 4·6·8초 |
| 이미지로 영상 생성 | `mode=image`, 첫 프레임 이미지 `image`와 텍스트, 마지막 프레임 `last_image`는 선택 | 4·6·8초 |
| 참조 이미지로 주체 지정 | `mode=reference`, `reference_image` 1~3장 | standard 등급만, 8초만, 화면 비율은 입력 이미지 기준(지정값 무시) |

![Veo 영상 생성 API 등급별 초당 요금과 8초 영상 비용](images/g-veo-video-api-price-calc/02.png)

*standard, fast, lite 세 등급의 초당 포인트와 8초 영상 한 건의 예약 차감액을 비교한 도해입니다.*

## 등급별 조건 매트릭스 (3.1 기준)

`version`은 생략하면 3.1이며 다른 버전으로 자동 변경하지 않습니다. 문서의 버전별 표를 하나로 합쳤습니다. 가격은 모든 해상도에서 같고 등급과 초수로만 결정됩니다.

| 모드·등급 | 초당 포인트 | 해상도 | 오디오 | 추가 옵션 |
|---|---|---|---|---|
| text·standard | 900P | 720p·1080p·4k | 선택 가능(기본 true) | `negative_prompt`, `seed` |
| text·fast | 360P | 720p·1080p·4k | 선택 가능(기본 true) | `negative_prompt`, `seed` |
| text·lite | 230P | 720p·1080p | 항상 포함(`audio=true`) | `seed` |
| image·standard | 900P | 720p·1080p·4k | 선택 가능 | `negative_prompt`, `seed`, 마지막 프레임 |
| image·fast | 360P | 720p·1080p·4k | 선택 가능 | `negative_prompt`, `seed`, 마지막 프레임 |
| image·lite | 230P | 720p·1080p | 항상 포함 | `seed`, 마지막 프레임 |
| reference·standard | 900P | 720p·1080p·4k | 선택 가능 | `negative_prompt`, `seed`, 참조 이미지 1~3개 |

text와 image 모드의 화면 비율은 16:9와 9:16이며, 길이는 4·6·8초(기본 8초)입니다. 1080p와 4k는 8초만 허용되고, reference 모드는 해상도와 관계없이 8초만 허용됩니다. 요금은 접수 시점에 실시간으로 확정되며 표의 금액은 기준 단가입니다. 실제 차감 포인트는 접수 응답의 `charged_point`와 `point_per_second`로 확인하라는 안내가 있고, `price_source`가 `live`면 실시간 견적, `table`이면 기본 단가표로 계산했다는 뜻입니다.

## 등급·길이별 요금 계산표

초당 포인트에 초수를 곱하면 한 건의 예약 차감액이 됩니다. 아래는 문서의 단가로 계산한 값이며 실제 차감은 응답의 `charged_point`로 확인하세요.

| 등급 | 4초 | 6초 | 8초 |
|---|---|---|---|
| standard (900P/초) | 3,600P | 5,400P | 7,200P |
| fast (360P/초) | 1,440P | 2,160P | 2,880P |
| lite (230P/초) | 920P | 1,380P | 1,840P |

문서 예시의 8초 standard 1080p는 900 × 8 = 7,200P로 `charged_point` 7,200과 일치합니다. 시안을 여러 개 만들 때는 fast 4초 720p가 1,440P로 가장 가볍고, 같은 장면을 standard 8초로 만들면 7,200P라 5배입니다. 이 비교는 단가표 계산이며 화질 차이는 문서에 수치로 적혀 있지 않습니다.

## 요청 파라미터 14개

필수는 `prompt` 하나입니다.

| 이름 | 필수 | 허용값·범위 | 설명 |
|---|---|---|---|
| `prompt` | 필수 | 최대 2,000자 | 장면·동작·카메라 움직임 |
| `version` | 선택 | `3.1` | 생략하면 3.1 |
| `mode` | 선택 | `text` `image` `reference` | 기본 text |
| `tier` | 선택 | `standard` `fast` `lite` | 품질·속도 등급 |
| `duration` | 선택 | 4~8 | 3.1은 4·6·8초 |
| `aspect_ratio` | 선택 | `16:9` `9:16` | reference는 지정값 무시 |
| `resolution` | 선택 | `720p` `1080p` `4k` | lite는 4k 불가 |
| `audio` | 선택 | true/false | lite는 항상 true |
| `negative_prompt` | 선택 | 최대 1,000자 | 빼고 싶은 요소. 미지원 등급에서는 무시 |
| `seed` | 선택 | 0~2147483647 | 같은 입력에서 비슷한 결과를 얻기 위한 값 |
| `idempotency_key` | 선택 | 128자 이하, `^[A-Za-z0-9_-]+$` | 같은 요청 재전송 시 중복 접수·과금 방지 |
| `image` | 조건부 | PNG·JPEG·WebP | image 모드의 첫 프레임 |
| `last_image` | 선택 | 이미지 1장 | image 모드의 마지막 프레임 |
| `reference_image` | 조건부 | 1~3장 | reference 모드 필수 |

입력 이미지는 PNG·JPEG·WebP, 가로·세로 128~8,192px, 종횡비 0.25~4, 50MB 이하입니다. 업로드 용량의 합계는 최대 100MB이며 넘으면 HTTP 413과 `REQUEST_TOO_LARGE`가 오고 요금은 차감되지 않습니다. 지원하지 않는 옵션을 보내면 과금 전에 중단됩니다. 예를 들어 `cfg_scale`을 보내면 `APICK_VIDEO_OPTION_NOT_SUPPORTED`입니다.

## 호출 예시

아래 요청은 문서의 사용 예시를 옮긴 것입니다.

```bash
# 1) 8초 1080p 텍스트 영상 (charged_point = 8 × 900)
curl --fail-with-body --request POST 'https://apick.app/rest/veo/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=안개 낀 새벽 숲을 가로지르는 드론 샷, 시네마틱 조명' \
  --form-string 'duration=8' \
  --form-string 'resolution=1080p'

# 2) 첫 프레임 이미지로 6초 영상
curl --fail-with-body --request POST 'https://apick.app/rest/veo/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'mode=image' \
  --form 'image=@./first_frame.jpg' \
  --form-string 'prompt=카메라가 서서히 줌아웃되며 전경이 드러나는 장면' \
  --form-string 'duration=6'

# 3) 빠른 시안: fast 등급 4초, 빼고 싶은 요소 지정
curl --fail-with-body --request POST 'https://apick.app/rest/veo/jobs' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=안개 낀 새벽 숲을 가로지르는 드론 샷' \
  --form-string 'tier=fast' \
  --form-string 'duration=4' \
  --form-string 'resolution=720p' \
  --form-string 'negative_prompt=사람, 글자, 로고' \
  --form-string 'seed=42'
```

![Veo 영상 생성 API 버전별 옵션과 요금 표, 요청 예시](images/g-veo-video-api-price-calc/03.png)

*스크롤 화면에서 버전·모드·등급별 지원 옵션과 초당 요금 표, 요청 예시를 확인한 화면입니다.*

## 진행 조회와 다운로드

접수 응답은 HTTP 202이며 `job_id`, `status`(처음에는 `waiting`), `model`, `mode`, `version`, `tier`, `duration`, `aspect_ratio`, `resolution`, `audio`, `point_per_second`, `charged_point`, `price_source`를 담습니다. 진행 조회는 같은 필드를 쓰고 5초 간격을 권장합니다. 상태는 `waiting`, `processing`, `completed`, `failed` 네 가지이며 `completed`나 `failed`가 되면 멈춥니다. 완료되면 `result_available`이 true가 되고 `result_url`과 `result_expires_at`이 채워집니다. 실패하면 `error.code`와 `error.message`가 오고 포인트는 환불됩니다.

아래는 이 글을 위해 문서의 필드로 만든 Python 예시이며 에이픽 제공 코드가 아닙니다.

```python
import time
import requests

def wait_for_video(job_id, headers, interval=5):
    while True:
        data = requests.get(
            f"https://apick.app/rest/veo/jobs/{job_id}", headers=headers, timeout=30
        ).json()["data"]
        if data["status"] == "completed":
            return data["result_url"]            # 이 주소로 MP4 다운로드(인증 헤더 필요)
        if data["status"] == "failed":
            raise RuntimeError(data["error"]["code"])   # 포인트는 환불됨
        time.sleep(interval)
```

다운로드는 `result_available`이 true일 때 같은 인증 헤더로 `result_url`을 호출합니다. MCP로는 `veo_jobs_create`와 `veo_jobs_status`가 있으며, 영상 파일은 MCP 응답으로 직접 받지 않고 진행 조회 응답의 `result_url`로 REST 다운로드한다고 문서가 안내합니다.

## 오류 코드와 대처

이 API의 오류 코드는 31개입니다. 자주 만나게 될 항목을 골랐습니다.

| 코드 | HTTP | 문서의 대처 |
|---|---|---|
| `APICK_VIDEO_DURATION_INVALID` | 400 | `duration`은 4·6·8만 됩니다. reference나 1080p·4k이면 8로 보냄 |
| `APICK_VIDEO_OPTION_NOT_SUPPORTED` | 400 | 선택한 버전·모드의 옵션 목록을 확인(예: `cfg_scale`) |
| `APICK_VIDEO_CONTENT_REJECTED` | 422 | 프롬프트·입력 파일·생성된 오디오가 정책 검수에서 거부됨. 예약 포인트는 환불. 표현을 바꾸거나 오디오가 원인이면 `audio=false`로 재접수(지원 버전) |
| `APICK_VIDEO_TOO_MANY_ACTIVE_JOBS` | 429 | 동시 진행 작업 수 초과. 진행 중인 작업이 끝난 뒤 접수 |
| `APICK_VIDEO_IDEMPOTENCY_CONFLICT` | 409 | 같은 `idempotency_key`로 다른 내용을 보냄. 새 작업에는 새 키 |
| `APICK_VIDEO_TIMEOUT`, `APICK_VIDEO_GENERATION_FAILED` | 408, 500 | 포인트 환불. 같은 내용으로 다시 접수할 수 있으며 새 접수는 다시 예약 차감 |
| `APICK_VIDEO_RATE_LIMITED`, `APICK_VIDEO_TEMPORARILY_UNAVAILABLE` | 429, 503 | `Retry-After` 헤더가 있으면 그 시간 뒤에 다시 보냄 |
| `APICK_VIDEO_RESULT_EXPIRED` | 410 | 결과 보관 기간(7일) 만료 |

그 밖에 인증(401), 이용 제한 계정(403), 최소 1회 결제 전(403, `APICK_VIDEO_PAYMENT_REQUIRED`), 포인트 부족(402), 프롬프트 누락·길이 초과, 모드·해상도·등급·비율 값 오류, 입력 파일 누락·개수 초과·형식 오류, 작업 없음(404) 등이 있습니다. 문서는 이 API가 최소 1회 결제 후 충전 포인트로 이용할 수 있다고 적고 있고, 무료 포인트는 제외됩니다.

## 활용 장면 (기획 예시)

아래는 문서의 값으로 만든 기획 예시이며 실제 이용 사례나 성과가 아닙니다. 쇼핑몰 마케터가 상품 상세 페이지의 도입 장면 시안 10개를 비교한다고 가정합니다. 먼저 fast 4초 720p로 10개를 만들면 1,440P × 10 = 14,400P입니다. 그중 두 개를 골라 standard 8초 1080p로 다시 만들면 7,200P × 2 = 14,400P가 더해져 합계 28,800P입니다. 같은 `seed`와 입력으로 다시 접수하면 비슷한 결과를 얻기 쉽지만, 새 접수는 다시 예약 차감됩니다. 시안 단계에서는 짧은 길이와 낮은 등급을 쓰고, 확정 단계에서만 높은 등급을 쓰는 순서가 포인트를 아끼는 방법입니다.

![Veo 영상 생성 API 접수 조회 다운로드 순서](images/g-veo-video-api-price-calc/04.png)

*작업 접수, 진행 조회, MP4 다운로드, 실패 환불로 이어지는 흐름을 정리한 도해입니다.*

## 문서 안에서 어긋나 보이는 부분

해석하지 않고 병기합니다. 첫째, 개요의 요금 칸은 "초당 standard 900P·fast 360P"인데 버전별 표에는 lite 230P/초가 더 있습니다. 둘째, 요금 안내의 "5초 예시"는 standard 4,500P·fast 1,800P인데 3.1이 허용하는 길이는 4·6·8초이고 5초는 없습니다. 셋째, 업로드 용량 안내는 참조 영상(MP4·MOV·WebM)과 참조 오디오(MP3·WAV)를 언급하지만, 3.1 요청 설명은 "참조 영상·오디오는 받지 않는다"고 적습니다. 넷째, `image` 파라미터의 공통 설명은 "분석할 이미지 파일"이지만 3.1에서는 첫 프레임 이미지입니다. 다섯째, `aspect_ratio` 설명에는 `1:1` 예시가 있으나 허용값은 `16:9`와 `9:16`뿐입니다. 여섯째, `duration`의 전체 범위는 4~8이지만 1080p·4k와 reference는 8초만 가능합니다. 실제 값은 접수 응답의 `charged_point`와 `version`으로 확인하고, 생성물의 저작권과 이용 조건은 문서에 없으므로 서비스에 쓰기 전에 직접 확인하세요. 법률 판단은 전문가와 상의하세요.

![Veo 영상 생성 API 접수 전 점검 목록](images/g-veo-video-api-price-calc/05.png)

*영상 작업을 접수하기 전에 확인할 다섯 가지 항목입니다.*

## 자주 묻는 질문

**접수한 작업을 취소할 수 있나요?**
접수하면 취소 없이 끝까지 진행됩니다. 실패하거나 시간이 초과되면 예약 포인트가 전액 환불됩니다.

**진행 조회와 다운로드에도 포인트가 드나요?**
둘 다 무료입니다.

**결과 영상은 언제까지 받을 수 있나요?**
완료 후 7일 동안 반복해서 내려받을 수 있고, 지나면 410 `APICK_VIDEO_RESULT_EXPIRED`입니다.

**1080p로 4초 영상을 만들 수 있나요?**
3.1에서는 1080p와 4k가 8초만 허용됩니다. 4초와 6초는 720p에서 씁니다.

## 정리와 공식 문서 링크

Veo 영상 생성 API는 접수, 조회, 다운로드 세 경로로 4·6·8초 영상을 만들고, 요금은 초당 900P(standard)·360P(fast)·230P(lite)에 길이를 곱한 예약 차감입니다. 시안은 fast나 lite와 짧은 길이로, 확정본은 standard로 나누면 비용을 예측하기 쉽습니다. 최신 명세는 [Veo 영상 생성 개발가이드](https://apick.app/dev_guide/veojobs)에서, 인증키와 공통 오류는 [시작하기 가이드](https://apick.app/dev_guide/start)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있으며, 가격과 조건은 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #Veo영상생성API #Veo31 #AI영상생성API #텍스트영상변환 #영상생성요금 #MP4다운로드
