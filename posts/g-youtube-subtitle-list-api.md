---
id: apick-20261130-g-youtube-subtitle-list-api
title: 유튜브 자막 목록 조회 API, 수동·자동 자막 언어 구분하는 법 #에이픽 #유튜브자막목록API #유튜브자막언어
labels: [유튜브 자막 목록 조회 API, 유튜브 자막 언어 확인, 유튜브 자동 생성 자막, 에이픽, 유튜브 자동 생성 자막 목록, 유튜브 수동 자막 구분, 유튜브 자막 유무 확인 API, 자막 번역 전 점검, youtube_subtitle_list, apick]
status: ready
---
유튜브 자막 목록 조회 API는 공개 영상 하나에서 받을 수 있는 자막 언어를 수동 자막과 자동 생성 자막으로 나눠 알려 주는 에이픽 API입니다. 자막 본문은 오지 않고 언어 코드(lang)와 형식 정보만 오기 때문에, 번역·요약·학습 서비스가 자막 처리를 시작하기 전에 "어떤 언어를 받을 수 있는가"를 먼저 확인하는 용도로 씁니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![유튜브 자막 목록 조회 API 개발가이드, 수동·자동 생성 자막 언어 목록 소개 화면](images/g-youtube-subtitle-list-api/01.png)

*개발가이드 위쪽에서 POST 주소, form-data 요청, 기본 단가 20P 건당을 확인한 화면입니다.*

## 유튜브 자막 목록 조회 API가 맡는 역할

문서의 소개는 "공개 영상에서 받을 수 있는 자막 언어를 수동 자막과 자동 생성 자막으로 나눠 알려 줍니다. 자막 본문은 오지 않으며, 응답의 lang 값을 유튜브 자막 다운로드의 lang에 그대로 넣습니다"입니다. 즉 자막 파이프라인에서 "확인" 단계를 맡고, 실제 파일은 자막 다운로드 API가 맡습니다. 문서가 드는 이용처는 번역·더빙 서비스의 작업 접수 전 점검, 다국어 학습 앱의 영상 선별, 영상 요약 서비스의 처리 대상 필터입니다.

자막이 있는지 모른 채 처리를 돌리면 시간과 비용만 쓰게 된다는 것이 이 API가 존재하는 이유입니다. 다만 이 확인 호출도 비용이 있으므로(아래 요금 절) 어떤 순서로 호출할지 설계가 필요합니다.

## 호출 개요

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/youtube_subtitle_list |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | JSON |
| 기본 단가 | 20P, 건당 |
| 요청 파라미터 | url 하나 (필수) |
| 응답 시간 | 보통 6초 이내, 최대 약 60초 (제한 시간 90초 이상 권장) |

url에는 영상 주소 또는 11자리 영상 ID를 보냅니다. 파라미터 설명이 직접 "재생목록·채널 URL은 영상 조회에 쓸 수 없습니다"라고 밝히고 있습니다. 사용 예시에서도 `https://youtu.be/…` 짧은 주소와 11자리 ID 단독 입력이 모두 나옵니다.

![유튜브 자막 목록 조회 API 자막 선택 순서](images/g-youtube-subtitle-list-api/02.png)

*수동 자막, 원어 자동 자막, 자동 번역 자막의 우선순위 도해입니다.*

## 응답 구조: subtitles와 automatic_captions

응답 data에는 video_id, title, original_language, subtitle_count, automatic_caption_count, subtitles, automatic_captions, success가 있습니다. 응답 필드 표는 23개 항목이고 하위 필드 9개를 더 보기로 펼칩니다.

| 필드 | 설명 |
|---|---|
| original_language | 영상 원어 코드, 확인할 수 없으면 null |
| subtitle_count | 수동 자막 언어 수 |
| automatic_caption_count | 자동 생성 자막이 제공되는 언어 수, 0이면 자동 자막 없음 |
| subtitles[] | 업로더가 직접 올린 자막. lang, name, auto(false), formats |
| automatic_captions[] | 자동 생성 자막. lang, name, auto(true), formats, translated |

응답 예시를 읽으면 구분이 선명해집니다. 수동 자막 항목은 lang이 en, ja이고 formats에 vtt와 srv3가 있으며 auto가 false입니다. 자동 생성 자막 항목은 en-orig(English Original, translated가 false)와 ko(Korean, translated가 true)가 있고 formats는 vtt뿐이며 auto가 true입니다. 자동 생성 자막의 lang이 en-orig처럼 일반 언어 코드와 다를 수 있다는 점은 예시로만 확인되며, 별도 설명은 문서에 없습니다. lang 문자열은 가공하지 말고 응답 값 그대로 다운로드 호출에 넣으세요.

## 언어를 고르는 순서

문서의 이용 전 확인은 언어를 고르는 우선순위를 세 단계로 적었습니다.

