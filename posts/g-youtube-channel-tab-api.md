---
id: apick-20261130-g-youtube-channel-tab-api
title: 유튜브 채널 조회 API 사용법, 영상·쇼츠·라이브 탭 목록 받기 #에이픽 #유튜브채널조회API #유튜브쇼츠목록
labels: [유튜브 채널 조회 API, 유튜브 쇼츠 목록 조회, 경쟁 채널 분석, 에이픽, 유튜브 라이브 목록 API, 유튜브 재생목록 목록 조회, 유튜브 채널 모니터링, 경쟁 채널 분석 API, youtube_channel, apick]
status: ready
---
경쟁 채널이 영상을 올렸는지, 쇼츠를 늘리고 있는지, 라이브를 여는지를 매번 채널 화면에서 확인하다 보면 놓치는 신호가 생깁니다. 유튜브 채널 조회 API는 채널 기본 정보와 원하는 탭(영상·쇼츠·라이브·재생목록)의 목록을 한 번에 JSON으로 돌려주는 호출입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 파라미터 `channel`·`tab`·`count`의 사용법과 응답 필드, 20P 요금, 실패 처리 기준을 차례로 설명합니다.

![유튜브 채널 조회 API 개발가이드, 기본 단가 20P와 POST 주소](images/g-youtube-channel-tab-api/01.png)

*개발가이드 첫 화면에서 POST 주소, Bearer 키 인증, form-data 요청 형식, 기본 단가 20P를 확인한 화면입니다.*

## 유튜브 채널 조회 API가 돌려주는 것

개발가이드는 이 API를 "채널 하나의 기본 정보(이름·핸들·구독자 수·소개·키워드·프로필 이미지)와 선택한 탭의 목록을 함께 받는" 기능으로 설명합니다. 호출 개요는 다음과 같습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/youtube_channel` |
| 인증 | Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON |
| 요금 | 기본 단가 20P, 성공한 조회 한 건당 |
| 목록 범위 | 최신 항목부터 최대 100개 |
| 응답 시간 | 보통 6초 이내, 최대 약 60초(제한 시간 90초 이상 권장) |

목록 항목의 형식은 유튜브 검색 결과와 같다고 문서에 적혀 있습니다. 그래서 영상 항목의 `id`는 영상 정보·댓글·자막 조회에, 재생목록 항목의 `id`는 재생목록 조회에 그대로 넘길 수 있습니다.

## 요청 파라미터: channel, url, tab, count

요청 파라미터는 모두 4개이고 필수는 `channel` 하나입니다.

| 이름 | 필수 | 설명 |
|---|---|---|
| `channel` | 필수 | 채널 URL·핸들(@이름)·채널 ID(UC로 시작) 중 하나. 세 값이 모두 같은 채널을 가리키며 채널 ID가 가장 안정적 |
| `url` | 선택 | `channel` 대신 같은 값을 이 이름으로 보내도 됨. 둘 다 보내면 `channel` 사용 |
| `tab` | 선택 | 목록 탭, 기본 `videos`. 허용값은 `videos`·`shorts`·`streams`·`playlists` |
| `count` | 선택 | 받을 항목 수 1~100, 기본 30 |

![유튜브 채널 조회 API 파라미터 tab count 범위](images/g-youtube-channel-tab-api/02.png)

*요청 파라미터 수와 tab 허용값, count 범위, 단가를 숫자로 정리한 도해입니다.*

## tab 값에 따라 달라지는 목록

`tab`을 어떻게 고르느냐에 따라 `data.items[]`에 채워지는 목록이 바뀝니다. 문서의 허용값 표를 풀어 쓰면 다음과 같습니다.

| tab 값 | 채워지는 목록 | 항목 type 등 |
|---|---|---|
| `videos` | 업로드한 영상(기본값) | `type`은 `video` |
| `shorts` | 쇼츠 | `type`은 `short`, `url`이 `/shorts/` 주소 |
| `streams` | 진행 중·지난 라이브 | `live_status`로 구분 |
| `playlists` | 채널이 만든 재생목록 | `type`은 `playlist` |

허용값 밖의 `tab`을 보내면 입력 오류(HTTP 400)이고, 채널이 없으면 HTTP 404입니다. 두 경우 모두 과금되지 않습니다. 라이브 탭에서는 `live_status`가 `is_live`면 진행 중, `was_live`면 지난 라이브입니다.

## 응답 필드 읽는 법

200 응답의 구조는 `data.channel`, `data.tab`, `data.count`, `data.items[]`, 그리고 호출 메타데이터 `api`입니다.

| 위치 | 필드 | 설명 |
|---|---|---|
| `data.channel` | `id`, `name`, `url`, `handle` | 채널 ID, 이름, 주소, 핸들 |
| `data.channel` | `description`, `follower_count`, `is_verified`, `tags`, `thumbnail` | 소개글, 구독자 수, 인증 여부, 키워드, 프로필 이미지 |
| `data` | `tab`, `count` | 조회한 탭, 이번 응답에 담긴 항목 수 |
| `data.items[]` | `type`, `id`, `url`, `title` | 항목 종류, ID, 주소, 제목 |
| `data.items[]` | `duration`, `view_count`, `live_status`, `published_at` | 길이(초), 조회수, 라이브 상태, 게시 시각 |
| `data.items[]` | `channel`, `thumbnail`, `description` | 항목의 채널 정보, 썸네일, 설명 |

문서가 주의를 주는 값이 몇 가지 있습니다. `follower_count`는 구독자 수를 숨긴 채널이면 null입니다. `view_count`와 `published_at`도 값이 없으면 null이며, 문서 예시에서는 `description`과 `published_at`이 null로 나옵니다. `data.count`가 요청한 `count`보다 작으면 그 탭에 항목이 그만큼만 있다는 뜻입니다. 필드 표 아래에는 "하위 필드 24개 더 보기"가 접혀 있으므로 전체 목록은 개발가이드 원문에서 확인하세요.

## 호출 예시

핸들로 쇼츠 20개를 받는 요청을 cURL로 쓰면 아래와 같습니다. 문서의 일부 예시는 `--form 'channel=@YouTube'`처럼 `--form`을 쓰지만, cURL의 `--form`은 `@`로 시작하는 값을 파일 첨부로 해석하는 동작이 있으므로 핸들을 보낼 때는 `--form-string`이 안전합니다. 사용 중인 환경에서 한 번 시험해 보세요.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_channel' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'channel=@YouTube' \
  --form-string 'tab=shorts' \
  --form-string 'count=20'
```

