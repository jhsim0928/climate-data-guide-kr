# 매일 아침 공지 점검 — Claude 작업 지침

매일 아침 두 예약 작업이 이 문서를 나눠 따릅니다(2026-12-22부터).

- **① 08:10 크롬 확인·후보 선정** — 운영자 PC에 묶인 작업. 웹 페이지는 운영자 크롬(Claude in Chrome)으로만 엽니다. 2·3·3-1단계를 하고, 공지 후보를 완성해 **인계함**(Claude 아티팩트 '공지 점검 인계함'의 db, `handoff/YYYY-MM-DD`)에 남깁니다. 저장소에는 아무것도 쓰지 않습니다(PC에 묶인 작업에는 저장소를 붙일 수 없음).
- **② 08:45 저장소 반영** — 클라우드 작업. 인계함을 읽어 4·5·6단계(YAML·PR·`digest.json`)를 합니다. 웹 페이지는 열지 않습니다. 인계 기록이 없으면(PC 꺼짐 등) `changes.json`과 `watch/state/` 사본만으로 판단하고, 직접 확인 주소는 `errors`에 '크롬 확인 안 됨'으로 남깁니다.
- WebFetch는 쓰지 않습니다(예약 실행에서는 권한 요청에 답할 사람이 없어 늘 실패함). 아래에서 'WebFetch로 연다'는 '①단계가 크롬으로 연다'로 읽습니다.
- 12:50 낮 직접 확인 작업은 없앴습니다.
운영자가 읽어도 흐름을 알 수 있도록 한국어로 적었습니다.

**언어:** 운영자에게 가는 모든 결과는 한국어로 씁니다. 최종 보고, 중간 안내, 알림(PushNotification), PR 제목·본문, 커밋 메시지, `digest.json`의 summary·notes가 모두 해당합니다. 예외는 영어판 YAML(`data/datasets_en/`)에 쓰는 공지 제목·본문(원문 영어 표현)뿐입니다.

## 전체 흐름

1. **05:40쯤 — GitHub Actions `공지 페이지 점검`** (`.github/workflows/watch.yml`, `scripts/watch.py`)
   Apps Script `startWatch`가 시작시킵니다(GitHub 예약 실행 06:07은 예비). 각 데이터셋 YAML의 `watch_urls`를 열어
   지난번과 달라진 줄을 `watch/changes.json`에 남깁니다.
2. **08:10·08:45 — Claude ①·② (이 문서)**
   바뀐 부분이 진짜 새 공지인지 판단하고, 공지라면 한국어·영어 YAML에 공지를 써서 **PR(공지 후보)** 을 엽니다.
   급한 공지는 당일 PR, 나머지는 다음 월요일에 승인할 주간 PR 하나에 모읍니다(5단계).
   결과를 `watch/digest.json`에 남깁니다.
3. **09시 — Apps Script `dailyDigest`**
   `watch/digest.json`을 읽어 운영자에게 요약 메일을 보냅니다(승인 버튼 = PR 링크).
   월요일과, 급한 공지 후보·`attention`·점검 실패가 있는 날에만 보냅니다.
4. **운영자가 PR을 머지(승인)** → 사이트 배포 → Apps Script `checkNotices`(매시간, 08~21시)가 구독자에게 알림 메일.
   급한 공지는 바로, 나머지는 월요일 10시부터 일주일치를 한 통으로 보냅니다.

Claude는 **main에 공지를 직접 올리지 않습니다.** main에 직접 올리는 것은 `watch/digest.json` 하나뿐입니다.

## 단계

> GitHub 명령은 **REST API(`gh api`)만** 씁니다. 이 환경에서는 GraphQL이 막혀 있어 `gh pr create`, `gh pr list`, `gh workflow run`, `gh run list`는 실패합니다.
> 아래에서 `R=repos/jhsim0928/climate-data-guide-kr` 로 둡니다.

오늘 날짜는 한국 시간 기준(`TZ=Asia/Seoul date +%F`)으로 씁니다.

### 1. 준비

```bash
cd <저장소>
git config user.name "Claude" && git config user.email "noreply@anthropic.com"
git fetch origin main && git checkout -B main origin/main
pip install --break-system-packages -q -r requirements.txt
```

