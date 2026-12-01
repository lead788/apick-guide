---
id: apick-20261130-g-voice-change-api
title: 음성 변조 API 사용법, 저음·고음 type 값과 60초당 10P #에이픽 #음성변조API #목소리변조
labels: [음성 변조 API, 목소리 변조 API, 에이픽, 인터뷰 음성 익명 처리, 음성 변조 API 사용법, 저음 고음 변환, 오디오 음성 변조, apick]
status: ready
---
인터뷰이나 제보자의 목소리가 그대로 나가면 곤란한 영상·오디오 담당자라면 음성 변조 API의 입력 조건과 응답 방식부터 확인해야 합니다. 에이픽의 음성 변조 API는 동영상 또는 오디오 파일 한 개와 변조 타입(저음 또는 고음)을 `POST https://apick.app/rest/voice_change` 로 보내면 목소리를 바꾼 파일을 돌려줍니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했으며, 필수 파라미터 type 의 규칙, 파일 응답 처리, 60초당 10P 요금, 오류 대처를 다룹니다.

![음성 변조 API 에이픽 개발가이드 상단 화면](images/g-voice-change-api/01.png)

*개발가이드 상단에 POST 주소와 인증·요금 요약이 보이는 공개 화면입니다.*

## 음성 변조 API가 하는 일

문서는 이 API를 인터뷰 음성의 화자를 알아보기 어렵게 하거나 영상 속 목소리 톤을 바꿀 때 쓰는 도구로 소개합니다. 도입 효과로는 편집 툴 없이 음성 변조 완료, 출연자 신원 노출 위험을 줄임, 업로드 전 처리를 자동 파이프라인으로 구성하는 것이 적혀 있고, 사용처 예시는 언론사 제보 영상 익명 처리, 상담 녹음 공유 전 목소리 가리기, 익명 인터뷰 영상 콘텐츠 제작, 재미용 목소리 효과 앱입니다.

주의할 점은 문서가 신원 노출 위험을 줄인다고만 적었다는 것입니다. 목소리 톤을 바꾸는 것만으로 화자가 식별되지 않는다는 뜻은 아니므로, 내용 속 정보나 영상 속 얼굴처럼 다른 단서는 별도로 점검해야 합니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/voice_change |
| 인증 | Authorization: Bearer 내 계정의 API 인증키 |
| 요청 형식 | multipart/form-data |
| 응답 | 성공은 파일 본문, 실패는 JSON |
| 기본 단가 | 10P, 재생시간 60초당 (60초 미만 올림) |
| 받는 파일 | 오디오(MP3·WAV 등)와 동영상(MP4·MOV 등) |
| 업로드 용량 | 첨부파일 합계 최대 1GB |

## 음성 변조 API 요청 파라미터

필수 파라미터가 둘입니다.

| 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|
| media | file | 필수 | 변조할 동영상 또는 오디오 파일. 동영상이면 오디오 트랙만 사용 |
| type | string | 필수 | 변조음 타입. 1 은 저음, 2 는 고음. 문자열로 보내며 빼거나 빈 값이면 요청 거부 |

type 은 숫자처럼 보이지만 문서가 문자열로 보내라고 명시합니다. curl 에서는 `--form-string 'type=1'` 로 보내면 됩니다. 값이 1 또는 2 가 아니거나 비어 있으면 `입력 항목을 확인해 주세요.`(400)가 돌아오고, 문서는 type 을 1 또는 2 로 보내라고 안내합니다. 파일 필드 이름은 `media` 여야 하며, 다른 이름이면 `첨부파일을 함께 보내 주세요.`(424)가 납니다.

![음성 변조 API type 1 저음 type 2 고음 비교 도해](images/g-voice-change-api/02.png)

*type 값별 변조음과 잘못 보냈을 때의 결과를 비교한 도해입니다.*

## curl 호출 예시

문서의 첫 번째 사용 예시는 인터뷰 음성을 저음으로 바꾸는 요청입니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/voice_change' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form 'media=@./interview.mp3' \
  --form-string 'type=1' \
  --dump-header response.headers --output result.bin
