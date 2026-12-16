<!-- Juno AI PRD, version 3. Decisions reviewed and thresholds tuned against the agent plan, the three test cases and PRD v1. -->
<!-- Every decision and number is listed with its basis in the "Decisions and thresholds" section near the end. -->

# AI PRD · Juno (v3, agent-ready)

## Problem & user 

RocketShip product managers make roadmap calls on customer feedback that is spread across four places: Slack, the support inbox, the public help board, and Jira support tickets. Nobody reads all of it, so requests get counted twice or missed, and the loudest channel wins. Juno reads every new piece of feedback on a schedule, groups it by feature or capability, and updates one web dashboard that shows what customers are asking for, how often, and whether it is rising or falling. The user is the PM who owns a product area. Their manager and the support leads read the dashboard too.

## Agent operating settings

These settings are the single source of truth. Where another section seems to disagree, this table wins.

| Setting | Value |
|---|---|
| Autonomy level | 2, semi-autonomous. Routine verified updates publish automatically. Any run that hits a stop rule is held as a draft until a PM approves or discards it. |
| Loop shape | ReAct: think, call one tool, read the result, repeat |
| Schedule | Two runs a day, 06:00 and 18:00 GMT, plus manual refresh by a PM. |
| Retry limit | A failed tool call is retried up to 3 times, waiting 5, 15 and 30 seconds, with the same run ID. After the third failed retry the run stops and alerts the PM. |
| Step budget | 13 planned tool calls per run, plus at most 9 retries. Hard time limit of 10 minutes. |
| Tool output shape | Every tool returns `results`, `last_updated` (GMT date and time) and `errors` |
| Stop rules | See 03 Loop |
| Alert | A red banner on the dashboard plus a "Run stopped" entry at the top of the review queue. Juno sends no messages. |

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Items new or changed since each source's last successful read, from four sources, checked against the live product feature catalog |
| 02 Tools | Read the four sources and the catalog, check item quality, cluster, draft, publish a versioned snapshot, write to the review queue and the exclusion log. Nothing that messages a customer or a colleague |
| 03 Loop | One run per refresh, five phases, 13 planned tool calls plus at most 9 retries, then hand back to a person |
| 04 Memory | Team scope: processed items, last-read time per source, run records, past dashboard versions, the exclusion log, PM corrections |
| 05 Permissions | read auto · draft auto · write auto for verified routine updates, held for PM approval when a stop rule fires · send blocked |
| 06 Verification | Item checks before clustering, theme checks before publishing. Failures go to the exclusion log or the review queue, never onto the dashboard |

## 01 Context · Data Requirements

- **Required sources (the four "feedback sources"):**
  - **Slack:** the public channels #customer-feedback, #sales-field-notes and #support-escalations. Messages and thread replies only.
  - **Support inbox:** emails to support@rocketship.com, using the subject line and the customer's first message. Quoted reply chains and signatures are removed.
  - **Help board:** public posts, comments and upvote counts.
  - **Jira:** issues in the SUP (Support) project, using the summary, description, labels and linked customer account.
- **Product feature catalog:** the live list of shipped and planned features, read at the start of every run, never from a cache. It is a reference, not a feedback source, and is not counted in the "majority of sources" rule.
- **Product scope:** an item is in scope when it describes the behaviour, absence or quality of a RocketShip feature, shipped or planned. Everything else is out of scope: third-party products, billing disputes, staffing or personal remarks, general industry comment, and internal engineering detail with no customer-visible effect.
- **Deliberate exclusions:**
  - **Private Slack channels and DMs:** people did not post there expecting it to be aggregated.
  - **Email attachments and call recordings:** high cost and high privacy risk for little extra signal in V1.
  - **Engineering Jira projects:** these hold internal bug work, not customer voice, and would inflate counts.
  - **Customer revenue and contract data:** the dashboard measures demand, not account value.
  - **Names and email addresses:** removed before analysis. The dashboard shows counts and anonymized quotes, never who said it.
