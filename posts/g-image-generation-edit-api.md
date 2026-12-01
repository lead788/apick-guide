---
id: apick-20261130-g-image-generation-edit-api
title: 이미지 생성 API 사용법, 동기 4장·작업형 50장과 품질별 장당 요금 #에이픽 #이미지생성API #AI이미지편집
labels: [이미지 생성 API, AI 이미지 생성 API, 이미지 편집 API, 에이픽, 투명 배경 이미지 생성, 에이픽 이미지 AI, 텍스트 이미지 변환 API, 상품 이미지 자동 생성, image-generation, apick]
status: ready
---
상품 이미지나 배너 시안 하나를 위해 요청서를 쓰고 며칠을 기다리는 대신, 설명 문장을 보내고 이미지를 받는 방식이 이미지 생성 API입니다. 에이픽의 이미지 생성·편집 API(에이픽 이미지 AI)는 텍스트만으로, 또는 참고 이미지와 설명을 함께 써서 새 이미지를 만들고, 원본 이미지를 편집하며, 최대 50장까지 작업으로 접수해 나중에 내려받는 7개 경로로 구성됩니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 경로를 고르는 기준, 품질별 장당 고정 요금의 계산, 차감·환급 규칙, 파라미터와 오류 코드, 프롬프트 작성 요령, 문서 안에서 서로 다르게 읽히는 부분을 문서에 적힌 범위에서만 설명합니다.

![이미지 생성 API 개발가이드, 에이픽 이미지 AI 7개 경로와 기본 단가 40P](images/g-image-generation-edit-api/01.png)

*개발가이드 위쪽에서 이미지 생성·편집 소개와 POST 주소, 품질별 장당 요금 안내를 확인한 화면입니다.*

## 이미지 생성 API의 7개 경로와 고르는 기준

문서가 먼저 알려 주는 것은 경로 선택입니다. 결과를 바로 받으려면 동기 경로(1~4장), 많이 만들거나 기다리지 않으려면 작업형 경로(1~50장)를 씁니다.

| 방식 | 경로 | 이미지 수 | 용도 |
|---|---|---|---|
| POST | `/rest/image-generation/generate` | 1~4장 | 텍스트만, 또는 참고 이미지와 텍스트로 새 이미지를 만들고 결과를 바로 받음 |
| POST | `/rest/image-generation/edit` | 1~4장 | 첨부한 원본의 색상·배경·요소·분위기를 바꾸고 결과를 바로 받음 |
| POST | `/rest/image-generation/jobs/generate` | 1~50장 | 여러 장을 작업으로 접수하고 완료된 이미지를 나중에 내려받음 |
| POST | `/rest/image-generation/jobs/edit` | 1~50장 | 원본 한 장에서 여러 편집 결과를 작업으로 만듦 |
| GET | `/rest/image-generation/jobs/:job_id` | - | 작업 상태, 완료·실패 장수, 환급·차감 포인트 조회(무료) |
| GET | `/rest/image-generation/jobs/:job_id/images/:index` | 1장 | 완료된 결과 중 0부터 시작하는 index번 이미지를 파일로 받음(무료) |
| GET | `/rest/image-generation/jobs/:job_id/result` | 전체 | 완료된 결과를 ZIP 하나로 받음(무료) |

공통으로 Bearer 인증과 multipart/form-data를 쓰며, 동기 경로의 응답은 JSON, 결과 내려받기는 파일입니다. 문서가 소개하는 쓰임은 쇼핑몰 상품 연출 이미지, 마케팅 배너 시안, 블로그·숏폼 썸네일 자동 생성, 앱의 사용자 이미지 꾸미기 기능입니다.

## 품질별 장당 고정 요금: 크기와 관계없이 같다