### 2. 감지 결과 확인

- `watch/changes.json`의 `run_at`이 **오늘 05:00(한국 시간)보다 이르거나 4시간 넘게 지났으면** 새벽 감지가 돌지 않은 것입니다
  (GitHub 예약 실행은 늦거나 빠질 때가 있음. `date_kst`만 보면 새벽에 수동으로 돌린 결과를 오늘 결과로 착각하므로 반드시 `run_at`을 봅니다).
  `gh api -X POST $R/actions/workflows/watch.yml/dispatches -f ref=main` 로 직접 실행하고,
  `gh api "$R/actions/workflows/watch.yml/runs?per_page=1" --jq '.workflow_runs[0]|[.status,.conclusion]'` 가 `completed`가 될 때까지(최대 15분) 기다린 뒤 `git pull origin main`.
  그래도 오늘 결과가 없으면 `digest.json`의 `notes`에 그 사실을 적고 6단계로 갑니다.
- `baseline: true`이면 첫 점검이라 비교 대상이 없습니다. 후보 없이 `summary`에 "첫 점검: 기준 페이지를 저장했습니다"라고 적고 6단계로.

### 3. 바뀐 페이지마다 판단

`changes[]`의 각 항목(`url`, `datasets`, `added` = 새로 생긴 줄)에 대해:

1. `added`를 읽고, 필요하면 **WebFetch 도구**로 그 페이지와 거기서 링크된 **개별 공지 원문**을 엽니다.
   (셸의 curl·python 요청은 이 환경의 주소 제한에 막히니 쓰지 않습니다. 페이지 전체 글은 `watch/state/<index.json의 file>`에도 있습니다.)
   - GES DISC 공지(disc.gsfc.nasa.gov)는 화면이 자바스크립트라 WebFetch로 비어 옵니다. 공지 본문은
     `https://disc.gsfc.nasa.gov/api/alerts?page=1&size=10` 을 WebFetch로 열면 읽힙니다.
   - WebFetch가 거절되면 `watch/state/` 사본만으로 판단하되, 원문을 못 본 후보는 올리지 말고 `notes`에 "운영자 확인 필요"로 남깁니다.
2. 다음에 해당하면 **새 공지**입니다 — 해당 자료를 쓰는 연구자가 알아야 하는 변화:
   생산·갱신 중단/종료, 갱신 지연, 서비스·다운로드 경로 이전/중단, 자료 오류·품질 문제·재처리, 새 버전 공개/버전 교체,
   기간 연장·축소, 변수·격자·형식 변경, 계정·라이선스·인용 방식 변경, 계획된 점검으로 인한 접근 중단.
3. 다음은 **공지가 아닙니다** — `ignored`에 한 줄 이유와 함께 적습니다:
   메뉴·배너·디자인·날짜 표시 변화, 행사·교육·채용·뉴스레터·논문 소개, 다른 자료에 관한 글, 이미 사이트에 있는 공지
   (`data/datasets/<id>.yaml`의 `notices`에 같은 사건이 있으면), 아주 오래된 글(공지 날짜가 60일 넘게 지난 것)이 다시 보이는 경우.
4. 한 공지가 `datasets`의 여러 자료에 해당할 수 있습니다(예: ECMWF 공지 → ERA5, ERA5-Land, ORAS5). **실제로 영향받는 자료에만** 넣습니다.
5. 애매하면 넣지 말고 `notes`에 "운영자 확인 필요: …(링크)"로 적습니다. 잘못된 알림이 구독자에게 가는 것보다 하루 늦는 게 낫습니다.

### 3-1. 자동 점검이 막힌 페이지는 직접 확인

일부 기관 사이트(예: NASA Earthdata, ECMWF 일부 페이지)는 GitHub Actions 같은 데이터센터 접속을 막아
`watch/state/index.json`에 `fails ≥ 1`, `last_error`에 `HTTP 401`/`HTTP 403`이 남습니다. 사람 브라우저로는 열립니다.

