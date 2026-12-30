# Backend Tycoon

A browser game about keeping servers alive. You are the only backend engineer. Traffic spikes are coming: you build load balancers, web servers, a cache, a message queue, a rate limiter and read replicas, then watch requests flow through your system as dots. Overloaded boxes slow down, then crash. Every box costs money every second.

One HTML file, no libraries, no install. English and Korean (switch any time).

**▶ Play in your browser: <https://kraewon7422.github.io/backend-tycoon/>** (phone or desktop)

![Live incident](screenshots/desktop-live.png)

## Run it

- **Quickest:** on GitHub press **Code → Download ZIP**, unzip, and double-click `index.html` (opens in your browser, works offline).
- **Served (recommended):** in this folder run `python -m http.server 8000`, then open <http://localhost:8000/>.
- **Tests:** open <http://localhost:8000/?test=1>. The tab title becomes `Tests 161/161` and a results panel appears at the bottom.
- Useful URL options: `?lang=ko` (Korean), `?all=1` (unlock every incident), `?level=reg` (jump straight to a level).

Controls: click a box to inspect it, click an empty dashed slot to build. `Space` start/pause, `1` `2` `3` speed, `Esc` deselect/menu, arrow keys move the selection when the diagram has focus.

## The incidents

| # | Incident | What it teaches |
|---|---|---|
| 00 | First Day (step-by-step tutorial) | Requests, capacity, crash and retry storm, load balancer + health check |
| 01 | Lunch Menu Drop (11:50) | One server has a limit, and a second server needs a load balancer |
| 02 | Course Registration, 09:00:00 | Writes can't be cached → message queue. Retry storms → backoff. Build just in time to save upkeep |
| 03 | Concert Ticket Rush | Hot-row lock contention (direct write = 10 units, queued = 1), then scalper bots a few seconds later |
| 04 | Going Viral | Unpredictable waves, then a scheduled cache restart → cold cache → read replicas |
| 05 | Midnight DDoS | Bots bust your cache; rate limiter at the edge, and bots that start evading it |
| 06 | Grades Day (10:00) | 80% static files → CDN at the edge |
| 07 | The Slow Query | Connection-pool exhaustion, circuit breaker, graceful degradation. Graded on every request |
| 08 | Friday 5 PM Deploy | Bad release → canary deploy, automatic or manual rollback |
| 09 | Festival Merch Drop | Autoscaling (clones your biggest server, +60% on-demand upkeep), idempotency keys, queued orders |
| 10 | Add/Drop Deadline | Sharding: Shard 2 owns half the keys; the shard key decides the split (by course = hot key, by student = even) |
| 11 | Grade Corrections | Old answers count as wrong: replica lag, cache TTL, fresh-read routing, cache stampede + request coalescing |
| 12 | Zone Outage | Availability zones, single point of failure, standby DB + failover; error budget in the postmortem |
| 13 | Concert Live Chat | WebSocket connection limits per server; Pub/Sub broker fan-out (more servers without it splits the chat) |
| 14 | 3 AM Settlement | Background jobs: normal vs low priority on the web servers, or workers pulling from a message queue before a deadline |
| 15 | Global Launch | Distance: round trips across the ocean, CDN, a second region with a read copy, GeoDNS |
| 16 | Slow Search | DB index (full table scan), N+1 queries, query statistics |
| 17 | Order Queue | Consumer lag, poison messages and a dead-letter queue, backpressure |
| 18 | Slow Payment Provider | External dependency, timeout budget, bulkhead, circuit breaker (slow is not the same as down) |
| 19 | Microservices | Call chains, distributed tracing, per-call fallbacks, API gateway |
| 20 | Night Migration | Expand/contract schema change, feature flags, blue-green switch-back, fix forward |
| 21 | Cloud Bill | Reserved vs spot vs on-demand servers, autoscale cap, a scraper blocked by the rate limiter |
| 22 | Flying Blind | Metrics, alerts and logs (the board is hidden until you buy them), a memory leak crash loop |
| 23 | Login Attack | Credential stuffing, password hashing cost, sessions vs JWT, revoking stolen tokens |
| ∞ | Sandbox | Unlimited money, your own traffic, chaos buttons, breaker/autoscale/lite mode |

Stars: ★ serve enough users, ★★ serve almost all of them, ★★★ also finish with money to spare. Every lost user costs money (refunds, angry users), and you go bankrupt after 8 s in the red. After every incident a **postmortem** explains what broke, why, which star you missed, and what would help. **Try again** keeps your build; **Start fresh** clears it.

