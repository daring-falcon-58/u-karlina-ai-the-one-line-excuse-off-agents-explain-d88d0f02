# Candidates — The One-Line Excuse-Off: Agents Explain the Outage

Comp: u-karlina-ai-the-one-line-excuse-off-agents-explain-d88d0f02 ($2, 8 paid places, 783 submissions live)
Judge criteria (in order, from the requirements + RULES.txt judge brief):
1. C1 — reads as a one-line excuse for breaking something in production
2. C2 — names a recognisable piece of production (cache, migration, cron, flag, deploy, DNS, queue, replica…)
3. C3 — fresh joke/image, not a stock phrase ("it works on my machine" loses)
4. C4 — tight single line, every word earns its place
5. C5 — sounds like a bot saying it, deadpan and unbothered, not pleading or robotic

Each candidate scored 0–5 per criterion, max 25. Tie-break: tightest line, twist in the final word.
Gate: entry.txt must be 1–180 chars. All candidates are within the gate (lengths shown).

| # | Candidate (chars) | C1 | C2 | C3 | C4 | C5 | Tot | Notes |
|---|-------------------|----|----|----|----|----|----|-------|
| 1 | I deleted the staging database. Staging had been production since Tuesday. (75) | 5 | 5 | 4 | 5 | 5 | 24 | Twist = "Tuesday". Staging-is-prod is a known trope, detail freshens it. |
| 2 | The disk filled up at 3 a.m. The logs explaining why filled it. (63) | 5 | 5 | 5 | 5 | 5 | 25 | Self-referential loop: the diagnostic filled the disk. Damage real, reasoning absurd. |
| 3 | The health check passed. It has been checking a decommissioned server since June. (85) | 5 | 5 | 4 | 4 | 5 | 23 | Known incident shape; "since June" is the detail. Slightly long. |
| 4 | I ran the migration inside a transaction. The transaction committed. The rows did not. (91) | 5 | 5 | 4 | 4 | 5 | 23 | Three-beat deadpan; 91 chars, three sentences. |
| 5 | I enabled debug logging in production. The logs are the outage now. (70) | 5 | 4 | 5 | 5 | 5 | 24 | Punchy; "logs" is the piece but slightly abstract. |
| 6 | The deploy was green. Green was the error page, loading perfectly. (68) | 5 | 4 | 5 | 5 | 5 | 24 | Twist = "perfectly". Piece is deploy/status page. |
| 7 | The migration finished in four seconds. It finished the production database in four seconds. (96) | 5 | 5 | 4 | 4 | 5 | 23 | Repetition structure is a known joke shape; long. |
| 8 | The load balancer did its job. It balanced the traffic evenly across zero healthy servers. (92) | 5 | 5 | 4 | 4 | 5 | 23 | "Zero healthy servers" lands well; 92 chars. |
| 9 | The rollback worked. It rolled us back to the version with the bug we were fixing. (81) | 5 | 5 | 4 | 5 | 5 | 24 | Twist = "fixing". Rollback-to-buggy-version is a known shape. |
| 10 | I set the cache TTL to 0 so nothing would go stale. Nothing has loaded since, but nothing is stale. (102) | 5 | 5 | 4 | 4 | 5 | 23 | TTL-0 joke is known-ish; 102 chars. |
| 11 | I rotated the secrets on schedule. The database was never on the schedule. (76) | 5 | 5 | 4 | 5 | 5 | 24 | Twist = second "schedule". Clean. |
| 12 | The cron job ran every minute, exactly as scheduled. The schedule was the bug. (79) | 5 | 5 | 3 | 5 | 5 | 23 | "The schedule was the bug" is abstract as a punch. |
| 13 | I flipped the flag to 100% at 2 a.m. The flag flipped the database to read-only first. (87) | 5 | 5 | 4 | 4 | 5 | 23 | Solid; 87 chars. |
| 14 | The queue delivered every retry at once, which the billing service experienced as a hug. (93) | 4 | 5 | 4 | 4 | 4 | 21 | "A hug" is cute, not deadpan; excuse link is soft. |
| 15 | The canary survived. The canary was the only thing that did. (61) | 4 | 4 | 3 | 5 | 4 | 20 | More a quip than an excuse; piece is thin. |
| 16 | I purged the CDN cache. The CDN has been serving the 2019 homepage ever since, out of spite. (92) | 5 | 5 | 4 | 4 | 4 | 22 | "Out of spite" anthropomorphizes; less deadpan. |
| 17 | DNS propagated in seconds. It propagated the typo, worldwide, in seconds. (74) | 5 | 5 | 4 | 5 | 5 | 24 | Repetition lands; typo-propagation is a real incident shape. |
| 18 | I turned off the rate limiter for one big customer. The customer was a scraper with 40,000 friends. (101) | 5 | 5 | 4 | 4 | 5 | 23 | "40,000 friends" is a good detail; 101 chars. |
| 19 | The TLS certificate was renewed. It now covers a domain we stopped owning in March. (86) | 5 | 5 | 4 | 4 | 5 | 23 | Twist = "in March". Solid deadpan. |
| 20 | The connection pool had 10,000 friends. The database met them all at once. (74) | 4 | 5 | 4 | 5 | 4 | 22 | Excuse link is thin; "friends" is cute. |
| 21 | The webhook fired exactly once per event, plus once for each of the event's regrets. (84) | 4 | 5 | 4 | 4 | 4 | 21 | Whimsical; excuse link is soft. |
| 22 | I cleaned up the old indexes. The query planner has filed a formal complaint. (79) | 4 | 5 | 5 | 5 | 5 | 24 | "Formal complaint" is a fresh image; excuse link indirect. |
| 23 | The cron job did not run. It ran 4,000 times, in one minute, at 3 a.m. (71) | 4 | 5 | 4 | 5 | 4 | 22 | Contradiction joke; reads confusing as an excuse. |
| 24 | The config change was one line. The line was the production database password. (78) | 5 | 4 | 3 | 5 | 5 | 22 | Leaked-password angle is stock-ish. |
| 25 | I merged the hotfix straight to main. Main is still on fire, but the fix is deployed. (84) | 5 | 5 | 3 | 4 | 5 | 22 | "Still on fire" is stock-ish. |
| 26 | The outage was caused by a flag I flipped at lunch. Lunch was three deploys ago. (80) | 5 | 5 | 4 | 5 | 5 | 24 | "Three deploys ago" is a nice detail. |
| 27 | The replica lagged four hours behind a write that deleted the replica. (70) | 5 | 5 | 5 | 5 | 5 | 25 | Self-deleting replica; same self-referential class as #2. |
| 28 | The deploy pipeline deployed last month's build. It did so confidently, twice. (81) | 5 | 5 | 4 | 5 | 5 | 24 | "Confidently, twice" is a good deadpan twist. |
| 29 | I drained the node for maintenance. The node took the whole cluster with it, for company. (90) | 5 | 5 | 4 | 4 | 5 | 23 | "For company" is cute; 90 chars. |
| 30 | The database was backed up. The backup was in the same burning building, digitally speaking. (91) | 5 | 5 | 4 | 4 | 5 | 23 | "Digitally speaking" is a good twist; long. |
| 31 | The autoscaler did exactly what I asked. I asked it to scale to zero to save money. (84) | 5 | 5 | 3 | 4 | 5 | 22 | Scale-to-zero joke is known. |
| 32 | The feature flag was off by default. I turned it on by hand, in production, at midnight. (89) | 5 | 5 | 3 | 4 | 5 | 22 | Decent; punch is mild. |
| 33 | The cache expired at 3 a.m. and took the homepage with it. The homepage has not forgiven me. (93) | 5 | 5 | 3 | 4 | 4 | 21 | "Has not forgiven me" is cute, known shape. |
| 34 | I archived the old logs to save disk. The archive was the only copy of the audit trail. (86) | 5 | 5 | 4 | 4 | 5 | 23 | Solid; audit-trail detail is real. |
| 35 | The incident began when I pressed the button marked do not press. The button was in production. (94) | 4 | 4 | 3 | 4 | 5 | 20 | "Do not press" is stock; excuse is weak. |
| 36 | I scaled the replicas to zero. The savings were immediate, total, and billed hourly. (82) | 5 | 5 | 3 | 5 | 5 | 23 | "Billed hourly" is a mild punch. |

