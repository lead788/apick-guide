---
id: apick-20261130-g-youtube-playlist-api
title: 유튜브 재생목록 조회 API, 최대 200개 영상을 순서대로 받기 #에이픽 #유튜브재생목록API #유튜브플레이리스트
labels: [유튜브 재생목록 조회 API, 유튜브 플레이리스트 API, 재생목록 동기화, 에이픽, 유튜브 재생목록 영상 목록, 강의 재생목록 동기화, 유튜브 playlist 조회, 재생목록 영상 200개, youtube_playlist, apick]
status: ready
---
유튜브 재생목록 조회 API는 공개 재생목록의 주소나 ID를 보내면 제목, 설명, 만든 채널, 전체 영상 수, 마지막 수정일과 수록 영상 목록을 재생목록 순서대로 최대 200개까지 JSON으로 돌려주는 에이픽 API입니다. 강의 시리즈를 서비스에 옮겨 적다 빠뜨리거나 순서를 틀려 본 운영자를 위해, 호출 규칙과 200개 한도, 실패 처리를 문서 기준으로 정리했습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![유튜브 재생목록 조회 API 개발가이드, 재생목록 수록 영상 목록 소개 화면](images/g-youtube-playlist-api/01.png)

*개발가이드 위쪽에서 POST 주소, form-data 요청, 기본 단가 20P 건당을 확인한 화면입니다.*

## 유튜브 재생목록 조회 API가 필요한 때

문서의 소개는 "공개 재생목록의 제목·설명·채널·전체 영상 수와 수록 영상 목록을 재생목록 순서대로 받습니다. 영상 항목의 id는 영상 정보·댓글·자막 조회에 그대로 넣을 수 있습니다"입니다. 문서가 드는 이용처는 온라인 강의 플랫폼의 커리큘럼 연동, 음악·팟캐스트 큐레이션 서비스, 사내 교육 포털의 영상 목록 동기화입니다. 공통점은 사람이 만든 재생목록의 순서를 그대로 믿고 가져와야 한다는 점입니다.

이 API가 하는 일은 목록과 요약 정보를 주는 것입니다. 각 영상의 업로드일, 태그, 챕터처럼 상세한 정보는 영상 정보 조회 API에서 얻습니다. 응답의 영상 항목이 가진 id를 다음 호출의 입력으로 쓰도록 설계되어 있습니다.

## 호출 개요

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/youtube_playlist |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 20P, 건당 |
| 응답 시간 | 보통 6초 이내, 최대 약 60초 (제한 시간 90초 이상 권장) |

![유튜브 재생목록 조회 API video_count와 count 차이](images/g-youtube-playlist-api/02.png)

*전체 영상 수와 이번 응답에 담긴 영상 수를 비교한 도해입니다.*

## 요청 파라미터: url과 count

| 파라미터 | 필수 | 설명 |
|---|---|---|
| url | 필수 | 재생목록 URL(list= 포함) 또는 재생목록 ID (예: PL로 시작) |
| count | 선택 | 받을 영상 수 1~200, 기본 50. 범위를 벗어나면 거부 |

url에 넣을 수 있는 형태가 세 가지로 문서에 나옵니다. 첫째는 `https://www.youtube.com/playlist?list=…` 형태의 재생목록 주소, 둘째는 PL 등으로 시작하는 재생목록 ID만 적은 값, 셋째는 재생 중인 영상 주소에 `list=` 가 붙은 주소입니다. 셋째는 영상 주소라도 list= 가 붙어 있으면 재생목록으로 조회합니다. 반대로 list= 가 없는 영상 주소는 입력 오류(HTTP 400)이며, 영상 한 개의 정보는 영상 정보 조회 API로 가야 합니다.

기본값이 50개라는 것도 기억하세요. count를 생략하면 앞에서부터 50개만 옵니다. 재생목록이 120개짜리인데 count를 빼먹으면 70개가 조용히 빠집니다.

## 200개 한도와 video_count, count의 차이

문서는 한도를 아주 분명하게 적었습니다. "앞에서부터 최대 200개까지 받습니다. 201번째 이후 영상은 이 API로 받을 수 없습니다. 삭제·비공개 처리된 영상은 목록에서 빠질 수 있습니다." 더 받기 위한 offset이나 페이지 지정 파라미터는 문서에 없습니다.

응답에서는 두 숫자를 구분해서 읽어야 합니다.

