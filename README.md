# MyDramaListCrawler

### Collects MyDramaList reviews of K-dramas - body, author, date and the site's own 'N people found this review helpful' count.

Live-tested on **2026-11-27 (UTC)** from a Korean IP with plain `requests`, no login and no API key. The collected sample in `samples/mydramalist_sample.csv` holds **25 real rows** from that run.

The complete research record for **all 16 platforms** that were probed (including the ones that are blocked and why) is in [`docs/ALL_PLATFORMS_TESTED.md`](docs/ALL_PLATFORMS_TESTED.md).

### What it collects

MyDramaList is the largest English-language K-drama community; its reviews are where international viewers argue about Korean dramas episode by episode, and the helpful-vote count gives a real ranking signal.

### How it gets the data

**Server-rendered HTML** on the reviews tab.

```
GET https://mydramalist.com/<id>-<slug>/reviews?page=<n>        (12 reviews per page)
```

* Selector `.review`; per review `.review-body` (text), `.datetime` (`Apr  1, 2025`), author `a[href^='/profile/']`, and the literal text `N people found this review helpful` inside the block.
* `.review-body` starts with the reviewer's own score table (`Overall 10 / Story 10 / Acting/Cast …`); the crawler strips it so `post_detail` begins with the actual review.
* The show page (`/<id>-<slug>`) renders only the two newest reviews; the `/reviews` tab is what is paged here.
* A wrong slug answers **HTTP 500 with a zero-byte body** - that is a bad URL, not a block. Slugs in the defaults come from `/shows/top`.

### Required Libraries

```
python -m pip install -r requirements.txt
```

`requests`, `beautifulsoup4`, `lxml` — nothing else. No browser, no account, no token.

### Usage

```
python MyDramaListCrawler.py                                   # defaults, 25-ish rows
python MyDramaListCrawler.py --limit 50 --out my_run.csv
```

| Flag | Default | Meaning |
|------|---------|---------|
| `--show` | When Life Gives You Tangerines, Alchemy of Souls | show URL, repeatable |
| `--pages` | `1` | review pages per show |
| `--limit` | `25` | max rows |
| `--out` | `MyDramaListCrawlerResults.csv` | output CSV path |
| `--days N` | off | only items from the last N days (`7` = last week, `30` = last month) |
| `--since YYYY-MM-DD` | off | only items on/after that day (midnight UTC); a full `YYYY-MM-DD HH:MM` works too |
| `--until YYYY-MM-DD` | off | only items on/before that day (through 23:59:59 UTC) |
| `--drop-undated` | off | also drop rows whose date the site did not print (they are kept by default) |

Examples:

```
python MyDramaListCrawler.py --limit 5 --out quick.csv
```

The CSV is written UTF-8 with a BOM so Excel opens Korean/Chinese text correctly.

### Date filtering

Every row carries `post_created_time` (UTC), so a run can be limited to a window:

```
python MyDramaListCrawler.py --days 7                # reviews from the last week
python MyDramaListCrawler.py --days 30 --pages 3    # the last month
python MyDramaListCrawler.py --since 2026-11-01 --until 2026-11-15
```

`--days` and `--since` cannot be combined (pick one); `--until` works with either. `--limit` counts the rows that survive the filter, so `--days 7 --limit 60` is 60 recent rows, not 60 rows minus the old ones.

**Early stop.** There is none here on purpose: MDL's review list is not in date order — page 1 of *When Life Gives You Tangerines* read on 2026-11-28 came back Apr 1 / Feb 22 / Jun 17 / May 19 / Aug 16 — so every requested page is fetched and then filtered.

**Undated rows.** A row whose date the site never printed is kept, because a missing date is not evidence of an old item; the CLI reports how many such rows it kept, and `--drop-undated` drops them instead.

### Output schema

`post_detail, platform, post_like, post_created_time, post_source, genre, author, title, topic, language, post_id`

| HTML element | Column |
|--------------|--------|
| `.review-body` (score table stripped) | `post_detail` |
| profile link text | `author` |
| `.datetime` | `post_created_time` (date only) |
| helpful count | `post_like` |
| `#review-<id>` | `post_id` |
| show title | `title` |

`post_created_time` is **UTC** in `YYYY-MM-DD HH:MM:SS`.

### Notes and limits

* Dates are date-only, stored at 00:00:00 UTC.
* Reviews that are image-only are skipped (nothing to store in `post_detail`).
* Episode-level comment widgets are JavaScript-only and are not touched; this crawler covers the review tab.

Seeded with `https://mydramalist.com/735043-life` (When Life Gives You Tangerines) and `https://mydramalist.com/52939-alchemy-of-souls`, both checked live.

### Tests

```
python -m tests.test_parsers
```

crawl() is exercised offline against `tests/fixtures/mydramalist_reviews.html` (one trimmed `.review`). No network is needed for the tests.

### Etiquette

The crawler waits 0.8 s between calls to the same host (1.5 s on rate-limited APIs) and backs off on `429/5xx`. Keep that pacing: the sites rate-limit by IP, and a fast loop gets the whole block page instead of data.

---

# 마이드라마리스트 크롤러 — 마이드라마리스트 K-드라마 리뷰 크롤러

### 마이드라마리스트의 K-드라마 리뷰(본문·작성자·날짜·'N명이 도움됐다고 표시' 수)를 수집합니다.