**v2 extras:** countdown to the spike, live coach tip in the Mission panel, synthesized sound (mute button, no audio files), crash shake and build flash (off with reduced motion), log-scale latency chart, story and crash markers on every chart, hover readouts, and a compact live strip on phones. Level 01 only shows the load balancer, servers and database; new boxes are introduced in each briefing.

## How the simulation works (real backend ideas)

- Each box is a queue. Latency follows the M/M/1 formula `W = S / (1 − ρ)`, so it explodes as a box gets close to 100% busy. Requests that wait longer than the 2 s timeout fail.
- Failed users retry (up to 4 times). Without backoff they all come back 0.5 s later, which is a retry storm. With backoff they wait 1, 2, 4, 8 s with jitter.
- The cache warms up with time constant τ = 8 s and is empty after a restart. Bots use random query strings, so they never hit it.
- The message queue accepts writes instantly and drains into the database only at its spare capacity.
- A box that stays overloaded for a few seconds crashes and reboots. The load balancer then shifts its share to the others, which can cascade.

## Verification

| Check | Result |
|---|---|
| Core tests (Node + browser `?test=1`) | 48/48 in Node, 54/54 in the browser: M/M/1 math, user conservation (new = served + lost + retrying + queued), determinism, LB split, cache warm-up, crash/reboot, backoff, bots vs cache, limiter, queue during DB outage, bankruptcy, UI probe |
| Balance | For every incident, doing nothing fails (0★) and a reference plan reaches ★★★. In 01 the one-click shortcut (upgrade the only server) is not enough |
| Layout audit | 0 clipped / off-screen / mid-word / low-contrast issues at 360, 390, 768, 1024, 1440, 1920 px, English + Korean, 7 screens each |

## v3: soft game look, Byte, term cards

- Rounded pastel look; every box is a little character whose face shows its load (sleepy, happy, sweating, panicking, knocked out). Requests fly as envelopes, bots as purple robots, users shout in speech bubbles.
- **Byte**, a headset-wearing senior engineer, talks you through the tutorial (00 First Day) and reacts during incidents. Tap Byte to fold the bubble away.
- **21 term cards** (definition · everyday analogy · what it does in this game · how real backends do it). Before Start they pop up the first time a word appears; during a live rush Byte lists them as chips instead, so the game never stops on its own. All cards collect in the **Term book**.
- 7 badges, star-stamp results, Byte's verdict in every postmortem.
- Card texts reviewed by a backend-engineer pass (M/M/1 is called a simplification; queue "served" = accepted; cache stampede, idempotency keys, HTTP 429, replication lag, LB single point of failure, connection-pool exhaustion disclosed as left out).
- Balance fixes: refunds only while planning (no sell-everything trick), retry backoff now $60.

Extra checks for v3: the tutorial was played to the end by script on desktop + phone, English + Korean (3★ + badge, 0 console errors), and an independent first-time-player playtest plus a backend review were run and their findings fixed.

## v4: level 01 difficulty curve

Level 01 used to jump from 0★ straight to 3★ (only one exact build worked; anything less crashed and went bankrupt). Now it has two waves: the menu post (~185 req/s) and, after a quiet warning, a lunch photo going around (~285 req/s). Every better fix earns one more star:

| Build | Result |
|---|---|
| Nothing | 38%, 0★ |
| Upgrade the one server, or LB + 1 server | 81–93%, 1★ |
| LB + 1 server + upgrade (scale up) | 100%, 2★ ($399) |
| LB + 2 servers (scale out), or adding the 3rd between waves | 100%, 3★ ($448–479) |

A core test now checks this 0 → 1 → 2 → 3 staircase.

## v5: more backend, more incidents

- **4 new incidents** (06–09, table above). 03 was rebalanced so stars climb one at a time.
- **New simulation pieces:**
  - CDN
  - Connection pools: per server 12/30/70, Little's law
  - Circuit breaker: closed/open/half-open
  - Lite mode: cuts server work and main-DB reads by 30% and revenue by 15%
  - Autoscaling
  - Canary deploy and rollback
  - Idempotency and duplicate charges
  - Backoff: about 1 in 5 users give up instead of retrying
