---
id: apick-20261130-g-youtube-search-api
title: 유튜브 검색 API 사용법, 이번 주 인기 영상·채널·긴 강의 조건 검색 #에이픽 #유튜브검색API #유튜브트렌드조사
labels: [유튜브 검색 API, 유튜브 영상 검색 API, 유튜브 트렌드 조사, 에이픽, 유튜브 쇼츠 검색, 유튜브 조회수순 검색, 유튜브 채널 검색, youtube_search, apick, 유튜브 영상 길이 필터]
status: ready
---
주제 하나를 정하고 이번 주에 올라온 영상 중 조회수가 높은 것, 20분이 넘는 긴 강의만, 혹은 관련 채널 목록만 뽑아 보고 싶을 때 검색창을 붙잡고 스크롤하는 방법은 오래 걸립니다. 유튜브 검색 API는 검색어와 조건을 보내면 영상·쇼츠·채널·재생목록 결과를 JSON으로 돌려주는 호출입니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 개발가이드를 정리한 설명서로, 여섯 개 파라미터의 허용값과 조합법, 한 번에 최대 50개라는 제한을 넘는 요청 설계, 20P 요금을 설명합니다.

![유튜브 검색 API 개발가이드, POST 주소와 기본 단가 20P](images/g-youtube-search-api/01.png)

*개발가이드 위쪽에서 영상·쇼츠·채널·재생목록 검색 소개와 POST 주소, 기본 단가 20P를 확인한 화면입니다.*

## 유튜브 검색 API가 하는 일

개발가이드의 소개는 "검색어로 유튜브 영상·쇼츠·채널·재생목록을 찾는다. 결과 종류·업로드 시기·영상 길이로 거르고 정렬을 바꿀 수 있다"입니다. 결과 항목의 `id`는 영상 정보·댓글·자막·채널·재생목록 조회에 그대로 넣을 수 있어, 다른 조회 API의 출발점 역할을 합니다.

| 항목 | 내용 |
|---|---|
| 메서드·주소 | POST `https://apick.app/rest/youtube_search` |
| 인증 | Bearer 키 |
| 요청 형식 | multipart/form-data |
| 응답 | JSON |
| 요금 | 기본 단가 20P, 성공한 검색 한 건당 |
| 결과 수 | 한 번에 최대 50개, 다음 페이지 기능 없음 |
| 응답 시간 | 보통 6초 이내, 최대 약 60초(제한 시간 90초 이상 권장) |

## 여섯 개 파라미터와 허용값

필수는 `query` 하나이고 나머지는 모두 선택입니다. 허용값은 문서의 표를 그대로 옮겼습니다.

| 이름 | 허용값·범위 | 기본값 | 의미 |
|---|---|---|---|
| `query` | 1~200자 | 없음(필수) | 검색 키워드. 여러 단어는 공백으로 구분, 특수문자는 결과에 영향을 줄 수 있음 |
| `count` | 1~50 | 10 | 결과 수 |
| `sort` | `relevance` `date` `views` `rating` | `relevance` | 관련도순, 업로드일순(최신 먼저), 조회수순, 평점순 |
| `type` | `any` `video` `channel` `playlist` `movie` | `any` | 모든 종류, 영상·쇼츠만, 채널만, 재생목록만, 영화만 |
| `upload_date` | `any` `hour` `today` `week` `month` `year` | `any` | 제한 없음, 지난 1시간, 오늘, 이번 주, 이번 달, 올해 |
| `duration` | `any` `short` `medium` `long` | `any` | 제한 없음, 4분 미만, 4~20분, 20분 초과 |

문서는 조건을 함께 쓸 수 있다고 안내합니다. 예를 들어 `upload_date=week`와 `sort=views`를 함께 보내면 이번 주 올라온 영상을 조회수순으로 받습니다.

![유튜브 검색 API sort type upload_date duration 허용값 개수](images/g-youtube-search-api/02.png)

*정렬, 결과 종류, 업로드 시기, 영상 길이 조건의 허용값 개수를 비교한 도해입니다.*

## 조건 조합 예시

문서의 사용 예시 네 가지는 서로 다른 조합을 보여 줍니다.

