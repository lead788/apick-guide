---
id: apick-20261130-g-youtube-comments-api
title: 유튜브 댓글 조회 API 사용법, 인기순·최신순·답글 최대 200개 #에이픽 #유튜브댓글조회API #유튜브댓글수집
labels: [유튜브 댓글 조회 API, 유튜브 댓글 수집, 유튜브 댓글 분석, 에이픽, 유튜브 댓글 API, 유튜브 답글 조회, 유튜브 댓글 모니터링, youtube_comments, apick, 댓글 감성 분석 데이터]
status: ready
---
신제품 리뷰 영상의 반응이나 우리 채널 영상에 달린 의견을 확인하려고 댓글창을 끝없이 내리고 있다면, 유튜브 댓글 조회 API가 그 작업을 구조화된 데이터로 바꿔 줍니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 인기순·최신순 정렬과 답글 포함 옵션, 한 번에 받을 수 있는 최대 200개 제한, 30P 요금과 연령 제한·회원 전용 영상의 처리 방식까지 순서대로 설명합니다.

![유튜브 댓글 조회 API 개발가이드, 기본 단가 30P](images/g-youtube-comments-api/01.png)

*개발가이드 위쪽에서 공개 영상 댓글을 인기순 또는 최신순으로 받는다는 소개와 30P 단가를 확인한 화면입니다.*

## 유튜브 댓글 조회 API 호출 개요

개발가이드는 이 API를 "공개 영상의 댓글을 인기순 또는 최신순으로 받는" 기능으로 소개합니다. 작성자·본문·좋아요 수·고정·하트 여부가 함께 오고, 원하면 답글도 받을 수 있습니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/youtube_comments` |
| 인증 | Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON |
| 요금 | 기본 단가 30P, 성공한 조회 한 건당 |
| 최대 수량 | 한 번에 최대 200개 |
| 응답 시간 | 보통 10초 이내, 최대 약 90초(제한 시간 120초 이상 권장) |

문서는 답글을 켜거나 개수를 늘리면 응답 시간이 길어진다고 밝히고 있어서, 클라이언트 제한 시간을 다른 조회 API보다 넉넉하게 120초 이상으로 두라고 권합니다.

## 요청 파라미터 4개

필수 파라미터는 영상을 가리키는 `url` 하나이고 나머지 셋은 선택입니다.

| 이름 | 필수 | 설명 |
|---|---|---|
| `url` | 필수 | 유튜브 영상 URL 또는 11자리 ID. 재생목록·채널 URL은 영상 조회에 쓸 수 없음 |
| `count` | 선택 | 받을 댓글 수 1~200, 기본 20. 답글도 개수에 포함 |
| `sort` | 선택 | `top`(인기순, 기본) 또는 `new`(최신순) |
| `replies` | 선택 | `true`면 댓글마다 답글을 최대 5개까지 함께 받음, 기본 `false` |

`url`에는 `https://youtu.be/dQw4w9WgXcQ` 같은 주소도, `dQw4w9WgXcQ` 같은 11자리 ID도 쓸 수 있습니다. 예를 들어 앞선 채널 조회 API의 항목 `id`를 그대로 넘기는 연결도 가능합니다.

## 응답 필드: 댓글 한 건에 들어 있는 것

200 응답은 영상 정보(`video_id`, `title`), 조회 조건(`sort`, `include_replies`), 건수(`count`), 댓글 배열(`comments`)로 이루어집니다. 댓글 한 건의 필드는 다음과 같습니다.

| 필드 | 설명 |
|---|---|
| `id` | 댓글 ID. 중복 수집을 막는 키로 쓰기 좋음 |
| `parent_id` | null이면 최상위 댓글, 값이 있으면 그 ID 댓글의 답글 |
| `text` | 댓글 본문 |
| `author`, `author_channel_id`, `author_url`, `author_thumbnail` | 작성자 이름, 채널 ID, 채널 주소, 프로필 이미지 |
| `author_is_uploader`, `author_is_verified` | 작성자가 영상 업로더인지, 인증 채널인지 |
| `like_count` | 댓글 좋아요 수 |
| `is_pinned`, `is_hearted` | 고정 댓글 여부, 하트 표시 여부 |
| `published_at` | 게시 시각. 날짜 단위 근사값 |