| 순서 | 대상 | 이유와 주의 |
|---|---|---|
| 1 | 원하는 언어의 수동 자막 | 업로더가 직접 등록한 자막 |
| 2 | translated가 false인 자동 생성 자막 | 영상 원어를 음성 인식한 자막 |
| 3 | 자동 번역 자막(translated가 true) | 다운로드에 실패할 수 있음 |

두 번째 사용 예시는 수동 자막이 없는 영상에서 음성 인식 원어 자막을 고르는 방법으로 original_language와 translated가 false인 항목을 짝지어 보라고 합니다. 그리고 translated가 true인 자동 번역 자막은 다운로드에 실패할 수 있으니 "원어 자막을 받은 뒤 직접 번역하는 편이 안정적"이라고 조언합니다. 번역 서비스를 만든다면 이 조언이 설계의 기준이 됩니다. 또 같은 언어가 수동과 자동 양쪽에 모두 있으면 자막 다운로드의 type 파라미터로 어느 쪽을 받을지 정하고, 기본은 수동 자막 우선이라는 설명도 있습니다.

![유튜브 자막 목록 조회 API 요청 예제와 응답 예시, subtitles와 automatic_captions 화면](images/g-youtube-subtitle-list-api/03.png)

*스크롤 화면에서 요청 예제와 응답 예시, 파라미터 표를 확인한 화면입니다.*

## 호출 예시

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_subtitle_list' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.youtube.com/watch?v=dQw4w9WgXcQ'
```

```python
# 문서의 응답 필드로 만든 예시이며 에이픽 제공 코드가 아닙니다.
import os
import requests

def pick_caption(video: str, want_lang: str):
    resp = requests.post(
        "https://apick.app/rest/youtube_subtitle_list",
        headers={"Authorization": "Bearer " + os.environ.get("APICK_API_KEY", "YOUR_API_KEY")},
        files={"url": (None, video)},
        timeout=95,
    )
    data = resp.json().get("data", {})
    if resp.status_code != 200 or data.get("error"):
        return None, f"{resp.status_code} {data.get('error')}"

    for s in data.get("subtitles", []):                 # 1순위: 수동 자막
        if s["lang"] == want_lang:
            return s["lang"], "manual"
    for a in data.get("automatic_captions", []):        # 2순위: 원어 자동 자막
        if not a.get("translated"):
            return a["lang"], "auto-original"
    return None, "원어 자막 없음"                       # 3순위(자동 번역)는 일부러 제외