개요의 요금 문장은 "품질별 장당 고정가(기본 40P · 고급 350P · 최고급 1,400P)이며 크기와 관계없이 같다"입니다. `quality` 값은 `basic`, `advanced`, `premium` 세 가지입니다. 문서는 basic을 가장 낮은 품질·가장 빠른 처리 등급으로 초안·대량 생성에 적합하다고, premium을 해상도·디테일이 좋은 대신 처리 시간과 단가가 가장 높은 등급이라고 설명합니다.

| 품질 | 장당 | 1장 | 4장 | 20장 | 50장 |
|---|---|---|---|---|---|
| basic (기본) | 40P | 40P | 160P | 800P | 2,000P |
| advanced (고급) | 350P | 350P | 1,400P | 7,000P | 17,500P |
| premium (최고급) | 1,400P | 1,400P | 5,600P | 28,000P | 70,000P |

위 표는 문서의 단가에 장수를 곱한 계산이며 실제 차감은 응답의 `api.cost`로 확인합니다. `image_count`가 늘어나면 비용도 정확히 비례하므로, 같은 장면이라도 시안은 basic으로 많이 만들고 마음에 드는 하나만 premium으로 다시 만드는 순서가 합리적입니다. 이 순서는 단가표 계산에서 나온 제안이며 화질 차이가 수치로 문서에 적혀 있지는 않습니다.

![이미지 생성 API 품질별 장당 요금 basic advanced premium](images/g-image-generation-edit-api/02.png)

*basic, advanced, premium 세 품질의 장당 포인트를 비교한 도해입니다.*

## 차감과 환급 규칙

작업형 경로의 규칙이 특히 중요합니다. 문서는 접수된 요청은 취소 없이 끝까지 진행되고, 접수 응답을 받은 뒤에는 연결을 끊어도 처리가 계속된다고 적습니다. 보내기 전에 장수와 예상 포인트를 확인하라는 안내가 붙어 있습니다.

| 상황 | 포인트 처리 |
|---|---|
| 입력 오류로 접수 전 거절 | 차감 없음. 예: 프롬프트 누락, 목록에 없는 크기, 포인트 부족 |
| 접수 | 품질별 장당 요금 × 장수를 먼저 차감 |
| 일부 이미지 실패 | 성공한 장의 요금만 확정하고 실패한 장의 요금은 환급 |
| 같은 요청을 다시 보냄 | 새 요청으로 만들어 다시 차감. 응답을 받지 못했다면 재전송 전에 포인트 사용 내역 확인 |

문서의 진행 조회 예시는 20장을 basic으로 접수해 선결제 800P, 18장 완료·2장 실패, 환급 80P, 최종 차감 720P가 된 경우입니다. 40P × 2장 = 80P가 환급되어 800 − 80 = 720P가 되므로 숫자가 맞습니다.

## 요청 파라미터 7개

필수는 `prompt` 하나이고 편집 경로에서는 `image`가 필수입니다.

| 이름 | 필수 | 허용값·범위 | 설명 |
|---|---|---|---|
| `prompt` | 필수 | 최대 28,000자 | 피사체·배경·구도·화풍을 구체적으로 |
| `image_count` | 선택 | 동기 1~4, 작업형 1~50 (기본 1) | 생성할 장수 |
| `quality` | 선택 | `basic` `advanced` `premium` (기본 basic) | 장당 40P·350P·1,400P |
| `size` | 선택 | 아래 5종 (기본 1024x1024) | 출력 크기 |
| `output_format` | 선택 | `png` `jpeg` `webp` | 결과 파일 형식, 생략 시 png |
| `background` | 선택 | `auto` `opaque` `transparent` | 배경 처리 |
| `reference_image` | 선택 | 파일 1장 | 생성 경로 전용. 제품·인물·색감·구도를 참고할 이미지 |
| `image` | 편집 필수 | PNG·JPEG·WebP 1장 | 편집 경로 전용. 바꿀 원본 |

첨부 파일은 50MB 이하 PNG·JPEG·WebP 한 장이며 마스크 파일은 받지 않습니다. 목록에 없는 조정 옵션을 보내면 `APICK_IMAGE_OPTION_NOT_SUPPORTED`로 중단됩니다. 같은 내용을 다시 보내도 재사용 없이 새로 만들어 다시 차감합니다.

