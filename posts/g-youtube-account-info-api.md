---
id: apick-20261130-g-youtube-account-info-api
title: 유튜브 계정 정보 조회 API, user_id 하나로 채널·최근 영상 60개 #에이픽 #유튜브계정정보조회API #유튜브채널API
labels: [유튜브 계정 정보 조회 API, 유튜브 채널 정보 API, 유튜브 구독자 수 조회, 에이픽, 유튜브 구독자 수 조회 API, 유튜브 최근 영상 조회, 유튜브 핸들 조회, 인플루언서 채널 검증 API, crawl_youtube, apick]
status: ready
---
섭외 후보 유튜브 채널을 하나씩 열어 구독자 수와 최근 영상을 표에 옮겨 적는 일이 길어졌다면, 유튜브 계정 정보 조회 API가 그 단계를 한 번의 호출로 바꿔 줍니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, `user_id` 하나로 채널 기본 정보와 최근 업로드 영상을 받는 방법과 요금, 실패했을 때의 처리 기준을 순서대로 확인합니다.

![유튜브 계정 정보 조회 API 개발가이드, POST 주소와 기본 단가 40P](images/g-youtube-account-info-api/01.png)

*개발가이드 위쪽에서 POST 주소, Bearer 키 인증, form-data 요청 형식, 기본 단가 40P 안내를 확인한 화면입니다.*

## 한눈에 보는 유튜브 계정 정보 조회 API

에이픽 개발가이드는 이 API를 "유튜브 채널의 계정 정보와 최근 게시한 동영상 정보를 조회"하는 기능으로 소개합니다. 호출 방식은 아래 표처럼 단순합니다.

| 항목 | 문서에 적힌 내용 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/crawl_youtube` |
| 인증 | Bearer 키(`Authorization: Bearer` 헤더) |
| 요청 형식 | form-data (multipart/form-data) |
| 응답 | JSON |
| 필수 파라미터 | `user_id` 1개 |
| 요금 | 기본 단가 40P, 건당 |
| 응답 시간 | 최대 1분 정도, 클라이언트 제한 시간은 90초 이상 권장 |

채널의 이름·핸들·구독자 수·설명·인증 여부·프로필 이미지와, 최근 업로드 영상 최대 60개가 한 번에 옵니다. 섭외 후보를 거르는 팀, 채널 상태를 정리하는 관리 도구처럼 "채널 하나당 한 줄짜리 요약"이 필요한 곳에서 쓰도록 만든 API입니다.

## user_id 에 넣을 수 있는 값

이 API의 입력은 `user_id` 하나뿐이지만, 받아 주는 형태는 여러 가지입니다. 문서가 정리한 값은 다음과 같습니다.

| 입력 형태 | 예시 |
|---|---|
| 채널 아이디 | `CNN` |
| 핸들 | `@CNN` |
| 채널 ID(UC로 시작하는 24자) | `UCupvZG-5ko_eiXAupbDfxWw` |
| 채널 주소 | `/@핸들`, `/channel/UC…`, `/c/이름`, `/user/이름` 형식 |
| 영상 주소 | 받지 않음(`watch?v=…` 를 보내면 입력 오류 HTTP 400) |

문서는 같은 채널을 계속 추적한다면 응답의 `data.user.channel_id`를 저장해 다음 요청에 쓰라고 안내합니다. 핸들은 채널 운영자가 바꿀 수 있기 때문입니다. 반대로 사용자가 복사해 붙여 넣은 주소를 그대로 입력받는 화면이라면 가공 없이 보내도 됩니다.

![유튜브 계정 정보 조회 API user_id 입력 형식 4가지](images/g-youtube-account-info-api/02.png)

*문서가 받는다고 적은 user_id 입력 형태 네 가지를 정리한 도해입니다.*

## 응답에서 읽을 필드

문서의 200 응답 예시에서 확인되는 구조는 `data`와 `api` 두 덩어리입니다. 업무 결과는 `data`, 호출 처리와 과금은 `api`에 있습니다.

| 필드 | 설명 |
|---|---|
| `data.type` | 요청 타입, 12로 고정 |
| `data.result` | 조회 결과 본문. 1이면 성공 |
| `data.user.id` | 요청에 보낸 값이 그대로 돌아옴 |
| `data.user.channel_id` | UC로 시작하는 채널 ID |
| `data.user.name`, `handle`, `link` | 채널 이름, 핸들, 채널 주소 |
| `data.user.subscribe` | 화면 표시용 구독자 표기(예: 1840만명) |
| `data.user.subscriber_count` | 계산·정렬용 구독자 수(숫자) |
| `data.user.description`, `is_verified`, `thumbnail` | 소개글, 인증 여부, 프로필 이미지 |
| `data.user.posts[]` | 최근 업로드 영상, 최신순 최대 60개 |
| `posts[].video_id`, `thumbnail_link`, `contents`, `duration`, `view_count`, `thumbnail` | 영상 ID, 영상 주소, 제목 계열 문구, 길이, 조회수, 썸네일 |
| `api.success`, `api.cost`, `api.ms`, `api.pl_id` | 처리 여부, 실제 차감 포인트, 처리 시간(ms), 차감 기록 ID |

문서가 따로 짚는 값 처리 규칙이 있습니다. 구독자 수를 숨긴 채널은 `subscriber_count`와 `subscribe`가 모두 null이므로 0으로 바꿔 저장하지 말아야 합니다. `view_count`는 문자열 숫자로 오기 때문에 계산 전에 숫자로 바꿔야 하고, null이면 조회수를 알 수 없는 영상입니다. 영상이 없는 채널은 `posts`가 빈 배열입니다. 필드 표 아래에 "하위 필드 17개 더 보기"가 접혀 있으므로 전체 목록이 필요하면 개발가이드의 원문 응답 필드 표를 확인하세요.

## 호출 예시

문서의 최소 요청은 다음과 같습니다. 키는 환경변수 `APICK_API_KEY`에 두고 서버에서만 사용합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/crawl_youtube' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'user_id=CNN'
```