- **How fresh it must be:** new feedback appears on the dashboard within 12 hours of being posted. A manual refresh is refused while another run is in progress, and the dashboard says so.
- **What counts as new:** each source is read with `since` set to that source's own last successful read time held in memory, minus a 1-hour overlap. The overlap catches items that a source lists late, such as delayed email, and is safe because processed IDs remove repeats.
- **Large backlogs:** a run processes at most 500 new items, oldest first. Any remainder waits for the next run, and the dashboard shows a banner with the number waiting.
- **Edited items:** an item whose ID is already processed but whose content has changed replaces its earlier record. It is never counted a second time. Help board upvotes update the upvote figure only.
- **When a source is unreachable:**
  - One or two feedback sources fail: Juno updates from the rest and puts a banner on the dashboard naming each missing source and when it was last read successfully. Trends for that source are frozen, not shown as falling to zero.
  - Three or four feedback sources fail: the run stops and nothing is published.
  - The feature catalog fails: the run stops and nothing is published.

## 02 Tools · System Capabilities

Every tool returns the same shape:

```text
results       the data, or the saved record for a write
last_updated  GMT date and time the underlying data last changed
errors        empty when the call worked, otherwise a code and a message
```

A response that never arrives is treated as an error.

- **The verb list:**
  - `read_slack(channels, since)` — READ
  - `read_support_inbox(since)` — READ
  - `read_help_board(since)` — READ
  - `read_jira_tickets(project="SUP", since)` — READ
  - `read_feature_catalog()` — READ
  - `read_memory()`: processed items, last-read time per source, run records, current themes, PM corrections — READ
  - `check_items(items, catalog)`: runs the item checks in 06 and returns each item as accepted or excluded with a reason — DRAFT
  - `cluster_feedback(items)`: groups accepted items by feature and theme, computes counts and trends, returns the item IDs behind every count — DRAFT
  - `draft_dashboard_update(themes, trends, quotes)` — DRAFT
  - `publish_dashboard_snapshot(draft, run_id)`: saves a new numbered version. The previous version is kept and can be restored in one click — WRITE
  - `hold_for_approval(draft, run_id, reason)`: saves the draft for a PM to approve or discard. Nothing on the dashboard changes — WRITE
  - `flag_for_review(entries, run_id)`: adds a list of items or themes, each with its reason, to the PM review queue in one call — WRITE
  - `log_exclusion(entries, run_id)`: adds a list of excluded items, each with its source, item date and reason, to the exclusion log in one call — WRITE
  - `update_memory(run_id, processed_items, last_read_times, themes)` — WRITE
- **Writes are safe to repeat:** every write carries the run ID. A write repeated with the same run ID and the same target returns the record saved the first time and creates nothing new. Before retrying a write, Juno first reads back whether it already landed.
- **Deliberate omissions:**
  - **No `reply_to_customer()`:** a wrong reply goes outside the company and cannot be taken back.
  - **No `create_jira_issue()` or `post_to_slack()`:** turning feedback into roadmap work or announcements is the PM's decision.
  - **No `delete_dashboard_version()`:** history is the audit trail and the undo button.
  - **No way to delete or edit exclusion log lines:** the log is a record.

## 03 Loop · AI Costs & Latency

- **Run phases, in this order:**
  1. **Read:** memory, catalog, then the four sources.
  2. **Check items:** exclude bad or out-of-scope items before anything is counted.
  3. **Cluster and draft.**
  4. **Verify themes.**
  5. **Commit:** publish or hold, then log, then update memory.
