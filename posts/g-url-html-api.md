---
id: apick-20261130-g-url-html-api
title: URL HTML 추출 API 사용법, 최종 주소와 유해 점수 읽기 #에이픽 #URLHTML추출 #유해사이트선별
labels: [URL HTML 추출 API, 웹페이지 HTML 가져오기, 에이픽, 유해 사이트 선별, URL HTML 추출 API 사용법, 웹페이지 HTML 가져오기 API, 유해 사이트 선별 API, 경쟁사 랜딩 페이지 변경 감시, 메타 태그 추출 API, apick]
status: ready
---
경쟁사 랜딩 페이지의 문구 변경을 추적하거나 상품 페이지의 메타 태그를 모아 분석하려는 개발팀은 브라우저 환경을 직접 띄우지 않고 URL 하나로 HTML 을 받는 방법을 찾게 됩니다. 에이픽의 URL HTML 추출 API는 `POST https://apick.app/rest/url_html` 에 주소를 보내면 페이지의 HTML 전체와 리디렉션을 거친 최종 주소, 불법·유해 사이트 가능성 점수를 JSON 으로 돌려줍니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했고, 요청 방법과 응답 필드, 5P 건당 요금, 오류 처리, 유해 점수를 해석하는 주의점을 설명합니다.

![URL HTML 추출 API 에이픽 개발가이드 상단 화면](images/g-url-html-api/01.png)

*개발가이드 상단에 POST 주소와 인증·요금 요약이 보이는 공개 화면입니다.*

## URL HTML 추출 API 한눈에 보기

문서는 이 API로 페이지 내용 분석, 메타 태그 확인, 변경 감시, 유해 사이트 선별을 할 수 있다고 설명합니다. 도입 효과로 브라우저 환경 운영 부담을 덜어냄, 페이지 변경 감시 자동화, 파싱 로직 개발에 집중이 적혀 있고, 사용처 예시는 가격 비교 서비스의 상품 페이지 분석, 마케팅팀의 경쟁사 랜딩 문구 변경 감시, 링크 미리보기 카드의 메타정보 추출입니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/url_html |
| 인증 | Authorization: Bearer 내 계정의 API 인증키 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 5P, 건당 (추출 성공 시) |
| 필수 파라미터 | url 1개 |
| 대상 | http·https 로 시작하는 공개 인터넷 주소 |
| 제외 대상 | 사내망·사설 IP·localhost, 로그인이 필요한 페이지 |

![URL HTML 추출 API 단가 대기시간 유해 점수 범위 도해](images/g-url-html-api/02.png)

*건당 단가와 권장 대기 시간, 유해 점수 범위를 숫자로 정리한 도해입니다.*

## 요청 파라미터와 호출 방법

