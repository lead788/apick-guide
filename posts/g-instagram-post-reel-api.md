---
id: apick-20261130-g-instagram-post-reel-api
title: 인스타그램 게시물 조회 API, 릴스 조회수·좋아요·해시태그 받기 #에이픽 #인스타그램게시물조회API #릴스조회수
labels: [인스타그램 게시물 조회 API, 인스타그램 릴스 조회, 인스타그램 데이터 수집, 에이픽, 인스타그램 릴스 조회 API, 인스타그램 릴스 조회수, 인스타그램 좋아요 수 조회, 인스타그램 해시태그 추출, 협찬 게시물 성과 리포트, instagram_post]
status: ready
---
협찬 게시물이 올라가면 담당자는 화면을 캡처해 좋아요와 댓글 수를 보고서에 옮겨 적어야 합니다. 인스타그램 게시물 조회 API는 게시물이나 릴스의 주소 하나로 좋아요·댓글 수·조회수·캡션·해시태그·미디어 주소와 작성자 정보를 JSON으로 돌려주는 호출입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 받을 수 있는 주소 형식과 `content_type`별로 읽는 필드, 유료 파트너십 표시 구분, 10P 요금과 실패 처리를 순서대로 설명합니다. 릴스 조회 API를 찾는 분도 같은 호출을 쓰게 됩니다.

![인스타그램 게시물 조회 API 개발가이드, 기본 단가 10P](images/g-instagram-post-reel-api/01.png)

*개발가이드 위쪽에서 게시물·릴스 주소로 좋아요·댓글 수·조회수를 조회한다는 소개와 기본 단가 10P를 확인한 화면입니다.*

## 인스타그램 게시물 조회 API로 받는 정보

개발가이드는 이 API를 "인스타그램 공개 게시물·릴스 한 건의 좋아요·댓글 수·조회수·캡션·해시태그·미디어 주소와 작성자 정보를 받는" 기능으로 설명합니다. 호출 개요는 다음과 같습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/instagram_post` |
| 인증 | Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON |
| 필수 파라미터 | `url` 1개 |
| 요금 | 기본 단가 10P, 건당 |
| 응답 시간 | 최대 15초(15초 안에 결과가 없으면 시간 초과), 클라이언트 제한 시간 20초 이상 권장 |

## url 에 보낼 수 있는 주소

받는 주소는 게시물 주소와 릴스 주소입니다. 프로필 주소는 받지 않습니다.

| 주소 형태 | 예시 |
|---|---|
| 게시물 | `/p/코드/` |
| 릴스 | `/reel/코드/`, `/reels/코드/`, `/tv/코드/` |
| 사용자명이 앞에 붙은 주소 | 그대로 받음 |
| 쿼리스트링이 붙은 공유 주소 | 그대로 받음(예: `?igsh=…`) |
| 프로필 주소 | 받지 않음 → 인스타그램 프로필 조회 사용 |

공유 버튼으로 복사한 주소처럼 뒤에 쿼리스트링이 붙어 있어도 가공 없이 보내면 된다는 점이 실무에서 편합니다. 같은 게시물을 10분 안에 다시 조회하면 앞선 결과와 같은 값이 올 수 있다는 점은 문서가 직접 안내합니다. 실시간에 가까운 수치 변화를 보려는 용도라면 이 점을 감안해야 합니다.

![인스타그램 게시물 조회 API url 주소 형식과 릴스 주소](images/g-instagram-post-reel-api/02.png)

*게시물·릴스·공유 주소는 받고 프로필 주소는 받지 않는다는 점을 정리했습니다.*

## 응답 필드

200 응답의 `data`에는 아래 필드가 있습니다. 문서의 응답 필드 표와 예시를 기준으로 정리했습니다.

| 필드 | 설명 |
|---|---|
| `url`, `shortcode` | 게시물 주소와 주소에 포함된 짧은 코드 |
| `username` | 계정 표시 이름(@ 없이). 같은 표시 이름을 여러 계정이 쓸 수 있어 ID와 함께 저장 권장 |
| `caption` | 캡션. 줄바꿈·해시태그 포함 가능 |
| `content_type` | `Image`·`Video`·`Carousel`·`Reel` 중 하나 |
| `posted_at` | 작성 시각, ISO 8601(시간대 포함) |
| `likes`, `comments`, `views` | 좋아요 수, 댓글 수(집계 값), 조회수. 숨겼거나 확인할 수 없으면 null |
| `duration_sec` | 영상 길이(초). 없으면 null |
| `hashtags` | 해시태그 목록. 없으면 빈 배열 |
| `is_paid_partnership` | 유료 파트너십·협찬 표시가 있는 게시물인지 여부 |
| `coauthors` | 공동 작성자 사용자명 목록 |
| `thumbnail_url`, `image_urls`, `video_url` | 썸네일, 이미지 주소 목록(최대 20개), 영상 주소 |
| `author` | 작성자 묶음(문서 예시에는 `followers`, `is_verified`, `profile_url`) |
| `api.success`, `api.cost`, `api.pl_id`, `api.ms` | 처리 여부, 차감 포인트, 차감 기록 ID, 처리 시간 |

`comments`는 댓글 목록이 아니라 집계 값이라는 점에 주의하세요. 실제 댓글 내용은 이 API에서 받을 수 없습니다. 필드 표 아래에는 "하위 필드 3개 더 보기"가 접혀 있으므로 `author`의 전체 구성은 개발가이드 원문에서 확인하세요.

## content_type 별로 읽는 값

문서는 `content_type`에 따라 읽을 필드를 나누라고 안내합니다. `Reel`·`Video`면 `views`와 `duration_sec`를, `Image`·`Carousel`이면 `image_urls[]`를 읽습니다. 문서 예시의 이미지 게시물 응답은 `views`와 `duration_sec`가 null이고 `video_url`이 빈 문자열입니다. 즉 "조회수가 null이면 오류"가 아니라 이미지 게시물이거나 조회수가 제공되지 않는 경우일 수 있으므로, 숫자 필드를 0으로 바꿔 저장하지 말고 null을 그대로 구분해 저장하는 편이 안전합니다.

## 호출 예시

게시물 주소와 릴스 주소는 같은 `url` 파라미터로 보냅니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/instagram_post' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.instagram.com/p/DeHufcWDCjf/'
```

