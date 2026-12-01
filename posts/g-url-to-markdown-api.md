---
id: apick-20261130-g-url-to-markdown-api
title: URL Markdown 변환 API 사용법, format·max_chars 옵션 정리 #에이픽 #URLMarkdown변환 #웹본문추출
labels: [URL Markdown 변환 API, 웹페이지 마크다운 변환, 에이픽, 웹 본문 추출 API, URL Markdown 변환 API 사용법, URL JSON 변환, 웹 문서 아카이빙, 요약 파이프라인 입력, apick]
status: ready
---
웹 문서를 요약·번역·사내 색인에 넣으려는 개발자는 페이지를 복사할 때마다 메뉴와 부가 영역이 섞여 들어오는 문제를 겪습니다. 에이픽의 URL Markdown 변환 API는 `POST https://apick.app/rest/url_to_markdown` 에 주소를 보내면 메뉴·각주 같은 본문 밖 요소를 걷어 낸 본문을 Markdown 이나 구조화된 JSON 으로 정리해 돌려줍니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했고, format 과 max_chars 옵션, 응답 필드, 건당 15P 요금, 오류 처리를 설명합니다.

![URL Markdown 변환 API 에이픽 개발가이드 상단 화면](images/g-url-to-markdown-api/01.png)

*개발가이드 상단에 POST 주소와 인증·요금 요약이 보이는 공개 화면입니다.*

## URL Markdown 변환 API 개요

문서는 이 API의 장점을 본문만 골라 정돈된 결과로 받는 것, 파싱 코드 유지보수 부담이 없는 것, 요약·번역 입력으로 바로 쓰는 것으로 소개합니다. 사용처 예시는 사내 자료 아카이빙, 요약 파이프라인 입력, 뉴스·리서치 정리 자동화입니다. 제공 정보 항목에는 주소 하나를 보내면 본문만 남기며, 자바스크립트로 나중에 표시되는 글도 결과에 포함된다고 적혀 있습니다. 같은 항목에 접힌 안내가 2개 더 있으나 공개 화면에는 펼쳐지지 않아 확인하지 못했습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/url_to_markdown |
| 인증 | Authorization: Bearer 내 계정의 API 인증키 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 15P, 건당 |
| 파라미터 | url(필수), format(선택), max_chars(선택) |

![URL Markdown 변환 API url format max_chars 파라미터 도해](images/g-url-to-markdown-api/02.png)

*요청 파라미터 세 가지와 기본값·범위를 카드로 정리했습니다.*

## 요청 파라미터 표

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| url | string | 필수 | 변환할 페이지의 전체 주소. http·https 포함 |
| format | string | 선택 | markdown, json, both 중 하나. 생략하면 both(기본) |
| max_chars | integer | 선택 | 본문 최대 글자 수. 기본 100000, 허용 범위 1000~200000 |

format 이 markdown·json·both 가 아니면 `format 은 markdown·json·both 중 하나여야 합니다.`(400)가 돌아옵니다. max_chars 가 범위를 벗어나면 요청이 거부된다고 문서가 적고 있습니다. 문서의 최소 요청 예제는 다음과 같습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/url_to_markdown' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://example.com/article' \
  --form-string 'format=both'
