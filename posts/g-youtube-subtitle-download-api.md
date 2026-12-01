---
id: apick-20261130-g-youtube-subtitle-download-api
title: 유튜브 자막 다운로드 API, VTT·SRT·txt 파일로 받는 법 30P #에이픽 #유튜브자막다운로드API #유튜브자막추출
labels: [유튜브 자막 다운로드 API, 유튜브 자막 추출, 유튜브 대본 추출, 에이픽, 유튜브 자막 SRT 다운로드, 유튜브 자막 VTT, 유튜브 자막 텍스트 변환, 유튜브 대본 추출 API, youtube_subtitle, apick]
status: ready
---
영상 속 말을 검색하거나 요약하거나 번역하려면 먼저 텍스트가 있어야 합니다. 직접 받아 적거나 따로 음성 인식을 돌리는 대신 이미 올라와 있는 자막 파일을 받아 쓰는 방법이 유튜브 자막 다운로드 API입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 일반 조회 API와 달리 성공하면 응답 본문이 JSON이 아니라 UTF-8 자막 파일 자체라는 점, 세 가지 파일 형식과 자막 종류 선택, 30P 요금과 실패 처리를 설명합니다.

![유튜브 자막 다운로드 API 개발가이드, 파일 응답과 기본 단가 30P](images/g-youtube-subtitle-download-api/01.png)

*개발가이드 위쪽에서 자막 한 언어를 VTT·SRT·텍스트 파일로 받는다는 소개와 30P 단가를 확인한 화면입니다.*

## 유튜브 자막 다운로드 API 개요

개발가이드는 이 API를 "공개 영상의 자막 한 언어를 VTT·SRT·텍스트 파일로 받는" 기능으로 소개합니다. 호출 개요는 다음과 같습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/youtube_subtitle` |
| 인증 | Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | 성공 시 파일, 실패 시 JSON |
| 요금 | 기본 단가 30P, 성공한 다운로드 한 건당 |
| 응답 시간 | 보통 8초 이내, 최대 약 60초(제한 시간 90초 이상 권장) |

문서가 이 API를 쓰기 전에 하라고 권하는 일은 먼저 유튜브 자막 목록 조회로 영상이 제공하는 언어를 확인하는 것입니다. 목록 응답의 `lang` 값을 그대로 이 API에 보내면 언어 코드 오타로 인한 실패를 피할 수 있습니다. 자막 목록 조회의 사용법은 [자막 목록 조회 개발가이드](https://apick.app/dev_guide/youtube_subtitle_list)에서 확인하세요.

## 요청 파라미터와 형식·종류 선택

모두 4개이며 필수는 `url`과 `lang` 두 가지입니다.

| 이름 | 필수 | 설명 |
|---|---|---|
| `url` | 필수 | 유튜브 영상 URL 또는 11자리 ID. 재생목록·채널 URL은 쓸 수 없음 |
| `lang` | 필수 | 자막 언어 코드(예: `ko`, `en`, `en-US`, `en-orig`). 자막 목록 조회 결과의 `lang` 값 |
| `format` | 선택 | `vtt`(기본)·`srt`·`txt` |
| `type` | 선택 | `any`(기본: 수동 자막 우선, 없으면 자동 생성)·`manual`·`auto` |

`format`에 따라 응답의 `Content-Type`과 용도가 달라집니다.

| format | 용도 | Content-Type |
|---|---|---|
| `vtt` | 웹 플레이어용 WebVTT(기본값) | `text/vtt; charset=utf-8` |
| `srt` | 영상 편집 프로그램용 SubRip | `application/x-subrip; charset=utf-8` |
| `txt` | 요약·검색 등 텍스트 분석용. 시간 정보와 태그를 빼고 한 줄에 자막 한 줄, 바로 앞 줄과 같은 줄은 한 번만 남김 | `text/plain; charset=utf-8` |

`type`은 자막 종류를 고릅니다. `any`는 수동 자막을 먼저 찾고 없으면 자동 생성 자막을 주고, `manual`은 업로더가 올린 수동 자막만, `auto`는 자동 생성 자막만 받습니다. 수동 자막이 있어도 음성 인식 자막을 원하면 `type=auto`, 수동 자막만 원하면 `type=manual`입니다.

![유튜브 자막 다운로드 API format vtt srt txt 비교](images/g-youtube-subtitle-download-api/02.png)

*format 파라미터의 세 가지 값과 용도를 정리한 도해입니다.*

## 성공 응답은 JSON이 아닌 파일입니다

성공하면 HTTP 200과 함께 UTF-8 자막 파일이 본문으로 옵니다. 응답 헤더에서 확인할 값은 아래와 같습니다.

| 헤더 | 값 | 설명 |
|---|---|---|
| `Content-Type` | format 표 참고 | 요청한 형식에 맞는 형식 |
| `Content-Disposition` | `attachment; filename=영상ID.언어.형식` | 저장할 파일 이름. 예: `dQw4w9WgXcQ.en.vtt` |
| `Content-Length` | 정수 | 파일 크기(바이트) |
| `cost` | 정수 | 차감된 포인트 |
| `success` | 1 | 성공 표시 |
| `ms` | 정수 | 처리 시간(밀리초) |

파일 응답에는 form-data 본문이 없으므로 차감액은 JSON의 `api.cost`가 아니라 응답 헤더 `cost`에서 확인해야 합니다. 문서의 VTT 본문 예시는 `WEBVTT`, `Kind: captions`, `Language: en` 머리말 다음에 `00:00:01.000 --> 00:00:03.500` 같은 시간 줄과 자막 줄이 이어지는 형태입니다.

실패하면 자막 대신 JSON이 옵니다. 문서의 실패 예시는 `data.error`에 "요청한 언어의 자막을 찾을 수 없습니다…" 같은 문구와 `data.success` 0, `api.cost` 0을 담고 있습니다. 성공과 실패의 본문 형식이 다르므로 저장 전에 HTTP 상태가 200이고 `Content-Type`이 자막 형식인지 먼저 확인하라는 것이 문서의 핵심 주의입니다.

## 호출 예시

한국어 자막을 VTT로 받는 문서의 요청은 다음과 같습니다. 헤더와 본문을 따로 저장하면 `Content-Type`을 확인한 뒤 파일을 쓸 수 있습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_subtitle' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.youtube.com/watch?v=dQw4w9WgXcQ' \
  --form-string 'lang=ko' \
  --dump-header response.headers --output result.bin
```