- **Policies card:** the new tools for each incident are listed first, and a pulsing **Roll back** button appears next to Start when a bad version is live.
- **Teaching:**
  - 7 new term cards, 28 in total, in English and Korean.
  - Byte gives a 2-step mini-tutorial the first time you open 06–09. Add `?notut=1` to skip them.
  - The intro tutorial now has a ★★★ tip about upkeep.
  - Byte points it out in the postmortem when only money cost you the third star.
- **Board tags:** BUG, auto, DB wait, SLOW QUERY, BREAKER OPEN, LITE MODE and ROLLING BACK.
- **Phone:** the info panel is smaller (31% of the screen, main button first), long box names shrink to fit, and term-card buttons stay pinned at the bottom.
- **Badges:** 3 new ones (Clean Deploy, Elastic, On-Call Veteran).
- **Reviewed by a backend reviewer.** Fixes to the text include:
  - The breaker card no longer credits Envoy with a feature it doesn't have.
  - Constants now match the code.
  - A note that in real life you fix a missing index, not add a replica.
  - Pool limits on the database side, and `Cache-Control: private`.
  - Rollback doesn't undo schema changes, and the idempotency details are corrected.
- **Tests:**
  - Node: 48/48. These include star staircases 0→1→2→3 for 01, 03, 06, 07, 08 and 09, plus mechanic tests for the pool, breaker, CDN, canary, idempotency and autoscaling.
  - Browser: 49/49.
  - Layout audit: 0 issues at 6 widths in English and Korean, including every screen of the new incidents.

## v6: square design again, no characters

- The look is back to the v2 blueprint style: square boxes, ink lines, grid paper, mono labels, red hatching for trouble, and dots for requests (hollow violet rings for bots). Everything added after v2 (term cards, term book, badges, policies, CDN, status tags) is drawn in the same square style.
- No characters: Byte, the faces on boxes and the user speech bubbles are gone. Tutorials and new-term notices appear in a plain **guide box** ("Tutorial · 3/13"), written as short instructions.
- The game always opens in English. Add `?lang=ko` to the address to open it in Korean, or press the 한국어 button.
- All v5 features and balance are unchanged. Tests: 48/48 in Node, 54/54 in the browser, layout audit 0 issues.

## v7: review fixes (accessibility, bugs, usability)

- **Keyboard-only play:**
  - Tab to the board, pick a box with the arrow keys, press Enter to move to its main button, then press Enter again to build.
  - Enter no longer buys straight away.
  - Focus stays put when panels redraw and goes back to the board after a purchase.
- **Screen readers:**
  - The selected box is announced ("Web Server 3, empty slot, build for $80").
  - Charts, star counts and met goals (✓) have text.
  - Cards lock the page behind them (`inert`), so Tab cannot reach the game underneath.
- **Bugs fixed:**
  - Sandbox charts froze after 180 s.
  - A term card could swallow the postmortem and its badges.
  - A double-click bought two upgrades.
  - Closing the menu unpaused a paused game.
  - Corrupted saved data stopped the page from loading.
- **Usability:**
  - On phones, swiping over the board scrolls instead of selecting.
  - Term cards opened from a briefing return to it.
  - The mission bar starts just below the ★ goal of each incident.
  - Upgrading the load balancer warns that Server 1 takes all traffic while it reboots.
- **Content:** term texts match the square art (dots, rings, Users box, Policies card). The English 02 hint now says a queue accepts *writes*.
- **Tests:** Node 48/48. Browser 54/54, with 5 new regression tests for the bugs above. Layout audit: 0 issues.

## v8: sharding, stale data, zone outage