| 목적 | 보내는 값 |
|---|---|
| 키워드로 영상 검색 | `query=파이썬 기초 강좌`, `type=video`, `count=10` |
| 이번 주 반응 큰 영상 | `query=캠핑 요리`, `type=video`, `upload_date=week`, `sort=views`, `count=20` |
| 주제 관련 채널 목록 | `query=홈베이킹`, `type=channel`, `count=5` |
| 20분 넘는 긴 강의 | `query=엑셀 함수 강의`, `type=video`, `duration=long` |

이번 주 조회수순 검색은 아래처럼 보냅니다.

```bash
curl --fail-with-body --request POST 'https://apick.app/rest/youtube_search' \
  --header "Authorization: Bearer $APICK_API_KEY" \
  --form-string 'query=캠핑 요리' \
  --form-string 'type=video' \
  --form-string 'upload_date=week' \
  --form-string 'sort=views' \
  --form-string 'count=20'
```

## 응답: type에 따라 읽는 필드가 다르다

200 응답은 `data.query`(검색에 쓴 키워드), `data.count`(담긴 결과 수), `data.results[]`(결과 목록)로 구성됩니다. 문서는 "항목의 `type`을 먼저 보고 필드를 읽으라"고 안내합니다.

| 항목 type | 주로 읽는 필드 |
|---|---|
| 영상(`video`)·쇼츠(`short`) | `id`, `url`, `title`, `duration`(초), `view_count`, `channel`, `thumbnail` |
| 채널 | `handle`, `follower_count`(구독자 수), `is_verified` |
| 재생목록 | `video_count`, `channel` |

문서 예시를 보면 쇼츠 항목의 `channel`이 null일 수 있고, 영상 항목의 `description`과 `published_at`이 null로 오는 경우도 있습니다. `view_count`가 null이면 조회수가 제공되지 않은 항목입니다. 정확한 업로드일과 좋아요 수가 필요하면 영상 정보 조회 API로 확인하라는 것이 문서의 안내이고, `duration`은 초 단위이므로 화면에는 시:분:초로 바꿔 표시해야 합니다.

![유튜브 영상 검색 API 이용 전 확인, 최대 50개와 요청 입력 항목](images/g-youtube-search-api/03.png)

*스크롤 화면에서 이용 전 확인 문구(한 번에 최대 50개)와 query·count·sort·type·upload_date·duration 입력 항목을 확인한 화면입니다.*

## 50개를 넘는 결과가 필요할 때의 설계

문서에는 "다음 페이지를 넘기는 기능은 없으므로 더 많은 결과가 필요하면 검색어나 조건을 나눠 요청하라"고 적혀 있습니다. 이 안내를 바탕으로 요청을 나누는 방식을 예로 들면 `duration`을 `short`·`medium`·`long`으로 나눠 세 번 호출하거나, `upload_date`를 기간별로 나누는 방법이 있습니다. 아래는 이 글을 위해 구성한 셸 예시이며, 문서에 있는 코드가 아닙니다.

```bash
for d in short medium long; do
  curl --fail-with-body --request POST 'https://apick.app/rest/youtube_search' \
    --header "Authorization: Bearer $APICK_API_KEY" \
    --form-string 'query=엑셀 함수 강의' \
    --form-string 'type=video' \
    --form-string "duration=$d" \
    --form-string 'count=50' \
    -o "result_$d.json"
done
```

조건을 나눈 요청 사이에서 같은 영상이 겹칠 수 있는지는 문서에 적혀 있지 않습니다. 합치기 전에 `id` 기준으로 중복을 제거하는 단계를 두는 것을 제안합니다. 이 경우 비용은 호출 횟수에 비례하므로, 위 예시처럼 3회 호출이 모두 성공하면 20P × 3건 = 60P입니다.

## 요금과 실패 응답

성공한 검색은 건당 20P이고, 입력 오류나 시간 초과처럼 실패한 호출은 `data.error` 안내 문구와 함께 오며 요금이 차감되지 않습니다(`api.cost` 0). 문서가 짚는 점은 "조건에 맞는 결과가 없어 `data.count`가 0인 응답도 정상 응답이라 과금된다"는 것입니다.

