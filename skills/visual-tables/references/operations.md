# Operational tables

The examples below use hypothetical organizations and policies. Replace their dates, responsibilities, thresholds, and rules with facts supplied for the user's task.

## Schedule or availability grid

A laboratory has one training room. Staff need to look up whether the room is open for booking during two dates in May.

| Local time (Pacific) | Monday, May 4, 2026 | Tuesday, May 5, 2026 |
|---|---|---|
| 09:00–11:00 | Available | Reserved |
| 11:00–13:00 | Closed for maintenance | Available |

Both headers determine the meaning of “Available.” Keep time slots in sequence and supply the time zone when readers work across locations. If activities start at irregular times or overlap, use an event list with start, end and location instead of forcing entries into equal slots. W3C's delivery schedule demonstrates why a screen reader needs the day and time slot associated with each cell. [W3C delivery schedule](https://www.w3.org/WAI/tutorials/tables/two-headers/)

## Decision rules or eligibility conditions

A training center has a stated enrollment policy. Completing the prerequisite is mandatory. Eligible students receive a seat when one is available and otherwise join the waiting list.

| Prerequisite completed | Seat available | Registrar's action |
|---|---|---|
| No | Either yes or no | Return the application with the prerequisite instructions. |
| Yes | Yes | Enroll the applicant. |
| Yes | No | Add the applicant to the waiting list. |

List the conditions that can change the outcome. “Either yes or no” means that the known seat condition cannot change the first action. Unknown prerequisite status is a different case. If the policy does not say what the registrar should do with an incomplete record, identify the missing rule. For numerical rules, check the outcomes immediately below, at, and above each threshold. Where rules overlap, use the source's stated precedence or flag the conflict. [ISTQB on decision table testing](https://glossary.istqb.org/en_US/term/decision-table-testing)

## Handoff, actions and owners

A coordinator is preparing a room for a July 10 workshop. As of July 6, the venue has offered two rooms but has not confirmed which one the group can use.

| Work item | Owner | Status on July 6 | Next action or dependency | Due |
|---|---|---|---|---|
| Confirm room | Venue coordinator | Awaiting venue reply | Obtain written confirmation of the room number. | July 7 |
| Send attendee directions | Program assistant | Waiting for room number | Email directions after the coordinator confirms the room. | July 8 |

Give each row an action with a responsible person or role. A single status such as “in progress” can hide whether the owner can act. The second row identifies the event that releases the assistant's work. When the source lists several participants, distinguish ownership from consultation. A proposed owner or deadline should be labeled as proposed. If the user needs to trace a branching process across roles, a separate workflow diagram can answer that additional question.

## Budget or reconciliation

A team has two approved expense categories for an event. The reader wants to reconcile actual spending against the approved amounts. The variance below equals spending minus budget.

| Expense | Approved budget (USD) | Recorded spending (USD) | Variance (USD) |
|---|---:|---:|---:|
| Room rental | 600 | 550 | −50 |
| Printing | 100 | 130 | +30 |
| Total | 700 | 680 | −20 |

State the sign convention so that a negative variance has a clear meaning. The event remained 20 dollars under budget because the 50 dollars saved on the room exceeded the 30-dollar printing overrun. Where a source tracks estimated, committed, and paid amounts, identify which stage the table measures. Adding commitments to paid amounts can count the same purchase twice.

## Requirement-to-test traceability

A team is checking a specification for an invoice export. Acceptance requires a successful test run against the named build.

| Requirement | Acceptance test | Evidence for build 18 |
|---|---|---|
| R1. Export totals with two decimal places. | T2. Export a total of 8 and inspect the output. | Passed. The run recorded `8.00`. |
| R2. Include the supplier identifier in each row. | T3. Export invoices from two suppliers and compare their identifiers. | Test defined. No run recorded. |

Stable identifiers let readers follow a requirement into a test and its recorded result. A linked test design establishes intended coverage. Only execution evidence can establish the outcome on this build. If one test covers several requirements, allow repeated test identifiers or use one row per requirement–test pair. A dense matrix can use short statuses, provided its key distinguishes planned, passed, failed, and untested.
