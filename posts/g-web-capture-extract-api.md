---
id: apick-20261130-g-web-capture-extract-api
title: 웹페이지 캡처 API, 화면 이미지와 텍스트 좌표를 한 번에 받기 #에이픽 #웹페이지캡처API #텍스트좌표
labels: [웹페이지 캡처 API, 스크린샷 API, 에이픽 API, 텍스트 좌표, 웹페이지 캡처+텍스트 좌표 API, web_capture_extract, 웹 스크린샷 API, 텍스트 좌표 추출, 웹페이지 증빙 캡처, 에이픽]
status: ready
---
가격표나 공지 페이지는 어느 날 바뀌고 나면 그날의 화면을 증명할 방법이 없어집니다. 웹페이지 캡처 API는 주소 하나를 보내면 전체 화면 캡처 이미지와, 화면에 보이는 제목·문단·목록·표의 글자와 위치 좌표를 한 번에 돌려주는 에이픽 API입니다. 이 글은 에이픽 `web_capture_extract` 개발가이드를 따라 호출 방법, 응답 필드, 좌표를 읽는 법, 이미지가 비는 경우의 대처, 건당 20P 요금을 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며 직접 호출한 결과는 담지 않았습니다.

![웹페이지 캡처 API 에이픽 개발가이드 첫 화면](images/g-web-capture-extract-api/01.png)

*POST 주소와 기본 단가 20P 건당이 보이는 웹페이지 캡처+텍스트 좌표 개발가이드 상단 화면입니다.*

## 웹페이지 캡처 API 호출 개요

문서의 소개 문장은 "입력한 URL의 전체 화면 캡처 이미지와, 화면에 보이는 제목·문단·목록·표의 글자와 좌표를 함께 돌려줍니다"입니다. 이미지만 주는 캡처 도구와 달리 글자 블록과 좌표가 함께 와서, 이미지 위에 글자 위치를 표시하거나 본문을 검색 가능한 텍스트로 보관할 수 있습니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/web_capture_extract |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON |
| 요금 | 기본 단가 20P, 건당 |
| 실패한 요청 | 요금 차감 없음 |

문서가 드는 사용처는 가격·공지 변동 기록, 심사 근거 자료 보관, 리포트 캡처 자동화입니다. 도입 효과는 화면과 본문의 동시 보관, 근거 자료의 시점 고정, 검토 보고서에 바로 첨부하기입니다.

## 요청 파라미터는 url 하나

파라미터는 `url` 하나이며 필수입니다. 문서는 http·https를 포함한 전체 주소를 보내라고 안내하고 예시는 `https://example.com`입니다. 도메인 이름만 받는 다른 도메인 API와 달리 이 API는 전체 주소를 받는다는 점이 다릅니다. 주소가 없거나 주소 형태가 아니면 `URL 형식이 올바르지 않습니다.`(400)로 응답합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/web_capture_extract' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://example.com'
```

## 응답 필드 읽는 법

문서의 응답 필드 표에는 31개가 있고 일부 하위 필드는 접힌 항목으로 처리되어 있습니다. 본문에서 확인되는 것만 정리합니다.

| 필드 | 타입 | 설명(문서 기준) |
|---|---|---|
| data.page | object | 예시에는 url, title, viewport(width·height), document_size(width·height)가 들어 있음 |
| data.blocks | array | 화면에 보이는 글자 블록. 각 항목에 tag(h1·p·li·td 등), text, x, y, width, height |
| data.block_count | integer | 돌려준 글자 블록 수 |
| data.truncated | boolean | 글자 블록이 200개를 넘어 잘렸으면 true |
| data.image_base64 | string | JPEG 이미지를 base64로 담은 값. 2MB를 넘으면 null이고 warnings에 안내 |
| data.image_bytes | integer | 이미지 크기(바이트). 이미지를 싣지 않았으면 0 |
| data.image_format | string | 항상 jpeg |
| data.full_page | boolean | 전체 페이지를 담았으면 true. 크기 때문에 화면 영역만 담으면 false |
| data.warnings | array | 이미지를 싣지 못한 이유 같은 안내 문구. 없으면 빈 배열 |
| data.success | integer | 1이면 정상, 0이면 실패 |
| api.cost | integer | 실제 차감 포인트 |

응답 예시는 아래처럼 생겼습니다. 이미지 값은 문서가 보여 주는 잘린 예시 문자열이고 숫자는 정적 예시입니다.

```json
{
  "data": {
    "page": {
      "url": "https://example.com/", "title": "예시 페이지",
      "viewport": { "width": 1280, "height": 720 },
      "document_size": { "width": 1280, "height": 2410 }
    },
    "blocks": [
      { "tag": "h1", "text": "예시 페이지", "x": 64, "y": 120, "width": 420, "height": 48 },
      { "tag": "p", "text": "첫 문단입니다.", "x": 64, "y": 188, "width": 980, "height": 24 }
    ],
    "block_count": 2, "truncated": false,
    "image_base64": "/9j/4AAQSkZJRgABAQ...", "image_bytes": 184320,
    "image_format": "jpeg", "full_page": true, "warnings": [], "success": 1
  },
  "api": { "success": true, "cost": 20, "ms": 6120, "pl_id": 50233 }
}
```

예시의 처리 시간은 6120ms입니다. 정적 예시일 뿐이지만 이미지를 만드는 호출이라 다른 도메인 조회 API보다 응답이 느릴 가능성을 염두에 두고 요청 대기 시간을 넉넉히 잡는 편이 좋습니다. 문서에 요청 시간 제한 수치는 적혀 있지 않습니다.

![웹페이지 캡처+텍스트 좌표 에이픽 응답 필드 화면](images/g-web-capture-extract-api/02.png)

*응답 예시와 필드 표가 이어지는 스크롤 화면입니다.*

## 좌표는 문서 좌표입니다

이 API에서 가장 헷갈리기 쉬운 부분이 좌표의 기준입니다. 문서는 좌표가 `data.page.document_size` 기준의 문서 좌표이고 화면 좌표가 아니라고 분명히 적습니다. 예시 응답에서 `document_size`는 1280×2410이고 `viewport`는 1280×720입니다. 스크롤해야 보이는 아래쪽 블록의 `y`가 화면 높이 720을 넘을 수 있다는 뜻입니다.

문서의 사용 예시는 `data.image_base64`를 JPEG로 디코딩한 뒤 `data.blocks[].x·y·width·height`를 그대로 그리라고 안내합니다. 아래 코드는 문서의 필드 이름으로 만든 예시이며 에이픽 제공 코드가 아닙니다. Pillow 사용은 예시를 위한 선택입니다.

```python
import base64, io, os, requests
from PIL import Image, ImageDraw