SRT, 본문만 있는 txt, 자동 생성 자막만 받는 요청은 `format`과 `type`만 바뀝니다.

```bash
  --form-string 'url=dQw4w9WgXcQ' --form-string 'lang=en' --form-string 'format=srt'
  --form-string 'url=dQw4w9WgXcQ' --form-string 'lang=en' --form-string 'format=txt'
  --form-string 'url=dQw4w9WgXcQ' --form-string 'lang=en' --form-string 'type=auto'
```

다음은 성공과 실패의 본문이 다르다는 점을 반영해 이 글을 위해 구성한 Python 예시입니다. 문서의 Python 탭 원문이 아니므로 적용 전에 개발가이드와 대조해 주세요.

```python
import os, requests

r = requests.post(
    "https://apick.app/rest/youtube_subtitle",
    headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
    files={"url": (None, "dQw4w9WgXcQ"), "lang": (None, "en"), "format": (None, "txt")},
    timeout=90,
)
ctype = r.headers.get("Content-Type", "")
if r.status_code == 200 and ctype.startswith(("text/plain", "text/vtt", "application/x-subrip")):
    open("dQw4w9WgXcQ.en.txt", "wb").write(r.content)
    print("차감 포인트:", r.headers.get("cost"))
else:
    print("실패:", r.json()["data"]["error"])      # 이 응답은 파일로 저장하지 않음
```

![유튜브 자막 추출 API 이용 전 확인과 요청 예제 curl](images/g-youtube-subtitle-download-api/03.png)

*스크롤 화면에서 이용 전 확인 문구(성공과 실패의 본문 형식이 다름)와 youtube_subtitle cURL 요청 예제를 확인한 화면입니다.*

## 실패 유형과 과금

성공한 다운로드는 건당 30P이고, 입력 오류·영상 없음·요청한 언어 자막 없음·시간 초과 같은 실패는 JSON 오류(`data.error`)가 오며 요금 차감이 없습니다(`api.cost` 0).

| 상황 | HTTP | 문서의 해결 안내 |
|---|---|---|
| 영상 주소 오류 | 400 | 영상 주소 형식이나 11자리 ID 확인 |
| 자막 조건 오류 | 400 | `lang` 누락 여부, `format`·`type` 허용값 확인 |
| 영상 없음 | 404 | 삭제·비공개 영상이거나 잘못된 주소. 주소와 공개 여부 확인 |
| 요청한 언어 자막 없음 | 404 | 자막 목록 조회의 `lang` 값을 그대로 전송. `manual`이었다면 `any`로 변경 |
| 자막 받기 실패 | 424 | 자동 번역 자막은 받지 못할 수 있음. 원어 자막으로 재요청 |
| 연령 제한·회원 전용 | 403 | 해당 영상은 조회 대상에서 제외. 누구나 볼 수 있는 공개 영상으로 요청 |
| 시간 초과 | 408 | 잠시 후 같은 요청 재전송 |
| 일시적 조회 실패 | 424 | 잠시 후 같은 요청 재전송 |