채널 ID로 라이브 탭을, 채널 주소로 재생목록 탭을 받는 요청은 파라미터만 바뀝니다.

```bash
--form-string 'channel=UCBR8-60-B28hp2BmDPdntcQ' --form-string 'tab=streams'
--form-string 'channel=https://www.youtube.com/@YouTube' --form-string 'tab=playlists' --form-string 'count=10'
```

다음은 문서의 파라미터로 구성한 Node.js(18 이상) 예시입니다. 문서의 Node.js 탭 원문이 아니라 이 글을 위해 만든 코드이므로 실제 적용 전에 개발가이드와 대조해 주세요.

```javascript
const form = new FormData();
form.append('channel', '@YouTube');
form.append('tab', 'videos');
form.append('count', '30');

const res = await fetch('https://apick.app/rest/youtube_channel', {
  method: 'POST',
  headers: { Authorization: `Bearer ${process.env.APICK_API_KEY}` },
  body: form,
  signal: AbortSignal.timeout(90000),   // 문서 권장 90초 이상
});
const body = await res.json();
if (res.status === 200 && !body.data.error) {
  console.log(body.data.channel.follower_count, body.data.items.length, body.api.cost);
} else {
  console.error(res.status, body.data.error);
}
```

![유튜브 채널 조회 API 이용 전 확인, 20P 과금 기준과 요청 폼](images/g-youtube-channel-tab-api/03.png)

*스크롤 화면에서 이용 전 확인 문구와 channel·tab·count 입력 항목이 있는 요청 영역을 확인한 화면입니다.*

## 요금과 과금 기준

성공한 조회는 건당 20P입니다. 문서가 눈여겨볼 점으로 적은 부분은 "고른 탭에 항목이 없어 `data.count`가 0인 응답도 정상 응답이라 과금된다"는 것입니다. 입력 오류, 채널 없음, 시간 초과처럼 실패한 호출은 `data.error`로 안내 문구가 오고 요금 차감이 없습니다(`api.cost` 0). 실제 차감액은 응답의 `api.cost`로 확인하세요.

