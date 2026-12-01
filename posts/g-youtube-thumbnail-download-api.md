---
id: apick-20261130-g-youtube-thumbnail-download-api
title: 유튜브 썸네일 다운로드 API, JPG 파일 응답과 cost 헤더 확인 #에이픽 #유튜브썸네일API #유튜브썸네일다운로드
labels: [유튜브 썸네일 다운로드 API, 유튜브 썸네일 추출, 파일 응답 API, 에이픽, 유튜브 썸네일 추출 API, 유튜브 썸네일 JPG 저장, 유튜브 쇼츠 썸네일 다운로드, 영상 카드 이미지 자동화, 썸네일 아카이브, youtube_thumbnail]
status: ready
---
유튜브 썸네일 다운로드 API는 공개 영상 하나의 주소나 11자리 영상 ID를 보내면 영상이 제공하는 가장 큰 썸네일을 JPG 파일로 받는 에이픽 API입니다. 다른 SNS 조회 API가 JSON을 돌려주는 것과 달리, 성공하면 응답 본문 자체가 이미지 파일이라서 저장 코드와 실패 처리를 따로 짜야 합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리하며 파일 응답의 확인 순서를 중심으로 썼습니다.

![유튜브 썸네일 다운로드 API 개발가이드, 가장 큰 썸네일 JPG 파일 응답 소개 화면](images/g-youtube-thumbnail-download-api/01.png)

*개발가이드 위쪽에서 POST 주소, 파일 응답, 기본 단가 20P 건당을 확인한 화면입니다.*

## 유튜브 썸네일 다운로드 API가 하는 일

문서의 소개는 "공개 영상에서 제공하는 가장 큰 썸네일을 JPG 파일로 받습니다. 성공하면 응답 본문이 이미지 파일 자체입니다"입니다. 문서가 드는 이용처는 큐레이션 서비스의 영상 카드 이미지, 썸네일 디자인 벤치마킹 아카이브, 사내 교육 포털의 영상 미리보기입니다. 화면을 캡처해 자르던 작업을 호출 한 번으로 바꾸는 것이 취지입니다.

이 API의 입력은 영상 주소 또는 11자리 ID 하나뿐입니다. 파라미터 설명은 "재생목록·채널 URL은 영상 조회에 쓸 수 없습니다"라고 밝힙니다. 이미지 크기나 품질 옵션 파라미터는 문서에 없으며, 크기는 영상마다 다르니 표시 영역에 맞춰 축소하라고만 안내합니다.

## 호출 개요

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST https://apick.app/rest/youtube_thumbnail |
| 인증 | Authorization: Bearer 헤더 |
| 요청 형식 | multipart/form-data |
| 응답 형식 | 성공은 파일(image/jpeg), 실패는 JSON |
| 기본 단가 | 20P, 건당 |
| 요청 파라미터 | url 하나 (필수) |
| 응답 시간 | 보통 6초 이내, 최대 약 60초 (제한 시간 90초 이상 권장) |

![유튜브 썸네일 다운로드 API 성공 응답과 실패 응답 비교](images/g-youtube-thumbnail-download-api/02.png)

*성공 시 JPG 파일, 실패 시 JSON인 응답을 비교한 도해입니다.*

## 성공과 실패는 본문 형식이 다릅니다

이 API를 쓸 때 가장 중요한 문장은 이용 전 확인에 있습니다. "성공과 실패의 본문 형식이 다르므로, 저장하기 전에 HTTP 상태가 200이고 Content-Type이 image/jpeg인지 먼저 확인하세요." 확인 없이 응답을 그대로 파일로 저장하면 실패 JSON이 .jpg 파일로 남을 수 있기 때문입니다.

성공 응답의 헤더는 문서에 다음처럼 정리되어 있습니다.

| 헤더 | 값 | 설명 |
|---|---|---|
| Content-Type | image/jpeg | 본문이 JPG 이미지 |
| Content-Disposition | attachment; filename=영상ID.jpg | 저장할 파일 이름 (예: dQw4w9WgXcQ.jpg) |
| Content-Length | 정수 | 이미지 크기(바이트) |
| cost | 정수 | 차감된 포인트 |
| success | 1 | 성공 표시 |
| ms | 정수 | 처리 시간(밀리초) |

JSON 응답에서는 api.cost에서 차감액을 읽지만, 파일 응답에는 form-data 본문이 없으므로 문서는 "차감액은 응답 헤더 cost에서 확인하세요"라고 안내합니다. 정산 로그를 만든다면 파일 저장 시 cost 헤더 값을 함께 기록해야 합니다.

