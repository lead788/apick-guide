---
id: apick-20261130-g-html-to-pdf-api
title: HTML PDF 변환 API, 에이픽 html_to_pdf A4·쪽번호 규칙 정리 #에이픽 #HTMLPDF변환API #html_to_pdf
labels: [HTML PDF 변환 API, HTML to PDF, 에이픽 API, PDF 처리 API, HTML to PDF API, HTML PDF 변환, html_to_pdf, 에이픽, apick, 영수증 PDF 발행]
status: ready
---
주문 영수증, 견적서, 월간 리포트를 PDF로 내려주려고 별도 템플릿 작업을 따로 만들고 있다면, 이미 웹에서 쓰는 HTML을 그대로 PDF로 바꾸는 방법이 있습니다. HTML PDF 변환 API는 HTML 코드를 보내면 화면에 그린 모습 그대로 PDF 파일로 돌려주는 기능입니다. 이 글은 에이픽 `html_to_pdf` 개발가이드를 기준으로 HTML을 보내는 방법, A4 고정 규칙, 페이지 나누기와 쪽 번호, 외부 리소스 처리, 요금과 오류를 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며 직접 호출한 결과는 담지 않았습니다.

![HTML PDF 변환 API 에이픽 개발가이드 첫 화면](images/g-html-to-pdf-api/01.png)

*POST 주소와 기본 단가 30P가 보이는 HTML PDF 변환 개발가이드 상단 화면입니다.*

## HTML PDF 변환 API 한눈에 보기

문서의 설명은 "HTML 코드를 보내면 화면에 그린 모습 그대로 PDF 파일로 돌려줍니다"입니다. 응답은 JSON이 아니라 PDF 파일입니다. 다른 파일 변환 API가 파일을 첨부하는 것과 달리, 이 API는 HTML을 문자열로 보냅니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/html_to_pdf |
| 인증 | Authorization 헤더의 Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | 성공 시 PDF 파일(application/pdf), 실패 시 JSON |
| 요금 | 기본 단가 30P, 건당 |
| 용지 | A4(21cm x 29.7cm), 위·아래 여백 1cm, 좌·우 여백 2cm 고정 |

문서가 드는 사용처는 쇼핑몰 주문 영수증 PDF 발행, SaaS 월간 리포트 PDF 내려받기, 견적 계산기 결과 PDF 전송입니다. 도입 효과는 웹 템플릿 재사용으로 개발 시간 절약, 견적서·영수증 자동 발행 구현, 화면과 같은 모양의 출력물 확보입니다.

## 요청 파라미터 2개

파라미터는 두 개이고 `html`만 필수입니다.

| 파라미터 | 타입 | 필수 | 설명 |
|---|---|---|---|
| html | string | 필수 | 변환할 HTML 코드. 외부 CSS·이미지를 참조하면 결과에서 빠질 수 있으므로 인라인 스타일 권장 |
| pagination | integer | 선택 | PDF 하단 쪽 번호 표시 여부. 0은 표시 안 함(기본값), 1은 표시. 숫자 또는 문자열 "0"/"1" 가능 |

문서의 예시값은 `<html><head><meta charset="utf-8"></head><body><h1>주문서</h1><p>주문번호 A-1001</p></body></html>`입니다. `pagination=1`을 보내면 각 페이지 하단 가운데에 "현재 / 전체" 형식의 쪽 번호가 들어갑니다. 쪽 번호의 글꼴이나 위치를 바꾸는 파라미터는 문서에 없습니다.

## HTML을 쓸 때의 규칙 네 가지

이용 전 확인에는 결과를 좌우하는 규칙이 몰려 있습니다.

1. **스타일은 HTML 안에 넣습니다.** `<style>` 태그나 인라인 스타일을 쓰라고 안내합니다.
2. **상대 경로 리소스는 불러오지 못합니다.** `./logo.png`처럼 상대 경로로 연결한 이미지·CSS는 불러오지 못하고, 외부 주소로 연결한 리소스도 결과에서 빠질 수 있습니다.
3. **이미지는 data URI로 넣으면 안전합니다.** `data:image/png;base64,…` 형식입니다.
4. **페이지 나누기는 CSS로 합니다.** 나누고 싶은 위치에 `page-break-after: always`를 준 빈 블록 요소를 넣습니다.

한글이 깨지면 `<meta charset="utf-8">`이 들어 있는지 확인하라는 안내도 있습니다. 용지 크기와 여백은 고정이라 바꿀 수 없으므로, 여백이 다른 양식은 HTML 쪽에서 맞춰야 합니다. 가로 용지로 바꾸는 방법은 문서에 없습니다.

![HTML PDF 변환 에이픽 이용 전 확인 화면](images/g-html-to-pdf-api/02.png)

*이용 전 확인 규칙과 요청·응답 영역이 이어지는 스크롤 화면입니다.*

## 호출 예시 1: 주문서 한 장

스타일을 HTML 안에 넣은 템플릿을 그대로 PDF로 만드는 문서의 예시입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/html_to_pdf' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'pagination=0' \
  --form-string 'html=<html><head><meta charset="utf-8"><style>h1{font-size:20px}</style></head><body><h1>주문서</h1><p>주문번호 A-1001</p><p>홍길동 님</p></body></html>' \
  --dump-header response.headers --output result.bin
```

HTML은 파일이 아니라 문자열이므로 `--form`이 아니라 `--form-string`으로 보냅니다. 응답 Content-Type이 `application/pdf`이면 `output.pdf`로 저장합니다.

## 호출 예시 2: 쪽 번호가 있는 여러 페이지

페이지를 나눌 위치에 `page-break-after`를 넣고 `pagination=1`로 하단 쪽 번호를 표시하는 예시입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/html_to_pdf' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'html=<html><head><meta charset="utf-8"></head><body><h1>1장</h1><div style="page-break-after: always"></div><h1>2장</h1></body></html>' \
  --form-string 'pagination=1' \
  --dump-header response.headers --output result.bin
```

