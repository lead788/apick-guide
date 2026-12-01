---
id: apick-20261130-g-pdf-watermark-api
title: PDF 워터마크 API, 에이픽 draw_watermark_pdf 9개 옵션 정리 #에이픽 #PDF워터마크API #draw_watermark_pdf
labels: [PDF 워터마크 API, 에이픽 API, 워터마크 API, PDF 처리 API, PDF 워터마크 삽입, PDF 워터마크 넣기, draw_watermark_pdf, 에이픽, apick, 대외비 워터마크]
status: ready
---
투자 제안서나 온라인 강의 교재를 PDF로 외부에 보낼 때, 파일이 어디서 새어 나가는지 모르면 막을 방법도 없습니다. PDF 워터마크 API는 모든 페이지에 "대외비"나 열람자 이름 같은 글자를 비스듬히 반복해 새겨서, 이 문서가 누구에게 어떤 용도로 간 것인지 눈에 보이게 만드는 도구입니다. 이 글은 에이픽 `draw_watermark_pdf` 개발가이드에 적힌 파라미터 아홉 개, 기본값, 요금, 오류를 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며 직접 호출한 결과는 담지 않았습니다.

![PDF 워터마크 API 에이픽 개발가이드 첫 화면](images/g-pdf-watermark-api/01.png)

*POST 주소와 기본 단가 10P가 보이는 PDF 워터마크 삽입 개발가이드 상단 화면입니다.*

## PDF 워터마크 API 호출 개요

문서의 설명은 "PDF 파일의 모든 페이지에 지정한 글자를 반복 무늬로 비스듬히 새긴 PDF를 돌려줍니다"입니다. 응답은 JSON이 아니라 PDF 파일입니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/draw_watermark_pdf |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | 성공 시 PDF 파일(application/pdf), 실패 시 JSON |
| 요금 | 기본 단가 10P, 건당 (페이지 수와 관계없음) |
| 업로드 용량 | 첨부파일 합계 최대 1GB |

문서가 드는 사용처는 온라인 강의 교재 PDF 배포, 투자 제안서 외부 공유본 표시, 견본 문서에 SAMPLE 표시입니다. 도입 효과로는 문서 무단 재배포 억제, 대외비·사본 표시 자동 삽입, 수작업 편집 없이 대량 문서 처리가 적혀 있습니다. 워터마크는 눈에 보이는 표시이므로 재배포를 망설이게 하는 장치이지 기술적으로 복사를 막는 장치가 아닙니다. 문서도 "망설이게 만듭니다"라는 표현에 머뭅니다.

## 파라미터 9개: 필수 2개와 선택 7개

필수는 `pdf`와 `wm`입니다. 나머지는 모두 선택이고, 생략하면 기본값이 적용됩니다.

| 파라미터 | 타입 | 필수 | 범위·기본값 |
|---|---|---|---|
| pdf | file | 필수 | 워터마크를 넣을 PDF. 암호가 설정된 PDF는 실패할 수 있음 |
| wm | string | 필수 | 반복 삽입할 문구, 최대 30자, 한글·영문·숫자 |
| font_size | integer | 선택 | 8~30, 기본 10 |
| color | string | 선택 | HEX 000000~FFFFFF, 기본 EEEEEE |
| opacity | number | 선택 | 0~1, 기본 0.05 |
| angle | integer | 선택 | 0~360도, 기본 35. 0이면 가로 방향 반복 |
| density | integer | 선택 | 100~200, 기본 150. 값이 작을수록 촘촘 |
| width | integer | 선택 | 0~2000(px), A4 기준 기본 550 |
| height | integer | 선택 | 0~2000(px), A4 기준 기본 800 |

숫자 옵션은 숫자로 보내야 하고 허용 범위를 벗어나면 요청이 거부됩니다. 특히 기본 opacity가 0.05라는 점이 눈에 띕니다. 아주 옅게 들어가므로 "눈에 잘 보이는 표시"를 원한다면 문서의 두 번째 예시처럼 0.2 정도로 올려야 합니다. 문서의 이용 전 확인에는 "글자가 너무 진하면 opacity를 낮추고, 간격이 넓으면 density를 높이세요"라고 적혀 있는데, 파라미터 표에는 "값이 작을수록 촘촘하게 반복"이라고 되어 있어 두 설명의 방향이 엇갈려 보입니다. 간격을 조정할 때는 문장 하나에 의존하지 말고, 작은 샘플 PDF로 density 값을 바꿔 가며 결과를 눈으로 확인하는 편이 안전합니다.

## 영역 크기: width와 height의 의미

글자는 각 페이지의 width × height 영역 안에 angle 각도로 반복해서 찍힙니다. 기본값 550 × 800은 세로 A4 한 장을 덮는 크기라고 문서가 설명합니다. 그래서 가로로 긴 슬라이드 PDF에는 영역 크기를 페이지에 맞춰 늘려야 하고, 문서의 세 번째 예시가 바로 `width=800`, `height=550`입니다. 파라미터 설명에는 "원본 이미지보다 크면 잘릴 수 있습니다"라는 문장이 있는데, 이미지용 가이드의 문구가 공통으로 쓰인 것으로 보입니다. PDF 페이지 기준의 정확한 좌표 규칙은 문서에 더 나와 있지 않으므로 가로형·정사각형 문서는 먼저 한 건으로 확인하세요.

![PDF 워터마크 삽입 에이픽 이용 전 확인 화면](images/g-pdf-watermark-api/02.png)

*업로드 용량 제한과 이용 전 확인이 이어지는 스크롤 화면입니다.*

## 호출 예시 3가지