실패하면 이미지 대신 JSON이 옵니다. 문서의 예시는 `{"data":{"error":"영상을 찾을 수 없습니다. 삭제·비공개 영상이거나 잘못된 주소입니다.","success":0},"api":{"cost":0,"success":true,"ms":2100}}` 형태입니다. 이 JSON을 이미지로 저장할 필요가 없다는 안내가 붙어 있습니다.

![유튜브 썸네일 다운로드 API 요청 예제와 성공 응답 헤더 화면](images/g-youtube-thumbnail-download-api/03.png)

*스크롤 화면에서 요청 예제와 응답 헤더 표를 확인한 화면입니다.*

## 호출 예시

아래 첫 번째 블록은 문서의 최소 요청 cURL입니다. 두 번째는 헤더를 확인한 뒤에만 저장하는 Python 예시이며 에이픽 제공 코드가 아닙니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_thumbnail' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.youtube.com/watch?v=dQw4w9WgXcQ' \
  --dump-header response.headers --output result.bin
# response.headers의 Content-Type을 확인한 뒤 파일을 사용하세요.
```

```python
# 문서의 파라미터와 헤더 설명으로 만든 예시이며 에이픽 제공 코드가 아닙니다.
import os
import requests

def save_thumbnail(video: str, out_dir: str = "."):
    resp = requests.post(
        "https://apick.app/rest/youtube_thumbnail",
        headers={"Authorization": "Bearer " + os.environ.get("APICK_API_KEY", "YOUR_API_KEY")},
        files={"url": (None, video)},
        timeout=95,
    )
    ctype = resp.headers.get("Content-Type", "")
    if resp.status_code == 200 and ctype.startswith("image/jpeg"):
        disp = resp.headers.get("Content-Disposition", "")   # 문서: filename=영상ID.jpg
        name = os.path.basename(disp.split("filename=")[-1].strip('"; ')) or "thumbnail.jpg"
        with open(os.path.join(out_dir, name), "wb") as f:
            f.write(resp.content)
        return {"saved": name, "cost": resp.headers.get("cost")}
    err = resp.json().get("data", {}).get("error") if "json" in ctype else resp.text[:80]
    return {"saved": None, "status": resp.status_code, "error": err}