r = requests.post("https://apick.app/rest/web_capture_extract",
                  headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
                  files={"url": (None, "https://example.com")}, timeout=120)
body = r.json()
data = body.get("data", {})
if data.get("success") != 1:
    raise RuntimeError(data.get("error"))
if data.get("image_base64"):
    img = Image.open(io.BytesIO(base64.b64decode(data["image_base64"])))
    draw = ImageDraw.Draw(img)
    for b in data["blocks"]:
        draw.rectangle([b["x"], b["y"], b["x"] + b["width"], b["y"] + b["height"]],
                       outline="red", width=2)
    img.save("capture_boxes.png")
print(data["page"]["document_size"], img.size if data.get("image_base64") else None)
```

문서에는 이미지의 픽셀 크기와 `document_size`가 같은지에 대한 설명이 없습니다. 마지막 줄처럼 첫 호출에서 두 값을 비교해 보고, 다르면 비율을 곱해 좌표를 조정해야 합니다. 이 비교는 이용자가 직접 확인해야 할 부분입니다.

## 응답이 불완전한 세 가지 경우

문서의 필드 설명에서 세 가지 경우를 구분할 수 있습니다. 모두 요청은 성공하지만 결과가 일부일 수 있다는 점에서 확인이 필요합니다.

| 상황 | 확인할 필드 | 문서 기준 대처 |
|---|---|---|
| 글자 블록이 200개를 넘음 | data.truncated가 true | 위쪽 블록부터 다룸 |
| 이미지가 너무 큼(2MB 초과) | data.image_base64가 null, data.warnings | 이미지가 없고 안내 문구가 warnings에 들어감 |
| 전체 페이지를 못 담음 | data.full_page가 false | data.page.viewport를 기준으로 봄(화면 영역만 담김) |

긴 페이지의 구조를 표로 정리하는 사용 예시 2에서 문서가 짚는 것도 이 두 가지입니다. 증빙 자료로 쓴다면 `truncated`가 true이거나 `full_page`가 false인 응답은 완전한 기록이 아니므로 별도 표시를 남기거나 다시 확인하는 절차가 필요합니다. 200개라는 블록 상한과 2MB라는 이미지 상한은 문서에 적힌 값이며, 그 밖의 한도는 문서에 없습니다.

## 오류 응답과 과금

잘못된 입력이나 캡처 실패는 `data.error`와 `data.success` 0으로 오며 `api.cost`는 0입니다.

| HTTP | data.error | 원인·조치 |
|---|---|---|
| 400 | URL 형식이 올바르지 않습니다. | http·https로 시작하는 전체 주소를 보냄 |
| 400 | 요청 가능한 호스트에서 다시 요청해 주세요. | 내부망·루프백 주소. 외부에 공개된 주소만 사용 가능 |
| 424 | 페이지를 캡처하지 못했습니다. 주소와 접속 가능 여부를 확인해 주세요. | 접속 실패·시간 초과. 잠시 후 다시 시도 |

인증·포인트 오류는 유효하지 않은 API키(401), 허용되지 않은 IP주소(401), 비활성화된 계정(401), 포인트 부족(HTTP 200이지만 오류 문구가 있으면 실패), 인증 정보 확인 불가(424)입니다. 문서는 같은 입력으로 짧은 간격의 자동 반복을 하지 말라고 적습니다. 424는 접속 실패·시간 초과이니 잠시 뒤 한 번만 다시 시도하세요.

![웹페이지 캡처 API 응답 구성 도해](images/g-web-capture-extract-api/03.png)

*응답의 세 묶음을 카드로 정리했습니다.*

## 근거 자료 보관 기획 예시

가격 페이지의 변동을 기록하는 팀이 있다고 가정해 보겠습니다. 하루에 한 번 페이지 50개를 캡처하면 단순 계산으로 50 × 20P = 1,000P가 하루에 듭니다. 공개 문서 본문에 보이는 응답 필드 중에는 캡처 시각을 알려 주는 것이 없으므로, 호출한 시각과 요청 주소는 직접 함께 저장해야 합니다. 저장 단위는 이미지 파일, `blocks`의 텍스트, 호출 시각, `api.pl_id`(과금 내역 문의용 번호) 정도로 잡을 수 있습니다. 텍스트를 보관하면 날짜별 변경 비교를 글자 단위로 할 수 있고, 이미지를 보관하면 화면 모양을 눈으로 확인할 수 있습니다. 이 구성은 문서의 필드를 조합한 예시이며 증빙의 법적 효력은 문서에 적혀 있지 않아 별도로 검토해야 합니다.

## 이용할 때 유의할 점

대상 페이지의 저작권과 이용 조건은 이용자가 확인할 일입니다. 개인정보가 보이는 화면을 캡처해 저장하면 그 보관도 개인정보 처리가 되므로 필요한 범위만 저장하세요. 문서는 내부망·루프백 주소는 요청할 수 없다고 적고, 로그인이 필요한 페이지를 캡처할 수 있는지는 적지 않습니다. 이 개발가이드에서 확인되지 않는 것은 접힌 하위 필드 14개의 구성, 요청 시간 제한 수치, 캡처 화면의 크기를 지정하는 파라미터(문서의 파라미터는 `url` 하나)입니다. 또 문서의 `data.page` 설명 문구는 "조회한 리뷰 페이지 번호"로 적혀 있는데 예시 응답에서는 url·title·viewport·document_size를 담은 객체입니다. 두 설명이 어긋나 보이므로 예시의 구조를 따르되 실제 응답을 한 번 확인하세요.

![웹페이지 캡처 API 단가와 상한 숫자 도해](images/g-web-capture-extract-api/04.png)

*단가와 두 가지 상한을 숫자로 정리했습니다.*

![웹페이지 캡처 API 응답 점검표 도해](images/g-web-capture-extract-api/05.png)

*증빙으로 쓰기 전에 확인할 다섯 가지를 정리했습니다.*

## 자주 묻는 질문

**주소에 https://를 꼭 붙여야 하나요?** 문서는 http·https를 포함한 전체 주소를 보내라고 안내합니다. 형식이 올바르지 않으면 400입니다.

**이미지는 어떤 형식인가요?** 항상 JPEG이며 base64 문자열로 옵니다. 2MB를 넘으면 `image_base64`는 null이고 `warnings`에 안내가 들어갑니다.

**글자 블록은 최대 몇 개인가요?** 문서는 200개를 넘으면 잘리고 `truncated`가 true라고 적습니다.

**요금은 얼마인가요?** 문서 기준 기본 단가는 건당 20P입니다. 실제 차감은 응답의 `api.cost`로 확인하고, 실패 응답은 0입니다. 포인트의 원화 환산은 이 문서에 나오지 않습니다.

**내부 서버 주소도 캡처되나요?** 아니요. 내부망·루프백 주소는 400으로 거절되며 외부에 공개된 주소만 사용할 수 있습니다.

## 마무리와 공식 문서

웹페이지 캡처 API는 이미지와 글자 좌표를 한 번에 받는 대신 문서 좌표, 200개 블록 상한, 2MB 이미지 상한을 이해하고 써야 합니다. 원문은 [에이픽 웹페이지 캡처+텍스트 좌표 개발가이드](https://apick.app/dev_guide/web_capture_extract)에서 볼 수 있고, 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 확인하세요. 가격과 조건은 2026-11-30 공개 화면 기준이므로 연동 전에 다시 확인하세요.

#에이픽 #apick #웹페이지캡처API #스크린샷API #web_capture_extract #텍스트좌표 #웹캡처 #개발가이드