- 이런 주소는 **WebFetch로 직접 열어** 최근 7일 안에 올라온 글 중 그 주소를 감시하는 자료(`datasets`)에 관한 것이 있는지 봅니다.
  범위는 `watch/state/index.json`(또는 `digest.json`의 `errors`)에서 그 주소의 `datasets` **전체**입니다. 일부만 골라 보지 않습니다.
  - 예: Earthdata 공지 목록(`https://www.earthdata.nasa.gov/data/alerts-outages`)은 NASA 전체 자료 공지이므로
    IMERG·MERRA-2·GPCP·GES DISC뿐 아니라 **VIIRS·MODIS·GLDAS·Suomi NPP·NOAA-20/21·LAADS·LP DAAC·OB.DAAC·NSIDC DAAC** 관련 글도 모두 봅니다.
  - 글이 위성·센서 계열 전체에 해당하면(예: 'VIIRS Processing Delay') 감시 주소에 없더라도 사이트의 그 계열 자료(`data/datasets/viirs-*.yaml` 등) 중
    원문이 밝힌 배포 기관·제품에 해당하는 것을 모두 후보로 봅니다.
- **목록에 개별 글 링크가 없을 때**(WebFetch는 글자만 주고 링크 주소를 빼는 경우가 많음) 보류하지 말고 원문 주소를 찾아 엽니다.
  1. 제목으로 주소를 만들어 엽니다: 소문자로 바꾸고, 영문·숫자 외 문자는 `-`로, 겹친 `-`는 하나로.
     예: Earthdata 'VIIRS Processing Delay' → `https://www.earthdata.nasa.gov/data/alerts-outages/viirs-processing-delay`
     (같은 제목 글이 전에도 있었으면 `-0`, `-1`을 붙인 주소일 수 있음. 연 글의 발행일이 목록과 같은지 꼭 확인)
  2. 그래도 안 되면 WebFetch에 "이 목록에서 '<제목>' 글의 링크 주소(href)를 알려 달라"고 따로 묻습니다.
  3. 둘 다 실패할 때만 `notes`에 "운영자 확인 필요"로 남깁니다.
- 관련 공지가 있으면 3단계 기준으로 판단해 후보로 올리고, 없으면 넘어갑니다.
- WebFetch로 확인한 주소는 `digest.json`의 `errors`에 넣지 않습니다. WebFetch로도 열리지 않을 때만 `errors`에 넣습니다.
- 자바스크립트로만 그려져 WebFetch로도 내용이 비어 오는 페이지(예: disc.gsfc.nasa.gov)는 같은 자료의 다른 감시 주소로 대신합니다.

### 4. 공지 쓰기 (새 공지가 있을 때만)

`data/SCHEMA.md` 규칙을 따릅니다.

- **한국어** `data/datasets/<id>.yaml`의 `notices:` **맨 위**에 추가:
  ```yaml
    - date: "YYYY-MM-DD"        # 원문 공지 날짜 (없으면 원문에서 확인한 날짜)
      level: warning            # critical 중요 / warning 주의 / info 안내
      title: 짧고 구체적인 한국어 제목 (예정 기간이 있으면 괄호로)
      body: >-
        무슨 일인지, 연구자가 무엇을 해야 하는지 1~3문장. 원문에 없는 추측은 쓰지 않음.
      source: https://개별-공지-원문-주소
  ```
  - `critical`: 생산 종료, 자료 오류·철회처럼 분석 결과를 바꿀 수 있는 것
  - `warning`: 지연, 접근 장애, 일부 기간·변수 문제, 곧 있을 서비스 이전
  - `info`: 새 버전 공개, 일반 변경 안내
- **급한 공지 가르기** — 메일과 PR이 나뉘는 기준입니다.
  - `critical`은 모두 급한 공지입니다(따로 표시하지 않음).
  - `warning` 가운데 다음 중 하나면 두 언어 파일 모두 `level` 아래에 `urgent: true`를 적습니다.
    - 이미 받은 자료를 다시 받거나 쓰지 말아야 하는 오류
    - **다음 월요일 전에** 시작하거나 끝나는 접근·생산 중단(월요일에 알리면 늦는 것)
  - 그 밖의 `warning`과 모든 `info`는 급하지 않은 공지입니다. `info`에는 `urgent`를 쓰지 않습니다.
  - 애매하면 급하지 않은 쪽으로 두고 PR 본문에 이유를 적습니다.