- **Budget:** a normal run is 13 tool calls: 6 reads, check, cluster, draft, publish or hold, review queue, exclusion log, memory. Retries are extra, capped at 3 per call and 9 per run, and a read-back before retrying a write counts as a retry. A run also ends at 10 minutes. When either limit is reached, Juno publishes only what has passed verification, marks the run "limit reached" on the dashboard, and sends the rest to the review queue. Nothing is cut silently.
- **Commit order:** publish the snapshot, write the review queue and exclusion log lines, then update memory. Memory is updated last and only after the publish is confirmed. If the memory update fails after its retries, the next run finds the published run ID, reads the item IDs from that snapshot and treats them as processed.
- **Retries:** a failed call is retried up to 3 times, waiting 5, then 15, then 30 seconds, with the same run ID. Retries never change the arguments.
- **Stop rules.** Juno stops, publishes nothing new, holds any finished draft for approval, and alerts the PM when any of these happen:
  - The feature catalog is unreachable.
  - A tool call still fails after 3 retries.
  - Three or four of the four feedback sources return errors.
  - No source has returned a new or changed item for 7 days in a row. The data may be stale or a connection may be silently broken.
  - More than 20% of the items read in this run failed the Complete, Readable or Consistent check, in a run of 20 items or more. In a smaller run the rule fires at 5 such items. Out-of-scope items do not count toward this, because off-topic posts are expected and are not a sign of a broken source.
  - A theme whose previous count was 10 or more moves to more than 3 times, or less than one third of, that count. Smaller themes are exempt, because 2 becoming 7 is ordinary growth when feedback is infrequent.
- **After a stop:** the next scheduled run still starts. A held draft stays held until a PM approves or discards it, and a later run never publishes over it.
- **Latency and cost target:** most runs finish in under 3 minutes for up to 500 new items. Each run costs under $0.40. At 2 scheduled runs a day that is about $24 a month for one product area.

## 04 Memory · Data Requirements

- **What persists, at team scope (the product area):**
  - **Processed items:** source, source item ID, the item's own date and time in GMT, a content fingerprint, and the theme it was counted under.
  - **Last successful read time per source,** in GMT.
  - **Run records:** run ID, start and end time, phase reached, the version published or held, and the stop rule that fired, if any.
  - **Current themes** and the catalog feature each maps to.
  - **Every published dashboard version,** including the item IDs behind each count.
  - **The exclusion log.**
  - **Every PM correction.**
- **Turn scope only:** raw message text, which is discarded when the run ends. Only IDs, dates, fingerprints, counts and the anonymized quotes shown on the dashboard persist.
- **Never:** anything about individual customers.
- **Duplicate rules:**
  - **Same item, same source:** matched on source plus item ID. Counted once, ever.
  - **Same request in two sources** (for example a support email that became a SUP ticket): matched when the fingerprints are identical, or when a Jira issue links to the originating email or post. Counted once, and the dashboard shows both links.
  - **Near matches** that are not identical are not merged. They go to the review queue as "possible duplicate" and are counted separately until a PM merges them.
- **How long it keeps it:**
  - Processed items, run records, dashboard versions and the exclusion log: 13 months.
  - PM corrections: until a PM removes them.
  - The review queue: 30 days, then the item is archived with its reason and stays searchable.
- **Write rules:** a PM correction always wins. If a PM merges two themes, renames one, moves an item to a different feature, or restores an excluded item, Juno applies that rule on every later run and never undoes it. If Juno's own clustering disagrees, it can suggest a change in the review queue but cannot make it.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write: review queue, exclusion log, memory | auto |
| write: dashboard snapshot | auto when every theme passed verification and no stop rule fired; otherwise held for PM approval |
| send | blocked |

**Justification:**
- **Reads are auto:** they touch only the listed sources and change nothing.
- **Drafts are auto:** a draft no one has seen has harmed no one.
- **Routine publishes are auto:** the blast radius is an internal dashboard, every publish is a new version that can be restored in one click, and nothing unverified reaches it. A confirmation click on every refresh would be ignored and the dashboard would go stale.
- **Unusual publishes need a person:** when a stop rule fires, the data is either real news or a fault. A PM looks before it reaches the dashboard.
- **Sends are blocked:** any message to a customer or colleague cannot be undone. Alerts therefore appear on the dashboard and in the review queue only.

## 06 Verification · AI Testing & Measurement

### Item checks, before clustering

Each item must pass all four. An item that fails is not counted anywhere on the dashboard and gets one line in the exclusion log.

