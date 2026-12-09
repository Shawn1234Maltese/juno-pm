<!-- This PRD was enhanced with Lovable and uploaded directly into GitHub from Lovable -->

# AI PRD · Juno

## Problem & user

RocketShip product managers make roadmap calls on customer feedback that is spread across four places: Slack, the support inbox, the public help board, and Jira support tickets. Nobody reads all of it, so requests get counted twice or missed, and the loudest channel wins. Juno reads every new piece of feedback on a schedule, groups it by feature or capability, and updates one web dashboard that shows what customers are asking for, how often, and whether it is rising or falling. The user is the PM who owns a product area. Their manager and the support leads read the dashboard too.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | New items since the last run from four sources (Slack feedback channels, the support inbox, the help board, Jira support tickets), checked against the live product feature catalog |
| 02 Tools | Read the four sources and the catalog, draft a dashboard update, write a versioned dashboard snapshot, write to the review queue. Nothing that messages a customer or a colleague |
| 03 Loop | One run per refresh, at most 5 turns, then hand back to a person |
| 04 Memory | Team scope: the record of items already processed, past dashboard versions, and PM corrections to themes |
| 05 Permissions | read auto · draft auto · write auto (dashboard snapshot and review queue only) · send blocked |
| 06 Verification | Each theme must trace to real source items and a catalog feature, and must pass a content filter. Failures go to a review queue, never onto the dashboard |

## 01 Context · Data Requirements

- **Required sources:**
  - **Slack:** the public channels #customer-feedback, #sales-field-notes and #support-escalations. Messages and thread replies only.
  - **Support inbox:** emails to support@rocketship.com, using the subject line and the customer's first message. Quoted reply chains and signatures are removed.
  - **Help board:** public posts, comments and upvote counts.
  - **Jira:** issues in the SUP (Support) project, using the summary, description, labels and linked customer account.
  - **Product feature catalog:** the live list of shipped and planned features, read at the start of every run. Juno uses it to match feedback to a real feature and to flag mentions of features that do not exist.
- **Deliberate exclusions:**
  - **Private Slack channels and DMs:** people did not post there expecting it to be aggregated.
  - **Email attachments and call recordings:** high cost and high privacy risk for little extra signal in V1.
  - **Engineering Jira projects:** these hold internal bug work, not customer voice, and would inflate counts.
  - **Customer revenue and contract data:** the dashboard measures demand, not account value. Mixing them in would quietly let big accounts outvote everyone else.
  - **Names and email addresses:** removed before analysis. The dashboard shows counts and anonymized quotes, never who said it.
- **How fresh it must be:** the dashboard refreshes every 4 hours on a schedule, and a PM can trigger a refresh by hand. New feedback appears on the dashboard within 4 hours of being posted. The feature catalog is read live on every run, never from a cache.
- **When a source is unreachable:** Juno still updates from the sources it can reach, and puts a banner on the dashboard naming the missing source and when it was last read successfully. Trends for that source are frozen, not shown as falling to zero. If the feature catalog is unreachable, the run stops and nothing is published, because without the catalog Juno cannot tell real features from invented ones.

## 02 Tools · System Capabilities

- **The verb list:**
  - `read_slack(channels, since)` — READ
  - `read_support_inbox(since)` — READ
  - `read_help_board(since)` — READ
  - `read_jira_tickets(project="SUP", since)` — READ
  - `read_feature_catalog()` — READ
  - `read_memory()`: processed-item IDs, the current themes, and PM corrections — READ
  - `cluster_feedback(items)`: groups items by feature and theme and computes counts and trends — DRAFT
  - `draft_dashboard_update(themes, trends, quotes)` — DRAFT
  - `publish_dashboard_snapshot(draft)`: saves a new numbered version. The previous version is kept and can be restored in one click — WRITE
  - `flag_for_review(item_id, reason)`: adds an item to the PM review queue, off the dashboard — WRITE
  - `update_memory(processed_ids, themes)` — WRITE
