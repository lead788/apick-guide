---
id: apick-20261130-g-ocr-driver-license-number-parts
title: 운전면허증 OCR API, 면허번호 4칸 조합과 암호일련번호 활용 #에이픽 #운전면허증OCRAPI #면허번호자동입력
labels: [운전면허증 OCR API, 면허번호 자동 입력, OCR API, 에이픽, 운전면허증 텍스트 추출, 암호일련번호 ghost_num, 렌터카 면허 등록, 라이더 가입 면허 촬영, ocr_identi2, 신분증 OCR 개인정보]
status: ready
---
렌터카 앱이나 라이더 가입 화면에서 면허번호를 손으로 받아 적게 하면 숫자 하나가 틀려 확인이 꼬이기 쉽습니다. 운전면허증 OCR API는 면허증 사진에서 이름·생년월일·주민등록번호·면허번호·암호일련번호를 항목별로 뽑아 줍니다. 이 글은 에이픽 개발가이드를 기준으로 면허번호가 네 칸(licen_no0~licen_no3)으로 나뉘어 오는 이유와 이어 붙이는 방법, 암호일련번호(ghost_num)를 다음 단계에서 어떻게 쓰는지, 일부 항목이 비었을 때 재촬영을 어떻게 판단하는지 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![운전면허증 OCR API 개발가이드 첫 화면](images/g-ocr-driver-license-number-parts/01.png)

*에이픽 개발가이드의 운전면허증 텍스트 추출(OCR) API 화면 상단입니다.*

## 운전면허증 OCR API 호출 개요

문서의 소개는 "운전면허증 사진에서 주요 정보를 텍스트로 추출합니다"입니다. 렌터카·차량 공유 가입 시 면허 정보 입력 자동 채움에 쓰며, 문서가 든 사용처는 렌터카 앱의 대여 전 면허 등록, 배달 플랫폼의 라이더 가입 화면, 카셰어링 회원의 면허 정보 갱신입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/ocr_identi2 |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data (파일 첨부) |
| 응답 형식 | JSON |
| 기본 단가 | 12P, 이미지를 판독한 호출 건당 (2026-11-30 개발가이드 화면 기준) |
| 입력 | image 하나. 파일 최대 50MB(첨부 이미지 합계 기준) |

요청 파라미터는 image 하나이고 필수입니다. 서버가 판독 가능한 크기로 이미지를 최적화하므로 지나치게 큰 해상도는 정확도를 높이지 않고 처리시간만 늘릴 수 있습니다. 제한을 넘으면 HTTP 413과 REQUEST_TOO_LARGE 오류가 오고 요금은 차감되지 않습니다.

## 면허번호 licen_no0~3 이어 붙이기

문서의 응답 예시에서 data.result에는 이름(name), 생년월일을 나눈 birth_y·birth_m·birth_d, 주민등록번호를 나눈 rrn1·rrn2, 면허번호 네 칸 licen_no0·licen_no1·licen_no2·licen_no3, 암호일련번호 ghost_num이 나옵니다. 그 밖에 전체 글자를 담은 data.raw_text와 결과 코드 data.success가 있습니다. 응답 필드는 모두 20개로 표시되고, data.result의 하위 필드 11개는 접힌 표에 있어 이 글은 예시 응답에 나타난 이름만 다룹니다.

| 필드 | 쓰임(문서 기준 또는 예시 응답에서 확인) |
|---|---|
| name | 이름 |
| birth_y · birth_m · birth_d | 생년월일을 연·월·일로 나눈 값(예시 응답 기준) |
| rrn1 · rrn2 | 주민등록번호 앞·뒤 자리(예시 응답 기준) |
| licen_no0 ~ licen_no3 | 면허번호 네 칸. 하이픈으로 이어 붙여 면허번호 형식으로 만듦 |
| ghost_num | 암호일련번호. 운전면허 진위확인 요청에 함께 씀 |
| raw_text | 이미지에서 읽은 전체 텍스트. 항목이 null일 때 직접 확인하는 용도 |

면허번호는 네 칸을 하이픈으로 이어 `<2자리>-<2자리>-<6자리>-<2자리>` 모양으로 만듭니다. 자리 수는 문서의 예시 응답이 보여 주는 모양이며, 문서가 명시한 검증 기준은 licen_no2 한 가지입니다. licen_no2가 6자리가 아니거나 null이면 사용자에게 다시 촬영하도록 안내하라는 것이 문서의 권장 처리입니다. 항목을 찾지 못하면 그 값은 null이라는 설명은 이 API 전체에 적용됩니다.

![운전면허증 OCR API 면허번호 licen_no 암호일련번호](images/g-ocr-driver-license-number-parts/02.png)

*응답에서 먼저 확인할 값 네 가지를 정리한 도해입니다.*

