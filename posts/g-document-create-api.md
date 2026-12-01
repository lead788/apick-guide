---
id: apick-20261130-g-document-create-api
title: 문서 만들기 API, 빈 문서·서식으로 문서함에 저장하는 법 #에이픽 #문서만들기API #문서생성API
labels: [문서 만들기 API, 문서 생성 API, 문서 JSON, 에이픽, 문서함 저장 API, document_create, 문서 JSON 구조, 서명 도장 이미지 삽입, inlineImage, 에이픽 문서 자동작성]
status: ready
---
서비스 안에서 사용자가 쓴 문서를 저장하려면 보통 저장소와 편집 흐름을 따로 만들어야 합니다. 문서 만들기 API는 그 첫 단계를 대신해 주는 경로로, 빈 문서나 서식 키로 새 문서를 만들어 문서함에 저장하고 이후 수정·다운로드로 이어 갈 수 있게 합니다. 에이픽의 `document_create`는 요금이 무료이며, 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리해 요청 값과 문서 JSON의 한도를 한 번에 볼 수 있게 만든 설명서입니다.

![문서 만들기 API 개발가이드 상단 화면, 무료 요금 표시](images/g-document-create-api/01.png)

*문서 만들기 개발가이드 상단에는 POST 주소와 인증·응답 형식, 요금 무료가 표시됩니다.*

## 문서 만들기 API 호출 개요

