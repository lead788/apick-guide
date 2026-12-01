---
id: apick-20261130-g-youtube-video-metadata-api
title: 유튜브 영상 정보 조회 API, 조회수·태그·챕터·자막 언어 한 번에 #에이픽 #유튜브영상정보API #유튜브메타데이터
labels: [유튜브 영상 정보 조회 API, 유튜브 메타데이터 API, 유튜브 조회수 조회, 에이픽, 유튜브 영상 메타데이터 API, 유튜브 조회수 좋아요 조회 API, 유튜브 태그 챕터 추출, 유튜브 영상 정보 수집, 유튜브 쇼츠 정보 조회, youtube_metadata]
status: ready
---
유튜브 영상 정보 조회 API는 공개 영상 하나의 주소나 11자리 영상 ID를 보내면 제목, 설명, 채널, 길이, 조회수·좋아요·댓글 수, 업로드일, 태그, 챕터, 썸네일 목록, 제공 자막 언어를 한 번에 JSON으로 받는 에이픽 API입니다. 조회수와 태그를 영상마다 복사해 시트에 붙여 넣던 담당자가 필드 구성과 null 처리, 실패 규칙을 문서 기준으로 확인하도록 정리했습니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![유튜브 영상 정보 조회 API 개발가이드, 조회수·태그·챕터 조회 소개 화면](images/g-youtube-video-metadata-api/01.png)

*개발가이드 위쪽에서 POST 주소, form-data 요청, 기본 단가 20P 건당을 확인한 화면입니다.*

## 유튜브 영상 정보 조회 API가 한 번에 주는 것

문서의 소개는 "공개 영상 하나의 제목·설명·채널·길이·조회수·좋아요·댓글 수·업로드일·태그·챕터·썸네일과 제공 자막 언어를 한 번에 받습니다"입니다. 영상 한 개만 조회하며, 재생목록은 유튜브 재생목록 조회, 채널은 유튜브 채널 조회를 쓰라고 이용 전 확인에 명시되어 있습니다. 문서가 드는 이용처는 대행사의 협찬 영상 성과 리포트, 콘텐츠 관리 시스템의 영상 카드 생성, 영상 SEO 분석 도구입니다.

이 API는 SNS 조회 묶음에서 허브 같은 위치에 있습니다. 해시태그·재생목록 응답이 주는 영상 id를 받아 상세를 채우고, 자막 언어와 썸네일 정보를 보고 자막 다운로드·썸네일 다운로드로 이어 가는 출발점이 되기 때문입니다.

## 호출 개요

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/youtube_metadata |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 20P, 건당 |
| 응답 시간 | 보통 6초 이내, 최대 약 60초 (제한 시간 90초 이상 권장) |

![유튜브 영상 정보 조회 API 응답 필드 묶음](images/g-youtube-video-metadata-api/02.png)

*성과, 분류, 구조, 자막 네 묶음으로 응답 필드를 나눈 도해입니다.*

## 입력: 주소 형태와 영상 ID

요청 파라미터는 url 하나이며 필수입니다. 파라미터 설명은 "유튜브 영상 URL 또는 11자리 영상 ID"이고, 첫 번째 사용 예시는 watch, youtu.be, shorts, live, embed 주소를 모두 받는다고 설명합니다. 세 번째 사용 예시는 영상 ID만 저장해 둔 경우 주소를 다시 만들지 말고 11자리 ID를 그대로 보내라고 합니다. 목록 API가 주는 id를 그대로 넣을 수 있다는 뜻입니다.

반대로 재생목록이나 채널 주소는 입력 오류(HTTP 400)입니다. 주소 입력창을 만들 때는 list= 가 붙은 주소나 채널 주소가 들어오지 않도록 안내 문구를 두는 편이 좋습니다.

## 응답 필드 지도

응답 필드 표는 37개 항목이고 하위 필드 9개가 따로 펼쳐집니다. 용도별로 묶으면 아래와 같습니다.

| 용도 | 필드 | 메모 |
|---|---|---|
| 식별 | video_id, url | url은 watch?v= 형태의 표준 주소 |
| 노출 | title, description, thumbnail, thumbnails | thumbnail은 가장 큰 해상도, thumbnails는 큰 것부터 주소·가로·세로 |
| 채널 | channel (id, name, url, handle, follower_count, is_verified) | 채널을 못 찾으면 null |
| 성과 | view_count, like_count, comment_count | 비공개·확인 불가이면 null |
| 분류 | categories, tags, language | language는 자동 감지라 실제 언어와 다를 수 있음 |
| 시점 | upload_date, live_status | upload_date는 YYYY-MM-DD, 예약 공개는 공개일 기준 |
| 접근 | availability, age_limit | public·unlisted 등, 0이면 연령 제한 없음 |
| 구조 | duration, chapters | duration은 초, chapters는 start_time 순서 |
| 자막 | subtitle_languages, automatic_caption_count | 아래 별도 설명 |