## 호출 예시

아래는 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다. 키는 YOUR_API_KEY로 표기했습니다. 문서의 사용 예시 1번과 같은 curl 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/ocr_identi2' \
  --header "Authorization: Bearer YOUR_API_KEY" \
  --form 'image=@./driver_license.jpg'
```

다음은 면허번호 네 칸을 검사해 이어 붙이고, 암호일련번호가 비었는지 확인하는 파이썬 예시입니다. 6자리 검사는 문서의 권고를 따랐고 나머지 검사는 이 글이 만든 단순한 규칙입니다.

```python
import os
import requests

with open("driver_license.jpg", "rb") as f:
    res = requests.post(
        "https://apick.app/rest/ocr_identi2",
        headers={"Authorization": "Bearer " + os.environ["APICK_API_KEY"]},
        files={"image": ("driver_license.jpg", f, "image/jpeg")},
        timeout=60,
    )

body = res.json()
data = body.get("data", {})
if data.get("error"):
    print("실패:", data["error"], "과금:", body["api"]["cost"])      # 과금 0
else:
    r = data["result"]
    parts = [r.get(k) for k in ("licen_no0", "licen_no1", "licen_no2", "licen_no3")]
    if not all(parts) or len(parts[2]) != 6:
        print("면허번호를 못 읽음, 재촬영 안내")                     # 호출은 과금됨
    else:
        license_no = "-".join(parts)       # 화면 입력칸에만 채우고 로그에는 남기지 않는다
        need_ghost = not r.get("ghost_num")  # 진위확인 요청에 쓸 값이 비었는지
        print("면허번호 조합 완료, 암호일련번호 비어 있음:", need_ghost)
```

Node.js에서도 FormData와 Blob으로 같은 요청을 만들 수 있고, 응답 처리 규칙은 같습니다.

```javascript
import fs from "node:fs";

const form = new FormData();
form.append("image", new Blob([fs.readFileSync("driver_license.jpg")], { type: "image/jpeg" }), "driver_license.jpg");