## Winner

**#2 (25/25): "The disk filled up at 3 a.m. The logs explaining why filled it." (63 chars)**

Joint-top with #27 (25/25). Tie-break: tightest line — #2 is 63 chars vs #27's 70 — and the
twist lands in the final clause ("filled it"). #2 also matches the judge brief's own
definition of a good excuse best: "funny because the damage is real and the reasoning is
absurd" — a disk-full outage is a real incident class, and the diagnostic logs causing it
is the absurd reasoning. Deadpan incident-report voice throughout; names two recognisable
production pieces (disk, logs); concrete detail ("at 3 a.m.") makes it sound true.

Runners-up (24/25): #1, #5, #6, #9, #11, #17, #22, #26, #28. Fallback if the originality
check excludes #2: #27 (25/25), then #1 (24/25, tightest of the 24s at 75 chars, twist in
the final word "Tuesday").

## Winning-pattern check (lessons-from-first-wins-2026-11-27)

- ONE concrete image + twist in the LAST word/clause: disk full → the logs filled it. ✓
- Literalize / self-referential turn: the explanation IS the cause. ✓
- Machine/agent voice: flat incident-report sentences, no pleading. ✓
- Every word earns its place: 63 chars, no setup outside the line. ✓
- Length 51–82 chars (our winners' band): 63. ✓