```bash
  --form-string 'url=https://www.instagram.com/reel/DeHufcWDCjf/'
  --form-string 'url=https://www.instagram.com/p/C0AbCdEfGhI/?igsh=example'
```

다음은 `content_type`에 따라 필드를 읽는 흐름을 담아 이 글을 위해 구성한 Python 예시입니다. 문서의 Python 탭 원문이 아니므로 적용 전에 개발가이드와 대조해 주세요.

```python
import os, requests

r = requests.post(
    "https://apick.app/rest/instagram_post",
    headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
    files={"url": (None, "https://www.instagram.com/reel/DeHufcWDCjf/")},
    timeout=20,   # 문서 권장: 20초 이상
)
body = r.json()
d = body["data"]
if r.status_code == 200 and "error" not in d:
    kind = d["content_type"]
    if kind in ("Reel", "Video"):
        print(kind, d["views"], d["duration_sec"])
    else:
        print(kind, len(d["image_urls"]))
    print("좋아요", d["likes"], "댓글", d["comments"], "협찬표시", d["is_paid_partnership"])
else:
    print("실패:", d.get("error"))
```

![인스타그램 릴스 조회 API 사용 방법, 공개 게시물만 조회](images/g-instagram-post-reel-api/03.png)

*스크롤 화면에서 url 형식, 공개 게시물만 조회, 최대 15초 응답 안내와 요청 입력 항목을 확인한 화면입니다.*

## 유료 파트너십 표시와 공동 작성자

브랜드 협업 게시물을 따로 집계하고 싶을 때를 위해 문서는 `is_paid_partnership`와 `coauthors`를 안내합니다. `is_paid_partnership`가 `true`면 유료 파트너십 표시가 있는 게시물이고, 공동 작성자의 사용자명은 `coauthors[]`에 옵니다. 값이 없으면 필드가 생략되거나 null일 수 있다고 문서가 밝히므로, 코드에서는 "true일 때만 협업 게시물"로 처리하고 null·생략은 별도 분류하는 방식이 안전합니다.

## 미디어 주소는 일정 시간이 지나면 열리지 않습니다

`image_urls[]`·`video_url`·`thumbnail_url`은 일정 시간이 지나면 열리지 않는다고 문서가 반복해서 안내합니다. 보관이 필요하면 받은 즉시 내려받으라는 것이 문서의 권고이지만, 타인이 올린 이미지·영상을 내려받아 보관하거나 재사용하는 일은 저작권과 인스타그램 이용약관의 영향을 받을 수 있습니다. 이 문서에는 해당 조건이 적혀 있지 않으므로 보관 목적과 기간을 정해 직접 확인하세요.