![유튜브 댓글 조회 API count sort replies 옵션](images/g-youtube-comments-api/02.png)

*댓글 조회 API의 네 가지 요청 파라미터를 한 장으로 정리한 도해입니다.*

문서가 따로 짚는 해석 규칙이 있습니다. 고정 댓글(`is_pinned`가 true)은 맨 앞에 올 수 있습니다. 답글은 부모 댓글 바로 뒤에 오며 `data.count`에 포함됩니다. `published_at`은 근삿값이므로 정렬은 시각 값이 아니라 응답 순서를 그대로 쓰라고 안내합니다. 댓글이 꺼진 영상이나 댓글이 없는 영상은 `data.count`가 0이고 `comments`가 빈 배열입니다.

## 상황별 호출 예시

인기 댓글 20개(기본값)를 받는 최소 요청은 아래와 같습니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_comments' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=https://www.youtube.com/watch?v=9bZkp7q19f0' \
  --form-string 'count=20' \
  --form-string 'sort=top'
```

새로 달린 댓글을 주기적으로 확인하는 요청은 `sort=new`로 최대치를 받습니다. 문서는 이미 받은 댓글의 `id`를 저장해 두고 다음 조회에서 중복을 건너뛰라고 안내합니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_comments' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'url=9bZkp7q19f0' \
  --form-string 'sort=new' \
  --form-string 'count=200'
```

답글까지 받아 대화 흐름을 보려면 `replies=true`를 추가합니다.

```bash
  --form-string 'url=https://youtu.be/9bZkp7q19f0' \
  --form-string 'replies=true' \
  --form-string 'count=50'
```

다음은 문서의 파라미터로 구성한 PHP 예시입니다. 문서의 PHP 탭 원문이 아니라 이 글을 위해 만든 코드이므로 실제 적용 전에 개발가이드의 코드와 대조해 주세요.

```php
$ch = curl_init('https://apick.app/rest/youtube_comments');
curl_setopt_array($ch, [
    CURLOPT_POST => true,
    CURLOPT_HTTPHEADER => ['Authorization: Bearer ' . getenv('APICK_API_KEY')],
    CURLOPT_POSTFIELDS => ['url' => '9bZkp7q19f0', 'sort' => 'new', 'count' => 200],
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT => 120,   // 문서 권장 120초 이상
]);
$body = json_decode(curl_exec($ch), true);
$status = curl_getinfo($ch, CURLINFO_HTTP_CODE);
if ($status === 200 && empty($body['data']['error'])) {
    foreach ($body['data']['comments'] as $c) {
        // $c['id'] 를 저장해 두면 다음 조회에서 중복을 건너뛸 수 있음
    }
}
```

![유튜브 댓글 수집 API 이용 전 확인, 최대 200개와 답글 안내](images/g-youtube-comments-api/03.png)

*스크롤 화면에서 이용 전 확인 문구(한 번에 최대 200개, 작성자 정보 관리 안내)와 요청 입력 항목을 확인한 화면입니다.*

## 요금과 실패 응답

성공한 조회 한 건에 30P가 차감됩니다. 입력 오류, 영상 없음, 연령 제한, 회원 전용, 시간 초과처럼 실패한 호출은 `data.error`로 안내 문구가 오고 요금 차감이 없습니다. 반대로 "댓글이 꺼졌거나 댓글이 없어 `data.count`가 0인 응답"은 정상 응답이라 과금된다고 문서에 적혀 있습니다. 실제 차감액은 `api.cost`로 확인하세요.

| 상황 | HTTP | 문서의 해결 안내 |
|---|---|---|
| 영상 주소 오류 | 400 | 영상 주소 형식이나 11자리 ID 확인 |
| 조회 조건 오류 | 400 | `count` 1~200 정수, `sort`·`replies` 허용값으로 전송 |
| 영상 없음 | 404 | 삭제·비공개 영상이거나 잘못된 주소. 주소와 공개 여부 확인 |
| 연령 제한 | 403 | 연령 제한 영상은 조회 대상에서 제외. 제한 없는 공개 영상으로 요청 |
| 회원 전용 | 403 | 채널 회원 전용 영상은 제외. 누구나 볼 수 있는 공개 영상으로 요청 |
| 시간 초과 | 408 | `count`를 줄이거나 `replies=false`로 재요청 |
| 일시적 조회 실패 | 424 | 잠시 후 같은 요청 재전송 |

