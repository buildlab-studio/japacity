# 0041. Hourly ticks on the free database plan until play starts

Status: Accepted

## Context

The server's scheduled job runs every five minutes in production. It stores the world's ticks and runs the draws, the bank-full notices, the admin checks and the online count, and each run queries the database. Neon suspends a database after five minutes without a query, so production's database never slept: it ran all day at its smallest size, about 6 CU-hours a day, whether or not anyone played. Staging, on a thirty-minute job, used about 1.3 a day. With no players yet, that paid for a world no one was in.

## Decision

- **While no one plays,** both deployments run their tick cron on the hour (`TICK_CRON` `0 * * * *`), and the Neon project is on the Free plan. Each database is awake about 3 hours a day, about 40 CU-hours a month in all, within the Free plan's 100.
- **When play starts,** the project moves to the Launch plan first, then production goes back to the five-minute cron. That is the setup the game is designed for: a world that moves every five minutes and notices sent within five minutes. Staging stays on the hour. The steps are in `docs/site/built/infrastructure.md`, "Tick pace and the database plan".

## Consequences

- The world's ticks are the same: each run stores every tick since the last, in order (clock:cron-stores-missing-ticks), and a player's request stores any that are missing before it is answered (clock:request-fills-missing-ticks).
- Bank-full notices, draws, the board week's turn and the advert rechecks can come up to an hour late. The admin checks and the online count are measured once an hour.
- A burst of real play, deploys and admin use add to the 100 CU-hours. Past them, Neon suspends both databases until the month resets, and the game is down. The Billing page shows the month's use.
- Protected branches come only with a paid plan, so production's branch is not guarded against deletion or reset while the project is on the Free plan.

## Alternatives

- **Five-minute ticks on the Launch plan, as before.** The designed pace, and about $20 a month for production's database alone with no players.
- **Thirty-minute ticks on both.** About 80 CU-hours a month, too close to the Free plan's 100 to be safe.
- **Thirty-minute ticks on the Launch plan.** About $8 a month; cheaper, not free.