## size 5종과 어울리는 용도

| size | 비율 | 문서의 추천 용도 |
|---|---|---|
| `1024x1024` | 1:1 | 상품 이미지, SNS 피드, 아이콘, 정사각형 썸네일 |
| `1536x1024` | 3:2 가로 | 아티클 커버, 홍보 배너, 웹사이트 대표 이미지, 풍경 |
| `1024x1536` | 2:3 세로 | 포스터, 전신 인물, 쇼츠·릴스 배경, 세로 배너 |
| `1152x864` | 4:3 가로 | 문서 삽화, 프레젠테이션, 인테리어, 제품 설명 이미지 |
| `864x1152` | 3:4 세로 | 문서 표지, 인물 사진, 카드 뉴스, 세로형 삽화 |

크기는 요금에 영향을 주지 않으므로 용도에 맞는 비율을 고르면 됩니다.

## 호출 예시

문서의 사용 예시 가운데 동기 생성, 편집, 투명 배경, 작업형 접수, 진행 조회를 옮겼습니다.

```bash
# 1) 텍스트로 2장, 고급 품질 (예상 차감 350P × 2)
curl --fail-with-body --request POST 'https://apick.app/rest/image-generation/generate' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=오프화이트 스튜디오 배경, 무광 세라믹 화병 하나, 창문으로 들어오는 부드러운 오전 햇빛, 자연스러운 그림자, 고급 제품 사진, 이미지 안에 글자 없음' \
  --form-string 'image_count=2' \
  --form-string 'size=1024x1024' \
  --form-string 'output_format=webp' \
  --form-string 'background=opaque' \
  --form-string 'quality=advanced'

# 2) 원본 일부만 편집 (최고급, 장당 1,400P)
curl --fail-with-body --request POST 'https://apick.app/rest/image-generation/edit' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form 'image=@./source.png' \
  --form-string 'prompt=제품과 로고의 모양은 유지하고 컵의 손잡이만 짙은 코발트블루로 바꿔 줘. 배경과 그림자는 변경하지 마' \
  --form-string 'quality=premium'

# 3) 배경이 투명한 스티커 (background=transparent는 png와 함께)
curl --fail-with-body --request POST 'https://apick.app/rest/image-generation/generate' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'size=1024x1024' \
  --form-string 'prompt=웃는 표정의 작은 우주비행사 고양이 3D 스티커. 둥근 형태, 흰색 테두리, 물체 하나만, 그림자 없음' \
  --form-string 'image_count=1' \
  --form-string 'background=transparent' \
  --form-string 'output_format=png' \
  --form-string 'quality=basic'

# 4) 20장을 작업으로 접수 (선결제 40P × 20 = 800P)
curl --fail-with-body --request POST 'https://apick.app/rest/image-generation/jobs/generate' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'prompt=같은 흰색 텀블러를 서로 다른 자연광과 카메라 각도로 촬영한 홍보 시안, 제품 전체가 프레임 안에, 글자 없음' \
  --form-string 'image_count=20' \
  --form-string 'size=1536x1024' \
  --form-string 'output_format=webp' \
  --form-string 'quality=basic'

# 5) 진행 조회 (무료, 2~5초 간격)
curl --fail-with-body --request GET "https://apick.app/rest/image-generation/jobs/${APICK_JOB_ID}" \
  --header "Authorization: Bearer $APICK_API_KEY"
```

![이미지 생성 API 경로 선택표와 차감 환급 규칙, 프롬프트 작성법](images/g-image-generation-edit-api/03.png)

*스크롤 화면에서 어떤 경로를 써야 하는지 표와 차감·환급 규칙, 프롬프트 작성법을 확인한 화면입니다.*

## 응답 읽기: b64_json 디코딩과 작업 상태