파라미터는 `url` 하나이며 필수입니다. http·https 를 포함한 전체 주소를 문자열로 보냅니다. 문서의 최소 요청 예제는 다음과 같습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/url_html' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://apick.app'
```

문서는 응답까지 길면 30초 가까이 걸리므로 클라이언트 대기 시간을 60초 이상으로 두라고 안내합니다. 기본 타임아웃이 짧은 HTTP 클라이언트라면 먼저 이 값을 조정해야 합니다. 인증키는 서버 환경변수에 두고 브라우저나 앱에 넣지 말라는 연동 팁도 같이 지키세요.

## 응답 필드 읽는 법

성공 응답의 구조는 문서 예시를 줄이면 아래와 같습니다.

```json
{
  "data": {
    "search_result_page": "https://apick.app/",
    "html": "<!DOCTYPE html><html lang=\"ko\">...</html>",
    "illegal_score": 2,
    "illegal_category": "none",
    "success": 1
  },
  "api": { "success": true, "cost": 5, "ms": 4551, "pl_id": 3022117 }
}
```

| 필드 | 의미 (문서 설명 요약) |
|---|---|
| data.html | 페이지의 HTML 전체. 크기가 큰 페이지는 수 MB 가 될 수 있음 |
| data.search_result_page | 사용 예시는 리디렉션 뒤 최종 주소라고 설명. 필드 표의 일반 설명은 검색 결과 페이지 주소로 적혀 있어 표현이 다름 |
| data.illegal_score | 성인·도박·불법 복제·마약·사기 같은 불법·유해 서비스일 가능성 점수 0~100. 클수록 가능성이 높음 |
| data.illegal_category | 점수가 50 이상일 때 가장 가까운 범주. adult·gambling·piracy·drugs·fraud·other_crime, 해당 없으면 none. 응답에 없을 수도 있음 |
| data.success | 1 정상, 0 실패 또는 무료 응답, 시간 초과 시 3 |
| data.error | 오류 원인 문구. 성공 응답에는 없거나 빈 문자열 |
| api.cost | 이번 호출에서 실제 차감된 포인트. 정산 기준 |

![URL HTML 추출 API 이용 전 확인과 응답 예시 화면](images/g-url-html-api/03.png)

*이용 전 확인 문구, curl 요청 예제, JSON 응답 예시가 보이는 공개 화면입니다.*

data.html 은 수 MB 가 될 수 있으므로 메모리에 통째로 올릴 때는 크기를 고려하세요. `illegal_category` 가 없을 수 있다는 문서의 단서도 중요합니다. 그 경우에는 `illegal_score` 만으로 판단하라고 안내합니다.

## 유해 점수를 해석하는 방법과 주의점

문서의 두 번째 사용 예시는 신고된 링크가 불법·유해 사이트인지 1차로 걸러 낼 때 이 API를 쓰는 장면입니다. 안내는 세 가지입니다. 첫째, `illegal_score` 가 정한 기준값 이상이면 검토 대상으로 표시합니다. 문서의 응답 처리 설명은 일정 값(예: 70) 이상인지를 예로 듭니다. 둘째, `illegal_category` 가 있으면 범주를 함께 기록합니다. 셋째, 점수만으로 삭제·차단·결제처럼 되돌릴 수 없는 처리를 하지 말고 사람이 확인하는 단계를 두라고 합니다.

| 점수·범주 | 권장 처리 (문서 취지) |
|---|---|
| illegal_score 기준값 미만 | 일반 처리. 기준값은 서비스가 직접 정함 |
| 기준값 이상 | 검토 대상으로 표시하고 사람이 확인 |
| illegal_category 있음 | 범주를 함께 기록 |
| illegal_category 없음 | illegal_score 만으로 판단하되 되돌릴 수 없는 조치는 보류 |

기준값 70 은 문서의 예시일 뿐 에이픽이 정한 공식 기준이 아닙니다. 이 점수는 가능성 점수이며 특정 사이트가 불법이라는 판정이 아니라는 점을 서비스 문구에서도 분명히 해야 합니다.

![URL HTML 추출 API 유해 사이트 선별 운영 원칙 도해](images/g-url-html-api/05.png)

*유해 점수를 쓸 때 문서가 권하는 사람 확인 원칙을 점검표로 만들었습니다.*

## 요금과 시간 초과

요금은 추출에 성공했을 때 건당 5P 입니다. 실패하거나 시간이 초과되면 `data.error` 로 응답하며 차감이 없습니다. 문서 규칙으로 계산한 예시는 아래와 같습니다. 실제 차감액은 `api.cost` 가 기준입니다.

| 호출 수 | 계산한 포인트 |
|---|---|
| 10건 | 50P |
| 100건 | 500P |
| 1,000건 | 5,000P |

![URL HTML 추출 API 응답 필드 html 최종주소 유해점수 도해](images/g-url-html-api/04.png)

*응답 data 의 핵심 필드 세 가지를 카드로 정리했습니다.*

## 오류 코드와 대처

| HTTP | data.error | 대처 |
|---|---|---|
| 400 | 필수 입력값을 넣어 주세요. | url 을 채워 다시 요청 |
| 424 | 요청을 처리하지 못했습니다. 잠시 후 다시 시도해 주세요. | 주소가 http·https 가 아니거나 공개 주소가 아니거나 페이지가 열리지 않은 경우. 브라우저에서 열리는지 확인 |
| 408 | 처리 시간 초과로 실패했습니다. | data.success 가 3. 잠시 뒤 다시 요청 |
| 401 | 유효하지 않은 API키 입니다. | Bearer 헤더의 인증키 확인 |
| 401 | 허용되지 않은 IP주소 입니다. | 마이페이지의 허용 IP 설정과 요청 서버 IP 확인 |
| 200 | 사용 가능한 포인트이 부족합니다. | result.error 가 있으면 실패. 충전 후 재요청 |

오류 응답은 모두 `api.cost` 가 0 입니다. 문서는 400 은 값을 고친 뒤, 408·424 는 잠시 후 한 번 다시 시도하되 같은 입력의 짧은 간격 자동 반복은 하지 말라고 안내합니다.

## 응답 HTML 활용 예시 (Python)

아래 코드는 문서의 필드 이름(`data.html`, `data.search_result_page`)으로 만든 예시이며, 에이픽 제공 SDK 가 아닙니다. 표준 라이브러리만 사용해 title 과 meta description 을 읽습니다.

```python
import os, requests
from html.parser import HTMLParser