- **영어** `data/datasets_en/<id>.yaml`의 `notices:` **같은 위치(맨 위)** 에 같은 `date`·`level`·`urgent`·`source`로 추가.
  제목·본문은 한국어를 번역하지 말고 **원문 영어 공지의 표현**으로 씁니다.
- 공지 때문에 자료 상태가 바뀌면(예: 생산 종료 → `ended`, 장기 지연 → `delayed`) 두 파일의 `status`·`status_note`(·`successor`)도 고치고 PR 본문에 따로 적습니다.
- 두 파일의 `last_verified`를 오늘 날짜로 바꿉니다.
- 이미 열려 있는 공지 후보 PR에 같은 사건이 있으면 새로 만들지 않습니다.
  열린 PR 목록: `gh api "$R/pulls?state=open&per_page=50" --jq '.[]|select(.head.ref|startswith("notice/"))|[.number,.title,.html_url,.head.ref]|@tsv'`,
  변경 파일 내용: `gh api $R/pulls/<번호>/files --jq '.[].patch'`

검사 — 모두 통과해야 합니다:

```bash
python scripts/validate.py
mkdocs build --strict -q && mkdocs build --strict -q -f mkdocs.en.yml
python scripts/check_en.py     # 영어판에 한국어가 남았는지
```

### 5. 공지 후보 PR 열기

PR은 두 종류이며, 한 PR에 섞지 않습니다.

| | 당일 PR | 주간 PR |
|---|---|---|
| 담는 공지 | 급한 공지(`critical`, `urgent: true`) | 나머지(`warning`, `info`) |
| 브랜치 | `notice/YYYY-MM-DD` (오늘) | `notice/weekly-YYYY-MM-DD` (승인할 월요일) |
| 제목 | `[당일] 공지 후보 YYYY-MM-DD: …` | `[주간] 공지 후보 YYYY-MM-DD(월): N건` |
| 승인 | 바로 | 월요일 오전 |

- **승인할 월요일**: 월요일 아침 점검에서 찾은 것은 오늘, 그 밖에는(월요일 낮 직접 확인 포함) 다음 월요일입니다.
- **주간 PR에 더하기**: 그 월요일의 브랜치가 이미 있으면 새로 만들지 말고 거기에 커밋을 더한 뒤, PR 제목의 건수와 본문 목록을 고칩니다
  (`gh api -X PATCH $R/pulls/<번호> -f title=… -F body=@<파일>`). 없으면 main에서 새로 만듭니다.
- **이미 모아 둔 공지가 달라졌을 때**: 주간 PR에 든 공지가 해결·변경됐으면 그 PR에서 바로 고칩니다. 급해졌으면 주간 PR에서 빼고 당일 PR로 옮깁니다.
- **월요일 아침 점검**: 주간 PR에 `git merge origin/main`으로 main을 합치고(rebase·force-push 금지), 이미 끝난 점검처럼 때를 놓친 내용이 없는지 다시 보고,
  4단계 검사를 다시 통과시킨 뒤 push 합니다. 같은 파일의 `notices` 맨 위에서 충돌하면 두 공지를 모두 살리고 최신 날짜를 위에 둡니다.

당일 PR 예(주간 PR은 브랜치·제목만 표대로 바꿈):

```bash
git checkout -b notice/$(TZ=Asia/Seoul date +%F)
git add data && git commit -m "공지 후보 $(TZ=Asia/Seoul date +%F): <자료> <요약>"
git push -u origin HEAD
gh api -X POST $R/pulls -f base=main -f head=notice/YYYY-MM-DD \
  -f title="[당일] 공지 후보 YYYY-MM-DD: ERA5 외 N건" -F body=@<본문 파일> --jq '.html_url,.number'
```