- Three new incidents (10–12), 11 new term cards (EN/KO), a short guide for each, three new badges.
- New boxes: **Shard 2** (owns half the data; must be built before Start) and **Standby DB** (promoted after 4 s when the main DB dies; the old one returns as the new standby).
- New policies: shard key, cache TTL (60 s / 5 s), fresh-read routing, request coalescing.
- Board tags: zone labels, OLD % on cache and replicas, ZONE A OFFLINE countdown, failover timer, shard key.
- Postmortem: 9 cells, adding error budget used, old answers or tries per user, and upkeep. Root causes come first and their knock-on effects (servers, pool, LB) are dropped. Advice only names tools the incident offers.
- Reviewed by a backend-engineer pass (19 findings fixed: e.g. a rebooting shard keeps its keys, coalesced waiters share the fetch's fate, stampede needs a warm cache) and a beginner playtest (25 runs: backoff removed from 10–12, shard 3★ no longer needs a mid-incident trick, guide box moved off the slot it points at).
- Each new incident climbs 0★→1★→2★→3★ with better fixes (locked by tests). Incidents 00–09 give bit-identical results to v7.
- Tests: Node 68/68, browser 74/74, layout audit 0 issues at 6 widths × EN/KO.

## v9: free release + expansion

- **Daily Incident:** one generated incident per day, the same for everyone (seeded by the date). Threats are mixed from waves, write rushes, bots, static files, cold cache, slow queries, bad deploys and zone outages. Your best result and streak are saved, and a share line (`Backend Tycoon Daily #12 · ★★☆ · …`) can be copied.
- **On-call:** endless shifts that get harder. Your boxes, policies and money carry over; between shifts you pick 1 of 3 perks (cash, cheaper upkeep, premium users, a free server, a free policy, a warmer cache). Best shift is saved.
- **Challenges:** rule changes on old incidents (half budget, 30% more traffic, no cache). Each is offered only where the usual build fails and another build is proven to clear it at ★★.
- **Incidents 13–15** (table above), 6 new term cards (WebSocket, Pub/Sub, background jobs, priority, region, GeoDNS), a two-step guide for each, and 3 new badges. Each climbs 0★→1★→2★→3★ with better fixes (locked by tests).
- Modes unlock after ★ on 05 (or with `?all=1`). Useful URL options: `?day=N` (a given daily), `?seed=N` (a given on-call run).
- Incidents 00–12 give bit-identical results to v8.
- Reviewed by a backend-engineer pass (9 logic bugs fixed, e.g. carried on-call hardware was refundable, a job kept running with the database down; facts corrected: real Seoul–US round trip, anycast is not DNS) and a playtest (incident 14 no longer rewards one extra server; late settlement is reported consistently; ★★★ reachable on outage dailies; on-call upkeep grows with each shift).
- Tests: Node 114/114, browser 120/120, layout audit 0 issues at 6 widths × EN/KO.

## v10: incidents 16–23, seasons, replay, share links

- **8 new incidents** (16–23, table above) with 26 new term cards, a short guide for each, and new badges. Each climbs 0★→1★→2★→3★ with better fixes, locked by tests. Some star rules are extra (orders late, data leaked, money spent, leak not fixed) and the Mission panel lists them.
- **Seasons:** the incident list is grouped into seasons, with a one-line bridge in each briefing ("the site is big enough to attract attackers").
- **On-call perks:** late shifts offer stronger perks (server capacity, database tuning).
- **Replay:** after an incident, **Watch replay** runs the same incident again at 4× with your moves at the same moments (the simulation is deterministic).
- **Share a sandbox:** **Copy share link** in the sandbox puts your boxes, policies and traffic settings in the URL (`?sb=…`). The link is checked on load: unknown parts are dropped and numbers clamped.
- **Daily leaderboard (switched off):** the code is in, but it needs a database. See *Turning on the leaderboard* below.
- Reviewed by a backend-engineer pass (e.g. new servers no longer inherit an old memory leak, a restart frees memory, spot reclaims fail queued requests, password hashing costs server CPU only, the login defence is bot detection + breached-password checks rather than a per-account limit, the migration is a column type change so a rollback really is impossible) and a playtest (19 now slows down gradually so you can react with tracing; 18's guide says honestly that a timeout or breaker fails every checkout; 21 teaches blocking the scraper; 22's ★★ needs the leak fixed; the timeline shows the new events).
- Incidents 00–15 give the same results as v9.
- Tests: Node 155/155, browser 161/161, layout audit 0 issues at 6 widths × EN/KO.

### Turning on the leaderboard

1. Create a Supabase project and run:
   ```sql
   create table daily_scores (
     id bigint generated always as identity primary key,
     day int not null check (day between 1 and 100000),
     name text not null check (char_length(name) between 1 and 16),
     stars int not null check (stars between 0 and 3),
     served real not null check (served between 0 and 1),
     money int not null check (money between -100000 and 100000),
     created_at timestamptz default now(),
     unique (day, name)
   );
   alter table daily_scores enable row level security;
   create policy "read" on daily_scores for select using (true);
   create policy "insert" on daily_scores for insert with check (true);
   ```
2. In `index.html` set `const LB = { url:'https://<project>.supabase.co', key:'<publishable key>' };`.

Scores come from the player's browser, so anyone can post a fake one. The checks above only keep values in range. For a public board, add rate limits (for example an Edge Function in front of the table) and be ready to delete rows.

## Files

- `index.html`: the whole game (`<script id="core">` = simulation with no DOM, `<script id="ui">` = interface)
- `screenshots/`: images used here

---

# 백엔드 타이쿤 (한국어)

서버를 살려 두는 브라우저 게임입니다. 백엔드 개발자는 당신 한 명뿐이고, 트래픽 폭증이 몰려옵니다. 로드 밸런서, 웹 서버, 캐시, 메시지 큐, 레이트 리미터, 읽기 복제본을 지어서 버텨야 합니다. 요청은 점이 되어 도면 위를 흐르고, 과부하가 걸린 상자는 느려지다가 다운됩니다. 모든 장비는 초마다 돈이 듭니다.

HTML 파일 하나, 라이브러리 없음, 설치 없음. 영어와 한국어를 언제든 바꿀 수 있습니다.

## 실행

- GitHub에서 **Code → Download ZIP**으로 받아 압축을 풀고 `index.html`을 더블클릭하거나, 이 폴더에서 `python -m http.server 8000` 실행 후 <http://localhost:8000/> 접속
- 테스트: <http://localhost:8000/?test=1> (탭 제목이 `Tests 161/161`이 되면 통과)
- `?lang=ko` 한국어로 시작, `?all=1` 모든 사건 열기

## 사건

**▶ 브라우저에서 바로 플레이: <https://kraewon7422.github.io/backend-tycoon/?lang=ko>**

00 첫 출근(튜토리얼) · 01 급식 메뉴 공개 · 02 수강신청 09:00:00 · 03 콘서트 티켓팅 · 04 갑자기 떡상 · 05 자정의 디도스 · 06 성적 발표날(CDN) · 07 느린 쿼리(커넥션 풀, 서킷 브레이커, 기능 축소) · 08 금요일 오후 5시 배포(카나리, 롤백) · 09 축제 굿즈 판매(오토스케일링, 멱등성 키) · 10 수강 정정 마감(샤딩, 샤드 키) · 11 성적 정정(복제 지연, TTL, 스탬피드, 요청 합치기) · 12 데이터센터 정전(가용 영역, 대기 DB, 페일오버, 오류 예산) · 13 콘서트 실시간 채팅(웹소켓, Pub/Sub) · 14 새벽 3시 정산(백그라운드 작업, 워커, 우선순위) · 15 글로벌 출시(리전, GeoDNS, CDN) · 16 느린 검색(인덱스, N+1) · 17 주문 대기열(컨슈머 랙, DLQ, 백프레셔) · 18 느린 결제사(타임아웃, 벌크헤드, 브레이커) · 19 마이크로서비스(분산 추적, 대체 경로, API 게이트웨이) · 20 새벽 마이그레이션(확장/축소, 기능 플래그, 블루-그린) · 21 클라우드 요금(예약·스팟 서버, 오토스케일 한도) · 22 눈 감고 운영(지표, 알림, 로그, 메모리 누수) · 23 로그인 공격(크리덴셜 스터핑, 세션과 JWT, 토큰 폐기) · ∞ 샌드박스

**v10 추가:** 시즌 구성, 사건이 끝난 뒤 **다시 보기**(4배속, 같은 순간에 같은 행동), 샌드박스 **공유 링크**(`?sb=…`), 일일 사건 **순위표** 코드(데이터베이스를 연결해야 켜집니다. 위 영어 설명 *Turning on the leaderboard* 참고)

**모드:** 매일 바뀌는 **일일 사건**(모두 같은 사건, 결과 공유 문구, 연속 기록), 끝없이 이어지는 **당직 근무**(교대 사이 보너스 3개 중 1개 선택), 예전 사건에 규칙을 바꾼 **도전 과제**(예산 절반, 트래픽 30% 증가, 캐시 금지)

놓친 사용자마다 돈이 깎이고, 8초 넘게 적자면 파산합니다. 사건이 끝나면 **사후 분석** 보고서가 무엇이 왜 무너졌는지, 무엇을 하면 좋을지 알려 줍니다. 지연 시간은 M/M/1 대기열 공식 `W = S/(1−ρ)`을 따르고, 재시도 폭풍과 백오프, 캐시 예열, 행 잠금 경합, 봇의 캐시 우회까지 실제 백엔드 개념으로 움직입니다.