동기 경로의 `data`에는 `request_id`, `image_count`, `images[]`가 있고 각 이미지에는 `index`, `b64_json`(이미지 바이트의 base64 문자열), `mime_type`(`image/png`·`image/jpeg`·`image/webp`), `width`, `height`가 들어 있습니다. 문서는 `b64_json`을 디코딩해 `mime_type`에 맞는 확장자로 저장하라고 안내합니다. 작업형은 접수 즉시 HTTP 202와 `job_id`, `status`(`waiting`), `requested_count`, `cost_per_image`, `prepaid_point`를 돌려주고, 진행 조회의 `status`는 `waiting`, `processing`, `completed`, `completed_partial`, `failed` 다섯 가지입니다. `completed_partial`은 일부만 완료된 상태로 요청 수·완료 수·실패 수를 비교해 실패분만 다시 요청할지 판단합니다. 아래는 이 글을 위해 문서의 필드로 만든 Python 예시이며 에이픽 제공 코드가 아닙니다.

```python
import base64, os, time, requests

headers = {"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"}
EXT = {"image/png": "png", "image/jpeg": "jpg", "image/webp": "webp"}

# 동기 경로: 응답의 b64_json을 파일로 저장
def save_images(data):
    for img in data["images"]:
        with open(f"out_{img['index']}.{EXT[img['mime_type']]}", "wb") as f:
            f.write(base64.b64decode(img["b64_json"]))

# 작업형 경로: 상태가 끝날 때까지 조회한 뒤 ZIP으로 받기
def fetch_job(job_id):
    base = "https://apick.app/rest/image-generation/jobs"
    while True:
        d = requests.get(f"{base}/{job_id}", headers=headers, timeout=30).json()["data"]
        if d["status"] in ("completed", "completed_partial", "failed"):
            break
        time.sleep(3)                       # 문서 권장 간격은 2~5초
    if d["result_available"]:
        z = requests.get(f"{base}/{job_id}/result", headers=headers, timeout=120)
        open("result.zip", "wb").write(z.content)
    return d["charged_point"], d["refunded_point"]
```

결과는 `/images/:index`로 한 장씩(실패한 번호는 받을 수 없음) 또는 `/result`로 ZIP 한 번에 받습니다. 성공한 이미지가 없는 작업이나 처리 중인 작업은 `APICK_IMAGE_JOB_CONFLICT`(409), 보관 기간이 지나면 `APICK_IMAGE_RESULT_EXPIRED`(410)입니다. 진행 조회 예시에는 `expires_at`이 있으므로 결과는 기간 안에 내려받아 따로 저장해 두세요. 드물게 동기 요청이 HTTP 202와 `job_id`, `status: "processing"`을 돌려줄 수 있고, 이때는 같은 `job_id`로 작업 상태를 조회해 결과를 받으라고 문서가 안내합니다.

## 프롬프트 작성 요령

문서의 권장 순서는 "무엇을 만들지 → 화면 구성 → 배경과 조명 → 색감과 표현 방식 → 반드시 유지하거나 제외할 조건 → 표시할 문구"입니다. 이미지 안에 넣을 문구는 작은따옴표로 감싸고 12단어 이내로 쓰라고 하며, 작은 글자·긴 문장·정밀한 표는 틀릴 수 있으니 결과를 확인하라고 경고합니다. 참고 이미지를 써도 인물·제품이 똑같이 유지된다고 가정하지 말고 결과를 확인하라는 안내도 있습니다. 배치가 중요하면 피사체 위치·여백·카메라 각도·잘리면 안 되는 요소를 직접 적습니다.

문서의 용도별 예시 가운데 두 가지입니다. 음식 사진은 "검은 도자기 접시에 담긴 트러플 파스타를 위에서 45도 각도로 촬영. 어두운 원목 테이블, 한쪽에서 들어오는 자연광, 식기 전체가 프레임 안에 보이게"의 구조이고, 원본 편집은 "인물의 얼굴, 자세, 의상은 그대로 유지하고 배경만 늦가을 은행나무 길로 변경해줘"처럼 유지할 것과 바꿀 것을 한 문장에 함께 적는 구조입니다.

