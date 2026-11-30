# Systems, data, and concepts

The examples are hypothetical. Each draws a different kind of relationship. Before choosing a layout, write down one connection in plain English. “The worker sends a message to the service,” “the step uses a dataset,” and “a subtype belongs to a category” each require a different reading of an arrow.

## 1. System context

Use a context diagram to show people and external systems that directly interact with the system in scope. Treat the system as one unit. Identify the boundary through a clear system name or enclosure and label the relationships from the reader's perspective. A component view can supply implementation details when the reader needs them. [C4, System context diagram](https://c4model.com/diagrams/system-context) · [C4, Notation](https://c4model.com/diagrams/notation)

A library patron uses a reservation service to hold a book. The service checks the lending catalog and asks an email service to send confirmation to the patron.

```mermaid
flowchart TD
    P["Library patron"] -->|"Requests a hold"| R["Reservation service"]
    R -->|"Checks copies available"| C["Lending catalog"]
    R -->|"Requests hold confirmation"| E["Email service"]
    E -->|"Sends confirmation"| P
```

Adding “Submit button” beside the lending catalog would mix an interface control with an independent system. A reader of this view can identify who requests the hold and which other systems the service relies on.

## 2. Internal components

Use a component diagram to explain how one selected software unit divides responsibility internally. Name the unit before drawing its contents. Give each component a responsibility and show what passes across its boundary. External systems can appear outside the enclosure if they directly interact with a component. In C4 terminology, a component view describes the components inside one container, such as a server application. [C4, Component diagram](https://c4model.com/diagrams/component)

Inside the library's reservation server, a request handler accepts a patron's request. An availability checker asks the external lending catalog for available copies. After the checker confirms availability, a hold writer records the reservation and a notification component asks the external mail service to send a confirmation. If the reader needs to see both successful and rejected attempts in execution order, use a sequence or workflow diagram for that separate question.

For the component figure, put the handler, checker, hold writer and notification component inside the server boundary. Put the catalog and mail service outside it. Label the connection from checker to catalog “queries available copies.” Omitting the boundary would make it unclear whether the reservation team maintains the catalog. Grouping a mail icon, a button, and a database under a single “Processing” box would obscure which component actually records the hold.

## 3. Data flow and provenance

Use data-flow figures when the reader needs to know which data a transformation consumes and which records it produces. Distinguish datasets from transformations through words or a small shape key. Label a join with the matching identifier if the method depends on it. Label the unit after a filter, aggregation, deduplication, or one-to-many expansion.

Suppose a test corpus contains known truth labels and text identifiers. A factuality classifier assigns each text a predicted label for RQ1. Analysts join the predictions to the known labels using the text identifier. They select the false texts the classifier marked true and examine their editing characteristics for RQ2.

```mermaid
flowchart TD
    A["Test texts with IDs"] --> B["Classifier predicts labels"]
    B -->|"IDs and predictions"| D["Match prediction to known label"]
    C["Known labels with IDs"] --> D
    D -->|"Known false and predicted true"| E["Analyze editing characteristics"]
```

The last arrow identifies which texts reach the second analysis. Connecting the full test set directly to that analysis would imply a different study population. If authors compare missed cases with a control group, add that separate input and specify how they selected it.

## 4. Classification hierarchy

Use a hierarchy when the relationship between a parent and child has a consistent meaning. Specify the basis for classification, such as ownership, document type, or mutually exclusive labels in a particular codebook. Distinguish an illustrative subset from an exhaustive list. When an item can belong to multiple categories, show multiple membership explicitly or use a table with separate attributes.

Suppose a research team defines a coding scheme for requirement edits. The first division is by whether an edit changes required behavior. A behavior-changing edit adds, removes, or modifies a required behavior. A behavior-preserving edit clarifies wording or corrects a typographical error. For this example the team has fixed one primary label per edit and has defined rules for edits involving multiple changes.

The figure can put “Requirement edit” at the root, the two first-level categories below it, and their subtypes one level lower. Use one relationship label in the key: every branch points to a narrower category under this codebook. Putting “developer” beside “clarification” mixes authorship and edit type. If the study needs both attributes, give authorship a second field so a human-authored clarification remains expressible.

## 5. Concept or relationship map

Use a concept map when several kinds of relationships matter. A labeled link between two concepts should read as a statement the source supports. A pair of adjacent boxes labeled “coverage” and “quality” leaves the asserted relationship unspecified. The IHMC account of concept mapping explains how a linking phrase turns a pair of concepts into a proposition. [Novak and Cañas, The Theory Underlying Concept Maps](https://cmap.ihmc.us/docs/theory-of-concept-maps.php)

Suppose a course teaches the relation between a software requirement, an acceptance criterion, a test case, and an observation from a test run. A requirement specifies expected behavior. An acceptance criterion defines a condition used to judge that behavior. A test case exercises the condition. A test run produces an observation that can be evaluated against the criterion.

Draw the acceptance criterion at the center. Connect the test case to it with “exercises,” the criterion to the requirement with “defines an acceptance condition for,” and the observed outcome to the criterion with “is compared with.” An arrow from a passing test case to “software is correct” would assert more than the example establishes. The actual relationships explain why a passing observation supports a conclusion about the tested condition.