| 상황 | HTTP | 문서의 해결 안내 |
|---|---|---|
| 입력 오류 | 400 | `query` 1~200자, `count` 1~50 정수, 각 조건의 허용값 확인 |
| 시간 초과 | 408 | 잠시 후 같은 요청 재전송. `count`를 줄이면 빨라짐 |
| 일시적 조회 실패 | 424 | 잠시 후 같은 요청 재전송 |

잘못된 키·허용되지 않은 IP(HTTP 401)와 포인트 부족(HTTP 200, `result.error`)은 모든 에이픽 API에 공통이며 과금되지 않습니다. 같은 입력으로 짧은 간격의 자동 반복은 하지 말라는 것이 문서의 일반 안내입니다.

## 활용 장면 (기획 예시)

아래는 문서의 값으로 만든 기획 예시이며 실제 이용 사례가 아닙니다. 콘텐츠 기획팀이 매주 월요일 키워드 10개의 트렌드를 점검한다고 가정합니다. 키워드마다 `upload_date=week`, `sort=views`, `type=video`, `count=20`으로 한 번씩 호출하면 성공 시 20P × 10건 = 200P가 주당 차감됩니다. 결과의 `view_count` 상위 영상 제목과 `duration`을 보고 쇼츠와 긴 영상의 비중을 비교하며, 관심 가는 채널은 `type=channel` 검색이나 채널 조회로 이어서 확인할 수 있습니다.

![유튜브 검색 API 목적별 조건 조합, 조회수순과 긴 강의](images/g-youtube-search-api/04.png)

*검색 목적에 따라 어떤 조건을 보내는지 네 가지로 요약했습니다.*

## 검색 결과를 쓸 때 확인할 점

이 API가 돌려주는 결과는 유튜브에서 검색해서 볼 수 있는 공개 정보입니다. 문서는 인증키를 서버 환경변수에만 두라고 안내하며, 플랫폼 약관에 대한 조항은 적고 있지 않습니다. 결과 목록을 서비스 화면에 노출하거나 대량으로 저장할 계획이라면 유튜브의 이용약관과 개인정보 관련 규정을 직접 확인하고, 약관 해석이나 법률 판단은 전문가와 상의하세요.

![유튜브 검색 API 요청 전 점검 목록](images/g-youtube-search-api/05.png)

*검색 요청 전에 확인할 다섯 가지 항목입니다.*

## 자주 묻는 질문

**쇼츠도 검색되나요?**
`type=video`는 영상과 쇼츠를 모두 포함하며, 쇼츠 항목은 `type`이 `short`이고 `url`이 `/shorts/` 주소로 옵니다.

**다음 페이지를 받을 수 있나요?**
문서에 따르면 다음 페이지 기능은 없습니다. 검색어나 조건을 나눠서 요청하세요.

**정확한 업로드일을 알 수 있나요?**
`published_at`은 제공되지 않으면 null입니다. 정확한 업로드일이 필요하면 영상 정보 조회 API에서 확인하라고 문서가 안내합니다.

**검색어 길이 제한이 있나요?**
`query`는 1~200자입니다. 범위를 벗어나면 HTTP 400 입력 오류이고 과금되지 않습니다.

## 정리와 공식 문서 링크

유튜브 검색 API는 검색어와 네 가지 조건(`sort`·`type`·`upload_date`·`duration`)으로 최대 50개 결과를 20P에 받는 호출입니다. 최신 명세는 [유튜브 검색 개발가이드](https://apick.app/dev_guide/youtube_search)에서, 결과 `id`를 이어 받을 [영상 정보 조회](https://apick.app/dev_guide/youtube_metadata)는 해당 문서에서 확인하세요. 인증키 발급은 [시작하기 가이드](https://apick.app/dev_guide/start), 서비스 소개는 [에이픽 바로가기](https://apick.app)에 있습니다. 가격과 허용값은 2026-11-30 공개 문서 기준입니다.

#에이픽 #apick #유튜브검색API #유튜브영상검색 #유튜브트렌드조사 #유튜브쇼츠검색 #youtube_search #조회수순검색