## SDK와 MCP

문서에 따르면 `apick-api` 패키지의 `generateImages`는 `referenceImage` 옵션으로 참고 이미지를, `imageCount`로 장수를 정합니다. MCP에서는 `image_generate`(참고 이미지 주소 `reference_image_url`과 `quality` 지원)와 `image_edit`로 한 장씩 만들고, 대량 작업은 `image_batch_create`로 접수한 뒤 `image_batch_status`와 `image_batch_result`로 확인합니다. 취소 도구는 없다고 문서가 밝힙니다.

## 오류 코드 23개 가운데 먼저 볼 것

| 성격 | 코드(HTTP) | 문서의 조치 |
|---|---|---|
| 프롬프트 | `PROMPT_REQUIRED`(400), `PROMPT_TOO_LONG`(400) | 비어 있지 않게, 28,000자 이하로 |
| 옵션 값 | `SIZE_INVALID`, `QUALITY_INVALID`, `COUNT_INVALID`, `FORMAT_INVALID`, `BACKGROUND_INVALID`(400) | 지원 값으로. 투명 배경에는 PNG·WebP |
| 입력 파일 | `SOURCE_REQUIRED`(400), `SOURCE_INVALID`(400·413) | 올바른 필드에 단일 이미지, 비어 있지 않은 50MB 이하 PNG·JPEG·WebP |
| 지원 안 하는 옵션 | `OPTION_NOT_SUPPORTED`(400) | 지원하지 않는 조정 옵션이나 파일 필드를 제거 |
| 인증·포인트 | `AUTH_FAILED`(401), `POINTS_INSUFFICIENT`(402) | 인증키 확인, 필요한 포인트 충전 |
| 정책 거부 | `CONTENT_REJECTED`(422) | 프롬프트 또는 입력 이미지를 변경 |
| 일시적 | `RATE_LIMITED`(429), `TIMEOUT`(408), `TEMPORARILY_UNAVAILABLE`(503) | 간격을 늘려 재시도, 작업 상태 확인 |
| 작업·결과 | `JOB_NOT_FOUND`(404), `JOB_CONFLICT`(409), `RESULT_EXPIRED`(410) | 작업 소유권·ID·번호 확인, 완료 여부 확인, 만료 |

코드 이름 앞에는 모두 `APICK_IMAGE_`가 붙습니다. 이 밖에 `INVALID_REQUEST`, `RESULT_INVALID`(502), `BILLING_FAILED`(424), `INTERNAL_ERROR`(500)가 있습니다. 입력 오류로 접수 전에 거절된 요청은 차감되지 않습니다.

## 활용 장면 (기획 예시)

아래는 문서의 값으로 만든 기획 예시이며 실제 이용 사례나 성과가 아닙니다. 쇼핑몰 담당자가 신상품 하나의 대표 이미지 후보를 찾는다고 가정합니다. basic으로 20장을 작업형으로 접수하면 800P가 선결제됩니다. 그중 마음에 드는 한 장의 설명 문장을 다듬어 advanced로 2장을 동기 경로에서 다시 만들면 700P, 최종 후보 한 장의 일부만 premium으로 편집하면 1,400P가 추가되어 합계 2,900P입니다. 처음부터 premium으로 20장을 만들면 28,000P이므로 단계를 나누는 방식과 큰 차이가 납니다. 이 계산은 모두 단가표 곱셈이며 이미지 품질에 대한 평가는 포함하지 않습니다.

![이미지 생성 API 동기 경로와 작업형 경로 비교, 4장과 50장](images/g-image-generation-edit-api/04.png)

*동기 경로와 작업형 경로의 이미지 수, 결과 받는 방식, 차감 시점을 비교한 도해입니다.*

## 문서 안에서 어긋나 보이는 부분과 이용 시 유의