각 페이지 하단 가운데에 현재 / 전체 형식 번호가 들어갑니다. 서버에서는 템플릿 엔진으로 HTML 문자열을 만든 뒤 같은 방식으로 보내면 됩니다. 키는 서버 환경변수에 두고 브라우저나 앱에 넣지 않습니다.

![HTML PDF 변환 API HTML 작성 규칙 점검표 도해](images/g-html-to-pdf-api/03.png)

*HTML을 보내기 전에 지킬 규칙 다섯 가지를 정리했습니다.*

## 요금과 오류 코드

요금은 성공한 건당 30P입니다. 페이지 수에 따라 달라진다는 설명은 없습니다. 기획 예시로 한 달에 주문 영수증 500건을 발행한다면 모두 성공했을 때 단순 계산으로 30P × 500 = 15,000P입니다. 실제 청구는 응답으로 확인해야 하고, 포인트의 원화 환산은 이 문서에 나오지 않습니다. 실패와 시간 초과 응답은 요금 차감이 없습니다.

실패하면 PDF 대신 JSON이 오며 HTTP 상태와 Content-Type을 먼저 확인해야 합니다.

| HTTP | data.error | 대처 |
|---|---|---|
| 400 | 입력 항목을 확인해 주세요. | html에 내용이 있는지 확인 |
| 424 | 요청을 처리하지 못했습니다. 잠시 후 다시 시도해 주세요. | HTML을 단순하게 줄여 다시 요청해 실패 원인 부분을 찾기 |
| 408 | 처리 시간 초과로 실패했습니다. | data.success가 3. 큰 이미지·긴 표를 줄이거나 문서를 나눠 요청 |

인증 오류(401), 허용 IP 오류(401), 포인트 부족(HTTP 200이지만 result.error 존재, 과금 없음), 폼 오류(FORM_DATA_INVALID 등)는 에이픽 공통 표와 같습니다. 이 문서에는 업로드 용량 제한 안내가 따로 없습니다. 다만 HTML 문자열도 multipart 요청 본문에 들어가므로 공통 오류 MULTIPART_LIMIT_OR_PARSE_ERROR의 "서비스별 제한이 우선 적용됩니다"라는 설명을 염두에 두세요.

![HTML PDF 변환 API 용지와 요금 숫자 도해](images/g-html-to-pdf-api/04.png)

*용지 크기와 여백, 단가를 숫자로 모았습니다.*

## 활용 장면 기획 예시

쇼핑몰 서버에서 주문이 완료되면 영수증 HTML 템플릿에 주문 정보를 채워 이 API로 보내고, 돌아온 PDF를 메일에 첨부하는 흐름을 생각해 볼 수 있습니다. 이때 템플릿은 다음을 지키면 문서의 주의를 피할 수 있습니다.

- 로고는 `<img src="data:image/png;base64,...">`로 넣기
- CSS는 `<style>`로 같은 HTML 안에 넣기
- `<meta charset="utf-8">` 넣기
- 여러 쪽이 될 수 있는 표는 `page-break-after` 위치를 정해 두기
- 여러 장 문서에는 `pagination=1` 사용

반대로 템플릿이 외부 CDN의 CSS나 폰트에 의존한다면 결과에서 빠질 수 있습니다. 문서는 "빠질 수 있다"고만 적고 구체적인 폰트 지원 목록은 제시하지 않으므로, 브랜드 글꼴이 중요한 문서는 먼저 한 건을 변환해 확인해야 합니다. 또 변환 실패 시에는 HTML을 단순하게 줄여 다시 요청해 어느 부분이 실패를 일으키는지 찾으라는 것이 문서의 방법입니다. 이 방식은 영수증처럼 정형화된 문서에 잘 맞고, 자바스크립트로 그린 화면의 변환 여부는 문서에 나오지 않습니다.

![HTML PDF 변환 API 이미지 CSS 리소스 처리 비교 도해](images/g-html-to-pdf-api/05.png)

*리소스를 넣는 방식별로 문서가 안내한 결과를 비교했습니다.*

## 자주 묻는 질문

**URL을 주면 그 페이지를 PDF로 만들어 주나요?** 문서의 파라미터는 HTML 코드(`html`)뿐이며 URL을 받는다는 설명은 없습니다.

**용지 크기나 여백을 바꿀 수 있나요?** A4와 여백(위·아래 1cm, 좌·우 2cm)은 고정이라고 적혀 있습니다.

**한글이 깨져요.** `<meta charset="utf-8">`이 들어 있는지 확인하라고 안내합니다.

**이미지가 안 나와요.** 상대 경로나 외부 주소의 이미지는 빠질 수 있으니 data URI로 넣으라는 것이 문서의 안내입니다.

## 마무리와 공식 문서

HTML PDF 변환 API는 HTML만 잘 준비하면 되는 단순한 구조입니다. 원문은 [에이픽 HTML PDF 변환 개발가이드](https://apick.app/dev_guide/html_to_pdf)에서 볼 수 있고, 결과 PDF를 여러 개 묶으려면 [PDF 파일 합치기](https://apick.app/dev_guide/pdf_merge)를 이어 쓸 수 있습니다. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 확인하세요. 가격과 조건은 2026-11-30 공개 화면 기준이므로 연동 전에 다시 확인하세요.

#에이픽 #apick #HTMLPDF변환API #HTMLtoPDF #영수증PDF #html_to_pdf #PDF쪽번호 #개발가이드
