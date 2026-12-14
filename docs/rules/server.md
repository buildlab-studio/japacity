# The server: the authority, its log, its limits and its tools

> Rests on `engine.md` (engine:same-inputs-same-result, engine:stale-commands-rejected, engine:view-holds-no-hidden-field, engine:seed-never-leaves-authority, engine:state-is-plain-data, engine:content-checked-before-play, engine:browser-authority-for-dev-only, engine:numbers-read-from-content), wallet:ledger-report-raises-alarms (the ledger report), `../design/04-where-things-live.md` (sections 3, 5 and 7 bind). The platform's limits are linked under Sources. The stack is in `../decisions/0006-the-online-stack.md`.
> Kinds: none of its own. The code lives in `apps/server`, `packages/store` and `packages/db`; `packages/sim` holds two pure functions for it (see Contract).

The server is the only authority for the public game (engine:browser-authority-for-dev-only). It holds each character's seed and commands, runs the same `step` the client was built against, and answers with a view. It keeps a log it can replay, so one wrong account can be found and mended on its own. Nothing a player does with the client can make a number the server did not make.

Paths such as `security/headers.ts` and `routes/cache.ts` are under `apps/server/src`.

## Rules: every command through the server

**server:commands-only-through-route** A command for a character reaches `step` only through the server's command route (`POST /api/command`). The server stamps it with the current tick (clock:server-owns-the-clock) and the sender `player`. It never accepts a state, a world, a seed, a tick or a result from the client.

**server:one-command-one-transaction** One command is one database transaction, in this order:

1. lock the character's row;
2. reject with `stale` unless `basedOn` equals the stored version (engine:stale-commands-rejected);
3. load the latest snapshot and replay the commands logged after it;
4. check the hash (server:log-rows-hash-state);
5. grant earned turns (clock:earned-turns-granted-first);
6. `step`;
7. append one log row per accepted command;
8. raise the stored version;
9. write a snapshot when server:snapshots-bound-replay says so;
10. record the ledger mark when the day has turned (server:daily-money-report);
11. commit.

The nudge is sent after the commit, never inside it (decision 0006).

**Inside the transaction** every read goes through its client. The handle's lock is never re-entered, since a command that re-entered it would wait on its own lock for ever. The work reads and writes only through the stores the transaction hands it (`TxStores`, bound to its own client: the world rows of the replay, the tickets of a purchase, the audit copy of a rollback), and a refused write rolls back what the work wrote through them.

**One database client per request** at most (decision 0006). It is opened when a store or the auth library sends its first statement, and closed in `waitUntil` once the reply and its background work have settled. A request that reads nothing from the database opens none: `/api/health`, a refusal before the session is read, the socket's upgrade until it asks for the character, and staging's files. A command opens exactly one, which the session, the stores and the transaction share. The switch and counter stores kept by the isolate open their own client per call, as server:four-off-switches and analytics:server-checks-every-batch say.

**server:log-rows-hash-state** Each log row holds the command, its tick, its sender, the version after it, and `hashState` of the state after it. Every load replays from the snapshot and compares the result's hash with the last row's. On a mismatch that account alone is refused with `diverged` and queued for the rollback tool (server:rollback-check-finds-divergence); every other account carries on.

**server:snapshots-bound-replay** A snapshot of the full state is written when a segment begins and whenever the version reaches a multiple of `server.snapshotEvery`, so a load never replays more than that many commands.

- A load with nothing logged after its snapshot checks the snapshot itself. A segment's first snapshot must hash as the segment's base, where the segment starts from one; any other snapshot must hash as the log row at its version. One that does not, or has no such row, is refused `diverged`, as a replay that differs is (server:log-rows-hash-state).
- A new life's first snapshot, before any command, is the only state its creation wrote. It has nothing to be checked against and stands as written.

**server:rejections-write-nothing** A rejected command writes nothing, logs nothing and raises nothing, as engine:only-events-change-state asks of the simulation. The server counts rejections by code, for the admin page only.

**server:authority-commands-same-path** An authority command (any of `AUTHORITY_COMMANDS`, server:apologies-never-currency) goes through the same transaction as a player's, with the sender `authority`, and is logged the same way. An authority command for a character whose row is locked waits for the lock.

**server:paired-rows-locked-in-order** A change that touches two characters locks both rows in ascending id order before reading either (`../design/04-where-things-live.md` section 7). The store interface supports this, so pairs need no locking of their own.

## Rules: the rollback tool

**server:rollback-check-finds-divergence** `pnpm rollback check <character>` replays that character from the base of its first segment, against the stored world rows (clock:command-uses-stamped-tick) and the content each segment names. It reports the first logged version whose hash differs, or that none does. It only reads, and locks no other account.

**server:rollback-apply-one-account** `pnpm rollback apply <character>` corrects that character's account only.

- Under the character's row lock it replays as the check does.
- A command the log says was accepted and that is now rejected is dropped and listed.
- The replayed state becomes the base of a new segment at the next version.
- The old segment's rows are kept in the audit table.
- The client's next command is `stale`, and the client refetches.

**server:no-mass-rollback** There is no command that freezes, rolls back or corrects more than one account. A fault that touches many accounts is mended by running the tool once per account, each in its own transaction, while every other account plays on. The one exception is `pnpm snapshot:all` (server:snapshot-before-deploy), which walks every character a page at a time and gives each its own transaction; the admin-source test names it.

## Rules: money

**server:daily-money-report** The money report runs once a day, at 00:00 UTC.

- A job takes every account that logged a command that day, subtracts the ledger totals stored at its last mark from its totals now, adds the difference to the day's totals by reason and currency, and stores the new mark.
- The day's report lists money created and destroyed by reason, by currency and by day, leaving out the transfers `convert`, `move` and `remit`, as `ledgerReport` does.
- Adding the day's totals and moving the mark happen in one transaction through the ledger store, both at the job and after a day's first commit, with the mark read again inside it (as decision 0006 hands a transaction its stores). A failure between the two writes keeps neither, and a rerun adds the day once.
- The admin page's Money tab asks for yesterday's report, or a UTC day typed as `2026-10-07`. A typed day that is not a day of the calendar (`2026-02-30`, `2026-04-31`, `2026-13-01`) cannot be sent.

**server:ledger-alarm-lists-suspects** The same job runs `ledgerReport` (wallet:ledger-report-raises-alarms) on each of those accounts and lists every account it names as a suspect, with the reason, currency, total and ceiling, as an alarm.

- A draw whose `win` payments exceed its prize fund raises a world alarm (lottery:money-report-checks-draws).
- A load whose replay hash differs from the stored one raises an alarm for that life (server:log-rows-hash-state).
- The alarms are read by the checks of admin:checks-have-three-states, which the admin page's Health section shows with a state, a history and a mail on each change (admin:check-change-sends-email).
- An alarm takes no action by itself. A person looks, uses server:rollback-apply-one-account on that account if it is wrong, and marks the check handled (admin:check-handled-with-reason).