```

## format 값에 따른 응답 차이

format 을 어떻게 보내느냐에 따라 응답에 들어가는 필드가 달라집니다. 문서의 설명을 정리하면 아래와 같습니다.

| format | 응답에 담기는 것 | 어울리는 일 |
|---|---|---|
| markdown | data.markdown 본문 (json 필드는 문서에 명시되지 않음) | 위키·문서 도구에 본문 붙이기 |
| json | data.json (headings, text, links, images). 이 경우 data.markdown 은 없음 | 검색 색인용 평문·링크·이미지 목록 |
| both | 둘 다 | 문서 저장과 색인을 한 번에 처리 |

문서는 format 이 json 이면 `data.markdown` 필드가 없다고 명시합니다. markdown 일 때 json 필드가 빠지는지는 공개 화면에 적혀 있지 않으니 코드에서는 필드가 없을 수 있다는 전제로 읽는 편이 안전합니다.

![URL Markdown 변환 API 요청 예제와 응답 예시 화면](images/g-url-to-markdown-api/03.png)

*제공 정보 안내, curl 요청 예제, markdown·json 응답 예시가 보이는 공개 화면입니다.*

## 응답 필드 읽는 법

문서의 응답 예시(format=both)를 줄이면 아래와 같습니다.

```json
{
  "data": {
    "url": "https://example.com/article",
    "title": "기사 제목",
    "description": "기사 요약",
    "markdown": "# 기사 제목\n\n첫 문단입니다.\n\n- 항목 하나\n- 항목 둘",
    "json": {
      "headings": [ { "level": 1, "text": "기사 제목" } ],
      "text": "기사 제목 첫 문단입니다. 항목 하나 항목 둘",
      "links": [ { "text": "자세히", "href": "https://example.com/more" } ],
      "images": [ { "src": "https://example.com/a.png", "alt": "그림" } ]
    },
    "word_count": 18,
    "markdown_chars": 62,
    "truncated": false,
    "success": 1
  },
  "api": { "success": true, "cost": 15, "ms": 4321, "pl_id": 50232 }
}
```

| 필드 | 의미 (문서 설명 요약) |
|---|---|
| data.url | 실제로 연 주소. 입력 주소가 다른 곳으로 넘겨졌으면 그 최종 주소 |
| data.title | 문서 제목. 없으면 빈 문자열 |
| data.description | 문서 설명(요약 메타). 없으면 빈 문자열 |
| data.markdown | 본문을 옮긴 Markdown. format 이 json 이면 없음 |
| data.json | headings(level, text), text, links(text, href), images(src, alt) 를 묶은 객체 |
| data.word_count | 본문 단어 수. 공백 기준으로 셈 |
| data.markdown_chars | Markdown 본문 글자 수 |
| data.truncated | 본문이 max_chars 를 넘어 잘렸으면 true |
| data.success | 1 정상, 0 실패 또는 무료 응답 |
| api.cost | 이번 호출에서 실제 차감된 포인트 |

응답 필드 표에는 26개가 있으며 하위 필드 10개가 접혀 있어 공개 화면에서 전부 확인하지는 못했습니다. 위 표는 화면에 펼쳐진 항목과 예시 응답을 기준으로 했습니다.

## max_chars 와 truncated 처리

본문이 길어 max_chars 를 넘으면 잘린 채 돌아오고 `data.truncated` 가 true 가 됩니다. 문서의 첫 번째 사용 예시는 truncated 가 true 이면 max_chars 를 올려 다시 요청하라고 안내합니다. 기본 100000자로 충분하다면 그대로 쓰고, 긴 문서를 다룬다면 상한 200000자까지 올릴 수 있습니다. 200000자를 넘는 본문은 이 API 한 번으로는 전부 받을 수 없으므로 잘림 여부를 반드시 확인해야 합니다. 요청마다 단가는 같습니다.

아래 Python 예시는 문서의 필드 이름으로 만든 것이며 에이픽 제공 SDK 가 아닙니다. truncated 이면 한 번 더 큰 값으로 요청합니다. 재요청은 15P 가 다시 차감되므로 처음부터 넉넉한 값을 쓰는 편이 비용 면에서 낫습니다.

```python
import os, requests

def fetch_md(url, max_chars=100000):
    r = requests.post(
        "https://apick.app/rest/url_to_markdown",
        headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
        files={"url": (None, url), "format": (None, "markdown"), "max_chars": (None, str(max_chars))},
        timeout=70,
    )
    data = r.json()["data"]
    if data.get("success") != 1:
        return None, data.get("error")
    return data, data.get("truncated")
