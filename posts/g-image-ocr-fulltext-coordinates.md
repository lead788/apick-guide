---
id: apick-20261130-g-image-ocr-fulltext-coordinates
title: 이미지 텍스트 추출 API, 전체 글자와 단어 좌표 읽는 법 12P #에이픽 #이미지텍스트추출API #OCRAPI
labels: [이미지 텍스트 추출 API, OCR API, 영수증 OCR, 에이픽, 이미지 글자 인식, 단어 좌표 OCR, 영수증 OCR API, 스캔 문서 텍스트화, text_coordinate, full_text]
status: ready
---
영수증 사진, 스캔한 계약서, 화면 캡처 속 글자를 사람이 다시 타이핑하는 일은 느리고 오타도 잦습니다. 이 글은 에이픽의 이미지 텍스트 추출 API가 사진 한 장에서 전체 글자(full_text)와 단어별 위치 좌표(text_coordinate)를 어떻게 돌려주는지, 좌표 배열의 첫 항목을 왜 건너뛰어야 하는지, 오류 코드 12개를 어떻게 읽는지를 개발가이드 기준으로 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![이미지 텍스트 추출 API 개발가이드 첫 화면](images/g-image-ocr-fulltext-coordinates/01.png)

*에이픽 개발가이드의 이미지 텍스트 추출(OCR) API 화면 상단입니다.*

## 이미지 텍스트 추출 API가 하는 일

문서의 소개는 "이미지 파일에서 텍스트를 추출합니다"입니다. 문서 사진, 스캔 이미지, 화면 캡처처럼 글자가 있는 이미지에서 전체 텍스트와 단어별 위치 좌표를 돌려주고, 영수증·명함·계약서 입력 자동화나 이미지 속 특정 단어의 위치 찾기에 쓴다고 안내합니다. 가장 중요한 성격은 항목을 나누지 않는다는 점입니다. 문서는 신분증에서 이름·번호 같은 항목을 바로 뽑으려면 신분증 OCR(ocr_identi1~5)을 쓰라고 하고, 이 API는 글자 그대로 돌려준다고 선을 긋습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/ocr |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data (파일 첨부) |
| 응답 형식 | JSON |
| 기본 단가 | 12P, 건당 (2026-11-30 개발가이드 화면 기준) |
| 업로드 상한 | 첨부 이미지 합계 최대 50MB |

## 요청 파라미터

파라미터는 image 하나뿐이고 필수입니다. 글자를 읽을 이미지 파일이며 JPG·PNG를 권장하고 최대 50MB입니다. 글자가 기울지 않고 선명할수록 정확하다고 되어 있습니다. 서버가 판독 가능한 크기로 이미지를 최적화하므로 지나치게 큰 해상도는 정확도를 높이지 않고 처리시간만 늘릴 수 있다는 안내가 있으니, 사진을 보내기 전에 해상도를 과하게 키울 필요는 없습니다.

| 이름 | 형식 | 필수 | 설명 |
|---|---|---|---|
| image | file | 필수 | 글자를 읽을 이미지. JPG·PNG 권장, 최대 50MB |

## full_text와 text_coordinate 읽는 법

성공 결과는 data.result 안에 들어 있고, 그 안의 필드는 크게 둘입니다.

| 필드 | 형식 | 설명(문서 기준) |
|---|---|---|
| data.result.full_text | string | 이미지 전체 텍스트. 줄바꿈은 \n |
| data.result.text_coordinate | array | 인식한 텍스트와 위치. 첫 항목은 텍스트 전체 영역, 두 번째 항목부터 단어 단위 |
| text_coordinate[].description | string | 인식한 텍스트 |
| text_coordinate[].vertices | array | 텍스트를 둘러싼 사각형의 네 꼭짓점 {x, y}. 왼쪽 위부터 시계 방향, 단위는 원본 이미지 픽셀 |
| data.success | integer | 1이면 정상 결과, 0이면 실패 또는 무료 응답 |
| api.cost / api.ms / api.pl_id | 숫자 | 실제 차감 포인트 / 서버 처리 시간(ms) / 과금 기록 ID |

실무에서 가장 자주 틀리는 부분은 text_coordinate[0]입니다. 문서가 첫 항목은 전체 영역이라고 못 박았으므로, 단어를 검색할 때는 두 번째 항목(인덱스 1)부터 비교해야 합니다. 문서의 응답 예시는 앞 3개 항목만 보여 주며 실제 응답은 더 길어질 수 있습니다. 좌표는 원본 이미지 픽셀이므로 화면에 강조 표시를 그리려면 표시 크기와 원본 크기의 비율로 변환해야 합니다.

![이미지 텍스트 추출 API full_text와 text_coordinate 구조](images/g-image-ocr-fulltext-coordinates/02.png)