**Who may open the admin page.** Only the accounts in the deployment's Worker secret `ADMIN_ACCOUNTS` (comma-separated account ids, each trimmed). Unset or empty, it is open to nobody.

- It is set once per environment with `wrangler secret put ADMIN_ACCOUNTS` (`--env staging` for staging), and named neither in `wrangler.jsonc` nor on a deploy's command line. So no account id is written in a committed file or shown as a plain variable, a deploy keeps it as set, and a fork starts with no admin.
- It is a secret, not a variable, because a variable shows its value in the dashboard, and a variable and a secret may not share a name.

**Admin reads never slow the game.** Every admin read (a GET under `/api/admin/`: the money report, the alarms, the rollback check, the analytics and the numbers, the moderation, adverts and switches pages) runs each store call as a transaction of its own that begins with `SET LOCAL statement_timeout` (5 seconds), so no statement of a heavy report runs longer.

- `SET LOCAL` is the form that is safe through Hyperdrive. Hyperdrive pools in transaction mode, holds one connection for a transaction to its end, and resets a connection before another client takes it, so the setting ends with its transaction and never reaches a player's statement. A session `SET` would last one statement or leak.
- A read stopped by the timeout (SQLSTATE 57014) is answered to the admin as a refusal, 503 with `not-possible` and words that say why, not as the server's failure. On a game route the same code stays the `unavailable` of server:no-platform-error-page.
- The admin's writes are single rows and run without that timeout.

**server:apologies-never-currency** Never give currency as an apology. When players are owed for an outage or a fault, the server gives turns through `turns/grant` or a cosmetic item, never money of any currency.