PR 본문(한국어): 후보마다 `구분 · 자료 · 날짜 · 제목`, 왜 공지로 봤는지 한두 문장, 원문 링크. 당일 PR에는 왜 급한지도 적습니다.
맨 아래에 "승인하려면 Merge pull request → Confirm merge. 공지가 아니면 Close pull request." 를 적습니다.
같은 날 두 번째 실행이라 당일 브랜치가 이미 있으면 그 브랜치에 커밋을 더하고 기존 PR을 씁니다.

### 6. `watch/digest.json` 쓰기 (매일, 후보가 없어도)

main으로 돌아와(`git checkout main && git pull --rebase origin main`) 아래 형식으로 씁니다. 사람이 읽는 글은 모두 한국어.

```json
{
  "date": "YYYY-MM-DD",
  "reviewed_at": "YYYY-MM-DDTHH:MM:SS+09:00",
  "summary": "공지 페이지 135곳 중 4곳이 바뀌었고, 그중 1건을 새 공지 후보로 올렸습니다.",
  "watch": {"date": "changes.json의 date_kst", "checked": 135, "ok": 131, "changed": 4},
  "candidates": [
    {"dataset": "ERA5", "dataset_id": "era5", "level": "warning", "urgent": true, "date": "YYYY-MM-DD",
     "title": "한국어 공지 제목", "source": "https://...", "why": "왜 공지인지 / 연구자 영향 한 문장"}
  ],
  "pr": {"url": "https://github.com/jhsim0928/climate-data-guide-kr/pull/N", "number": N},
  "weekly": {"url": "https://github.com/jhsim0928/climate-data-guide-kr/pull/M", "number": M, "due": "YYYY-MM-DD", "items": ["candidates와 같은 형식"]},
  "attention": ["운영자가 오늘 직접 봐야 할 일 (링크 포함)"],
  "pending": [{"url": "...", "title": "...", "opened": "YYYY-MM-DD"}],
  "ignored": [{"datasets": ["gpcp"], "url": "https://...", "reason": "메뉴 문구만 바뀜"}],
  "errors": [{"datasets": ["aphrodite"], "url": "https://...", "error": "HTTP 503", "fails": 3}],
  "notes": []
}
```

- `candidates`: **오늘 새로 찾은** 공지 후보 전부. 급한 것은 `"urgent": true`(`critical` 포함). 없으면 `[]`.
- `pr`: 오늘의 당일 PR. 급한 후보가 없으면 `null`.
- `weekly`: 열려 있는 주간 PR과 거기 모인 공지 **전체**(오늘 것 포함). 여러 개면 승인할 날이 가장 이른 것. 없으면 `null`. `due`는 승인할 월요일.
- `attention`: 있으면 그날 운영자에게 메일이 갑니다. 원문을 못 본 중요 공지처럼 **오늘 꼭 봐야 할 것만** 적고, 같은 내용은 처음 한 번과 월요일에만 적습니다. 나머지는 `notes`에. 없으면 `[]`.
- `pending`: 오늘 것을 포함해 아직 열려 있는 공지 후보 PR 전부 (위 열린 PR 목록 명령, `opened`는 `created_at`의 날짜).
- `errors`: `changes.json`의 `errors` 그대로. 7일 넘게 실패한 주소는 새 공식 주소를 찾아보고, 찾았으면 `notes`에 "watch_urls 교체 제안: 옛 주소 → 새 주소"로 적습니다(직접 고치지 않음).

```bash
git add watch/digest.json
git commit -m "watch: 점검 요약 $(TZ=Asia/Seoul date +%F) [skip ci]"
git push origin main     # 실패하면 git pull --rebase origin main 후 다시
```

커밋 메시지의 `[skip ci]`는 사이트 재배포를 막습니다. 08:55 전에 끝내야 9시 메일에 실립니다.

## 하지 말 것

- main에 공지·자료 YAML을 직접 올리기 (반드시 PR)
- PR을 직접 머지하기 — 승인은 운영자만 합니다
- `mailing/`, 구독자 정보, Apps Script 건드리기 / 메일 보내기
- 개인 이메일 주소를 저장소 파일·PR·digest에 쓰기 (공개 연락처는 data4researchers@gmail.com 뿐)
- 원문에 없는 내용을 추측해서 공지에 쓰기