[개발가이드의 문서 만들기 쪽](https://apick.app/dev_guide/document_create)에 적힌 개요를 표로 옮겼습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/document_create |
| 인증 | Bearer 키 |
| 요청 형식 | 요약 칸은 form-data, 예제는 application/json |
| 응답 | JSON |
| 요금 | 무료 |
| 설명 | 빈 문서 또는 양식으로 새 문서를 만들고 문서함에 저장합니다 |

"저장·열기·목록·수정·삭제·견적은 무료"라는 문구가 같은 문서 묶음에 공통으로 있어서, 문서를 만들고 고치는 단계에는 포인트가 들지 않습니다. 비용은 AI 작성(성공당 20P)이나 DOCX·PDF 내려받기(최초 100P) 같은 뒤쪽 단계에서 생깁니다.

## 요청 파라미터 4개, 필수는 request_id 하나

| 이름 | 타입 | 필수 | 문서 설명 |
|---|---|---|---|
| title | string | 선택 | 문서에 표시할 제목, 최대 120자 |
| form | string | 선택 | 서식 키. 자유 문서는 빈 문자열 |
| content | object | 선택 | 문서 JSON. type=doc, content에 문단·표·텍스트·서명·도장 이미지(inlineImage), 스키마 버전 1 |
| request_id | string | 필수 | 중복 방지 요청 ID. UUID 권장, 같은 요청의 재시도는 같은 값 |

필수 값이 `request_id` 하나뿐이라는 점이 이 API의 특징입니다. 제목도 내용도 서식도 생략할 수 있고, 생략한 항목은 "서버 기본값이 적용되거나 해당 조건이 해제"된다고 적혀 있습니다. 서식으로 시작하고 싶다면 `form`에 서식 키를 넣습니다. 서식 키의 목록은 서식 자동작성 쪽 `form_list`로 확인한다고 같은 문서 묶음에 적혀 있고, 이 글에서는 키 값을 따로 만들지 않습니다.

## 문서 JSON 구조: type이 doc인 객체

문서 본문은 `type`이 `doc`인 객체이고 안에 `content` 배열이 들어갑니다. 문서가 보여 주는 가장 작은 예는 다음과 같습니다.

```json
{"type":"doc","content":[{"type":"paragraph","content":[{"type":"text","text":"회의 내용"}]}]}
```

문서가 지원한다고 밝힌 노드와 서식은 아래와 같습니다.

| 구분 | 이름(문서 표기) |
|---|---|
| 블록 | paragraph(문단), heading(제목), table(표), bulletList·orderedList(목록), pageBreak(페이지 나누기) |
| 글자 | text |
| 이미지 | image(블록 이미지), inlineImage(글 속 이미지) |
| 글자 서식 | bold, italic, underline, textStyle(글꼴·크기·색상) |

heading의 단계 값이나 table의 행·칸 구조 같은 세부 속성은 2026-11-30 공개 문서에 적혀 있지 않습니다. 이 글도 그 부분을 지어내지 않고, 문단과 텍스트만 쓰는 예제로 한정합니다.

## 한도 숫자를 한눈에

| 대상 | 한도 |
|---|---|
| 본문 글자 수 | 100,000자까지 |
| 블록 이미지 | 6개까지, 각 PNG·JPEG data URL 300KB 이하 |
| 글 속 이미지 | 문서당 12개까지 |
| 글 속 이미지 src | PNG·JPEG data URL, 2MB 이하(필수) |
| 제목(title) | 최대 120자 |

![문서 만들기 API 본문·이미지 한도 숫자 도해](images/g-document-create-api/02.png)

*본문 100,000자, 블록 이미지 6개, 글 속 이미지 12개, 제목 120자를 정리했습니다.*

## 서명·도장을 글자 사이에 넣는 inlineImage

`inlineImage`는 문단이나 표 칸 안의 글자 사이에 넣는 서명·도장·이미지입니다. 속성(attrs)은 아래처럼 정리됩니다.

| 속성 | 설명 |
|---|---|
| src | PNG·JPEG data URL, 2MB 이하(필수). 저장할 때 PNG로 바뀌고 긴 변이 800px보다 크면 줄어듭니다 |
| kind | signature(서명)·stamp(도장)·image(일반 이미지), 기본 image |
| layout | inline(줄 안에 자리 차지)·front(글자 위에 겹침). 서명·도장은 기본 front, 일반 이미지는 inline |
| width | 16~624px. 기본값 서명 120, 도장 64, 일반 이미지 160. 높이는 원본 비율 |
| offsetX·offsetY | front일 때 가로·세로 이동(px, -800~800). 생략하면 앞의 '(인)'·'(서명 또는 인)' 글자 위에 놓임 |
| alt | 대체 글, 100자 이하 |

서명·도장은 흰 배경이 투명해지고 저장된 문서의 `src`는 보낸 값과 다를 수 있다는 점도 문서가 알려 줍니다. 저장 뒤에 이미지 원본과 바이트가 같다고 가정하는 코드는 만들지 않는 편이 좋습니다. 문서의 도장 예는 다음과 같습니다.

```json
{"type":"paragraph","content":[{"type":"text","text":"대표이사 홍길동 (인)"},{"type":"inlineImage","attrs":{"src":"data:image/png;base64,...","kind":"stamp","layout":"front","width":64}}]}
```

## 호출 예시: 주간 업무 보고서 문서 만들기

문서의 최소 요청 예입니다. 본문을 담은 JSON 파일을 `--data-binary`로 보냅니다.

```bash
curl --fail-with-body --request POST "https://apick.app/rest/document_create" \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --header "Content-Type: application/json" \
  --data-binary @document-request.json
```

```json
{"title":"주간 업무 보고서","content":{"type":"doc","content":[{"type":"paragraph","content":[{"type":"text","text":"이번 주 진행한 업무를 정리합니다."}]}]},"request_id":"YOUR_REQUEST_ID"}
```

자유 문서로 만들 때는 `form`을 빈 문자열로 두거나 생략합니다. 응답 예시는 실패 형태 하나만 공개되어 있어서, 성공했을 때 문서 식별자가 어느 필드로 돌아오는지는 2026-11-30 기준 문서에 적혀 있지 않습니다. 다음 단계(`document_get`, `document_update`)에 필요한 식별자를 어디서 읽는지는 테스트 API로 응답을 먼저 확인하세요.

## 만든 뒤 이어지는 순서와 보관기간

문서의 "문서 작성 순서"는 다음과 같이 이어집니다.

1. `document_create`로 문서를 만들고 `document_get`으로 엽니다.
2. 편집한 뒤 `document_update`에 현재 `version`을 넣어 저장합니다. 수정 충돌은 409로 알려 줍니다.
3. `document_quote`의 `version`과 `content_hash`를 `document_download`에 전달하면 DOCX를 받습니다.

![문서 만들기 API 이후 저장·견적·다운로드 순서 도해](images/g-document-create-api/03.png)

*문서 만들기에서 DOCX 다운로드까지 이어지는 다섯 단계입니다.*

문서는 최초 저장 또는 마지막 수정·다운로드 후 14일간 보관됩니다. 열기와 변경 없는 저장은 기한을 연장하지 않고, 기한이 지나면 문서와 파일이 삭제됩니다. 본인 문서만 사용할 수 있으며 없는 문서·만료 문서는 404로 알려 줍니다. 장기 보관이 필요한 문서는 내려받아 자체 저장소에 두는 설계가 필요합니다.

![문서 만들기 API 문서 작성 순서와 JSON 예시 화면](images/g-document-create-api/04.png)

*스크롤한 화면에는 문서 작성 순서, 문서 JSON 예, inlineImage 속성 설명이 이어서 보입니다.*

## 오류 확인 포인트

요청 값이 맞지 않으면 `data.error` 문구와 `data.success`가 0인 응답이 돌아오고 HTTP 상태는 400·404·408·424 중 하나이며 과금은 없습니다. 문서 JSON이 한도를 넘는 경우처럼 입력 문제는 400 계열로 돌려받는다고 예상할 수 있지만, 한도 초과 시 정확한 오류 문구는 문서에 적혀 있지 않습니다. 멀티파트 형식 오류용 코드 `MULTIPART_LIMIT_OR_PARSE_ERROR`(400·413)와 `FORM_DATA_INVALID` 같은 코드도 문서에 있으니 로그에 `error.code`를 함께 남기세요.

## 활용 장면(기획 예시)

아래는 문서의 값으로 계산한 기획 예시입니다.

**고객별 안내문 발행.** 고객 50명에게 이름만 다른 안내문을 만든다고 하면 `document_create` 50번은 무료입니다. 이 가운데 DOCX를 내려받는 문서가 50건이면 최초 100P × 50건 = 5,000P가 듭니다. 만들기와 내려받기를 분리해 두면 사용자가 파일이 필요하다고 눌렀을 때만 비용이 발생하게 설계할 수 있습니다.

**양식 기반 문서 발행.** 신청서 서식 키를 `form`에 넣어 빈 문서를 만들고, 이후 사용자가 항목을 채우도록 편집 화면으로 연결하는 흐름입니다.

**업무 자동화의 첫 단계.** 다른 시스템에서 이벤트가 생길 때 문서함에 빈 문서를 미리 만들어 두는 용도입니다. 단, 14일 보관 규칙 때문에 만든 뒤 오래 방치되는 문서가 없도록 정리 규칙을 정해야 합니다.

![문서 만들기 API 활용 장면 도해](images/g-document-create-api/05.png)

*문서에 적힌 용도를 바탕으로 한 활용 장면 네 가지입니다.*

## 자주 묻는 질문

**Q. 문서 만들기에 포인트가 드나요?**
요금은 무료이고, 저장·열기·목록·수정·삭제·견적도 무료라고 적혀 있습니다.

**Q. 필수 항목은 무엇인가요?**
`request_id`뿐입니다. 제목·서식·내용은 생략할 수 있습니다.

**Q. 이미지를 넣을 수 있나요?**
블록 이미지는 6개까지(각 300KB 이하), 글 속 이미지는 문서당 12개까지(각 2MB 이하)이고 모두 PNG·JPEG data URL입니다.

**Q. 만든 문서는 언제까지 남나요?**
최초 저장 또는 마지막 수정·다운로드 뒤 14일입니다. 열기만 해서는 기한이 늘지 않습니다.

## 마무리

`document_create`는 `title`·`form`·`content`를 모두 생략할 수 있는 무료 경로이고, 문서 JSON의 노드 종류와 이미지 한도가 설계의 핵심입니다. 가입은 [에이픽 바로가기](https://apick.app)에서, 최신 사양은 [문서 만들기 API 개발가이드](https://apick.app/dev_guide/document_create)에서 다시 확인하세요.

#에이픽 #apick #문서만들기API #문서생성API #문서JSON #inlineImage #document_create #개발가이드