해석하지 않고 병기합니다. 첫째, 동기 생성 요청 예시는 `image_count=2`, `quality=advanced`인데 정적 응답 예시는 이미지 1장에 `api.cost` 40입니다. 사용 예시 본문은 `api.cost`가 "고급 350P × 2"라고 설명하므로 응답 예시는 형태만 보여 주는 값으로 읽힙니다. 둘째, 투명 배경은 `output_format` 설명에서 "png를 선택하세요", 사용 예시와 오류 안내에서는 "PNG 또는 WebP"입니다. 셋째, `size` 설명에는 "모델별 지원 크기가 다르므로 견적·모델 설명을 확인하라"는 문구가 있지만 허용값은 5종으로 고정되어 있습니다. 넷째, 포인트 부족이 공통 안내에서는 HTTP 200의 `result.error`이고 이 API의 오류 코드 표에서는 `APICK_IMAGE_POINTS_INSUFFICIENT`(402)입니다. 다섯째, `idempotent_replay`는 호환용 필드로 같은 요청도 매번 새로 처리하므로 true가 되지 않는다고 하면서, 설명 문구에는 true일 때의 의미도 함께 적혀 있습니다. 실제 값은 첫 호출의 `api.cost`와 `data` 필드로 확인하세요.

생성한 이미지에 사람의 얼굴이 있거나 실존하는 상표·작품을 닮을 수 있다는 점은 문서에 적혀 있지 않습니다. 사람이 찍힌 원본을 편집하려면 촬영 대상의 동의와 초상권을, 상표나 저작물이 들어가는 용도라면 권리 관계를 서비스 운영자가 먼저 확인해야 합니다. 생성물의 이용 조건과 저작권은 이 문서에 없으므로 직접 확인하고, 법률 판단은 전문가와 상의하세요. 이 API는 최소 1회 결제 후 충전 포인트로 이용할 수 있으며 무료 포인트는 제외됩니다.

![이미지 생성 API 작업형 경로 접수 조회 결과 받기 순서](images/g-image-generation-edit-api/05.png)

*작업형으로 이미지를 접수하고 상태를 조회한 뒤 ZIP으로 받는 순서를 정리한 도해입니다.*

## 자주 묻는 질문

**크기를 키우면 요금이 올라가나요?**
문서는 요금이 크기와 관계없이 품질별 장당 고정가라고 적고 있습니다.

**접수한 작업을 취소할 수 있나요?**
접수된 요청은 취소 없이 끝까지 진행되며 MCP에도 취소 도구가 없다고 문서가 밝힙니다. 일부 이미지가 실패하면 실패한 장의 요금만 환급됩니다.

**동기 경로와 작업형 경로 중 무엇을 쓰나요?**
결과를 바로 받으려면 1~4장의 동기 경로, 많이 만들거나 기다리지 않으려면 1~50장의 작업형 경로입니다.

**같은 요청을 다시 보내면 이전 결과를 재사용하나요?**
재사용하지 않고 새로 만들어 다시 차감합니다. 응답을 받지 못했다면 다시 보내기 전에 포인트 사용 내역을 확인하세요.

## 정리와 공식 문서 링크

이미지 생성 API는 동기 1~4장, 작업형 1~50장, 생성과 편집으로 나뉜 7개 경로를 가지며 요금은 크기와 무관한 품질별 장당 40P·350P·1,400P입니다. 접수 전에 장수와 품질을 곱해 예상 포인트를 확인하고, 시안은 basic, 확정은 높은 품질로 나누는 순서가 기본 설계입니다. 최신 명세는 [이미지 생성·편집 개발가이드](https://apick.app/dev_guide/ai_image_generation)에서, 인증키와 공통 오류는 [시작하기 가이드](https://apick.app/dev_guide/start)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있으며, 가격과 조건은 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #이미지생성API #AI이미지생성 #이미지편집API #투명배경이미지 #이미지대량생성 #상품이미지자동생성