```

cURL 쪽에서 헷갈리기 쉬운 부분이 하나 있습니다. 문서의 요청 예시 설명은 "--fail을 붙이면 실패 응답(JSON)을 이미지 파일로 저장하지 않습니다"라고 하지만, 예제 코드 자체는 `--fail-with-body` 를 씁니다. cURL의 일반 동작에서 이 옵션은 오류 상태에서도 응답 본문을 출력합니다. 그러므로 예제대로 실행하면 result.bin에 오류 JSON이 들어갈 수 있고, 그래서 문서가 거듭 Content-Type을 먼저 확인하라고 말하는 것으로 읽힙니다. 이 부분은 문서의 두 문장이 다른 옵션을 가리키는 것이므로, 파일로 쓰기 전에 응답 헤더를 보는 방식으로 통일하세요.

## 요금과 실패 처리

성공한 다운로드 한 건에 20P입니다. 실패한 호출은 요금이 차감되지 않고 api.cost가 0입니다.

| HTTP | 상황 | 해결 안내 |
|---|---|---|
| 400 | 입력 오류 | 영상 주소 형식이나 11자리 ID 확인 |
| 404 | 영상 없음 | 삭제·비공개 영상이거나 잘못된 주소. 여러 영상을 받는 중이면 이 ID는 건너뜀 |
| 404 | 썸네일 없음 | 썸네일 값이 비어 있는 영상. 영상 정보 조회의 thumbnails[] 확인 |
| 403 | 연령 제한 | 조회 대상에서 제외 |
| 403 | 회원 전용 | 조회 대상에서 제외 |
| 408 | 시간 초과 | 잠시 후 같은 요청 |
| 424 | 일시적 조회 실패 | 잠시 후 같은 요청 |

문서의 세 번째 사용 예시 제목은 "영상 ID 목록으로 일괄 저장"입니다. 그런데 요청 예제는 ID 하나만 보내는 호출 한 건이고, 설명은 "검색·채널 조회 결과의 id를 하나씩 넣어 썸네일을 차례로 받습니다"입니다. 여러 ID를 한 번에 받는 파라미터는 없고, 영상마다 한 번씩 호출해야 한다는 뜻입니다. 기획용 비용은 단순 산식으로 영상 수 × 20P가 됩니다. 영상 50개의 썸네일을 받으면 1,000P입니다. 실제 차감은 cost 헤더로 확인하세요.

## 썸네일 주소만 필요하다면

문서에는 대안이 하나 적혀 있습니다. "썸네일 주소만 필요하면 유튜브 영상 정보 조회의 thumbnail·thumbnails[]를 쓰세요." 영상 정보 조회도 건당 20P이므로 가격은 같습니다. 선택 기준은 무엇을 받을 것인가입니다.

| 필요한 것 | 어울리는 API | 받는 결과 |
|---|---|---|
| 이미지 파일 자체를 우리 저장소에 보관 | 썸네일 다운로드 | JPG 파일 |
| 주소와 여러 해상도 정보, 조회수·태그도 함께 | 영상 정보 조회 | JSON의 thumbnail, thumbnails[] |

영상 정보까지 어차피 받아야 하는 화면이라면 JSON 한 번으로 주소와 지표를 함께 얻는 쪽이 호출 수가 적습니다. 이미지 파일을 아카이브에 보관해야 한다면 이 API가 맞습니다.

![유튜브 썸네일 다운로드 API 저장 전 확인 항목](images/g-youtube-thumbnail-download-api/04.png)

*파일로 저장하기 전에 확인할 상태와 헤더 항목입니다.*

## 활용 장면 (기획 예시)

아래는 문서의 이용처를 바탕으로 한 기획 예시이며 실제 이용 사례가 아닙니다.

- **사내 교육 포털 미리보기**: 교육팀이 승인한 영상 40개의 썸네일을 한 번 받아 포털 저장소에 보관하고, 목록 화면에는 축소본을 씁니다. 문서가 크기는 영상마다 다르다고 하니 화면 영역에 맞춘 축소가 필요합니다.
- **디자인 벤치마킹 아카이브**: 디자인팀이 분석 대상 영상의 썸네일을 파일로 모아 내부 검토 자료로 정리합니다. 이때도 자료의 외부 공개 여부는 아래 유의 단락을 먼저 확인합니다.
- **누락 처리**: 삭제·비공개로 404가 난 ID는 건너뛰고 로그에만 남겨 다음 순서로 진행합니다.

## 썸네일을 쓰기 전에 확인할 점

이 API는 공개 영상만 다룹니다. 연령 제한과 채널 회원 전용 영상은 조회 대상에서 제외되고 요금도 차감되지 않습니다. 썸네일은 영상 게시자가 만든 이미지이거나 영상에서 가져온 장면일 수 있어, 서비스 화면에 게시하거나 아카이브를 외부에 공개하거나 가공해 쓰는 일은 게시자의 권리와 유튜브의 서비스 약관에 영향을 받을 수 있습니다. 문서에는 썸네일 이용 허락이나 약관 내용이 적혀 있지 않으므로 이용 범위를 직접 확인하세요. 썸네일 안에 사람 얼굴이나 개인정보가 담겨 있을 수 있으니 보관 범위와 기간을 정해 두는 것도 좋습니다. 법령 판단은 관련 법령 확인과 전문가 상담이 필요합니다.

![유튜브 썸네일 다운로드 API 여러 영상 차례 호출](images/g-youtube-thumbnail-download-api/05.png)

*영상 id를 하나씩 호출해 썸네일을 받는 순서 도해입니다.*

## 자주 묻는 질문

**응답이 JSON인가요, 이미지인가요?**
성공하면 이미지 파일(image/jpeg)이고, 실패하면 JSON입니다. Content-Type으로 구분합니다.

**파일 이름은 어떻게 되나요?**
Content-Disposition 헤더에 영상ID.jpg 형태로 옵니다.

**해상도를 고를 수 있나요?**
해상도 선택 파라미터는 문서에 없으며 가장 큰 썸네일이 제공됩니다.

**차감액은 어디서 보나요?**
파일 응답에는 form-data 본문이 없으므로 응답 헤더의 cost로 확인합니다.

**쇼츠도 되나요?**
됩니다. 문서의 두 번째 사용 예시가 /shorts/ 주소를 그대로 보냅니다.

## 정리와 공식 문서 링크

유튜브 썸네일 다운로드 API는 20P로 영상의 가장 큰 썸네일을 JPG 파일로 받는 호출입니다. 저장 전에 HTTP 200과 Content-Type을 확인하고, 차감액은 cost 헤더로 읽고, 여러 영상은 한 건씩 호출하는 것이 핵심입니다. 단가와 규칙은 2026-11-30 공개 문서 기준입니다.

- [유튜브 썸네일 다운로드 API 개발가이드](https://apick.app/dev_guide/youtube_thumbnail)
- [유튜브 영상 정보 조회 API 개발가이드](https://apick.app/dev_guide/youtube_metadata)
- [유튜브 채널 조회 API 개발가이드](https://apick.app/dev_guide/youtube_channel)
- [API 시작하기·인증](https://apick.app/dev_guide/start)
- [에이픽 바로가기](https://apick.app)

#에이픽 #apick #유튜브썸네일다운로드API #유튜브썸네일추출 #썸네일JPG #파일응답 #youtube_thumbnail #영상카드이미지