```

## 요금 계산

요금은 건당 15P 입니다. 같은 문서군의 URL HTML 추출 API 는 건당 5P 이므로 본문 정리까지 맡길 때 단가가 다른 점을 비교해 선택하세요.

| 비교 | URL HTML 추출 | URL Markdown 변환 |
|---|---|---|
| 건당 단가 | 5P | 15P |
| 돌려주는 것 | HTML 전체, 최종 주소, 유해 점수 | 본문 Markdown·JSON, 제목, 설명 |
| 100건 계산 | 500P | 1,500P |
| 1,000건 계산 | 5,000P | 15,000P |

계산 값은 공개 단가를 곱한 예시이며 실제 차감액은 `api.cost` 가 기준입니다. 실패 응답은 `data.success` 0, `api.cost` 0 이라 차감이 없습니다.

![URL Markdown 변환 API format markdown json both 비교 도해](images/g-url-to-markdown-api/04.png)

*format 세 값의 응답과 쓰임새를 비교한 도해입니다.*

## 오류 코드와 대처

| HTTP | data.error | 원인·조치 |
|---|---|---|
| 400 | URL 형식이 올바르지 않습니다. | 주소가 없거나 형태가 아님. http·https 전체 주소 전송 |
| 400 | http 또는 https로 시작하는 주소만 사용할 수 있습니다. | 다른 방식의 주소는 열 수 없음 |
| 400 | 요청 가능한 호스트에서 다시 요청해 주세요. | 내부망·루프백 주소. 외부에 공개된 주소만 가능 |
| 400 | format 은 markdown·json·both 중 하나여야 합니다. | 셋 중 하나로 전송 |
| 424 | 본문을 찾지 못했습니다. 다른 주소로 시도해 주세요. | 읽을 본문이 없음(이미지·스크립트만 있는 화면 등) |
| 424 | 페이지를 열지 못했습니다. 주소와 접속 가능 여부를 확인해 주세요. | 접속 실패·시간 초과. 잠시 후 재시도 |
| 401 | 유효하지 않은 API키 입니다. | Bearer 헤더의 인증키 확인 |
| 200 | 사용 가능한 포인트이 부족합니다. | result.error 가 있으면 실패. 충전 후 재요청 |

오류 응답은 `data.success` 0, `api.cost` 0 이며 요금이 차감되지 않습니다. 문서는 408·424 는 잠시 후 한 번 다시 시도하고 같은 입력의 짧은 간격 자동 반복은 하지 말라고 안내합니다.

![URL Markdown 변환 API 건당 15P max_chars 기본값 도해](images/g-url-to-markdown-api/05.png)

*건당 단가와 max_chars 기본값·최대값을 숫자로 정리한 도해입니다.*

## 문서에서 확인되지 않는 부분

본문을 고르는 판정 기준, 표(table)나 코드 블록이 Markdown 에서 어떻게 표현되는지, 응답 시간의 수치 기대값은 문서에 없습니다. 접힌 안내 2개와 하위 필드 10개 역시 공개 화면에서 확인하지 못했습니다. 로그인이 필요한 페이지를 지원하는지도 적혀 있지 않으므로 공개 주소만 쓴다고 가정하세요. 결과를 요약·번역에 쓸 때 원문 저작권과 이용 조건은 서비스 운영자가 별도로 확인해야 하며, 법률 판단은 전문가의 영역입니다.

## 활용 장면 (기획 예시)

아래는 문서의 사용처를 바탕으로 만든 기획 예시이며 실제 고객 사례가 아닙니다.

- 리서치 팀이 참고 기사 주소 목록을 보내 Markdown 으로 받아 사내 위키에 붙인다.
- 검색 색인 팀이 format=json 으로 `data.json.text` 를 색인 본문으로, `links` 를 연결 정보로 쓴다.
- 요약 파이프라인이 `data.markdown_chars` 로 길이를 확인한 뒤 요약 단계로 넘긴다.

## 자주 묻는 질문

**format 을 생략하면 어떻게 되나요?**
기본값은 both 이며 Markdown 과 JSON 이 모두 옵니다.

**긴 문서가 잘리나요?**
max_chars(기본 100000, 최대 200000)를 넘으면 잘리고 `data.truncated` 가 true 가 됩니다.

**JSON 의 links 는 중복이 있나요?**
문서는 links 와 images 가 같은 주소를 한 번만 담는다고 설명합니다.

**실패하면 요금이 나가나요?**
실패 응답은 `api.cost` 가 0 이며 차감이 없습니다.

**자바스크립트로 그려지는 글도 되나요?**
문서의 제공 정보 항목은 나중에 표시되는 글도 결과에 포함된다고 적고 있습니다.

## 마무리와 공식 링크

URL Markdown 변환 API는 url 하나로 시작해 format 과 max_chars 두 옵션으로 결과 모양과 길이를 정합니다. truncated 확인과 건당 15P 비용만 챙기면 요약·색인 파이프라인의 첫 단계로 쓸 수 있습니다. 가격과 조건은 바뀔 수 있으니 이용 직전에 공식 화면을 다시 확인하세요.

- [에이픽 바로가기](https://apick.app)
- [URL을 Markdown·JSON으로 변환 개발가이드](https://apick.app/dev_guide/url_to_markdown)

#에이픽 #apick #URLMarkdown변환API #웹페이지마크다운 #웹본문추출 #URLJSON변환 #문서아카이빙 #요약파이프라인