```

두 번째 예시는 동영상 속 목소리를 고음으로 바꾸는 요청입니다. 파일 이름과 type 값만 다릅니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/voice_change' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form 'media=@./clip.mp4' \
  --form-string 'type=2' \
  --dump-header response.headers --output result.bin
```

## 파일 응답과 확장자 처리

성공하면 JSON 이 아니라 변조된 파일 본문이 바로 옵니다. 결과 파일은 올린 파일과 같은 형식이고, 그 형식은 Content-Type 헤더에 담깁니다. 문서의 두 번째 예시처럼 mp4 영상을 올렸다면 Content-Type 이 `video/mp4` 로 오고 `.mp4` 로 저장하면 됩니다. 한 가지 함정이 있습니다. 문서는 내려받기 파일명이 항상 `output.mp3` 로 온다고 적고 있으므로, 동영상을 올렸을 때 파일명 확장자를 그대로 믿으면 안 되고 Content-Type 에 맞는 확장자를 직접 붙여야 합니다.

응답 헤더에서 확인할 값도 두 가지 있습니다. `success` 헤더가 1 이면 본문이 변조된 파일이고, `video_duration`(초)이 요금 기준이며 60초 단위로 올림됩니다. 실제 차감액은 헤더 `cost` 로 확인합니다.

아래 Python 코드는 이 규칙을 반영한 예시입니다. 문서의 필드 이름과 헤더 설명으로 만든 것이며 에이픽 제공 SDK 가 아닙니다.

```python
import os, requests

EXT = {"audio/mpeg": ".mp3", "audio/mp3": ".mp3", "audio/wav": ".wav", "video/mp4": ".mp4"}

def change_voice(path, type_value):
    r = requests.post(
        "https://apick.app/rest/voice_change",
        headers={"Authorization": f"Bearer {os.environ['APICK_API_KEY']}"},
        files={"media": open(path, "rb")},
        data={"type": str(type_value)},
        timeout=300,
    )
    ctype = r.headers.get("Content-Type", "")
    if ctype.startswith("application/json"):
        return None, r.json().get("data", {}).get("error")
    out = "changed" + EXT.get(ctype.split(";")[0], ".bin")
    open(out, "wb").write(r.content)
    return out, r.headers.get("cost")
```

위 확장자 표는 예시로 넣은 것이며 문서에 전체 목록이 있는 것은 아닙니다. 실제로는 응답의 Content-Type 을 기준으로 확장자를 정하세요.

![음성 변조 API 이용 전 확인과 curl 요청 예제 화면](images/g-voice-change-api/03.png)

*type=1 은 저음, type=2 는 고음이라는 안내와 curl 요청 예제가 보이는 공개 화면입니다.*

## 요금 계산과 업로드 제한

요금은 재생시간 60초당 10P 이고 60초 미만은 올림합니다. 아래는 문서 규칙을 적용한 계산 예시이며 실제 차감액은 응답 헤더 `cost` 로 확인해야 합니다.

| 재생시간 | 구간 수(60초 단위 올림) | 계산한 포인트 |
|---|---|---|
| 30초 | 1구간 | 10P |
| 61초 | 2구간 | 20P |
| 10분 | 10구간 | 100P |
| 1시간 | 60구간 | 600P |

실패와 시간 초과 응답은 요금이 차감되지 않습니다. 첨부파일 합계가 1GB 를 넘으면 HTTP 413 과 `REQUEST_TOO_LARGE` 가 반환되고 역시 차감이 없습니다.

![음성 변조 API 60초당 10P 요금 업로드 한도 도해](images/g-voice-change-api/04.png)

*단가와 필수 파라미터 수, 업로드 한도를 숫자로 정리한 도해입니다.*

## 오류 코드와 대처