특히 자동 번역 자막(자막 목록의 `translated`가 `true`)은 유튜브 제한으로 받지 못할 수 있으며, 이때 HTTP 424로 실패하고 과금되지 않습니다. 문서는 원어 자막을 받은 뒤 직접 번역하는 편이 안정적이라고 안내합니다.

![유튜브 자막 다운로드 API 자막 목록 확인 후 저장 흐름](images/g-youtube-subtitle-download-api/04.png)

*자막 목록 조회, 다운로드 요청, 응답 확인, 파일 저장의 네 단계입니다.*

## 활용 장면 (기획 예시)

아래는 문서의 값으로 계산한 기획 예시이며 실제 이용 사례가 아닙니다. 어떤 팀이 강의 영상 20편의 대본을 검색용 텍스트로 만든다고 가정합니다. 영상마다 `lang=ko`, `format=txt`로 한 번씩 받아 모두 성공하면 30P × 20건 = 600P가 차감됩니다. 사전에 자막 목록 조회로 한국어 자막이 있는지 확인하면 "요청한 언어 자막 없음" 실패를 줄일 수 있으며, 목록 조회 자체의 요금은 해당 문서에서 확인해야 합니다. 받은 `txt`는 시간 정보가 빠진 본문이므로 요약·검색용 입력에, `srt`는 편집 프로그램에, `vtt`는 웹 플레이어에 붙이는 식으로 용도를 나눌 수 있습니다.

![유튜브 자막 다운로드 API type any manual auto 비교](images/g-youtube-subtitle-download-api/05.png)

*type 값별로 어떤 자막을 받는지, 자동 번역 자막의 주의점과 함께 정리했습니다.*

## 자막 파일을 쓰기 전에 확인할 점

자막은 영상 제작자가 올렸거나 자동 생성된 텍스트입니다. 이 API 문서는 공개 영상의 자막을 받는 방법을 설명할 뿐 자막 내용의 저작권이나 플랫폼 약관에 대한 조항을 담고 있지 않습니다. 받은 자막을 요약·번역해 외부에 공개하거나 판매할 계획이라면 유튜브의 이용약관과 저작권 관련 규정을 직접 확인하세요. 문서가 안내하는 이용 조건은 연령 제한·채널 회원 전용 영상이 대상에서 제외된다는 점이고, 인증키는 서버 환경변수에만 두어야 합니다. 약관 해석과 법률 판단은 전문가의 영역입니다.

## 자주 묻는 질문

**어떤 언어 코드를 보내야 하나요?**
자막 목록 조회 결과의 `lang` 값을 그대로 보내세요. 예시로 `ko`, `en`, `en-US`, `en-orig`가 문서에 나옵니다.

**txt로 받으면 무엇이 달라지나요?**
시간 정보와 태그를 뺀 본문만 오며, 한 줄에 자막 한 줄씩 담기고 바로 앞 줄과 같은 줄은 한 번만 남습니다.

**자동 번역 자막도 받을 수 있나요?**
문서에 따르면 실패할 수 있습니다. 자막 목록의 `translated`가 `true`인 언어는 HTTP 424로 실패할 수 있으니 원어 자막을 받아 직접 번역하라고 안내합니다.

**차감 포인트는 어디서 확인하나요?**
파일 응답에는 JSON 본문이 없으므로 응답 헤더 `cost`에서 확인합니다.

## 정리와 공식 문서 링크

유튜브 자막 다운로드 API는 영상 한 편의 자막 한 언어를 VTT·SRT·txt 파일로 30P에 받는 호출이며, 성공과 실패의 응답 형식이 다르다는 점만 주의하면 연동이 단순합니다. 최신 명세는 [유튜브 자막 다운로드 개발가이드](https://apick.app/dev_guide/youtube_subtitle)에서, 인증키 발급은 [시작하기 가이드](https://apick.app/dev_guide/start)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 허용값은 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #유튜브자막다운로드API #유튜브자막추출 #유튜브자막SRT #유튜브자막VTT #youtube_subtitle #유튜브대본추출