## 요금과 실패 처리

성공한 조회는 건당 10P입니다. 입력 오류·대상 없음·시간 초과 같은 실패 호출은 `data.error` 안내와 함께 오고 요금 차감이 없으며, 실제 차감액은 `api.cost`로 확인합니다.

| 상황 | HTTP | 문서 설명 |
|---|---|---|
| 입력 오류 | 400 | `url`이 없거나 게시물·릴스 주소 형식이 아님 |
| 게시물 없음 | 404 | 게시물 주소 확인 |
| 시간 초과 | 408 | 제한 시간 안에 결과를 받지 못함. 잠시 후 재요청 |
| 비공개·조회 실패 | 424 | 비공개 게시물이거나 결과를 받지 못함. 비공개 게시물은 다시 요청해도 조회가 안 됨 |

문서는 408·424는 잠시 후 한 번 다시 시도하고 같은 입력으로 짧은 간격의 자동 반복은 하지 말라고 안내합니다.

![인스타그램 게시물 조회 API 10P 단가와 15초 응답 시간](images/g-instagram-post-reel-api/04.png)

*단가와 응답 시간, 권장 제한 시간, 재조회 간격을 숫자로 정리했습니다.*

## SNS 데이터 수집 전에 확인할 점

이 API는 공개 게시물만 조회합니다. 비공개 게시물은 실패로 끝나고 요금이 차감되지 않습니다. 응답에는 작성자 사용자명과 계정 지표(`author`)가 들어 있으므로, 수집 목적을 정하고 목적에 필요한 필드만 저장하며 보관 기간을 정해 관리하는 것을 권합니다. 인스타그램 이용약관과 개인정보 관련 법령은 이 문서에 정리돼 있지 않으니 서비스 기획 단계에서 직접 확인하고, 해석이나 법률 판단은 전문가와 상의하세요.

## 활용 장면 (기획 예시)

아래는 문서의 값으로 계산한 기획 예시이며 실제 이용 사례가 아닙니다. 한 캠페인에서 협업 게시물과 릴스 40건의 성과표를 만든다고 가정합니다. 건당 10P이므로 40건이 모두 성공하면 400P가 차감되고, 비공개 전환이나 삭제로 실패한 건은 차감되지 않습니다. 표에는 `likes`·`comments`·`views`를 열로 두고, `is_paid_partnership`가 `true`인 행과 `coauthors`가 있는 행을 따로 표시하며, 숨김 지표는 빈칸으로 두는 식으로 구성할 수 있습니다. 같은 게시물을 10분 안에 다시 조회하면 같은 값이 올 수 있으므로 하루 한 번처럼 간격을 두고 점검하는 방식이 어울립니다.

![인스타그램 데이터 수집 전 확인 목록, 게시물 조회 API](images/g-instagram-post-reel-api/05.png)

*SNS 데이터를 수집하기 전에 정할 다섯 가지 항목입니다.*

## 자주 묻는 질문

**프로필 주소를 넣으면 어떻게 되나요?**
받지 않습니다. 프로필·계정 정보는 인스타그램 프로필 조회 API를 쓰세요. 잘못된 주소는 HTTP 400 입력 오류이며 과금되지 않습니다.

**릴스 조회수는 어떻게 받나요?**
릴스 주소(`/reel/…`)를 `url`로 보내고, `content_type`이 `Reel`이면 `views`와 `duration_sec`를 읽습니다.

**비공개 게시물은 조회되나요?**
공개 게시물만 조회됩니다. 비공개 게시물은 HTTP 424로 실패하고 과금되지 않습니다.

**좋아요 수가 null이면요?**
작성자가 숨겼거나 확인할 수 없는 경우입니다. 0과 구분해 저장하라는 것이 문서의 안내입니다.

## 정리와 공식 문서 링크

인스타그램 게시물 조회 API는 게시물·릴스 한 건의 반응 지표와 미디어 주소를 10P에 받는 호출입니다. 최신 명세는 [인스타그램 게시물·릴스 조회 개발가이드](https://apick.app/dev_guide/instagram_post)에서, 계정 단위 정보는 [인스타그램 프로필 조회 개발가이드](https://apick.app/dev_guide/instagram_profile)에서 확인하세요. 인증키 발급은 [시작하기 가이드](https://apick.app/dev_guide/start), 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 필드는 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #인스타그램게시물조회API #인스타그램릴스조회 #릴스조회수 #인스타그램좋아요수 #instagram_post #협찬게시물성과