live_status는 not_live, is_live, is_upcoming, was_live, post_live 중 하나이며 모르면 null입니다. is_live나 is_upcoming이면 지표가 계속 바뀐다고 문서가 알려 줍니다. 그러니 성과 보고서에 쓸 값은 live_status가 not_live나 was_live로 정리된 뒤에 저장하는 편이 해석이 쉽습니다.

가장 중요한 습관은 null 처리입니다. 응답 처리 안내는 "채널이 숨긴 지표나 확인이 어려운 값은 null이므로 0과 구분하세요"라고 적습니다. 좋아요를 비공개로 한 영상은 like_count가 null이고, 이를 0으로 저장하면 평균 계산이 틀어집니다.

![유튜브 영상 정보 조회 API 요청 예제와 응답 예시 화면](images/g-youtube-video-metadata-api/03.png)

*스크롤 화면에서 요청 예제와 응답 예시, 파라미터 표를 확인한 화면입니다.*

## 자막 필드: subtitle_languages와 automatic_caption_count

두 필드는 이름이 비슷하지만 뜻이 다릅니다. subtitle_languages는 "사용자가 직접 등록한 자막의 언어 코드 목록"이며 자동 생성 자막은 포함되지 않습니다. automatic_caption_count는 자동 생성 자막이 제공되는 언어의 수이고 0이면 자동 자막이 없는 영상입니다. 문서는 수동 자막 언어가 있으면 자막 다운로드 API의 lang으로 그대로 쓸 수 있다고 안내하고, 자동 생성 자막까지 확인하려면 유튜브 자막 목록 조회를 쓰라고 말합니다.

문서 두 곳의 예시를 나란히 보면 같은 영상 ID(dQw4w9WgXcQ)인데 영상 정보 조회 예시에서는 automatic_caption_count가 158, 자막 목록 조회 예시에서는 2입니다. 예시는 길이를 줄이려고 목록을 두 개만 적었다는 설명이 자막 목록 쪽에 붙어 있습니다. 예시 값은 설명을 위한 것이므로 실제 수치를 기대하지 말고 항상 응답을 확인하세요.

## 호출 예시

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_metadata' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.youtube.com/watch?v=dQw4w9WgXcQ'
```

```python
# 문서의 파라미터로 만든 예시이며 에이픽 제공 코드가 아닙니다.
import os
import requests

def video_info(video: str):
    resp = requests.post(
        "https://apick.app/rest/youtube_metadata",
        headers={"Authorization": "Bearer " + os.environ.get("APICK_API_KEY", "YOUR_API_KEY")},
        files={"url": (None, video)},  # 주소 또는 11자리 ID
        timeout=95,
    )
    data = resp.json().get("data", {})
    if resp.status_code != 200 or data.get("error"):
        return {"ok": False, "status": resp.status_code, "error": data.get("error")}
    return {
        "ok": True,
        "id": data["video_id"],
        "views": data.get("view_count"),   # null 은 0 과 다릅니다
        "likes": data.get("like_count"),
        "chapters": len(data.get("chapters") or []),
        "manual_langs": data.get("subtitle_languages") or [],
    }