| 필드 | 의미 |
|---|---|
| data.video_count | 재생목록 전체 영상 수, 모르면 null |
| data.count | 이번 응답에 담긴 영상 수 |

문서의 응답 처리 안내는 "두 값이 다르면 count를 늘려 다시 요청하세요(최대 200)"라고 말합니다. 그리고 두 번째 사용 예시는 video_count가 200보다 크면 201번째 이후는 이 API로 받을 수 없다고 덧붙입니다. 그러므로 강의 시리즈를 동기화하는 시스템이라면 video_count와 count를 비교해 잘림 여부를 로그에 남기고, 200개를 넘는 목록은 운영자에게 알리는 경고를 만들어 두는 편이 안전합니다. 또 삭제·비공개 영상이 목록에서 빠질 수 있으므로 video_count와 count가 같아도 화면에서 본 번호와 어긋날 수 있습니다.

![유튜브 재생목록 조회 API 요청 예제와 응답 예시, url과 count 파라미터 화면](images/g-youtube-playlist-api/03.png)

*스크롤 화면에서 요청 예제, 응답 예시, 파라미터 표를 확인한 화면입니다.*

## 응답 구조

최상위 data에는 playlist_id, url, title, description, channel, video_count, view_count, modified_date, count, videos, success가 있습니다. 문서는 이 API의 응답 필드를 36개로 세고 하위 필드 19개를 더 보기로 펼쳐 둡니다.

| 필드 | 설명 |
|---|---|
| title | 재생목록 제목, 없으면 null |
| description | 재생목록 설명, 없으면 빈 문자열 |
| channel | 만든 채널 id, name, url, handle. 값이 없으면 null이며 그때는 영상 항목의 channel을 확인 |
| view_count | 재생목록 조회수, 비공개·삭제 항목은 집계에서 빠지고 실시간으로 변동 |
| modified_date | 마지막 수정일 YYYY-MM-DD, 모르면 null |
| videos[] | 재생목록 순서대로 type, id, url, title, duration, view_count, channel, thumbnail 등 |

videos의 항목은 응답 예시에서 description, live_status, published_at이 null이었습니다. 목록 API는 가볍게 설계되어 있어서 이런 필드가 비는 경우가 많다고 보고, 필요하면 영상 정보 조회로 채우는 것이 문서 구조에 맞는 접근입니다.

## 호출 예시

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_playlist' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.youtube.com/playlist?list=PLRqwX-V7Uu6ZiZxtDDRCi6uhfTH4FilpH' \
  --form-string 'count=2'
```

```python
# 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.
import os
import requests

def get_playlist(list_id_or_url: str, count: int = 200):
    resp = requests.post(
        "https://apick.app/rest/youtube_playlist",
        headers={"Authorization": "Bearer " + os.environ.get("APICK_API_KEY", "YOUR_API_KEY")},
        files={"url": (None, list_id_or_url), "count": (None, str(count))},
        timeout=95,
    )
    data = resp.json().get("data", {})
    if resp.status_code != 200 or data.get("error"):
        raise RuntimeError(f"{resp.status_code} {data.get('error')}")
    total, got = data.get("video_count"), data.get("count")
    truncated = total is not None and total > got   # 잘림 여부를 로그에 남긴다
    return data["videos"], truncated