채널 ID나 채널 주소로 바꿔 보내는 경우도 파라미터 이름은 같습니다.

```bash
  # 채널 ID로 정확히 조회
--form-string 'user_id=UCupvZG-5ko_eiXAupbDfxWw'

  # 채널 주소를 그대로 붙여 넣기
--form-string 'user_id=https://www.youtube.com/@CNN'
```

아래는 문서의 파라미터와 판정 순서(HTTP 상태, `data.result`, `api.cost`)를 따라 만든 Python 예시입니다. 문서에 있는 Python 탭의 원문이 아니라 이 글을 위해 구성한 예시이므로, 실제 적용 전에 개발가이드의 언어 탭 코드와 대조해 주세요.

```python
import os
import requests

resp = requests.post(
    "https://apick.app/rest/crawl_youtube",
    headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
    files={"user_id": (None, "@CNN")},   # multipart/form-data
    timeout=90,                           # 문서 권장: 90초 이상
)
body = resp.json()
if resp.status_code == 200 and body["data"].get("result") == 1:
    user = body["data"]["user"]
    print(user["name"], user["subscriber_count"], len(user["posts"]))
    print("차감 포인트:", body["api"]["cost"])
else:
    print("실패:", body["data"].get("error"))
```

![유튜브 채널 정보 API 요청 예제, user_id=CNN cURL 호출](images/g-youtube-account-info-api/03.png)

*스크롤 화면에서 알아둘 점과 cURL 요청 예제(user_id=CNN) 영역을 확인한 화면입니다.*

## 요금과 실패했을 때의 과금

가격은 건당 기본 단가 40P입니다. 다만 문서는 "화면의 표시 단가와 실제 차감액이 다를 수 있으므로 정산은 응답의 `api.cost` 값을 기준으로 하라"고 적고 있습니다. 포인트 정산은 이 값으로 대조하는 것이 안전합니다.

입력 오류, 채널 없음, 시간 초과처럼 실패한 호출은 요금이 차감되지 않습니다. 실패 응답에는 `data.error`에 사유 문구와 `data.success`=0이 담기고 `api.cost`는 0입니다.

| HTTP | 상황 | 조치 |
|---|---|---|
| 400 | `user_id`가 비었거나 형식이 아님 | 값을 고친 뒤 다시 요청 |
| 404 | 채널 없음 | 주소·핸들 확인 |
| 408 | 시간 초과 | 잠시 후 다시 요청 |
| 424 | 조회 실패 | 잠시 후 다시 요청 |
| 401 | 인증키 오류·허용되지 않은 IP·비활성 계정 | 키, 마이페이지의 허용 IP 설정 확인 |

포인트 부족은 HTTP 200으로 오지만 `result.error`가 있으면 실패이며 과금되지 않습니다. 408·424는 잠시 후 한 번 다시 시도하고, 같은 입력으로 짧은 간격의 자동 반복은 하지 말라는 것이 문서의 안내입니다.

![유튜브 계정 정보 조회 API 응답 확인 순서와 api.cost](images/g-youtube-account-info-api/04.png)

*응답을 HTTP 상태부터 api.cost까지 네 단계로 확인하는 순서입니다.*

## 성공 여부를 판단하는 순서

문서는 "HTTP 성공과 업무 결과를 구분하라"고 강조합니다. HTTP 200이어도 업무가 실패일 수 있고, 반대로 과금 여부는 결과 유무와 별개로 `api.cost`에서 확인합니다. 응답을 읽는 순서는 HTTP 상태 → `api.success` → `data`의 `result`·`error` → `api.cost`입니다. 이 순서를 코드의 분기 순서와 맞추면 실패 응답을 성공으로 저장하는 실수를 줄일 수 있습니다.

## 활용 장면 (기획 예시)

