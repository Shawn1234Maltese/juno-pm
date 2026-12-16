# Agent Control Panel · Juno 

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** based on the input gathered from the various sources, propose an update to the dashboard by highlighting any changes from the previous version.  Do this before updating the version of the dashboard and get explicit human permission

**Loop shape:** ReAct

**Failure modes to watch:** Reasoning Drift, Duplicates, Partial Completion

## Control Panel

**Stop condition:** Stop after 3 retries and alert the human

**Tool output shape:** Every tool returns the results, date of last update, and errors

**Confidence threshold:** stop if a majority of the data sources return errors.  Stop if there are no updates to results after 1 week.

**North Star:** The Juno product updates a dashboard based on feedback from various sources.  It automatically checks for updates from the sources once per day.  It presents this in a way the highlights trends and insights in an actionable way.

## Test Cases

### Reasoning Drift

**Situation:** The feedback from the project may get very technical or stray into areas that are beyond the scope of the product.   Therefore, Juno may accidentally start to highlight issues that are not relevant to the product

**What should happen:** Feedback that is clearly outside the scope of the product should be noted as such and not included in the trends/insights unless there is a simple way to solve this external problem with an enhancement to the product

**Result:** It did not go as it should.

**PRD section to tighten:** 06 Verification: add an item-to-feature relevance check and an "out of scope" reason. Out of scope: state whether Juno may suggest enhancements.

### Duplicates

**Situation:** Whether reading from the source feedback material or writing to the dashboard, in some cases the agent may not receive the proper feedback that the action has been completed and make additional  attempts to repeat the action.

**What should happen:** To avoid duplicate material, the agent should track actions.  For the actions related to reading the source feedback material, the agent should keep a record of the last date and time of the particular  feedback content.  This will avoid the case where the agent may accidentally "count" the feedback twice.  In addition, because we do not expect frequent feedback, the agent only needs to check source twice, once in the morning GMT and once in the evening GMT.  For actions related to writing to the dashboard, the agent should keep track of the dates and times of the source material and check to make sure that the same source material is not being incorporated into the dashboard more than once.  In addition, as with read actions, we do not expect frequent feedback, the agent only needs to check source twice, once in the morning GMT and once in the evening GMT.

**Result:** It did not go as it should.

**PRD section to tighten:** 04 Memory: store a last-read date and time per source, and a run ID. 02 Tools: make writes safe to repeat and define return values. 01 Context: settle one schedule. 03 Loop: one retry limit.

### Partial Completion

**Situation:** Since the dashboard is built from the content in the source feedback, there may be cases where the feedback content is incomplete, non-sensical, or internally inconsistent.

**What should happen:** In situations where there are problems with the source content (such as incomplete, non-sensical, or internally inconsistent), the content should not be used in updating the dashboard.  The agent should keep a running log, accessible from a small clickable link in the dashboard, which lists the feedback content which has been excluded from the dashboard and why it was excluded.

**Result:** It did not go as it should.

**PRD section to tighten:** 06 Verification: add an item-level completeness and consistency check before clustering. Add a permanent exclusion log linked from the dashboard.