**2026-11-27(UTC)** 한국 IP에서 일반 `requests`로, 로그인·API 키 없이 실제 테스트했습니다. `samples/mydramalist_sample.csv`에는 그 실행에서 나온 **실제 25행**의 결과가 들어 있습니다.

### 무엇을 수집하나

마이드라마리스트는 영어권 최대 K-드라마 커뮤니티로, 해외 시청자가 드라마를 두고 논쟁하는 곳이며 '도움돼요' 수가 실제 순위 신호로 쓸 수 있는 지표입니다.

### 동작 방식

**서버 렌더링 HTML**(리뷰 탭)입니다.

```
GET https://mydramalist.com/<id>-<slug>/reviews?page=<n>        (페이지당 12개)
```

* `.review` 블록: `.review-body`(본문), `.datetime`(날짜), 작성자 링크 `a[href^='/profile/']`,
  블록 안의 `N people found this review helpful` 문구
* `.review-body` 맨 앞의 작성자 점수표(`Overall 10 / Story 10 …`)는 잘라내고 본문만 저장합니다
* 드라마 페이지(`/<id>-<slug>`)에는 최신 리뷰 2개만 보이므로 `/reviews` 탭을 사용합니다
* 슬러그가 틀리면 **HTTP 500(빈 본문)** 이 옵니다. 차단이 아니라 잘못된 URL이라는 뜻입니다.

### 설치

```
python -m pip install -r requirements.txt
```

`requests`, `beautifulsoup4`, `lxml` 세 개면 됩니다. 브라우저도, 계정도, 토큰도 필요 없습니다.

### 사용법

```
python MyDramaListCrawler.py                          # 기본값 실행
python MyDramaListCrawler.py --limit 50 --out my_run.csv
```

| 옵션 | 기본값 | 설명 |
|------|--------|------|
| `--show` | 《폭싹 속았수다》, 《환혼》 | 작품 URL, 여러 번 지정 가능 |
| `--pages` | `1` | 작품당 리뷰 페이지 수 |
| `--limit` | `25` | 최대 행 수 |
| `--out` | `MyDramaListCrawlerResults.csv` | 출력 CSV 경로 |
| `--days N` | 꺼짐 | 최근 N일만 (`7` = 지난 한 주, `30` = 지난 한 달) |
| `--since YYYY-MM-DD` | 꺼짐 | 이 날짜 이후(자정 UTC 기준)만; `YYYY-MM-DD HH:MM` 형식도 가능 |
| `--until YYYY-MM-DD` | 꺼짐 | 이 날짜 이전(23:59:59 UTC까지)만 |
| `--drop-undated` | 꺼짐 | 사이트가 날짜를 표시하지 않은 행도 버림(기본은 유지) |

CSV는 UTF-8(BOM)으로 저장되어 엑셀에서 한글·중국어가 깨지지 않습니다.

### 날짜 필터

모든 행에 `post_created_time`(UTC)이 있으므로 실행 범위를 기간으로 좁힐 수 있습니다.

```
python MyDramaListCrawler.py --days 7                # reviews from the last week
python MyDramaListCrawler.py --days 30 --pages 3    # the last month
python MyDramaListCrawler.py --since 2026-11-01 --until 2026-11-15
```

`--days`와 `--since`는 함께 쓸 수 없고(하나만), `--until`은 둘 중 어느 것과도 함께 쓸 수 있습니다. `--limit`은 필터를 통과한 행을 기준으로 셉니다. 즉 `--days 7 --limit 60`은 "최근 7일 안의 60행"입니다.

**조기 종료.** 여기서는 의도적으로 조기 종료가 없습니다. MDL 리뷰 목록은 날짜 순이 아닙니다(2026-11-28에 읽은 《폭싹 속았수다》 1페이지: 4-1 / 2-22 / 6-17 / 5-19 / 8-16). 그래서 요청한 페이지만큼 읽은 뒤 필터합니다.

**날짜 없는 행.** 사이트가 날짜를 표시하지 않은 행은 기본적으로 유지합니다. 날짜가 없다는 것은 오래된 항목이라는 증거가 아니기 때문입니다. CLI가 그런 행이 몇 개인지 알려 주고, `--drop-undated`를 주면 함께 버립니다.

### 출력 컬럼

`post_detail, platform, post_like, post_created_time, post_source, genre, author, title, topic, language, post_id`

`post_created_time`은 **UTC** 기준 `YYYY-MM-DD HH:MM:SS` 형식입니다.

### 주의사항

* 날짜는 일 단위만 제공되어 00:00:00 UTC로 저장됩니다.
* 이미지만 있는 리뷰는 건너뜁니다(저장할 본문이 없음).
* 회차별 댓글 위젯은 자바스크립트 전용이라 다루지 않습니다. 이 크롤러는 리뷰 탭을 수집합니다.

### 테스트

```
python -m tests.test_parsers
```

네트워크 없이 수집해 둔 fixture로 파서를 검증합니다.

### 수집 예절

같은 호스트에 0.8초 간격(속도 제한이 있는 API는 1.5초)을 두고, `429/5xx`에서는 백오프합니다.
사이트는 IP 기준으로 요청을 제한하므로 이 속도를 유지해 주세요. 빠르게 반복하면 데이터 대신 차단
페이지가 돌아옵니다.