```

![유튜브 재생목록 조회 API 최대 개수와 기본값](images/g-youtube-playlist-api/04.png)

*최대 개수, count 기본값, 단가를 정리한 도해입니다.*

## 요금과 실패 처리

성공한 조회 한 건에 20P입니다. 눈여겨볼 문장은 이것입니다. "재생목록이 비어 있어 data.count가 0인 응답도 정상 응답이라 과금됩니다." 영상이 하나도 없는 재생목록을 조회해도 20P가 나갈 수 있다는 뜻입니다. 반대로 실패한 호출은 요금이 차감되지 않습니다.

| HTTP | 상황 | 해결 안내 |
|---|---|---|
| 400 | 입력 오류 | 재생목록 주소·ID 형식과 count 범위 확인, list= 없는 영상 주소는 영상 정보 조회 사용 |
| 404 | 재생목록 없음 | 삭제·비공개 재생목록이거나 잘못된 주소 |
| 408 | 시간 초과 | 잠시 후 같은 요청, count를 줄이면 빨라짐 |
| 424 | 일시적 조회 실패 | 잠시 후 같은 요청 |

기획용 계산도 해 보겠습니다. 단가는 각 문서 기준이며 실제 차감은 api.cost로 확인하세요.

| 작업 | 호출 | 합계 |
|---|---|---|
| 재생목록 1개(120개 영상) 목록 받기 | 재생목록 조회 1회 | 20P |
| 120개 영상 상세 채우기 | 영상 정보 조회 120회 | 2,400P |
| 재생목록 10개 정기 동기화 | 조회 10회 | 200P |

목록만 갱신하는 정기 작업은 싸고, 상세 채우기는 영상 수만큼 비용이 늘어납니다. 그래서 새로 생긴 영상 id만 골라 상세를 채우는 방식이 비용을 줄입니다.

## 활용 장면 (기획 예시)

아래는 문서의 이용처를 바탕으로 한 기획 예시이며 실제 이용 사례가 아닙니다.

- **강의 커리큘럼 동기화**: 강의 서비스가 강사의 재생목록 id를 등록해 두고, 하루 한 번 목록을 받아 차시 번호와 제목을 갱신합니다. videos 순서가 곧 차시 순서입니다.
- **사내 교육 포털**: 교육팀이 만든 재생목록의 modified_date가 이전 값과 바뀌었을 때만 상세 갱신을 실행해 호출 수를 줄입니다.
- **큐레이션 페이지**: 여러 재생목록에서 title, thumbnail, duration만 뽑아 카드 목록을 만듭니다.

![유튜브 재생목록 조회 API 영상 id 연결 순서](images/g-youtube-playlist-api/05.png)

*재생목록 조회, 잘림 확인, 영상 정보 조회로 이어 가는 순서 도해입니다.*

## 유튜브 데이터 수집 전에 확인할 점

이 API는 공개 재생목록만 조회하고, 삭제·비공개 재생목록은 404로 처리합니다. 재생목록을 만든 채널과 수록 영상의 제목·썸네일은 각 게시자의 저작물이거나 이를 표시한 정보입니다. 목록을 자기 서비스에 옮겨 보여 줄 때는 유튜브 서비스 약관과 게시자의 권리, 영상 재생을 어떤 방식으로 제공할지에 관한 정책을 따로 확인해야 하며, 문서에는 이에 대한 내용이 적혀 있지 않습니다. 개인 채널 정보를 대량으로 쌓는다면 수집 목적과 보관 기간을 정하고 필요한 필드만 남기세요. 법령 판단은 관련 법령 확인과 전문가 상담이 필요합니다.

## 자주 묻는 질문

**재생목록 ID만으로 되나요?**
됩니다. PL 등으로 시작하는 ID를 url 값에 그대로 보냅니다.

**영상 재생 주소에 list=가 붙어 있으면요?**
그 주소를 그대로 보내면 재생목록으로 조회합니다.

**200개가 넘는 재생목록은 어떻게 하나요?**
201번째 이후 영상은 이 API로 받을 수 없다고 문서가 명시합니다. 이어 받는 방법은 적혀 있지 않습니다.

**count를 생략하면 몇 개가 오나요?**
기본 50개입니다.

**빈 재생목록도 과금되나요?**
data.count가 0인 정상 응답도 과금된다고 문서가 설명합니다.

## 정리와 공식 문서 링크

유튜브 재생목록 조회 API는 20P로 재생목록의 요약 정보와 수록 영상을 순서대로 최대 200개 받는 호출입니다. count 기본값이 50이라는 점, video_count와 count를 비교해 잘림을 확인할 것, 상세 정보는 영상 정보 조회로 따로 채워야 한다는 점이 실무 포인트입니다. 규칙은 2026-11-30 공개 문서 기준입니다.

- [유튜브 재생목록 조회 API 개발가이드](https://apick.app/dev_guide/youtube_playlist)
- [유튜브 영상 정보 조회 API 개발가이드](https://apick.app/dev_guide/youtube_metadata)
- [유튜브 채널 조회 API 개발가이드](https://apick.app/dev_guide/youtube_channel)
- [API 시작하기·인증](https://apick.app/dev_guide/start)
- [에이픽 바로가기](https://apick.app)

#에이픽 #apick #유튜브재생목록조회API #유튜브플레이리스트API #재생목록동기화 #강의목록연동 #youtube_playlist #영상목록수집