- The authority commands are the closed list `AUTHORITY_COMMANDS` (`packages/sim/src/engine/step.ts`, decision 0005):
  - `turns/grant`, `lottery/pay`, `wallet/top-up`;
  - the people commands of `person.md`: `people/link`, `people/facts`, `people/moments`, `people/proposal`, `people/agreed`, `people/ended`, `people/declined`, `people/withdrawn`, `people/gossip`, `people/stand-in`, `people/family-request`;
  - the interview's `interview/open` and `interview/scored`;
  - `home/host` (the host learns of a guest; it raises the host's own upkeep and credits nothing).
- Only `lottery/pay` and `wallet/top-up` credit money. `lottery/pay` pays only from a draw's prize fund. `wallet/top-up` credits only naira bought with real money, marked (wallet:top-ups-are-marked); no server route sends it.
- A test lists every command the simulation accepts from the authority and proves no other one credits a pocket.

**server:overlays-never-multiply-prices** Never fix prices by multiplying them. An overlay names each value it changes; it has no factor field. `checkOverlay(base, overlay)` refuses an overlay that raises any cost or fee a new character can meet: the entries whose requirements hold for some scenario's starting state, judged with `check` on that state. Drains go on what only established characters buy, and new players are left alone.

## Rules: secrets and public defaults

**server:secrets-stay-on-server** These stay on the server and never reach a reply, a socket, a log line the client can read, or the client bundle:

- every character seed and the world seed;
- the stream draw counts;
- the director's book;
- any world tick after the current one;
- a result not yet announced to the player (whether an offer is a fraud, a decision not yet due, a draw's secret before it is revealed);
- the overlay's values;
- the alarm ceilings.

A reply carries only the view, the report lines, the current world and the clock.

**server:hidden-values-made-once** Hidden values are made once, and none is ever made again from the request:

- a character's seed is 128 bits from `crypto.getRandomValues`, made when the character is created;
- the world seed is made the same way once, at the first deploy, and kept as a secret of the deployment;
- an overlay is applied once when the server starts (`applyOverlay`), and the result is kept for the life of the isolate.

**server:build-scanned-for-secrets** A test builds the production client with a test overlay holding sentinel values, a test world seed and a test character seed, then scans every file of the build output and fails if any of the three appears. It also fails if the bundle contains any module of `apps/server`, `packages/store` or `packages/db`.

**server:public-defaults-run-the-game** The public defaults alone run the whole game and pass every test (engine:numbers-read-from-content). A private overlay may change the live numbers; it never changes a rule.

**server:client-never-predicts** The client does not predict results: it shows the command as sent until the reply arrives. The client holds a view, not a state, and almost every turn draws on a hidden stream, so a prediction would be wrong too often to be worth the code. The round trip from Lagos to London is about 100 ms each way.

## Rules: content versions and old saves

**server:save-is-list-of-segments** A save is a list of segments. Each segment names its content version and overlay version, and starts from either the scenario and seed (the first segment) or a base state (each later one); its commands follow. Replay runs each segment under the content it names.

**server:newer-content-upgrades-state** When a character is loaded under content newer than its last segment's, the server, in one transaction:

1. replays the segment under its own content;
2. applies `upgradeState(state, from, to)`;
3. checks the result with every kind's invariants and `checkContent`;
4. opens a new segment with that state as its base.

**server:upgrade-state-is-pure** `upgradeState` is pure. It renames ids through the content's rename table, builds any slice the state lacks with that kind's `initial` (decision 0001, point 3), and raises `schema` where the shape changed.

- `grownTo4` in `upgradeStateWith` raises a state of schema 3 or below to 4. It fills the fields that grew inside a slice (the month's `turn.spent`, `offer.rolled` and `offer.rolledMonth`, the body's `quality.belly` and `quality.energy`) with their kind's starting values and keeps every value the state holds. A state with no `things` slice gets it built by its kind's `initial` (home:things-a-life-owns). The invariants are not loosened.
- A test upgrades the end state of every golden life from an older content (a stand-in with older ids) to the current one and checks the invariants.
- A test upgrades every golden life from the schema 3 shape, under a stand-in older content, to the current one.

**server:older-contents-bundled** The server bundles the current content and every older content version a life may still name.

- **Where they are.** The older versions are `olderContents`, beside `version` in `packages/content/src/index.ts`, each kept exactly as it shipped. Content version 1 is the first, and the list holds every version below the current one, each frozen as it shipped (server:older-content-frozen). When only the simulation's code changed, a frozen version is the current data under the old version's name (server:content-version-sealed says when a version is raised).
- **How the server finds them.** `withContentBefore` (`authority/overlay.ts`) adds them to the worker's `Contents.older`, and under an overlay adds each a second time with the overlay applied when it fits. So a segment saved under one is found and upgraded on its first load (server:newer-content-upgrades-state). The lookups in the dials and the money job read the same list.
- **A version not bundled.** A segment that names one cannot be loaded, and nothing is written. Its life is refused 409 `no-content`, never a server error, and is listed for the rollback tool with an alarm, as a diverged life is, while every other life carries on. The snapshot tool lists its character as failed (server:snapshot-before-deploy).
- **When a character is carried forward.** A character still on an older content is carried to the current one when it is next loaded, in that load's transaction: a command, the view's fetch, a pair's invite, or the snapshot tool when it opens a new segment for it (server:snapshot-before-deploy). The upgrade is written only when that transaction writes; a rejected command writes neither (server:rejections-write-nothing). Nothing upgrades a character that is not loaded.
- **Removing an older version.** It can leave the list only when no character's segment in force names it, since a segment under a content the server does not bundle cannot be loaded.
- **Divergence first.** A life whose commands since its last snapshot replay differently under the current simulation is refused as diverged before the upgrade runs (server:log-rows-hash-state). At a staging deploy such lives start again.
- **The test.** `apps/server/src/authority/carry.test.ts` plays typical lives through the server's own routes under each version in `olderContents` and under a stand-in older version, then loads and plays each under the current content: none diverges or is rejected, the upgrade is written once, and the carried state passes the invariants.
- **Rolling back a deploy.** Only to a commit that bundles every content version a life's segment names, since a life carried to a newer version cannot be loaded by code that does not bundle it.

**server:overlay-change-opens-segment** An overlay change counts as a content change here: a segment records the overlay it ran under (engine:state-is-plain-data), and a new overlay opens a new segment at the character's next load.

**server:content-version-sealed** The content version moves with what a replay depends on.

- A content version is a whole number from 1, written as a string (`version` in `packages/content/src/index.ts`).
- `packages/content/src/seal.json` holds the version and a fingerprint. The fingerprint is SHA-256 over:
  - the content object serialized with its keys in the order the content has them, its version aside. The simulation meets a table's entries in that order, so a reorder alone moves the fingerprint;
  - every file of the simulation's source (`packages/sim/src`, without its tests, its test helpers, and the `simulated-play`, `testing` and `goldens` folders), each printed by the TypeScript printer with comments removed and kept as its tokens.
- A comment, a change of layout or a test leaves the fingerprint as it was. A changed number in content, a changed line of the simulation's code, or a file added to it moves it.
- `pnpm check:version` (`tools/check/version.ts`, a step of `pnpm check` and of the `check` workflow) fails when the fingerprint moved and the version did not, and says what to do: set the change aside (`git stash`), run `pnpm content:freeze`, which writes the sealed version's content to `packages/content/src/older/<version>` and lists it in `olderContents` (server:older-content-frozen), bring the change back (`git stash pop`), raise the version by one and run `pnpm content:seal`. Every lower version is frozen and listed, whether or not lives exist under it. It also fails while the seal names a version other than the content's.
- `pnpm content:seal` writes the seal, and refuses a changed fingerprint under the version already sealed.
- A version that is not a whole number from 1, or is below the sealed one, is refused by both.

**server:older-content-frozen** `pnpm content:freeze` keeps the shipped content before a version is raised.

- It writes the sealed version's content, exactly as the server bundles it, to `packages/content/src/older/<version>`, with the fingerprint of that content alone, and lists it in `olderContents`.
- It refuses while the content's fingerprint differs from the seal (only what shipped is frozen), and when that version is already frozen.
- Every version below the current one is frozen and listed, whether or not lives were found under it, since no check can see the databases.
- `pnpm check:version` fails when a version below the current one is not frozen or not listed, when a frozen version's content no longer matches its fingerprint (nobody edits a frozen version), and when a frozen version is at or above the current one.
- A frozen version reaches the server's bundle and never the client's first visit (engine:first-download-has-budget).

## Rules: rate limits

**server:per-account-rate-limits** Each account may send at most `limits.commandsPer10s` commands in 10 seconds and `limits.commandsPer60s` in 60 seconds, and fetch the view at most `limits.readsPer60s` times in 60 seconds.

- **Over a limit**, the request is answered `429` with the code `rate-limited` and a `retryAfter` in seconds. The command is not stepped and nothing is logged.
- **What else counts.** The command limits also count the account's change and deletion, the age screen's answer, feedback and an appeal. The read limit also counts reading the account and the age screen, a place's people, opening the presence socket, and the standing.
- **Guest creation.** The anonymous sign-in counts as a command for this rule, and is refused `too-many` by account:guest-floods-are-capped before it.
- **The client keeps under the command limit on its own.** Every request on it leaves the remote authority at most eight in any ten seconds, two under `limits.commandsPer10s`, and the next waits for room rather than be refused.
- **The client asks the read limit nothing it already holds.**
  - The hour's advert slots are read once for a region and kept for the page's life until the reply's `until`, shared by the phone's tile and the place boards however often they come and go.
  - Each advert picture is held once drawn.
  - The account's region is read once, and the account the screens show stands until it is read again with an answer.
  - A read refused over the limit, or out of reach, keeps the last good answer on screen and is asked again after its `retryAfter`. A refusal never shows an error or an empty slot where a good answer stood, and never stands for another region.
  - Switching the adverts off clears the slots (server:four-off-switches).
- **The prologue's preset** is not sent step by step. Begin sends it as one request to `POST /api/prologue/preset` (server:server-plays-prologue-preset, decision 0008), which counts once against the limit.

**server:anonymous-limit-by-address** A request with no session is limited by address: `limits.anonPer60s` in 60 seconds, keyed on the `cf-connecting-ip` header. Every limit the server keeps by address (this one, the lights, the content policy reports, the counters and the account routes' own) keys an IPv4 address whole and an IPv6 address by its first 64 bits, since one phone or home holds a whole /64 and could step round a limit keyed on the full address.

**server:noisy-socket-closed** A socket that sends more than `limits.socketPer10s` messages in 10 seconds is closed with code 1008, and may reconnect after the wait in clock:sockets-reconnect-with-backoff. A ping answered by the automatic reply (clock:client-sends-only-pings) never wakes the place's object and is not counted; every other message is.

**server:limits-are-approximate** The limits use Cloudflare's rate-limit binding, which counts per location and is eventually consistent. That is enough for abuse control. The limits are not an accounting system, and nothing in the game depends on a count being exact.

**server:spending-alerts** The bill has no cap, so the deployment carries spending alerts: a warning at $50 and $200 in a month, levels the operator may change.

## Rules: dials, switches and one shared world

While players are few, these rules keep a small crowd together and let it be steered without a deploy. The rules are public; the numbers are the operator's to set.

**server:private-settings-and-dials** The private settings are the private overlay (server:public-defaults-run-the-game) plus the switch row of server:four-off-switches, both server-only (server:secrets-stay-on-server).

- Two dials live in the switch row's `dials` (`Dials` in `packages/store/src/switches.ts`), set from the admin page through `POST /api/admin/dials`: the target headcount of each place (city:residents-fill-to-target) and how readily a computer partner is offered (person:computer-partner-offer-dial). A dial left unset (null) falls back to the content: each entry's `crowd.target` and `tuning.people.computerAfterMonths`.
- The lottery's odds (lottery:odds-fixed-at-draw-open) are read from the content's `tuning.lottery.odds`, which the private overlay may change (`lotteryOdds` in `apps/server/src/switches/dials.ts`).
- The public content holds working values for all three, and the public defaults run the whole game.

**server:four-off-switches** Four off switches live in one switch row in the database: `signups`, `lottery`, `adverts` and `partnerPlay`, each on by default. The server reads the row on each request, cached for at most `switches.cacheMs`, so a switch takes effect without a deploy. Every change is written to the admin log (moderation:admin-actions-logged-append-only) with who and why. The same row also holds the board switches of city:boards-switch-when-and-who.

Off, each does only this:

- `signups`: creating an account is refused with `switched-off`, and the visitor sees the screen of server:signups-off-shows-full. Accounts that exist sign in and play as usual.
- `lottery`: `lottery/buy` is refused with `switched-off` before it reaches `step`, and the lottery screen says sales are paused. A draw already on sale still closes, draws and pays what was sold.
- `adverts`: no campaign is served (advert:campaign-chosen-without-player-data), and no slot renders an advert.
- `partnerPlay`: invite cards cannot be made or opened, and no new pair record is made between players. Pairs that exist carry on, and computer characters fill every slot as `person.md` allows.

**server:signups-off-shows-full** While `signups` is off, a new visitor sees one screen: the text key `server.full` ("Japacity is full right now. Try again shortly."), with no sign-in form and a button that checks again after `switches.retryMs`. A signed-in player never sees it.

**server:one-shared-world** There is one copy of each place and one lottery for everyone: no copy of the world per country, no modes, no separate servers by country. The only split is the numbered rooms of clock:busy-place-splits-rooms, which open only when a place passes its socket cap. A small crowd split in two looks empty twice.

## Rules: headers, origin and size checks

**server:security-headers-on-replies** Every reply carries the security headers (`security/headers.ts`):

- a content policy;
- nosniff;
- no framing;
- no referrer;
- `Strict-Transport-Security` of two years with `includeSubDomains` and without `preload` (`max-age=63072000; includeSubDomains`), so a browser that has reached the game once reaches it and its subdomains only over https;
- `no-store`, unless the route sets its own caching.

The socket upgrade is left alone.

**server:same-origin-writes-only** A write under `/api/` is refused 403 unless its origin is SITE_URL's. A cross-site fetch with no origin is refused too. `/api/auth/` is the auth library's to check.

**server:body-size-limits** A body over 64 KiB is refused 413. Admin routes allow 1 MiB. `/api/counters` still answers 204.

**server:command-size-limit** A command over 4 KiB of JSON is refused before it is read.

## Rules: production, staging and the local stack

**server:production-and-staging** Two deployments run from `apps/server/wrangler.jsonc`:

- production: `japacity-server` at `japacity.app`;
- staging: `japacity-server-staging` at `staging.japacity.app` (`--env staging`).

Each has its own Worker, database, secrets and passkeys. Neither has a workers.dev address or preview URLs, and staging's block says so itself.

**Deploying.**

- Staging deploys through `.github/workflows/deploy-staging.yml` after a green run of the `check` workflow on a push to `main`, deploying the commit that run passed.
- Production deploys through `.github/workflows/deploy-production.yml` from a `v*` tag, or when started by hand from `main`, after the maintainer approves the run in the `production` environment. It deploys only the commit staging serves: the job stops first unless the commit is an ancestor of `origin/main` and equals the commit in staging's `japacity-build` meta, read at the environment's `STAGING_URL` through staging's Access service token.
- Each deploy ends by checking that the root answers 200, `/api/health` answers ok, and the page's meta carries the commit deployed. It asks up to six times, five seconds apart (staging's through the Access service token), and fails when they never all hold.
- A deploy by hand from a checkout, in the same order and with the same checks (`apps/server/README.md`), is the fallback.

**The tick cron.** Each deployment sets `TICK_CRON`, its tick cron, and lists it as its first cron (clock:cron-stores-missing-ticks). The jobs that run on the five-minute cron run on that cron instead, and the daily jobs stay at 00:00 UTC.

- While no one plays, both tick on the hour, so each database sleeps between runs and stays within the database's free plan (decision 0041).
- When play starts, production goes back to the five-minute cron, on the paid database plan; staging stays on the hour.

**What staging does differently.** Staging sets `NOINDEX`, which production never has.

- `NOINDEX` keeps staging out of search engines. There the Worker runs first for every path and serves the client's files itself through its `ASSETS` binding; every reply carries `X-Robots-Tag: noindex, nofollow, noarchive, nosnippet`; `/robots.txt` disallows every crawler from the whole site; and a page or a file never opens a database client.
- Production lets the platform serve its files first and sends no such header.
- Both send the same files, compressed by the edge.

**The local stack** is a third way to run it, on one machine with no paid service. It deploys nothing.

- `pnpm dev:full` starts Postgres 18 and Mailpit in Docker Compose, applies the migrations, builds the client with Vite (watching), and runs `wrangler dev` on the top-level config, with no `--env`. It serves that build and `/api` on one https origin, `https://localhost:8787`, as one Worker serves a deployment.
- Its values come from `.env.example` and the git-ignored `.env.local`, are checked to be on this machine, and reach wrangler only on its command line and in a git-ignored file, never in `wrangler.jsonc`.
- Hyperdrive's two bindings get the local string. The bot check uses Cloudflare's always-pass test keys, whose passes account:bot-check-on-guest-creation accepts on a local SITE_URL only. The mail goes to Mailpit (account:sign-in-routes-rate-limited). The five-minute cron is run by the command through wrangler's local explorer, since wrangler runs no cron locally.
- `pnpm test:browser:real` plays the game against it in a browser. Neither is part of `pnpm check`.

**The shell is never stale.** The client's `_headers` serves:

- `/`, `/index.html` and every other path with `Cache-Control: no-cache` (kept, but always asked about again);
- the content-hashed files under `/assets/` with `public, max-age=31536000, immutable`;
- `/assets/manifest.json`, the one fixed name there, with `no-cache` again.

On staging, the Worker's `ASSETS` binding carries these headers (checked with a local `wrangler dev --env staging`).

**No fallback page.** Neither deployment has one (`not_found_handling: "none"`).

- Production names only `/api/*` for the Worker to run first. The platform serves every file that exists from the location nearest the player, a navigation to `/api/*` (a sign-in callback) still reaches the Worker, and otherwise only a request that matches no file reaches it.
- There, as on staging, a missing file under `/assets/` is answered `404` with `no-store` and the security headers, never the page under a year's caching. Any other address gets the page (`security/files.ts`).
- The notice's service worker keeps no cache and answers no fetch.

**The build stamp.** Every build puts its commit in `index.html` (`<meta name="japacity-build">`, marked `+changes` when the tree had uncommitted changes), and the page says it once in the console.

**Logs.** Both environments keep Workers Logs, traces and Issues through the top-level `observability` block of server:shared-observability-block. Staging has no block of its own and inherits it, as wrangler's environments inherit `observability`, so a tester's failure can be read from the server's side.

**Automated browsers against staging** get as far as Begin and no further: the managed bot check refuses them (account:bot-check-on-guest-creation). So the real tests stop there and skip the life's later tests, and the play driver ends its run there; none of this is a failure. The whole life is played automatically on the local stack, where the test key passes, and on staging by a person.

**server:unknown-address-becomes-root** Every address that is not one of the client's files opens the game (the Worker answers it with the page through its `ASSETS` binding, server:production-and-staging), except a missing file under `/assets/`, which gets a 404.

- The game knows `/`, `/admin` for an account the admin view opens or asks a passkey of (moderation:admin-view-for-admin-list), and the invite address (pair:invite-link-single-use), which keeps its own page and is replaced when it closes.
- Once the game has settled, any other address, including `/admin` for anyone else, is replaced by `/` in the address bar with `history.replaceState`, keeping its query and fragment, with no reload. So no player plays under an address the game does not know.

## Rules: the server's cache and placement

**server:public-replies-cached** The public replies that are the same for everyone are kept in the server's cache, Cloudflare's Cache API (`caches.default`), and read from it before the database (`routes/cache.ts`).

- **Where it is.** That cache is local to the data centre where the Worker runs, London with placement (server:worker-placed-near-database). A hit saves the database query, not the player's trip to the server. The cache is not copied to other data centres, so the database is read once per key in each location the Worker runs in.
- **What is kept, and for how long:**
  - the world (`GET /api/world`), keyed by the tick and kept until the next tick (clock:world-fetch-is-jittered);
  - a draw's page (`GET /api/draw/:n`), keyed by the draw's number and kept 60 seconds while it is not drawn and a day once it is (lottery:fingerprint-commits-secret, lottery:ticket-list-frozen-anonymously, lottery:result-published-in-tick-row);
  - the advert slots (`GET /api/adverts`), keyed by the region the server settles on and the hour, and an approved advert image, keyed by its creative, its version and the hour (advert:campaign-chosen-without-player-data). The browser keeps each until the hour ends; the server's cache keeps each for at most five minutes (300 seconds, or until the hour ends if that is sooner);
  - the two lights (`GET /api/lights`, account:two-lights-and-wink-lines), keyed by the hour and kept, in the cache and by the browser alike, until the hour ends.
- **Keys.** A key is a URL of the game's own origin under `/api/cache/`, with a shape number raised whenever a kept reply changes shape, since the cache outlives a deploy. Nothing of the request's path, query, cookies, headers or account enters it.
- **Order.** The rate limit is counted first (server:per-account-rate-limits), and the `adverts` switch is read before the cache (server:four-off-switches), so a refusal or a closed switch never reaches it.
- **What is never kept.** A missing draw or image is never kept, and nothing kept carries a cookie.
- **Freshness.** A kept reply carries the moment it stops being fresh for the browser and the moment the server's cache lets it go. Asked for at or after the sooner of the two, it is made again. A hit is sent with `public, max-age` of the browser's seconds left, so no browser is told to keep a reply longer than the first reply said.
- **A cache that fails or is missing** is a miss: the reply is made from the database. It is missing in Node and in the browser tests. The Cache API is not available to a Worker behind Cloudflare Access, which covers staging, so there every public read goes to the database.
- **Adverts.** The advert replies stay in the server's cache at most five minutes (advert:reported-advert-pulled-at-once), so a pulled campaign leaves new visitors' screens within five minutes, and the `adverts` switch stops every advert within its own cache of 30 seconds.
- **Clearing early.** A kept reply may be cleared before its hour or window ends (`forgetKept`, and an optional `delete` on `EdgeCache`, the Cache API's own). Only the dedication's shared part uses it. The clearing reaches only the data centre that serves the request, so another may serve a copy until its window ends (five minutes for the dedication).

**server:worker-placed-near-database** Both deployments run the Worker's fetch handler near their database rather than near the player: `placement` is `{ "region": "aws:eu-west-2" }`, Neon's London region (`../design/04-where-things-live.md` sections 5 and 6), at the top level of `apps/server/wrangler.jsonc` and again in staging's block.

- A command makes several queries in a row (server:one-command-one-transaction), each a round trip, so each becomes short and the reply crosses from London once.
- Placement moves only the default fetch handler. The scheduled jobs run where they ran.
- Production's static files are served from the location nearest the player. On staging, where the Worker runs first for every path (server:production-and-staging), they come through the Worker, so with placement they come from London. Staging's page-load numbers therefore do not stand for production's; only `/api` timings compare.
- The world's kept reply (server:public-replies-cached) is kept where the Worker runs, so mostly in one place.
- The effect is measured on staging by the time of `GET /api/world` with the Access service token, before and after a deploy that changes placement.

## Rules: content security policies

**server:csp-reports-to-own-origin** The page carries two content policies in `apps/client/public/_headers`.

**`Content-Security-Policy` is enforced:**

- `default-src 'self'`;
- scripts from `'self'`, `'wasm-unsafe-eval'` (the picture decoders), `https://challenges.cloudflare.com`, `https://static.cloudflareinsights.com`, and the sha256 hash of the page's one inline script, the life's hint (world:lazy-part-fails-softly). The build writes the hash into both policies in place of `{inline-script-hashes}`. Never `'unsafe-inline'` or `'unsafe-eval'`;
- frames from the bot check alone;
- connections to `'self'`, `blob:` and `https://cloudflareinsights.com`;
- images `'self' data: blob:`;
- media and workers `'self' blob:`;
- fonts `'self' data:`;
- styles `'self' 'unsafe-inline'`;
- `object-src`, `base-uri`, `form-action` and `frame-ancestors` all `'none'`.

**`Content-Security-Policy-Report-Only`** is the same policy plus `require-trusted-types-for 'script'` and `trusted-types japacity`, with `style-src 'self'` plus the hash of every inline style the build writes, and `style-src-attr 'none'`.

**Hosts, not hashes, for outside scripts.** The two outside scripts are named by host, not by hash or nonce: neither has a versioned address, and the page is static files with no server to mint a nonce.

**The build checks the hashes.** The build stops when the built pages' inline scripts and the hashes in the built `_headers` disagree: any inline script but the hint, on any page; a hint whose hash either policy lacks; a hash no script has; or the token left unwritten.

**Reports.** Both policies report to `POST /api/csp-report` on the page's own origin: `report-to csp` with `Reporting-Endpoints: csp="/api/csp-report"`, and `report-uri /api/csp-report` for a browser without the Reporting API.

- The route (`routes/csp.ts`) counts every request against the address limit (`ANON_60S`, server:anonymous-limit-by-address) and reads no session.
- It accepts only `application/csp-report` and `application/reports+json` (else 415), refuses a body over 16 KiB (413) and one that is not a report of its type (400), and answers 204 with no body.
- Each violation, at most 20 in one request, writes one log line, `{"event":"csp-report","directive":...,"blocked":...,"path":...}`:
  - the effective directive, from a fixed list (else `other`);
  - the blocked address's origin alone (or its scheme, or the browser's word such as `inline`);
  - the document's path with no host, query or fragment (an invite link's code written `:code`).
- Nothing else of the report is kept or logged: never the user agent, the full address, the referrer, the sample or the policy (server:secrets-stay-on-server, analytics:store-holds-nothing-personal).
- Each violation also adds one to two counters, a count and nothing more, as the numbers of analytics:admin-stats-for-admins-only are:
  - `client/csp`, keyed by its directive, under the request's region;
  - `client/csp-blocked`, keyed `<disposition>:<directive>:<kind>`. The disposition is `enforce` or `report` as the report says, else `other`. The kind comes from `CSP_BLOCKED_KINDS` in content: the browser's word (`inline`, `eval`, `wasm-eval`, `trusted-types-policy`, `trusted-types-sink`, `data`, `blob`), `extension` for a browser extension's scheme, `self` for the page's own origin, a host the policy names (https on the default port only), `other-host` for any other web address, and `other` for anything else. Never an address.

**Rolling back and promoting.** Rolling back is one rename, `Content-Security-Policy` to `Content-Security-Policy-Report-Only`. Promoting the stricter policy is the reverse.

**server:csp-holds-every-page** Every page the game serves loads under both policies without one refusal.

- The browser suite and the screen catalog can run against a build served by `vite preview` with the shipped `_headers` (`E2E_BUILD=development` for specs that drive the dev hooks, `production` for the build players get). Every test fails on any `securitypolicyviolation` event or policy console line (`apps/client/e2e/support/policy.ts`).
- A violation is fixed at its cause, never by widening a policy without the reason beside it in `_headers`.
- The client keeps to the policies:
  - Zod is set `jitless` before any shape is built (`apps/client/public/zod-jitless.js`, deferred ahead of the entry), since its check for `Function` is itself a refused eval;
  - a script loaded from code takes its address from the page's one Trusted Types policy, `japacity`, which passes only `https://challenges.cloudflare.com`;
  - a built page carries no style attribute. The build writes each inline style's hash into `_headers`, and the hash of the page's one inline script, the life's hint, into both policies.

## Rules: failures and logs

**server:shared-observability-block** Every Worker deploys with the same top-level `observability` block in its `wrangler.jsonc` (the game's, which staging inherits): `enabled`, `logs` with `head_sampling_rate: 1` and `invocation_logs` off, `traces` off, and `issues`.

- Cloudflare's own invocation logs and traces are off, since they would record the address with its codes, the client's IP and place, and the cookie header.
- The server writes one log line per failure, one per policy report (server:csp-reports-to-own-origin), and nothing else. A failure is a failed request, a scheduled job that failed, an error of the auth library, or a client that would not close.
- The line is `console.error(JSON.stringify(...))` from `apps/server/src/log.ts`, the only file of the Worker that writes to the console (tests and the Node command lines `*.main.ts` aside). The auth library's own printing goes through it too.
- The line has these fields only:
  - `level`;
  - `what`;
  - the job's name;
  - the method;
  - the path's shape: every segment that is not a route word or a content id replaced by `:id`, and never the query string;
  - the status answered;
  - the error's name, and the first line of its message with emails, addresses, long ids or tokens and quoted values taken out, cut to 200 characters;
  - its cause's name;
  - a SQLSTATE or socket code.
- It never carries a header, a cookie, a body, a session, an account id, an address or a secret (server:secrets-stay-on-server).
- The server has no build stamp, so the line has none.

**server:no-platform-error-page** No failure reaches the platform's error page.

- A route that throws is answered by `app.onError`. Anything that escapes the app (before or outside it, the database client's and the auth library's set-up included) is answered by a catch around the whole of `fetch`.
- Each answers JSON `{ ok: false, code: "unavailable", detail }` with the security headers of server:security-headers-on-replies and `no-store`, and logs one line (server:shared-observability-block).
- **The status.** 503, with `Retry-After: 5` and `retryAfter: 5`, when the database or an upstream did not answer: the request's own connection was refused or dropped, a socket code, pg's words for a cut connection, or a SQLSTATE of class 08, 40, 53, 57 or 58. 500, with no wait, for anything else, including a Postgres error about the statement itself. Outside the app it is always 503.
- `unavailable` is not one of the game's refusals: the client shows its trouble card for it (engine:browser-authority-for-dev-only).
- **Scheduled jobs.** Each runs on its own: its rejection is caught and logged with its name, so one never stops or hides another. Once all have settled, a last rejection naming the failed jobs keeps the cron's own record failed.

**server:text-the-database-can-store** Text holding U+0000 or a lone UTF-16 surrogate is refused before any query, so it never reaches the database as a failure line: in a body with 400 `not-legal`, and as an id in the path with 404 `unknown-id`. A command keeps only its type's own keys.

**server:switch-log-insert-only** The switch log is insert-only at the database, as the admin log is: a trigger refuses every change and removal.

## Rules: migrations, snapshots and the deploy

**server:migration-before-deploy** Every deploy of the game's Worker is preceded by its migration.

**The deploy's order.** Each deploy workflow:

1. installs (production once its guard of server:production-and-staging has passed);
2. runs `pnpm --filter @japacity/db db:migrate` with the environment's `DATABASE_URL_UNPOOLED` secret: the branch's direct string for the migrator role that owns the schema and drizzle's journal, never the app role's, which cannot write them;
3. snapshots every character from the live commit (server:snapshot-before-deploy);
4. builds the client;
5. deploys;
6. checks the deployment (server:production-and-staging).

The snapshot, the build and the deploy run only after the migration succeeded. Once the environment's Cloudflare pair is set, a missing `DATABASE_URL_UNPOOLED` is an error, and nothing is snapshotted, built or deployed. With no Cloudflare pair, the job still stops quietly at its first step. A deploy by hand keeps the same order (`apps/server/README.md`).

**Migrations are additive.** The Worker still running serves requests against the migrated schema until the new one is up, so a migration must be safe beside it: expand first, and remove a column or table only in a later migration, once no deployed Worker reads it.

**The migration files.**

- They start from one file, `packages/db/migrations/0000_japacity.sql`: every table in full, generated from the Drizzle schema, and at its end the insert-only functions and triggers of the admin log and the switch log, written by hand.
- `packages/db/src/migrations.test.ts` proves the committed migrations build the same structure a fresh generate of the schema builds, apart from those hand-written functions and triggers, and that the triggers refuse an update and a delete.
- Migrations are incremental: a new one is generated after the last, a committed one is never edited, and with players on a database every migration only adds.

**server:snapshot-before-deploy** Every character is snapshotted before a deploy, since a deploy that changes the rules would otherwise make old commands replay to another hash.

- **The tool.** `pnpm snapshot:all` runs against the database on `DATABASE_URL_UNPOOLED` (the migrator's string, as the migration step uses), one character per transaction under its row lock (server:no-mass-rollback). For each character it:
  1. loads the character as a command would (the snapshot, the replay of the logged commands under the content each segment names, the hash checked). A character that diverges is skipped, listed and left for the rollback tool;
  2. opens a new segment at the next version with that state as its base and an empty tail, writing its snapshot (server:snapshots-bound-replay, server:save-is-list-of-segments).
- So the rules deployed next never replay commands logged under the rules before. A content upgrade still goes through server:newer-content-upgrades-state on the next load.
- It prints each character's id, versions and outcome, and ends non-zero when any was skipped.
- **In the deploy workflows** (`.github/workflows/deploy-staging.yml`, `deploy-production.yml`) it runs on every deploy, after the migration and before the client is built and the Worker deployed. Each workflow reads the commit the environment is running from its page's `japacity-build` meta (staging's through its Access service token), checks that commit out in a worktree of the whole history, installs it with a frozen lockfile, and runs `pnpm snapshot:all` on the environment's `DATABASE_URL_UNPOOLED`.
  - A live commit that cannot be read stops the deploy, and so does a character the tool skipped.
  - A live commit with no `snapshot:all` has nothing to run; the step says so in a notice and goes on.
- A deploy by hand runs it the same way, at the same point.
- **Why the live commit.** The tool loads each character under the rules that wrote it, so it runs from a checkout of the commit the environment is running, never from the commit about to be deployed. A database with no character needs no run.
- **The rollback tool** (server:rollback-check-finds-divergence, server:rollback-apply-one-account), `pnpm rollback check|apply <character>`, also runs against the database on the same string through `packages/db`, one character per run. The `--memory <save.json>` form is for a save in a file.
- **Rehearsing a version raise.** A raise is rehearsed before its deploy on the local stack: lives kept by the play driver (`--keep`), the snapshot step run from the commit before the raise, then each life resumed under the raise (`--resume`) and checked with `pnpm rollback check`.

## Rules: the prologue's preset and the dedication routes

**server:server-plays-prologue-preset** The server plays the prologue's preset (decision 0008).

- **The request.** `POST /api/prologue/preset` takes `{ archetype, age, home, basedOn }`: the archetype's id from content's table, the age and the home chosen at the door, and the version seen.
- **One transaction**, run as server:one-command-one-transaction runs a command: the lock, `stale` unless `basedOn` is the stored version, the load and replay, the hash check, the turns granted.
- **The steps.** It steps `prologue/choose` for each step of the prologue in turn, with the answer content's `presetAnswer(archetype, age, home, step, answers)` gives (the preset's answer where allowed, else the open answer that suits the archetype). It writes one log row per accepted command, until the prologue closes or an answer is refused, at most `limits.presetSteps` steps (twenty).
- **The version** rises by the count stepped, plus an earned turn when real time has earned one.
- **A refusal** ends the batch, with the steps before it committed and the refusal in the reply. Refused at its first step, the preset writes nothing and answers the refusal with the clock, as a command does.
- **The reply** carries the view after the last step, the clock, the count stepped, the steps' lines (on which the handover opens), and the trail for the page (each step with its answer, the draw once made, and the outcome its draw gave) (prologue:printed-page-hands-over).
- **Limits and refusals.** The request counts once against the command limit of server:per-account-rate-limits. A character past its prologue, an unknown archetype, or an age or home the door does not offer is refused `not-legal`. The client reduces a stale draft (an age past the door's range, a home the tile is not offered) to what the door offers before it is sent.
- The nudge is sent once, after the commit.
- The request keeps a guest's last play (account:idle-guests-cleaned-by-hand), and its refusals are counted (analytics:nightly-game-counters).

**server:dedication-routes** The dedication routes (account:dedication-page-and-its-doors and account:name-a-light-for-yours). The counts route of account:two-lights-and-wink-lines is `/api/lights`, separate from these.

- **`GET /api/dedication/lights`** answers `{ count, lights, mine }`:
  - `count`: the whole number of lights;
  - `lights`: at most 240 of `{ id, name?, years? }`. The `id` is an opaque per-light id, never the account id. The name is present only when approved, and the years only when it is approved and has at least one year. The approved named ones come first, newest first, then the rest, newest first;
  - `mine`: the asker's own light in full (its opaque `id`, so the page keeps it off the strings, the name, its years as `{ from, to }`, and whether it is approved) when the session has one; otherwise absent.
- **Caching.** The shared part is kept in the server's cache for five minutes (server:public-replies-cached), and `mine` is read fresh. A request with no session gets the shared part alone. The cached shared part is cleared whenever a light is lit, put out, approved or refused, so every other account sees a new light at once. The reply is `private, no-store`, so a browser never keeps a reply holding `mine`.
- **`PUT /api/dedication/light`** with `{ name, from?, to? }` is checked by content's `checkLight`, and is otherwise refused `bad-light`, with the reply carrying the check's `problems` list. `bad-light` is a `ServerCode` (`packages/api/src/reply.ts`) and a rejection key of analytics:nightly-game-counters.
- **One light per account.** A second `PUT` replaces it and clears its approval. `DELETE /api/dedication/light` removes it.
- **Sessions and limits.** `PUT` and `DELETE` need a session (a guest's will do: account:social-needs-secured-account lists no bar) and count against the account's command limits (server:per-account-rate-limits). A `PUT` from a session with no account row is refused `signed-out`.
- **The table.** `dedication_lights` (`account_id` primary and a foreign key that deletes with the account, `id` opaque, `name`, `from_year`, `to_year`, `lit_at`, `approved_at`, `approved_by`) is in the migrations (`0000_japacity`, server:migration-before-deploy). The table touches no life and needs no content version raise (`.claude/skills/japacity-shipped-lives`).

## Numbers

| Setting | Value | Source | In config as |
|---|---|---|---|
| Snapshot every | 20 versions | `../design/04-where-things-live.md` section 5 | `server.snapshotEvery` |
| Commands at the viral peak | about 420 a second | `../design/04-where-things-live.md` section 5 | the load test's target |
| Lagos to London | about 100 ms each way | `../design/04-where-things-live.md` section 5 | |
| Commands per account | 10 in 10 s, 60 in 60 s | working values; a busy player sends a command every few seconds | `limits.commandsPer10s`, `limits.commandsPer60s` |
| View fetches per account | 120 in 60 s | working value | `limits.readsPer60s` |
| An admin read's statement | 5 seconds | working value (server:ledger-alarm-lists-suspects) | `ops/timeout.ts` `ADMIN_STATEMENT_MS` |
| A request body | 64 KiB; 1 MiB on admin routes | working values (server:body-size-limits) | `limits.bodyBytes`, `limits.adminBodyBytes` |
| A command's JSON | 4 KiB | working value (server:command-size-limit) | `limits.commandBytes` |
| Requests with no session | 60 in 60 s per address | working value | `limits.anonPer60s` |
| Socket messages | 10 in 10 s | working value; a client pings every 30 s | `limits.socketPer10s` |
| Limit periods allowed | 10 s or 60 s | Cloudflare's rate-limit binding | |
| Money report runs | daily at 00:00 UTC | working value | `wrangler.jsonc` `triggers.crons` |
| Where the fetch handler runs | near `aws:eu-west-2` (London) | Neon's region (server:worker-placed-near-database) | `wrangler.jsonc` `placement.region`, both environments |
| Tick cron, both deployments | on the hour | working value while no one plays; lets each database sleep between runs (server:production-and-staging) | `wrangler.jsonc` `vars.TICK_CRON`, `env.staging.vars.TICK_CRON` |
| Character seed | 128 bits | working value; the engine hashes it to 32-bit bases | `server.seedBits` |
| Spending alerts | $50 and $200 a month | working value | the Cloudflare account |
| Switch row cache | 30 seconds | working value | `switches.cacheMs` |
| Wait before "try again" checks | 30 seconds | working value | `switches.retryMs` |
| Wait after a failure | 5 seconds | working value (server:no-platform-error-page) | `security/fail.ts` `RETRY_AFTER_SECONDS` |
| A log line's message | 200 characters | working value (server:shared-observability-block) | `log.ts` `MESSAGE_MAX` |

## Sources

All read on 8 Oct 2026.

- [Cloudflare: rate-limit binding](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/): periods of 10 or 60 seconds; counters local to a location, "permissive, eventually consistent".
- [Cloudflare: Hyperdrive supported features](https://developers.cloudflare.com/hyperdrive/reference/supported-databases-and-features/): no advisory locks, no listen and notify, no SQL-level prepared statements, so locks are row locks.
- [Cloudflare: Hyperdrive query caching](https://developers.cloudflare.com/hyperdrive/concepts/query-caching/): caching is on by default for 60 seconds and is turned off per configuration, so game state uses a second configuration with caching off.
- [Cloudflare: Hyperdrive limits](https://developers.cloudflare.com/hyperdrive/platform/limits/): about 100 origin connections per configuration on the paid plan.
- [Cloudflare: Workers limits](https://developers.cloudflare.com/workers/platform/limits/): 30 seconds of CPU per request by default, 128 MB of memory.
- [Cloudflare: Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/): $5 a month minimum, with no cap on usage.
- [Cloudflare: Cache API](https://developers.cloudflare.com/workers/runtime-apis/cache/), read 11 Oct 2026: the cache stays in the data centre that stored it; `put` refuses a method other than GET, a 206 and `Vary: *`, never keeps a reply with `Set-Cookie`, and answers 413 when `Cache-Control` says not to keep it; a Worker behind Cloudflare Access cannot use it.
- [Cloudflare: Workers placement](https://developers.cloudflare.com/workers/configuration/placement/) and [Hyperdrive FAQ](https://developers.cloudflare.com/hyperdrive/reference/faq/), read 11 Oct 2026: `placement.region` takes `aws:<region>`; it moves only the fetch handler; placement helps a Worker that makes several queries per request.
- [W3C: Web Cryptography API](https://w3c.github.io/webcrypto/): `getRandomValues` gives cryptographically secure random bytes.

## Contract

What the contract holds for this page:

1. `packages/sim`: `upgradeState(state: State, from: Content, to: Content) -> State`, pure, with a rename table on content: `Content.renames?: Record<string, string>` (old id to new).
2. `packages/sim`: `checkOverlay(base: Content, overlay: Overlay) -> string[]`, empty when the overlay may be applied (server:overlays-never-multiply-prices), beside `applyOverlay`.
3. `packages/sim`: `Save` is `{ schema; segments: SaveSegment[] }` with `SaveSegment = { content: string; overlay?: string; start: { scenario; seed; worldSeed } | { base: State }; commands: { command; tick; sender }[] }`, and `replay` runs the segments in order. A single-segment save loads as one segment. It bears on engine:state-is-plain-data (decision 0004).
4. `packages/sim`: the authority command list as data, `AUTHORITY_COMMANDS: readonly CommandType[]`, for the test in server:apologies-never-currency.
5. `packages/api` (`reply.ts`): `ServerRejection = { ok: false; code: ServerCode; detail: string; retryAfter?: number }` with `ServerCode` the engine's `RejectionCode` and the server's own codes, among them `rate-limited`, `signed-out`, `diverged`, `no-content`, `one-character`, `no-character` and `switched-off` (server:four-off-switches).
6. `packages/store`: `PlayerStore` with `transact(ids: string[], work: (rows) => Writes)` that locks in ascending id order; `CharacterRow = { id; account; v: number; refilledAt: number; segment: number; fullAt; fullNotifiedAt }`; `LogRow = { character; v; tick; sender; command; hash; at }`; `SnapshotRow = { character; v; segment; content; overlay?; state }`.
7. `packages/store`: `LedgerStore` with `mark(character)`, `setMark(character, totals, day)`, `addDay(day, created, destroyed)`, `day(day)`.
8. `packages/store`: `AuditStore` for rows retired by server:rollback-apply-one-account and server:newer-content-upgrades-state.
9. Server config: `server = { snapshotEvery, seedBits }`, `limits = { commandsPer10s, commandsPer60s, readsPer60s, anonPer60s, socketPer10s, bodyBytes, adminBodyBytes, commandBytes, presetSteps }`.
10. `packages/store` (`switches.ts`): `SwitchStore` with `read(): SwitchRow`, `set(name, on, admin, reason, at)`, `setDial(change, admin, reason, at)` and `log()`; `SwitchRow = { switches: Switches; dials: Dials }`, where `Switches` holds `signups`, `lottery`, `adverts` and `partnerPlay` (server:four-off-switches) beside the board switches of city:boards-switch-when-and-who. Server config holds `switches = { cacheMs, retryMs }`.
11. Text key `server.full` (server:signups-off-shows-full).