const res = await fetch("https://apick.app/rest/ocr_identi2", {
  method: "POST",
  headers: { Authorization: "Bearer " + process.env.APICK_API_KEY },
  body: form,
});
const { data, api } = await res.json();
console.log(data.error ?? Object.keys(data.result), api.cost);
```

## 재촬영 판단과 오류 처리

문서는 빛 반사나 흔들림으로 일부 항목을 못 읽는 경우를 별도의 사용 예시로 다룹니다. 판독이 끝난 호출은 일부 항목이 null이어도 과금되므로, 촬영 화면에서 반사를 줄이도록 안내하라고 합니다. 반대로 파일이 없거나 이미지가 아니거나 판독에 실패하면 data.error로 응답하고 요금은 차감되지 않습니다.

| data.error 요지 | 의미 | 대처 |
|---|---|---|
| 첨부파일을 함께 보내 주세요 | image 파일이 없음 | 파일 필드 이름이 image인지 확인 |
| 이미지 형식의 파일을 보내 주세요 | 이미지가 아닌 파일 | JPG·PNG 이미지로 전송 |
| JPG 이미지로 변환한 뒤 다시 보내 주세요 | 읽을 수 없는 이미지 형식 | JPG로 변환해 재전송 |
| 요청을 처리하지 못했습니다 | 일시적인 실패 | 잠시 후 한 번만 재요청 |

모든 오류는 요금이 차감되지 않습니다. 파일 형식 오류는 HTTP 400, 첨부 누락·문서 처리 실패는 HTTP 424이며, 이 경로는 별도의 data.code를 보장하지 않습니다. 인증 오류는 잘못된 키·허용되지 않은 IP·비활성 계정이 401이고, 포인트 부족은 HTTP 200으로 오면서 result.error 문구가 담깁니다. 408·424는 잠시 후 한 번 다시 시도하고 같은 입력으로 짧은 간격의 자동 반복은 하지 말라는 안내가 있습니다.

![운전면허증 OCR API 업로드 제한과 이용 전 확인](images/g-ocr-driver-license-number-parts/03.png)

*아래로 스크롤한 개발가이드 화면입니다.*

## 개인정보 유의 단락

운전면허증에는 이름·생년월일·주민등록번호·면허번호가 함께 들어 있어 노출되면 피해가 큰 개인정보입니다. 이 API는 본인(또는 위임받은 이용자)이 직접 촬영해 올리는 흐름에서, 이용자의 동의를 받은 뒤 쓰는 것을 전제로 설계해야 합니다. 이 문서에는 응답 값을 가려서 돌려준다는 안내가 없습니다. 같은 에이픽에서 사업자 서류 판독이 주민등록번호 뒤 6자리를 가려 돌려주는 것과 다르게, 이 API의 rrn2는 읽은 값을 그대로 다룬다고 보고 설계하는 편이 안전합니다.

- 면허번호·주민등록번호 값은 화면 입력칸에만 채우고, 서버 로그·오류 추적·분석 도구에 남기지 않습니다.
- 렌터카 대여처럼 번호 저장이 필요한 업무라도 저장 항목을 최소로 정하고, 보관 기간·접근 권한·암호화는 관련 법령과 내부 지침을 확인해 정합니다.
- 이미지 보관본의 번호를 가려야 한다면 신분증별 개인정보 마스킹 API([운전면허증 개인정보 마스킹 개발가이드](https://apick.app/dev_guide/identity_document_driver_license))를 검토합니다.
- 이 글의 예시 값은 모두 자리표시이며 실제 번호를 쓰지 않았습니다.

법령 해석은 전문가 영역이며 이 글은 법률 자문이 아닙니다.

## 요금과 활용 장면(기획 예시)

기본 단가는 이미지를 판독한 호출 한 건당 12P입니다. 실제 차감은 api.cost로 확인합니다. 아래는 설계를 돕기 위한 기획 예시이며 실제 고객 사례가 아닙니다. 카셰어링 앱이 면허 정보 갱신 요청을 한 달에 500건 받아 모두 한 번에 성공하면 OCR 호출은 6,000P입니다. 갱신 요청의 10%인 50건이 반사 때문에 면허번호를 못 읽어 한 번씩 다시 찍으면 호출이 50번 늘어 6,600P가 됩니다. 문서는 암호일련번호를 운전면허 진위확인 요청에 함께 쓴다고 하며, 에이픽에는 [운전면허증 진위 확인 개발가이드](https://apick.app/dev_guide/identi_card2)와 이미지·PDF를 받는 [파일형 개발가이드](https://apick.app/dev_guide/identi_card_image2)가 따로 있습니다. 진위확인 단가는 해당 문서에서 확인하세요.

![운전면허증 OCR API 면허번호 검증과 재촬영 흐름](images/g-ocr-driver-license-number-parts/04.png)

*촬영부터 진위확인 연결까지의 흐름을 단계로 나눈 기획 예시 도해입니다.*

## 문서에서 확인되지 않거나 어긋나는 부분

- 요청 파라미터 표는 image가 JPG·PNG·WEBP를 지원한다고 적지만, 오류 대처 표는 JPG·PNG 이미지로 보내라고 적습니다. WEBP가 실제로 되는지는 이 문서만으로 확인되지 않으므로 JPG나 PNG로 보내는 편이 안전합니다.
- 응답 필드 20개 중 data.result의 하위 필드 11개가 접힌 표에 있고, 필드별 설명 문장은 이 글에서 확인하지 못했습니다. birth_y·rrn1 같은 이름의 의미는 예시 응답의 모양으로 해석한 것입니다.
- 암호일련번호의 자리 수와 형식은 문서에 설명이 없습니다.
- 면허 종류·적성검사 기간 같은 항목은 이 API의 응답에 없습니다.

## 자주 묻는 질문

**면허번호는 한 칸으로 오나요?**
네 칸(licen_no0~licen_no3)으로 오며, 하이픈으로 이어 붙여 사용합니다.

**암호일련번호는 어디에 쓰나요?**
문서는 data.result.ghost_num(암호일련번호)을 운전면허 진위확인 요청에 함께 쓴다고 안내합니다.

**일부 항목이 비어도 과금되나요?**
판독이 끝난 호출은 일부 항목이 null이어도 과금됩니다. 파일 누락·이미지 아님·판독 실패는 과금되지 않습니다.

**재촬영은 언제 안내하나요?**
문서는 licen_no2가 6자리가 아니거나 null이면 다시 촬영하도록 안내하라고 합니다.

## 마무리와 공식 문서 링크

운전면허증 OCR API는 12P에 면허 정보를 항목별로 돌려주고, 면허번호 네 칸과 암호일련번호가 다음 단계의 입력이 됩니다. 이미지 형식 안내가 문서 안에서 다르다는 점과 응답 값이 그대로 오는 점을 먼저 정리해 두세요. 최신 응답 필드는 [운전면허증 텍스트 추출 개발가이드](https://apick.app/dev_guide/ocr_identi2)에서 확인하고, 인증키 발급은 [개발가이드 시작하기](https://apick.app/dev_guide/start), 서비스 소개는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다.

![운전면허증 OCR API 12P와 면허번호 4칸 요약](images/g-ocr-driver-license-number-parts/05.png)

*단가와 검증 기준을 숫자로 요약한 도해입니다.*

#에이픽 #apick #운전면허증OCRAPI #면허번호 #암호일련번호 #렌터카면허등록 #신분증OCR #개발가이드