| 상황 | HTTP | 문서의 해결 안내 |
|---|---|---|
| 입력 오류 | 400 | 채널 값 형식(핸들은 @ 포함), `tab` 허용값, `count` 범위 확인 |
| 채널 없음 | 404 | 없는 채널이거나 핸들이 바뀜. 채널 ID(UC…)로 다시 조회 |
| 시간 초과 | 408 | 잠시 후 같은 요청 재전송. `count`를 줄이면 빨라짐 |
| 일시적 조회 실패 | 424 | 잠시 후 같은 요청 재전송 |

인증·포인트 오류(HTTP 401의 잘못된 키·허용되지 않은 IP·비활성 계정, HTTP 200의 포인트 부족)는 모든 에이픽 API 공통이며 이 경우도 과금되지 않습니다.

![유튜브 채널 조회 API 호출 전 점검 목록](images/g-youtube-channel-tab-api/04.png)

*입력 오류와 시간 초과를 줄이기 위한 다섯 가지 점검 항목입니다.*

## 다음 호출로 이어 붙이는 방법

채널 조회의 결과는 다른 API의 입력이 됩니다. 문서가 안내한 연결 방식은 다음과 같습니다.

![유튜브 채널 조회 API 결과를 영상 정보 댓글 자막 조회로 연결](images/g-youtube-channel-tab-api/05.png)

*채널 조회 응답의 id를 다른 조회 API로 넘기는 방법을 세 갈래로 정리했습니다.*

- 영상 항목의 `id` → [영상 정보 조회](https://apick.app/dev_guide/youtube_metadata), 댓글 조회, 자막 조회의 `url`에 그대로 입력
- 재생목록 항목의 `id` → [재생목록 조회](https://apick.app/dev_guide/youtube_playlist)의 `url`에 입력
- 채널 ID(UC…) → 같은 채널을 계속 추적할 때의 식별 키로 저장

## 활용 장면 (기획 예시)

아래는 문서의 값으로 만든 기획 예시이며 실제 이용 사례가 아닙니다. 브랜드 담당자가 경쟁 채널 5곳을 매주 점검한다고 가정하겠습니다. 채널당 `tab=videos`와 `tab=shorts`를 각각 한 번씩 호출하면 주 10회, 성공 시 20P × 10건 = 200P가 차감됩니다. `data.items[]`의 `view_count`와 `duration`으로 영상 길이대별 반응을 비교하고, `tab=streams`로 라이브 운영 여부를 가볍게 확인하는 식으로 점검표를 만들 수 있습니다. 매주 같은 채널을 보려면 첫 응답의 채널 ID를 저장해 두는 것이 문서의 권장 방식입니다.

## SNS 데이터 수집 전에 확인할 점

채널 정보와 영상 목록은 유튜브에 공개된 값입니다. 이 문서에는 플랫폼 약관에 대한 별도 조항이 적혀 있지 않으며, 인증키는 서버 환경변수에만 두라는 안내가 있습니다. 경쟁 채널을 지켜보더라도 수집한 목록의 이용 목적과 보관 기간을 미리 정하고, 플랫폼 이용약관과 개인정보 관련 법령은 서비스 기획 단계에서 직접 확인하세요. 약관 해석과 법률 판단은 전문가의 영역입니다.

## 자주 묻는 질문

**쇼츠만 따로 받을 수 있나요?**
`tab=shorts`를 보내면 쇼츠 탭 목록이 오고, 항목의 `type`은 `short`이며 `url`은 `/shorts/` 주소입니다.

**한 번에 몇 개까지 받나요?**
`count`는 1~100이며 기본값은 30입니다. 범위를 벗어나면 요청이 거부됩니다.

**핸들이 바뀌어 404가 나면요?**
문서는 없는 채널이거나 핸들이 바뀐 경우라고 설명하며, 채널 ID(UC…)로 다시 조회하라고 안내합니다.

**탭에 영상이 없어도 요금이 나가나요?**
`data.count`가 0인 응답은 정상 응답이므로 과금됩니다. 실패 응답과 구분해서 비용을 계산하세요.

## 정리와 공식 문서 링크

유튜브 채널 조회 API는 채널 정보와 탭 목록을 20P에 받는 호출이고, `tab`과 `count`로 받는 범위를 조절합니다. 최신 명세는 [유튜브 채널 조회 개발가이드](https://apick.app/dev_guide/youtube_channel)에서, 인증키 발급과 첫 호출은 [시작하기 가이드](https://apick.app/dev_guide/start)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 필드는 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #유튜브채널조회API #유튜브쇼츠목록 #유튜브라이브목록 #경쟁채널분석 #youtube_channel #유튜브채널모니터링