| HTTP | data.error | 대처 |
|---|---|---|
| 400 | 입력 항목을 확인해 주세요. | type 을 1 또는 2 로 보내기 |
| 400 | 동영상 또는 오디오 형식의 파일을 보내 주세요. | 오디오·동영상 파일인지, 손상되지 않았는지 확인 |
| 424 | 첨부파일을 함께 보내 주세요. | 파일 필드 이름을 media 로 확인 |
| 424 | 요청을 처리하지 못했습니다. 잠시 후 다시 시도해 주세요. | 파일을 다른 형식으로 다시 저장한 뒤 한 번 더 요청 |
| 408 | 처리 시간 초과로 실패했습니다. | data.success 가 3. 파일을 나눠 다시 요청 |
| 401 | 유효하지 않은 API키 입니다. | Bearer 헤더의 인증키 확인 |
| 401 | 허용되지 않은 IP주소 입니다. | 마이페이지의 허용 IP 설정과 요청 서버 IP 확인 |
| 200 | 사용 가능한 포인트이 부족합니다. | result.error 가 있으면 실패. 충전 후 재요청 |

실패하면 파일 대신 JSON 이 오므로 HTTP 상태와 Content-Type 을 먼저 확인하고, JSON 이면 `data.error` 문구를 그대로 기록하라는 것이 문서의 안내입니다. 실패 응답의 `api.cost` 는 0 입니다.

## 문서에서 확인되지 않는 부분

저음·고음이 원본보다 몇 반음 변하는지, 변조 강도를 조절하는 파라미터가 있는지는 문서에 없습니다. type 은 1 과 2 두 값뿐이라고만 적혀 있습니다. 출력 오디오의 품질 수치와 최대 재생시간도 나와 있지 않습니다. 또 응답 형식이 `*/*` 로만 표기되어 있어 파일 종류는 실제 응답의 Content-Type 헤더로 판단해야 합니다.

![음성 변조 API 호출 전후 점검 체크리스트 도해](images/g-voice-change-api/05.png)

*요청 필드와 파일 응답 처리를 한 번에 점검하는 목록입니다.*

## 활용 장면 (기획 예시)

아래는 문서의 사용처를 바탕으로 만든 기획 예시이며 실제 고객 사례가 아닙니다.

- 제작팀이 익명 인터뷰 영상을 게시하기 전에 mp4 파일을 type=1 로 변조해 업로드 파이프라인에 넣는다.
- 상담 품질 점검 팀이 사내 공유용 녹음 파일을 mp3 로 변환한 뒤 type=2 로 목소리 톤을 바꿔 공유한다.
- 재미용 효과를 넣는 앱이 사용자가 올린 짧은 오디오를 서버에서 변조해 돌려준다.

변조 대상 음성에 개인정보가 담겨 있다면 서비스 운영자가 별도로 수집·보관 기준을 점검해야 하며, 법률 판단은 전문가의 영역입니다.

## 자주 묻는 질문

**type 은 숫자로 보내도 되나요?**
문서는 문자열로 보내라고 하고, 빼거나 빈 값으로 보내면 요청이 거부된다고 명시합니다.

**동영상을 올리면 결과도 동영상인가요?**
그렇습니다. 결과 파일은 올린 파일과 같은 형식이고 Content-Type 헤더에 형식이 담깁니다. 동영상 입력은 오디오 트랙만 사용한다고 적혀 있습니다.

**파일 이름이 항상 output.mp3 로 오는데요?**
문서가 그렇게 안내합니다. 동영상을 올렸다면 Content-Type 에 맞는 확장자로 저장하세요.

**실패하면 요금이 나가나요?**
실패·시간 초과 응답은 차감이 없고 실패 응답의 `api.cost` 는 0 입니다.

**어디서 요금을 확인하나요?**
응답 헤더 `cost` 와 `video_duration` 으로 확인합니다.

## 마무리와 공식 링크

음성 변조 API는 media 와 type 두 값만 지키면 되는 단순한 구조입니다. type 을 문자열로 보내고, 응답은 Content-Type 으로 확장자를 정하며, 비용은 헤더 cost 로 대조하세요. 가격과 조건은 바뀔 수 있으니 이용 직전에 공식 화면을 다시 확인하세요.

- [에이픽 바로가기](https://apick.app)
- [음성 변조 개발가이드](https://apick.app/dev_guide/voice_change)

#에이픽 #apick #음성변조API #목소리변조 #인터뷰익명처리 #저음고음 #voicechange #오디오처리