첫 번째는 문구만 정하고 나머지는 기본값(옅은 회색, 35도)으로 모든 페이지에 넣는 최소 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/draw_watermark_pdf' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form 'pdf=@./report.pdf' \
  --form-string 'wm=CONFIDENTIAL' \
  --dump-header response.headers --output result.bin
```

두 번째는 유출 추적용으로 열람자 이름을 진하고 촘촘하게 넣는 예시입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/draw_watermark_pdf' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form 'pdf=@./report.pdf' \
  --form-string 'wm=홍길동 열람용' \
  --form-string 'font_size=16' \
  --form-string 'color=888888' \
  --form-string 'opacity=0.2' \
  --form-string 'angle=45' \
  --form-string 'density=180' \
  --dump-header response.headers --output result.bin
```

세 번째는 가로 문서에 맞추는 예시로, `wm=SAMPLE`에 `width=800`, `height=550`을 더합니다. 문서는 color를 `#` 없이 6자리로 보내라고 하고, 범위를 벗어난 값은 "… 값만 허용됩니다."라는 문구로 거절되며 과금되지 않는다고 적고 있습니다. 성공하면 `Content-Type`이 `application/pdf`이므로 `output.pdf`로 저장합니다.

![PDF 워터마크 API 기본값 숫자 도해](images/g-pdf-watermark-api/03.png)

*문서에 적힌 기본값 네 가지를 큰 숫자로 모았습니다.*

## 요금: 페이지 수가 아니라 건당

문서의 요금 안내는 성공한 건당 10P이며 페이지 수와 관계없다는 것입니다. 10페이지든 200페이지든 성공 1건이 10P라는 뜻이므로, 분량이 많은 교재 PDF에서 유리한 구조입니다. 기획 예시로 열람자 30명에게 각자 이름이 들어간 PDF를 따로 만들어 보낸다면, 열람자별로 한 번씩 호출해야 하니 모두 성공했을 때 단순 계산으로 10P × 30 = 300P입니다. 실패 응답은 요금 차감이 없고 실제 차감액은 응답으로 확인하라고 되어 있습니다. 포인트의 원화 환산은 이 문서에 나오지 않습니다.

## 오류 코드와 대처

실패하면 PDF 대신 JSON이 오며, 문서는 HTTP 상태와 Content-Type을 먼저 확인한 뒤 `data.error`를 기록하라고 합니다.

| HTTP | data.error | 대처 |
|---|---|---|
| 400 | 필수 입력값을 넣어 주세요. | wm에 글자 넣기 |
| 400 | 마킹 문자는 최대 30자까지 허용됩니다. | wm을 30자 이하로 |
| 424 | opacity·angle·font_size·density·width·height 값은 … 값만 허용됩니다. | 문구에 나온 항목을 범위 안으로 |
| 400 | PDF 형식의 파일을 보내 주세요. | 실제 PDF인지 확인 |
| 424 | 첨부파일을 함께 보내 주세요. | 파일 필드 이름이 pdf인지 확인 |

용량이 1GB를 넘으면 HTTP 413과 `REQUEST_TOO_LARGE`가 반환되고 요금은 빠지지 않습니다. 문서는 처리시간이 재생시간, 페이지 수와 파일 형식에 따라 늘어날 수 있다고도 적는데, 재생시간이라는 말은 다른 파일 변환 가이드의 공통 문구로 보입니다. 인증·포인트·폼 오류 표는 에이픽 API 공통 형식입니다.

![PDF 워터마크 API 사용 예시 세 가지 도해](images/g-pdf-watermark-api/04.png)

*개발가이드의 사용 예시 세 가지를 카드로 요약했습니다.*

## 이미지 워터마크 API와 무엇이 다른가

같은 에이픽 워터마크 계열이지만 범위와 기본값이 다릅니다. 이미지용은 font_size 10~100에 opacity 기본 0.5, density 5~15이고, PDF용은 font_size 8~30에 opacity 기본 0.05, density 100~200입니다. PDF용에만 angle, width, height가 있습니다. 두 API를 함께 쓰는 서비스라면 값을 그대로 복사해 넣지 말고 각 문서의 범위를 따로 확인해야 합니다.

![이미지 워터마크 API와 PDF 워터마크 API 비교 도해](images/g-pdf-watermark-api/05.png)

*두 워터마크 API의 범위와 한도를 표로 비교했습니다.*

## 자주 묻는 질문

**암호가 걸린 PDF도 되나요?** 문서는 암호가 설정된 PDF는 실패할 수 있다고 안내합니다. 암호를 해제한 파일로 요청하는 편이 안전합니다.

**글자가 너무 옅어서 안 보여요.** 기본 opacity가 0.05라서 그렇습니다. 문서의 예시처럼 0.2 정도로 올리고 color를 진하게 조정하세요.

**페이지마다 다른 문구를 넣을 수 있나요?** 문서에는 모든 페이지에 같은 문구를 반복하는 기능만 적혀 있습니다.

**원본이 바뀌나요?** 응답으로 새 PDF가 돌아오며, 원본 파일을 서버에서 수정한다는 설명은 없습니다.

## 마무리와 공식 문서

PDF 워터마크 API는 `pdf`와 `wm` 두 개만 있으면 호출되고, 나머지 일곱 개는 상황에 맞춰 고르면 됩니다. 원문은 [에이픽 PDF 워터마크 삽입 개발가이드](https://apick.app/dev_guide/draw_watermark_pdf)에 있고, 이미지용은 [Image 워터마크 삽입](https://apick.app/dev_guide/draw_watermark_image)입니다. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다. 가격과 조건은 2026-11-30 공개 화면 기준이니 연동 전에 다시 확인하세요.

#에이픽 #apick #PDF워터마크API #PDF워터마크삽입 #대외비워터마크 #draw_watermark_pdf #문서보호 #개발가이드
