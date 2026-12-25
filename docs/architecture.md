# ReworkRadar: proposed AWS architecture

ReworkRadar runs on AWS so each firm's client work stays confidential and isolated, feedback is processed as it arrives, and every classification traces back to the comment and version behind it.

## Request flow

1. Projects and inboxes
2. Amazon S3
3. AWS Glue
4. Comprehend
5. Bedrock
6. DynamoDB
7. Lead review
8. QuickSight

## Services

### Amazon S3

**Role:** Store versions and feedback

Keeps project file metadata, feedback exports and time records with encryption, versioning and per-firm prefixes.

### AWS Glue

**Role:** Link project records

Runs jobs that match versions, comments and time entries to each deliverable and build the project timeline.

### Amazon Comprehend

**Role:** Classify feedback

Custom classifiers trained on reviewed examples label each comment by likely revision cause, with a confidence score.

### Amazon Bedrock

**Role:** Compare requests with the brief

Compares new requests with the agreed brief to flag possible scope changes, and drafts retrospective summaries for a lead to edit.

### Amazon DynamoDB

**Role:** Keep classifications and decisions

Stores revision labels, lead confirmations, scope flags and audit events with fast reads for the workspace.

### Amazon QuickSight

**Role:** Practice dashboards

Powers dashboards for delivery and finance leads showing rework hours by cause, client and project type.

## Principles

- **Client work stays confidential**. Each firm's data is isolated, encrypted and kept in the AWS region agreed with the customer.
- **Every label is traceable**. Each classification links to the comment, version and time entries behind it.
- **Causes, not blame**. Data is modelled at revision and project level, never as individual performance scores.

## Safeguards

- **Leads decide**. ReworkRadar classifies and flags. Project leads confirm causes and decide what to raise with a client or team.
- **No performance scoring**. Internal errors are tracked to improve process, not to rank or discipline individual staff.
- **Evidence on every label**. Each classification quotes the feedback and shows the version and time it relates to.
- **Confidential by design**. Role-based access, encryption and a full log of who viewed and changed what.

## MVP scope

We start with five to ten current projects. Your team shares project folders, feedback threads and time records; ReworkRadar classifies revisions and flags scope drift, and your leads review the results with us each week.

- Version, feedback and time import
- Revision-cause classification
- Rework hours by cause
- Scope drift flags
- Pilot rework report