*응답의 글자·좌표 필드가 가리키는 대상을 정리한 도해입니다.*

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY로 표기했습니다. 먼저 문서의 사용 예시와 같은 형태의 curl 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/ocr' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form 'image=@./receipt.jpg'
```

다음은 영수증에서 "합계"라는 단어를 찾아 같은 줄 오른쪽에 있는 단어를 금액 후보로 모으는 파이썬 예시입니다. 단어 비교는 이 글이 만든 단순한 규칙이라 실제 영수증 모양에 맞게 고쳐 써야 합니다.

```python
import os
import requests

with open("receipt.jpg", "rb") as f:
    res = requests.post(
        "https://apick.app/rest/ocr",
        headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
        files={"image": ("receipt.jpg", f, "image/jpeg")},
        timeout=60,
    )

data = res.json().get("data", {})
if data.get("code") or data.get("error"):
    print("실패:", data.get("code"), data.get("error"))   # api.cost 는 0
else:
    words = data["result"]["text_coordinate"][1:]        # 첫 항목은 전체 영역이라 건너뜀
    target = next((w for w in words if w["description"] == "합계"), None)
    if target:
        ys = [v["y"] for v in target["vertices"]]
        right = max(v["x"] for v in target["vertices"])
        same_line = [w["description"] for w in words
                     if min(v["y"] for v in w["vertices"]) < max(ys)
                     and max(v["y"] for v in w["vertices"]) > min(ys)
                     and min(v["x"] for v in w["vertices"]) > right]
        print("금액 후보:", same_line)
    print("전체 글자:\n", data["result"]["full_text"])