class Meta(HTMLParser):
    def __init__(self):
        super().__init__()
        self.title, self.desc, self._in_title = "", "", False
    def handle_starttag(self, tag, attrs):
        a = dict(attrs)
        if tag == "title": self._in_title = True
        if tag == "meta" and a.get("name") == "description":
            self.desc = a.get("content", "")
    def handle_endtag(self, tag):
        if tag == "title": self._in_title = False
    def handle_data(self, data):
        if self._in_title: self.title += data

r = requests.post(
    "https://apick.app/rest/url_html",
    headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
    files={"url": (None, "https://apick.app")},
    timeout=70,
)
body = r.json()
if body["data"].get("success") == 1:
    m = Meta(); m.feed(body["data"]["html"])
    print(m.title, "|", m.desc, "|", body["data"]["search_result_page"])
else:
    print("실패:", body["data"].get("error"))
```

## 문서에서 확인되지 않는 부분

자바스크립트로 나중에 그려지는 화면까지 HTML 에 포함되는지는 이 문서에 적혀 있지 않습니다. 다른 문서(URL Markdown 변환)는 그 점을 명시하지만, URL HTML 추출 문서에는 해당 문구가 없으므로 단정하지 마세요. 유해 점수의 산출 기준과 정확도 수치, User-Agent 나 로그인 세션 지원 여부도 나와 있지 않습니다.

## 활용 장면 (기획 예시)

아래는 문서의 사용처를 바탕으로 만든 기획 예시이며 실제 고객 사례가 아닙니다.

- 가격 비교 서비스가 상품 페이지 HTML 을 주기적으로 받아 가격 영역 마크업의 변화를 감지한다.
- 마케팅팀이 경쟁사 랜딩 페이지의 title 과 본문 문구를 날짜별로 저장해 변경 시점을 기록한다.
- 신고 접수 시스템이 신고된 링크를 먼저 추출해 점수가 높은 건을 담당자의 검토 큐 상단에 올린다.

## 자주 묻는 질문

**로그인이 필요한 페이지도 되나요?**
문서는 사내망·사설 IP·localhost, 로그인이 필요한 페이지를 추출 대상에서 제외한다고 적고 있습니다.

**요금은 언제 차감되나요?**
추출에 성공했을 때 건당 5P 이며 실패·시간 초과는 차감이 없습니다.

**유해 점수가 높으면 차단해도 되나요?**
문서는 점수만으로 되돌릴 수 없는 처리를 하지 말고 사람이 확인하라고 안내합니다.

**응답이 오래 걸리면요?**
30초 가까이 걸릴 수 있으니 클라이언트 대기 시간을 60초 이상으로 두세요.

**HTML 크기 제한이 있나요?**
크기가 큰 페이지는 수 MB 가 될 수 있다고만 적혀 있고 별도 한도는 문서에 없습니다.

## 마무리와 공식 링크

URL HTML 추출 API는 url 하나로 시작하지만 응답 속 유해 점수를 어떻게 다룰지가 운영 품질을 좌우합니다. 기준값은 서비스가 정하고, 되돌릴 수 없는 조치 전에는 사람이 확인하는 단계를 두세요. 가격과 조건은 바뀔 수 있으니 이용 직전에 공식 화면을 다시 확인하세요.

- [에이픽 바로가기](https://apick.app)
- [URL HTML 추출 개발가이드](https://apick.app/dev_guide/url_html)

#에이픽 #apick #URLHTML추출API #웹페이지HTML #유해사이트선별 #변경감시 #메타태그 #크롤링API