연령 제한과 회원 전용 영상이 별도 코드(HTTP 403)로 구분된다는 점이 이 API의 특징입니다. 모니터링 대상 목록을 만들 때는 이런 영상이 섞여 있지 않은지 먼저 점검하세요.

![유튜브 댓글 조회 API 연령 제한 회원 전용 오류와 과금](images/g-youtube-comments-api/04.png)

*실패 응답은 과금되지 않고, 댓글 0건 정상 응답은 과금된다는 점을 표로 정리했습니다.*

## 댓글 수집 전에 반드시 확인할 이용 조건

댓글에는 작성자의 이름, 채널 ID, 프로필 이미지처럼 개인을 식별할 수 있는 정보가 함께 담깁니다. 개발가이드는 이 점을 직접 안내합니다. "댓글 작성자 정보는 공개된 값만 오며, 이용 목적에 맞게만 쓰고 보관 기간을 정해 관리하라"는 문구입니다. 실무에서는 다음처럼 해석할 수 있습니다.

- 수집 목적(예: 반응 분석)을 먼저 적어 두고, 그 목적에 필요 없는 작성자 정보는 저장하지 않는 설계를 검토합니다.
- 댓글 본문과 작성자 정보를 보관할 기간을 정하고 기간이 지나면 삭제하는 절차를 둡니다.
- 유튜브의 이용약관과 개인정보 관련 법령은 이 문서에 정리돼 있지 않으므로 서비스 기획 단계에서 직접 확인합니다.

약관 해석과 법률 판단은 전문가의 영역이므로, 외부에 공개하거나 판매하는 서비스에 쓸 계획이라면 전문가와 먼저 상의하세요.

## 활용 장면 (기획 예시)

아래는 문서의 값으로 계산한 기획 예시이며 실제 이용 사례가 아닙니다. 어떤 팀이 신제품 리뷰 영상 3편의 댓글 흐름을 하루 한 번 확인한다고 가정합니다. 영상당 `sort=new`, `count=200`으로 하루 3회 호출하면 성공 시 30P × 3건 = 90P가 하루 차감되고, 30일이면 최대 2,700P입니다. 두 번째 조회부터는 저장한 댓글 `id`와 비교해 새 댓글만 추려 읽으면 됩니다. 다만 한 번에 200개가 상한이므로 하루에 새 댓글이 200개를 넘게 달리는 영상은 호출 간격을 줄여야 누락을 피할 수 있습니다.

![유튜브 댓글 모니터링 새 댓글 확인 흐름](images/g-youtube-comments-api/05.png)

*최신순 수집, id 저장, 중복 건너뛰기, 보관 기간 관리의 네 단계 흐름입니다.*

## 자주 묻는 질문

**전체 댓글을 한 번에 받을 수 있나요?**
한 번에 받을 수 있는 최대 개수는 200개이며 답글을 켜면 답글도 그 개수에 포함됩니다. 문서에는 다음 페이지를 이어 받는 파라미터가 나와 있지 않습니다.

**답글은 몇 개까지 오나요?**
`replies=true`일 때 댓글마다 최대 5개이고, 답글은 부모 댓글 바로 뒤에 `parent_id`와 함께 옵니다.

**댓글이 없는 영상도 과금되나요?**
정상 응답(`data.count` 0)이므로 과금됩니다. 실패와 구분해 비용을 계산하세요.

**영상이 연령 제한이면 어떻게 되나요?**
HTTP 403과 안내 문구가 오며 과금되지 않습니다. 연령 제한이 없는 공개 영상으로 다시 요청해야 합니다.

## 정리와 공식 문서 링크

유튜브 댓글 조회 API는 영상 한 편의 댓글을 인기순·최신순으로 최대 200개, 30P에 받는 호출입니다. 최신 명세는 [유튜브 댓글 조회 개발가이드](https://apick.app/dev_guide/youtube_comments)에서, 인증키 발급과 첫 호출은 [시작하기 가이드](https://apick.app/dev_guide/start)에서 확인하세요. 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 필드는 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #유튜브댓글조회API #유튜브댓글수집 #유튜브댓글분석 #유튜브답글조회 #youtube_comments #댓글모니터링
