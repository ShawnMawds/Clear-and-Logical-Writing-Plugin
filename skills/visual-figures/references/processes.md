# Processes, interactions, and decisions

The examples are hypothetical except for the published PRISMA guidance. Choose the representation that answers the reader's specific question about the process.

## 1. Workflow with branches and rework

Use a workflow to trace one item through actions and outcomes. Name the item at entry, label each branch condition, and draw a return arrow to the step that must actually be repeated. If the route with missing information can end in abandonment, draw that outcome only when the source establishes it.

A conference desk checks each registration request for a signed consent form. The desk returns incomplete requests to the applicant, who may resubmit them. The desk issues a registration number after a complete request passes the check.

```mermaid
flowchart TD
    A["Desk receives request"] --> B{"Consent form present"}
    B -->|"Yes"| C["Desk issues registration number"]
    B -->|"No"| D["Desk requests missing form"]
    D -->|"Applicant resubmits"| A
```

Ending the missing-form branch at “Registration declined” would make a correctable omission appear final. The return path shows that the registration desk checks the resubmission before issuing a number. A note can explain any response deadline the source supplies.

## 2. Decision tree

Use a decision tree when readers must apply successive conditions to reach a recommendation or classification. Choose testable conditions, state their order, and label terminal actions. Specify where an unknown answer goes if the supplied policy gives an instruction. An unexplained blank branch leaves readers unable to apply the rule.

Suppose a course accepts resubmissions before the deadline. After the deadline, a student needs an approved extension covering the submission date. The first decision tests whether the submission arrived on time. An on-time submission is accepted. A late submission leads to the extension check. A covered date leads to acceptance, and a confirmed absence of coverage leads to referral under the late-work policy. If approval status is still unknown, label that outcome “await confirmation” only if the policy permits a hold. Otherwise identify the missing rule.

A branch labeled “extension requested” changes the decision because a request does not establish approval. A decision tree preserves the order in which the two conditions determine the outcome. A decision table is easier to search if the reader already knows all the conditions and only needs the corresponding action.

## 3. Swimlane diagram

Use lanes to show who performs a task and where responsibility changes. Give each lane a consistent meaning, such as one role, team, or department. Place each action in the responsible party's lane. Label the item crossing the boundary if the handoff could otherwise be misread. A cross-functional map is particularly useful for locating repeated handoffs. [AHRQ, Job Aid: Process Mapping](https://www.ahrq.gov/sites/default/files/wysiwyg/ncepcr/resources/job-aid-process-mapping.pdf)

A clerk finds a supplier invoice whose number matches a paid invoice. The clerk sends the invoice pair to a supervisor. The supervisor checks both documents and either releases the new invoice or places it on hold.

```mermaid
flowchart TD
    subgraph clerk["Accounts payable clerk"]
        A["Find matching invoice number"] --> B["Send both invoices"]
    end
    subgraph supervisor["Accounts payable supervisor"]
        C{"Same charge on both invoices"} -->|"Confirmed"| D["Place new invoice on hold"]
        C -->|"Different charges"| E["Release new invoice"]
    end
    B -->|"Invoice pair"| C
```

Putting “Place new invoice on hold” in the clerk's lane would attribute authority to the wrong person. Giving the supervisor both documents explains what evidence the supervisor has for deciding.

## 4. Sequence diagram

Use a sequence diagram when readers need the order of messages among named participants. Give each participant a lifeline. Label a message with what the sender requests or delivers. Keep the vertical order of events meaningful. Equal spacing between messages carries no timing information unless the figure specifies a time scale. [IBM, Lifelines in UML diagrams](https://www.ibm.com/docs/en/dma?topic=diagrams-lifelines-in-uml)

A client submits a document to an indexing service. The service queues the document and acknowledges receipt before a worker finishes indexing. A receipt only confirms that the service accepted the submission.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Indexing service
    participant W as Indexing worker
    C->>S: Submit document
    S->>S: Queue document
    S-->>C: Return submission ID
    W->>S: Request queued document
    S-->>W: Send document
    W->>S: Report completed index
```

A single return message labeled “Success” would let readers confuse acceptance with completion. Two named events establish when the client can rely on each result. Draw a failure or timeout branch only when it changes the account and the source supplies its behavior.

## 5. State-transition diagram

Use states for conditions that persist and transitions for events that change them. Anchor the drawing to one entity. Name the initial state, permitted transitions, and outcomes within the chosen scope. A state such as “Under review” can persist for days. An action such as “Assign reviewer” describes an event.

An issue in a hypothetical editorial tracker starts as a draft. Submission moves it into review. Approval closes it. A requested correction returns it to draft, where the author can change it and resubmit.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview: Author submits
    InReview --> Draft: Editor requests changes
    InReview --> Closed: Editor approves
    Closed --> [*]
```

An arrow directly from Draft to Closed would authorize an undocumented route around review. The reader should be able to trace both the successful submission and the resubmission cycle. If reopening a closed issue belongs to another workflow, say where this figure ends.

## 6. Prerequisite and dependency diagram

Use a dependency diagram when one task needs the output of another. Define the direction of each edge. Draw an edge only for a real prerequisite. Horizontal placement alone gives no evidence of sequence or of staff availability. A calculated completion time depends on durations, calendars, capacity and the work's dependencies. [U.S. Government Accountability Office, Schedule Assessment Guide](https://www.gao.gov/assets/gao-16-89g.pdf)

Suppose a team needs repository access before it can select a sample. The team can prepare its coding guide independently using public examples. Coding the private sample requires both the selected sample and the guide. Analysis requires the completed coding.

```mermaid
flowchart TD
    A["Repository access approved"] --> B["Select sample"]
    B -->|"Selected sample"| D["Code records"]
    C["Prepare coding guide"] -->|"Coding guide"| D
    D -->|"Completed labels"| E["Analyze results"]
```

A single chain that puts preparation of the guide after sample selection would create a false dependency. The two incoming edges show why coding must wait for both outputs and why guide preparation may start earlier.

## 7. Study selection and attrition

Use a selection diagram when readers must account for records that continue or leave at each stage. Identify the unit in each box. A search record is a database entry, a report is a document, and one study may have several reports. Subtract counts within a stage only when the categories are disjoint and use the same unit. Preserve an unexplained discrepancy as an open issue in the supplied data.

The published PRISMA 2020 flow diagram places duplicates removed before screening on a different path from reports reviewers could not retrieve and reports they evaluated and excluded. Its templates differ for new and updated reviews and according to the search sources used. Use the appropriate template when a formal PRISMA diagram is requested. [PRISMA flow diagrams](https://www.prisma-statement.org/prisma-2020-flow-diagram) · [Explanation and elaboration, item 16a](https://pmc.ncbi.nlm.nih.gov/articles/PMC8005925/)

In an illustrative review, 50 search records include 5 duplicates. Reviewers screen the remaining 45 and exclude 30 on title and abstract. They seek 15 reports, cannot obtain 2, read 13, and exclude 4 because the study design is ineligible. Nine reports remain. Suppose two of the nine reports describe the same study and the other seven each describe a different study. The final boxes may then report nine included reports and eight included studies.

Combining the two unobtainable reports with the four ineligible reports would imply that reviewers assessed all six for eligibility. Separate branches preserve what the reviewers knew at each stage. An accessibility description can follow the surviving path in order and state the number and reason at each exit.