아래는 문서의 값으로 계산해 본 기획 예시이며, 실제 고객 사례가 아닙니다. 한 팀이 섭외 후보 30개 채널의 현황표를 만든다고 가정해 보겠습니다. 채널당 1회 호출이 모두 성공하면 40P × 30건 = 1,200P가 차감됩니다. 입력 오류나 채널 없음으로 실패한 건은 차감되지 않으므로, 최종 비용은 응답마다 `api.cost`를 더해 확인합니다. 응답에서는 `subscriber_count`로 구독자 수를 정렬하고, `posts[0]`의 `view_count`를 숫자로 바꿔 최신 영상 반응을 비교하며, `posts`가 빈 배열인 채널은 최근 활동이 없는 후보로 따로 표시하는 식으로 표를 채울 수 있습니다.

## 계정 정보 조회 API와 채널 조회 API의 차이

문서는 쇼츠·라이브·재생목록 탭이나 받을 개수를 직접 고르고 싶다면 유튜브 채널 조회 API를 쓰라고 안내합니다. 두 문서에 적힌 차이를 표로 정리하면 다음과 같습니다.

| 비교 항목 | 계정 정보 조회 | 채널 조회 |
|---|---|---|
| 요청 주소 | `/rest/crawl_youtube` | `/rest/youtube_channel` |
| 단가 | 40P | 20P |
| 영상 목록 | 최근 업로드 최대 60개 | 탭 선택, 최대 100개 |

![유튜브 계정 정보 조회 API와 채널 조회 API 단가 비교](images/g-youtube-account-info-api/05.png)

*두 API의 주소, 단가, 영상 목록 범위, 응답 시간을 비교한 표입니다.*

채널 조회 쪽 사용법은 [유튜브 채널 조회 개발가이드](https://apick.app/dev_guide/youtube_channel)에서 확인할 수 있습니다.

## 이용할 때 확인할 점과 문서에 없는 부분

SNS 데이터는 각 플랫폼의 이용약관과 개인정보 보호 기준의 영향을 받습니다. 이 API 문서에는 플랫폼 약관에 관한 조항이 따로 적혀 있지 않고, 인증키를 서버 환경변수에만 두고 브라우저·앱에 넣지 말라는 안내가 있습니다. 채널 이름·소개·구독자 수는 채널 화면에 공개된 정보이지만, 여러 채널을 모아 목록으로 보관한다면 이용 목적을 정하고 보관 기간을 정해 관리하는 편이 안전합니다. 같은 계열의 다른 SNS 조회 문서(댓글 조회)가 "공개된 값만 오며 이용 목적에 맞게만 쓰라"고 안내하는 것과 같은 취지입니다. 플랫폼 약관 해석이나 개인정보 관련 법률 판단은 이 글이 다루는 범위가 아니므로 필요하면 전문가와 상의하세요.

또 문서의 응답 예시에서 확인되지 않는 것도 있습니다. 구독자 수의 시간별 변화 기록, 영상별 좋아요·댓글 수, 쇼츠와 일반 영상의 구분은 이 API 문서에 적혀 있지 않습니다. 이런 값이 필요하면 영상 단위 조회나 채널 조회 문서를 따로 확인해야 합니다.

## 자주 묻는 질문

**영상 주소로도 채널 정보를 받을 수 있나요?**
받을 수 없습니다. 문서에는 영상 주소를 받지 않는다고 적혀 있고, `watch?v=…` 형태를 보내면 HTTP 400 입력 오류가 됩니다.

**핸들이 바뀌면 어떻게 하나요?**
핸들은 운영자가 바꿀 수 있으므로, 같은 채널을 계속 추적할 때는 응답의 `data.user.channel_id`를 저장해 이 값으로 요청하라는 것이 문서의 안내입니다.

**호출이 실패해도 포인트가 빠지나요?**
입력 오류, 채널 없음, 시간 초과 같은 실패 호출은 요금 차감이 없다고 문서에 적혀 있습니다. 실제 차감액은 `api.cost`로 확인하세요.

**응답이 느린데 정상인가요?**
문서는 응답까지 최대 1분 정도 걸릴 수 있다고 안내하며 클라이언트 제한 시간을 90초 이상으로 두라고 권합니다.

## 정리와 공식 문서 링크

유튜브 계정 정보 조회 API는 `user_id` 하나로 채널 기본 정보와 최근 영상 최대 60개를 JSON으로 받는 40P짜리 호출입니다. 처음 연동한다면 키 발급과 첫 호출 순서가 적힌 [에이픽 시작하기 가이드](https://apick.app/dev_guide/start)를 먼저 보고, 이 API의 최신 명세는 [유튜브 계정 정보 조회 개발가이드](https://apick.app/dev_guide/crawl_youtube)에서 확인하세요. 서비스 전체는 [에이픽 바로가기](https://apick.app)에서 볼 수 있습니다. 가격과 응답 필드는 2026-11-30 공개 문서 기준이므로 연동 직전에 한 번 더 확인하는 것을 권합니다.

#에이픽 #apick #유튜브계정정보조회API #유튜브채널정보 #유튜브구독자수조회 #유튜브최근영상 #crawl_youtube #인플루언서채널검증