```

예시는 3순위를 일부러 제외했습니다. 문서가 실패 가능성을 경고하기 때문입니다. 자동 번역 자막까지 시도하는 구성이라면 실패 응답을 받았을 때 포인트가 어떻게 처리되는지 자막 다운로드 문서에서 반드시 확인하세요.

## 요금: 자막이 없어도 과금됩니다

한 건당 20P이며, 문서는 이런 문장을 적어 두었습니다. "자막이 하나도 없는 영상도 정상 응답(개수 0)이라 과금됩니다." 대신 입력 오류, 영상 없음, 연령 제한, 회원 전용, 시간 초과처럼 실패한 호출은 data.error 안내와 함께 api.cost 0으로 처리됩니다.

비용 구조를 기획용으로 따져 보겠습니다. 아래 단가는 각 API 개발가이드 기준이며 실제 차감은 api.cost로 확인하세요.

| 방식 | 호출 | 영상 1개당 |
|---|---|---|
| 목록 확인 후 받기 | 자막 목록 조회 20P + 자막 다운로드 30P | 50P |
| 목록 없이 바로 받기 | 자막 다운로드 30P (자막이 없을 때의 처리는 다운로드 문서에서 확인) | 30P |
| 영상 정보 조회를 이미 하는 경우 | 영상 정보 조회 응답의 subtitle_languages(수동 자막 언어)와 automatic_caption_count로 일부 판단 | 추가 비용 없음 |

영상 정보 조회도 20P라서, 자막 확인만을 위해 영상 정보를 추가로 부르면 자막 목록 조회와 값이 같습니다. 이미 영상 정보를 받는 파이프라인이라면 그 응답으로 "수동 자막 언어가 있는가, 자동 자막 수가 0인가"를 먼저 거르고, 언어 선택이 필요할 때만 목록 조회를 부르는 방식이 호출 수를 줄입니다. 이는 문서의 필드 설명에서 끌어낸 설계 아이디어이지 문서가 제시한 절차는 아닙니다.

![유튜브 자막 목록 조회 API 다운로드 전 확인 순서](images/g-youtube-subtitle-list-api/04.png)

*목록 조회로 언어를 정한 뒤 다운로드하는 네 단계 도해입니다.*

## 오류와 복구

| HTTP | 상황 | 해결 안내 |
|---|---|---|
| 400 | 입력 오류 | 영상 주소 형식이나 11자리 ID 확인 |
| 404 | 영상 없음 | 삭제·비공개 영상이거나 잘못된 주소 |
| 403 | 연령 제한 | 연령 제한 영상은 조회 대상에서 제외 |
| 403 | 회원 전용 | 채널 회원 전용 영상은 조회 대상에서 제외 |
| 408 | 시간 초과 | 잠시 후 같은 요청 |
| 424 | 일시적 조회 실패 | 잠시 후 같은 요청 |

공통으로 408·424는 잠시 후 한 번만 다시 시도하고 짧은 간격의 자동 반복은 하지 말라고 문서가 당부합니다. 대량 처리 배치라면 실패 영상을 별도 큐에 모아 시간을 두고 재시도하세요.

## 활용 장면 (기획 예시)

아래는 문서의 이용처를 바탕으로 한 기획 예시이며 실제 이용 사례가 아닙니다.

- **번역 작업 접수 전 점검**: 번역 의뢰로 들어온 영상 주소마다 자막 목록을 확인해, 수동 자막이 있으면 우선 처리하고 원어 자동 자막만 있으면 "품질 확인 필요"로 표시합니다.
- **학습 영상 선별**: 다국어 학습 앱이 영상 후보 100개 중 한국어와 영어 수동 자막이 모두 있는 영상만 추려 목록에 올립니다. 목록 조회 100회는 단순 합계 2,000P입니다.
- **요약 대상 필터**: 자막이 하나도 없는 영상은 요약 처리 대상에서 제외하고 이유를 기록합니다.

![유튜브 자막 목록 조회 API 단가와 자막 없는 영상 과금](images/g-youtube-subtitle-list-api/05.png)

*단가, 자막 수 필드, 자막 없는 영상의 과금 규칙을 정리한 도해입니다.*

## 자막 데이터를 쓰기 전에 확인할 점

이 API는 공개 영상의 자막 언어 정보만 줍니다. 연령 제한과 채널 회원 전용 영상은 조회 대상에서 제외되고 요금도 차감되지 않습니다. 자막 자체는 영상 게시자나 제작자가 만든 글이거나 음성을 자동 인식한 결과이고, 이를 번역·요약해 서비스로 제공하거나 자막 파일을 재배포하는 일은 유튜브 서비스 약관과 영상 게시자의 권리와 관련이 있습니다. 문서에는 이에 대한 약관이 적혀 있지 않으니 서비스를 만들기 전에 직접 확인하세요. 영상에 사람의 목소리나 개인정보가 담긴 경우 자막에도 그대로 나타날 수 있으므로, 저장 범위와 기간을 정하고 필요한 만큼만 보관하세요. 법령 판단은 관련 법령 확인과 전문가 상담이 필요합니다.

## 자주 묻는 질문

**자막 본문도 이 응답에 오나요?**
오지 않습니다. 본문은 자막 다운로드 API가 파일로 줍니다.

**자막이 없는 영상을 조회하면 요금이 나가나요?**
정상 응답(개수 0)이라 과금된다고 문서가 설명합니다.

**자동 번역 자막(translated가 true)을 받아도 되나요?**
다운로드에 실패할 수 있으므로 원어 자막을 받은 뒤 직접 번역하라는 것이 문서의 조언입니다.

**수동과 자동 자막 둘 다 있는 언어는 어느 쪽을 받나요?**
자막 다운로드의 type으로 정하며 기본은 수동 자막 우선입니다.

**original_language가 null이면요?**
영상 원어를 확인할 수 없다는 뜻입니다. 이 경우의 처리 방법은 문서에 적혀 있지 않습니다.

## 정리와 공식 문서 링크

유튜브 자막 목록 조회 API는 20P로 한 영상의 수동·자동 자막 언어를 나눠 보여 주는 호출입니다. lang 값은 가공 없이 다운로드에 넘기고, 수동 자막, 원어 자동 자막, 자동 번역 순으로 고르며, 자막이 없어도 과금된다는 점이 핵심입니다. 내용은 2026-11-30 공개 문서 기준입니다.

- [유튜브 자막 목록 조회 API 개발가이드](https://apick.app/dev_guide/youtube_subtitle_list)
- [유튜브 자막 다운로드 API 개발가이드](https://apick.app/dev_guide/youtube_subtitle)
- [유튜브 영상 정보 조회 API 개발가이드](https://apick.app/dev_guide/youtube_metadata)
- [API 시작하기·인증](https://apick.app/dev_guide/start)
- [에이픽 바로가기](https://apick.app)

#에이픽 #apick #유튜브자막목록조회API #유튜브자막언어확인 #유튜브자동자막 #유튜브수동자막 #youtube_subtitle_list #자막번역