- **Deliberate omissions:**
  - **No `reply_to_customer()`:** Juno summarizes customer voice, it does not speak to customers. A wrong reply goes outside the company and cannot be taken back.
  - **No `create_jira_issue()` or `post_to_slack()`:** turning feedback into roadmap work or announcements is the PM's decision, and automated posts would flood channels.
  - **No `delete_dashboard_version()`:** history is the audit trail and the undo button.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** 5 turns per refresh run, typically read, cluster, draft, verify, publish. On turn 5 it publishes only what has passed verification, marks the run "turn limit reached" on the dashboard, and sends the rest to the review queue. Nothing is cut silently.
- **Escalation trigger:** Juno stops and hands back to the PM when any of these happen:
  - The feature catalog is unreachable.
  - The same tool call fails twice in a row.
  - More than 20% of a run's items are flagged by verification, which suggests spam or a broken source.
  - A theme's count moves more than 3x from the previous version. That is either real news or a bug, and a person should look first.
- **Latency and cost target:** this is a background job, so speed matters less than predictability. Most runs finish in under 3 minutes for up to 500 new items. Each run costs under $0.40. At 6 scheduled runs a day that is about $72 a month for one product area.

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - **Team scope (the product area):** the IDs of source items already processed, the current list of themes and which feature each maps to, every published dashboard version, and every PM correction.
  - **Turn scope only:** raw message text, which is discarded when the run ends. Only IDs, counts and the anonymized quotes shown on the dashboard persist.
  - **Never:** anything about individual customers.
- **How long it keeps it:**
  - Processed-item IDs: 13 months, so a year-over-year trend never double-counts an item.
  - Dashboard versions: 13 months.
  - PM corrections: until a PM removes them.
  - The review queue: 30 days, then the item is archived with its reason.
- **Write rules:** a PM correction always wins. If a PM merges two themes, renames one, or moves an item to a different feature, Juno applies that rule on every later run and never undoes it. If Juno's own clustering disagrees, it can suggest a change in the review queue but cannot make it. Model output never overwrites a human edit.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto |
| write | auto (dashboard snapshots, review queue and memory only) |
| send | blocked |

**Justification:**
- **Reads are auto:** they touch only the listed sources and change nothing.
- **Drafts are auto:** a draft no one has seen has harmed no one.
- **Writes are auto, unusually:** the blast radius is an internal dashboard, every publish is a new version that can be restored in one click, and nothing unverified reaches it. If each refresh needed a confirmation click, PMs would stop clicking and the dashboard would go stale, which defeats the product. Auto applies only to the three write tools above.
- **Sends are blocked:** any message to a customer or colleague leaves the dashboard's undo button behind. That is irreversible, so it stays out of V1 whatever the evals show.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** every theme in a draft must pass all four checks before it can be published.
  1. **Traceable:** it links to at least 2 real source item IDs read in this run or held in memory. A theme backed by a single item goes to the review queue as "emerging."
  2. **Real feature:** it maps to a feature in the catalog read this run. A theme about a feature that is not in the catalog never shows up as a product feature. It goes to the review queue labeled "possible new request or confusion."
  3. **Clean:** every quote shown is copied word for word from its source item, and contains no profanity, personal data or nonsense text, according to the content filter.
  4. **Counts add up:** the counts on the dashboard equal the number of linked source items, with no item counted twice.
- **Failure behavior:** anything that fails a check goes to the PM review queue with the check it failed and links to its source items. The dashboard shows how many items are waiting for review, so a failed check is always visible. Juno never rewrites a quote or invents a source to pass a check. Spam and abuse are flagged in the queue, never deleted.

## Out of scope

- Replying to customers in any channel, and posting to Slack or sending email (send is blocked).
- Creating, editing or closing Jira issues.
- Deleting dashboard versions or source content.
- Reading private Slack channels, DMs, email attachments, call recordings, engineering Jira projects, or revenue and contract data.
- Ranking feedback by customer value, or naming individual customers on the dashboard.
- Prioritizing the roadmap. Juno shows the demand and the PM decides.