```

전체 글자만 필요한 문서 화면이라면 data.result.full_text만 읽고 저장하면 됩니다. 이때도 data.code가 OCR_NO_TEXT인지 먼저 확인해, 글자가 선명한 원본으로 다시 보내도록 안내하는 것이 문서의 권장 처리입니다. 이 경우 과금은 없습니다.

![이미지 텍스트 추출 API 업로드 제한과 이용 전 확인](images/g-image-ocr-fulltext-coordinates/03.png)

*아래로 스크롤한 개발가이드 화면입니다.*

## 오류 코드 12개와 처리

이 API는 실패하면 data.error(안내 문구)와 data.code를 돌려주며 요금은 차감되지 않습니다. 알려지지 않은 코드도 실패로 처리하라고 문서가 권합니다.

| data.code | HTTP | 의미와 대처 |
|---|---|---|
| OCR_IMAGE_MISSING | 400 | image 파일이 없거나 비어 있음. 필드 이름이 image인지 확인 |
| OCR_UNSUPPORTED_IMAGE | 400 | 이미지 형식·상태 확인. JPG 또는 PNG로 바꿔 재전송 |
| OCR_IMAGE_TOO_LARGE | 413 | 50MB 이하로. 해상도를 줄이거나 JPG로 압축 |
| OCR_NO_TEXT | 422 | 읽을 글자 없음. 글자가 선명한 원본으로 재전송 |
| OCR_TIMEOUT | 408 | 처리 시간 초과. 이미지 크기와 품질 확인 후 잠시 뒤 재요청 |
| OCR_CREDENTIALS_ERROR 외 6개 | 424 | 문서 처리 서비스를 일시적으로 이용할 수 없음. 잠시 후 재시도, 반복되면 코드와 함께 문의 |

424로 묶인 코드는 OCR_CREDENTIALS_ERROR, OCR_CREDENTIALS_MISSING, OCR_UNAUTHORIZED, OCR_RATE_LIMITED, OCR_UPSTREAM_UNAVAILABLE, OCR_REQUEST_FAILED, OCR_EMPTY_RESPONSE 일곱 개이고 안내 문구가 모두 같습니다. 이 일곱 개는 이용자가 고칠 수 있는 입력 문제가 아니라 일시적인 처리 오류로 다루고, 408·424는 잠시 후 한 번 다시 시도하되 짧은 간격으로 자동 반복하지 말라는 일반 안내를 따르면 됩니다. 인증·포인트 오류는 잘못된 키·허용되지 않은 IP·비활성 계정이 401이고, 포인트 부족은 HTTP 200으로 오면서 result.error 문구가 담깁니다. HTTP 상태만 보고 성공으로 판단하지 마세요.

![이미지 텍스트 추출 API 오류 코드 확인 순서](images/g-image-ocr-fulltext-coordinates/04.png)

*응답을 받은 뒤 확인 순서를 단계로 나눈 도해입니다.*

## 요금과 용량 계산

기본 단가는 글자를 추출한 호출 한 건당 12P입니다. 글자를 찾지 못했거나 처리에 실패하면 요금이 차감되지 않습니다. 실제 차감은 응답의 api.cost로 확인합니다. 기획 예시로 계산하면 영수증 사진 500장을 한 번씩 보내 모두 성공하면 6,000P입니다. 화질 문제로 글자를 못 찾은 호출은 과금되지 않지만, 같은 사진을 다시 찍어 보낸 호출이 성공하면 그 호출에 12P가 차감됩니다. 그래서 업로드 전에 촬영 가이드를 보여 주는 쪽이 사용자 대기 시간과 호출 수를 함께 줄이는 데 맞습니다.

![이미지 텍스트 추출 API 12P와 50MB 요약](images/g-image-ocr-fulltext-coordinates/05.png)

*단가·상한·오류 코드 수를 숫자로 요약한 도해입니다.*

## 개인정보 유의 단락

이 API의 문서 응답 예시는 신분증 모양의 가상 텍스트를 보여 줍니다. 즉 신분증·계약서·진료 서류처럼 개인정보가 담긴 이미지도 글자로 꺼낼 수 있는 범용 API입니다. 문서에는 이 API가 결과를 마스킹한다는 안내가 없습니다. 따라서 개인정보가 들어 있는 이미지를 보내려면 이미지 주인의 동의를 먼저 받고, 받은 full_text를 저장·전달하는 경로에서 필요한 항목만 남기도록 이용 서비스가 직접 설계해야 합니다. 신분증 항목을 구조화해서 받고 싶다면 문서가 안내하는 신분증별 OCR을 쓰고, 이미지 속 주민등록번호를 가리려면 별도의 개인정보 마스킹 API([개인정보 마스킹 개발가이드](https://apick.app/dev_guide/hide_rrn))를 살펴보세요. 보관 기간과 접근 권한은 관련 법령과 내부 지침을 확인해 정하고, 법령 해석은 전문가에게 맡기는 것이 안전합니다.

## 활용 장면(기획 예시)

문서가 든 사용처는 경비 정산 앱의 영수증 내용 입력, 물류 창고 송장 사진의 텍스트화, 교육 앱의 문제집 사진 검색 기능입니다. 아래는 이를 바탕으로 한 기획 예시이며 실제 고객 사례가 아닙니다. 경비 정산 앱이라면 사진을 보내 full_text를 받아 날짜·합계 후보를 사용자에게 보여 주고, 사용자가 확인한 값만 저장합니다. 송장 사진이라면 text_coordinate로 송장번호 줄의 위치를 찾아 그 영역만 강조 표시합니다. 문제집 사진 검색이라면 full_text를 검색 색인에 넣어 글자 검색이 가능하게 합니다. 어느 경우든 이 API는 글자를 꺼내는 단계이고, 값의 의미를 해석하는 규칙은 이용 서비스가 만들어야 합니다.

## 확인되지 않은 부분

- 지원 언어와 글꼴, 손글씨 인식 여부는 문서에 적혀 있지 않습니다. 한글·영문·숫자는 문서의 예시에 나오지만 다른 언어는 확인되지 않았습니다.
- 정확도 수치와 처리량 한도는 문서에 없습니다. 이 글도 수치를 제시하지 않습니다.
- 413 오류 이름이 두 가지로 보입니다. 알아둘 점에는 REQUEST_TOO_LARGE, 이 API의 오류 코드 표에는 OCR_IMAGE_TOO_LARGE가 적혀 있습니다. 두 값 모두 처리하도록 분기하는 편이 안전합니다.
- 요청 형식이 form-data라고만 표시되며 파일 이외의 선택 파라미터는 없습니다.

## 자주 묻는 질문

**좌표 배열의 첫 항목은 무엇인가요?**
문서는 첫 항목이 텍스트 전체 영역이고 두 번째 항목부터 단어 단위라고 설명합니다. 단어 검색은 인덱스 1부터 하세요.

**한 번 호출에 얼마가 차감되나요?**
건당 12P입니다. 글자를 못 찾았거나 처리에 실패하면 차감되지 않으며, 실제 값은 api.cost로 확인합니다.

**PDF도 보낼 수 있나요?**
이 API 문서는 JPG·PNG 이미지를 권장하며 PDF 처리 안내는 없습니다. PDF를 이미지로 바꾸는 API는 [PDF 이미지 변환 개발가이드](https://apick.app/dev_guide/pdf_to_image)에 따로 있습니다.

**신분증 항목을 바로 받을 수 있나요?**
이 API는 글자를 그대로 돌려줍니다. 이름·번호 같은 항목은 신분증별 OCR API가 따로 있다고 문서가 안내합니다.

## 마무리와 공식 문서 링크

이미지 텍스트 추출 API는 12P에 전체 글자와 단어 좌표를 돌려주는 단순한 구조입니다. 좌표 배열의 첫 항목, 오류 코드의 이름, 개인정보가 들어 있는 이미지의 취급만 먼저 정리해 두면 연동이 수월합니다. 최신 단가와 응답 필드는 [이미지 텍스트 추출 개발가이드](https://apick.app/dev_guide/ocr)에서 확인하고, 인증키 발급은 [개발가이드 시작하기](https://apick.app/dev_guide/start), 서비스 소개는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

#에이픽 #apick #이미지텍스트추출API #OCRAPI #영수증OCR #단어좌표 #스캔문서텍스트화 #개발가이드