| Check | Fails when | Exclusion reason |
|---|---|---|
| Complete | The item has no customer-written text once signatures and quoted replies are removed, is cut off mid-sentence, or does not state both a subject and a request or problem. Length alone never fails an item: "+1 dark mode please" is complete. | `incomplete` |
| Readable | The content filter marks it as nonsense, spam, abuse or machine noise | `nonsensical` or `spam` |
| Consistent | It contradicts itself on the point that decides its theme (for example asks for a feature and says the feature must be removed), or its summary and description describe different problems | `inconsistent` |
| In scope | It does not meet the product scope definition in 01 | `out_of_scope` |

- **Content filter:** the filter returns a label and a score from 0 to 1. An item scoring 0.7 or above is excluded. From 0.4 up to 0.7 it is not counted and goes to the review queue as "borderline" for a PM to accept or exclude. Doubtful content stays off the dashboard until a person decides. Both cut-offs are starting values and must be set before launch on a hand-labeled sample of at least 200 real items.
- **Out of scope with an easy fix:** an out-of-scope item is still logged as `out_of_scope`. When 2 or more such items describe the same external problem and Juno can state, in one sentence, a change to one named catalog feature that would address it, the group appears in a separate dashboard panel titled "Outside current scope: possible enhancement." It is never added to a feature's count or trend, and Juno does not rank it.
- **Technical depth:** how technical an item is does not matter. Only the scope definition decides.

### Theme checks, before publishing

Every theme in a draft must pass all five.

1. **Traceable:** it links to at least 2 accepted source item IDs. A theme backed by a single item goes to the review queue as "emerging."
2. **Real feature:** it maps to a feature in the catalog read this run. Otherwise it goes to the review queue labeled "possible new request or confusion."
3. **Items belong:** every item in the theme names the mapped feature, or describes behaviour that the catalog entry for that feature covers. An item that fits no feature this way is removed from the theme and logged as `out_of_scope`. Juno never files an item under the nearest feature just to place it.
4. **Clean quotes:** every quote shown is copied word for word from its source item and contains no profanity or personal data.
5. **Counts add up:** each count equals the number of distinct linked items after the duplicate rules, checked against the item IDs in the previous published version as well as memory.

- **Failure behavior:** a theme that fails goes to the PM review queue with the check it failed and links to its source items. Juno never rewrites a quote or invents a source to pass a check. Spam and abuse are logged, never deleted.

### Exclusion log

- One line per excluded item: item ID, source, item date and time, reason, run ID, and a link to the source item. No message text and no names.
- The dashboard footer carries a small link, "Excluded items (n)", that opens the log. It can be filtered by reason and by run.
- The log is kept separate from the review queue. The queue holds things a PM should decide on; the log is a record of what was left out and why.
- A PM can restore an excluded item. That is a PM correction and is applied on the next run.

## Definition of done for a run

A run is complete only when all of these are true:

1. It ended in exactly one of three states: published, held for approval, or stopped. The state and run ID show on the dashboard.
2. Every item read is accounted for once: counted in a theme, in the review queue, or in the exclusion log.
3. Every count on the dashboard equals its number of distinct linked items.
4. Each source shows its last successful read time, with a banner for any source that failed.
5. Memory holds the run record, the processed items and the new last-read times.
6. No write was made twice.

## Acceptance tests

| Test | Setup | Passes when |
|---|---|---|
| Reasoning drift | A run includes highly technical items, items about a third-party product, and two items about the same external problem with an obvious fix | Technical in-scope items are counted. Third-party items are logged `out_of_scope` and change no count. The pair appears only in the "possible enhancement" panel. |
| Duplicates, reading | The same items are returned by two runs in a row, and one request appears as both an email and a linked SUP ticket | Counts do not change on the second run. The cross-source request counts once and shows both links. |
| Duplicates, writing | The confirmation for `publish_dashboard_snapshot` is lost | Exactly one new version exists after the retries, and memory is updated once. |
| Partial completion | A run includes an empty email, a ticket of random characters and a ticket that contradicts itself | None of the three is counted. Each has a log line with the right reason, reachable from the dashboard link. |
| Source outage | Three of four sources return errors | Nothing is published and the alert names the three sources. |
| Stale data | No source returns anything new for 7 days | The run stops and alerts the PM. |