```

![유튜브 영상 정보 조회 API와 자막·썸네일 API 연결](images/g-youtube-video-metadata-api/04.png)

*영상 정보 조회 다음에 어떤 API로 이어 가는지 정리한 도해입니다.*

## 오류와 문서의 불일치

실패한 호출은 요금이 차감되지 않으며 data.error에 안내 문구가 담깁니다. 문서의 오류 표는 이렇습니다.

| HTTP | 상황 | 문서 설명 |
|---|---|---|
| 400 | 입력 오류 | 주소 형식·11자리 ID 확인, 재생목록·채널 주소는 각 API 사용 |
| 404 | 영상 없음 | 삭제·비공개·지역 제한 영상, 시작 전 예약 방송도 올 수 있음 |
| 403 | 연령 제한 | 연령 제한 영상은 조회 대상에서 제외 |
| 403 | 회원 전용 | 채널 회원 전용 영상은 조회 대상에서 제외 |
| 408 | 시간 초과 | 잠시 후 같은 요청 |
| 424 | 일시적 조회 실패 | 잠시 후 같은 요청 |

한 가지 어긋나는 대목이 있습니다. 위 오류 표는 연령 제한과 회원 전용을 HTTP 403으로 적었지만, 두 번째 사용 예시에는 "연령 제한·회원 전용 영상은 HTTP 424이며 과금되지 않습니다"라고 쓰여 있습니다. 어느 쪽이 현재 동작인지는 문서만으로 알 수 없습니다. 과금되지 않는다는 점은 두 곳이 같으니, 코드에서는 상태 코드 하나에 의존하지 말고 data.error 문구와 api.cost를 함께 기록하세요. 한 가지 더, 404 설명에 "시작 전 예약 방송도 이 응답이 올 수 있습니다"가 있어서 예약된 라이브를 수집 대상에서 놓칠 수 있습니다.

## 요금과 파이프라인 계산

조회 한 건에 20P입니다. 영상 정보를 다른 API와 이어 붙일 때의 단순 합계를 기획용으로 계산해 보면 다음과 같습니다. 단가는 각 API 개발가이드 기준이며, 실제 차감은 응답의 api.cost로 확인하세요.

| 흐름 | 호출 | 합계 |
|---|---|---|
| 영상 50개 성과 시트 | 영상 정보 조회 50회 | 1,000P |
| 위 50개 중 자막 있는 영상만 자막 목록 확인 | 자막 목록 조회(건당 20P) 최대 50회 | 최대 1,000P |
| 그중 8개 자막 파일 받기 | 자막 다운로드(건당 30P) 8회 | 240P |

자막이 없는 영상은 이 응답의 subtitle_languages가 비어 있고 automatic_caption_count가 0일 때 걸러 낼 수 있어서, 자막 목록 호출을 줄이는 데 쓸 수 있습니다. 다만 자동 자막 유무는 이 필드의 개수만 알려 주므로 언어는 목록 조회로 확인해야 합니다.

## 활용 장면 (기획 예시)

아래는 문서의 이용처를 바탕으로 한 기획 예시이며 실제 이용 사례가 아닙니다.

- **협찬 영상 성과표**: 협찬 계약 영상 20개의 주소를 모아 월말에 조회하고 view_count, like_count, comment_count를 표로 만듭니다. 비공개 지표는 빈칸으로 두고 사유를 비고에 적습니다.
- **챕터 목차 생성**: chapters가 비어 있지 않은 영상에서 start_time으로 목차를 만들어 사내 교육 포털에 붙입니다.
- **영상 SEO 점검**: tags와 description, thumbnails 개수를 점검 항목으로 삼아 영상별 점검표를 만듭니다.

![유튜브 영상 정보 조회 API null 처리 점검](images/g-youtube-video-metadata-api/05.png)

*비공개 지표와 상태 값을 저장하기 전에 확인할 항목입니다.*

## 유튜브 데이터 수집 전에 확인할 점

문서가 명시한 조회 대상은 공개 영상입니다. 연령 제한, 채널 회원 전용, 삭제·비공개·지역 제한 영상은 제외되고, 이때 요금은 차감되지 않습니다. 설명 전문과 채널의 구독자 수·인증 여부 같은 정보가 함께 오지만, 이 값을 외부에 재게시하거나 가공해 판매하는 일은 유튜브의 서비스 약관과 관련 정책의 적용을 받을 수 있습니다. 문서에는 해당 약관이 적혀 있지 않으니 이용 전에 직접 확인하세요. 개인 채널의 정보를 대량으로 저장할 때는 수집 목적과 보관 기간을 정하고 필요한 필드만 남기는 것을 권합니다. 법령 판단은 관련 법령 확인과 전문가 상담이 필요합니다.

## 자주 묻는 질문

**쇼츠 주소도 조회되나요?**
됩니다. 문서의 두 번째 사용 예시가 /shorts/ 주소를 그대로 보내는 방법을 보여 줍니다.

**영상 ID만으로도 되나요?**
됩니다. 11자리 ID를 url 값에 그대로 보냅니다.

**좋아요 수가 null이에요.**
비공개로 설정된 경우 null이며 0과 구분해야 합니다.

**연령 제한 영상은 조회되나요?**
조회 대상에서 제외되며 요금은 차감되지 않습니다. 상태 코드는 문서 안에서 403과 424가 함께 적혀 있습니다.

**language 값은 정확한가요?**
문서는 자동 감지 값이라 실제 언어와 다를 수 있다고 설명합니다.

## 정리와 공식 문서 링크

유튜브 영상 정보 조회 API는 20P로 영상 한 개의 메타데이터와 자막 언어 정보를 받는 호출입니다. 주소 형태가 넓게 허용되고 11자리 ID도 되며, 비공개 지표는 null, 연령 제한·회원 전용 영상은 제외, 제한 시간은 90초 이상이 핵심입니다. 단가와 필드는 2026-11-30 공개 문서 기준이며 오류 상태 코드는 문서 안에서 어긋나는 곳이 있습니다.

- [유튜브 영상 정보 조회 API 개발가이드](https://apick.app/dev_guide/youtube_metadata)
- [유튜브 자막 목록 조회 API 개발가이드](https://apick.app/dev_guide/youtube_subtitle_list)
- [유튜브 자막 다운로드 API 개발가이드](https://apick.app/dev_guide/youtube_subtitle)
- [API 시작하기·인증](https://apick.app/dev_guide/start)
- [에이픽 바로가기](https://apick.app)

#에이픽 #apick #유튜브영상정보조회API #유튜브메타데이터 #유튜브조회수 #유튜브챕터 #유튜브태그 #youtube_metadata