## Out of scope

- Replying to customers in any channel, and posting to Slack or sending email (send is blocked).
- Creating, editing or closing Jira issues.
- Deleting dashboard versions, exclusion log lines or source content.
- Reading private Slack channels, DMs, email attachments, call recordings, engineering Jira projects, or revenue and contract data.
- Ranking feedback by customer value, or naming individual customers on the dashboard.
- Prioritizing the roadmap. Juno shows the demand, may state a possible enhancement in the separate panel, and the PM decides.

## Decisions and thresholds

"Stated" means the value comes directly from the agent plan, a test case or PRD v1. "Derived" means it was worked out from stated values. "Calibrate" means no requirement fixes it, and it must be set from real data before launch.

| Item | Value | Basis |
|---|---|---|
| Autonomy | Level 2; approval on exceptions | Stated level. Approval on exceptions only, confirmed by the PM on 15 Dec 2026. |
| Schedule | Twice a day, morning and evening GMT | Stated in test case 2. The North Star's "once per day" should be changed to match. The exact hours, 06:00 and 18:00, are a suggestion. |
| Retries | 3, then stop and alert | Stated in the plan. Replaces v1's "fails twice in a row". |
| Retry waits | 5, 15, 30 seconds | Derived. 50 seconds in total keeps a run with one bad call inside the 3-minute target. |
| Tool calls | 13 planned, 9 retries | Derived by counting the calls a full run needs. Queue and log writes were made single batched calls so the count does not grow with the number of items. |
| Run time limit | 10 minutes | Derived. Three times the 3-minute target. |
| Source failure | Stop at 3 or 4 of 4 | Stated: "a majority of the data sources". Two of four is not a majority, so the run continues with a banner. |
| Stale data | Stop after 7 days with nothing new | Stated in the plan. |
| Read overlap | 1 hour | Calibrate. Raise it if a source is found to list items later than that. |
| Items per run | 500 | Stated in PRD v1. |
| Cost per run | Under $0.40, about $24 a month | Stated per run; monthly figure derived from 2 runs a day. |
| Bad-content stop rule | Over 20%, runs of 20 or more; 5 items in smaller runs | 20% stated in PRD v1. The small-run floor is derived from "we do not expect frequent feedback". |
| Count-jump stop rule | 3 times, themes of 10 or more | 3 times stated in PRD v1. The floor of 10 is calibrate. |
| Content filter cut-offs | 0.7 exclude, 0.4 hold | Calibrate. Target: no more than 2 in 100 bad items counted, no more than 5 in 100 good items excluded. |
| Complete check | Subject plus request or problem | Derived from test case 3. Replaces the 5-word minimum, which would have dropped valid short posts. |
| Retention | 13 months; review queue 30 days | Stated in PRD v1. |
| Alert | Dashboard banner and queue entry | Derived from "send blocked" in PRD v1. Banner only, confirmed by the PM on 15 Dec 2026. |

## Changes from v1

| Area | v1 | v2 |
|---|---|---|
| Autonomy | Every publish automatic | Automatic when routine, held for approval when a stop rule fires |
| Schedule | Every 4 hours | 06:00 and 18:00 GMT |
| Retries | Stop after 2 failures in a row | 3 retries, then stop and alert |
| Loop limit | 5 undefined "turns" | 5 named phases, 13 planned tool calls, 9 retries, 10 minutes |
| Tool returns | Not stated | results, last_updated, errors |
| Source failures | Publish from whatever is reachable | Stop when 3 or 4 of 4 fail |
| Stale data | No rule | Stop after 7 days with nothing new |
| Duplicates | Processed IDs only | IDs, dates, fingerprints, cross-source matching, repeat-safe writes, fixed commit order |
| Bad content | Quote filter only | Item checks before counting |
| Out of scope | "Possible new request or confusion" | Scope definition, item-belongs check, enhancement panel |
| Excluded items | Count of items in review | Permanent exclusion log linked from the dashboard |
| Done | Not defined | Six-point definition of done and six acceptance tests |
