# Configuration-Driven Workflow Orchestration Platform

## Complete Requirements and AI-Copilot Handoff

**Purpose:** Give another AI coding assistant or engineering team the
complete business context, requirements, proposed architecture, UI
scope, safety requirements, and implementation expectations for a
reusable workflow orchestration platform in Spring Boot.

**Status:** Architecture and requirements brief. Items requiring
confirmation are explicitly listed in Section 24. Do not invent missing
business/API details.

------------------------------------------------------------------------

## 1. Executive summary

Build a reusable, configuration-driven workflow orchestration platform
inside an existing Spring Boot application.

The immediate use case is automating manual operational activities
around a holiday such as Good Friday. The solution must not be
hard-coded for Good Friday. It must support multiple independently
configurable workflows for holiday processing, month-end/year-end
operations, settlement activities, file movements, and other business
processes.

Authorized users configure workflow definitions through a UI. The engine
executes configured steps in order or according to dependencies and
conditions. A step can execute automatically or pause for human action
and approval.

The platform must provide:

-   Workflow definition and version management.
-   Reusable, registered action types.
-   Rule and condition evaluation.
-   Sequential and dependency-based execution, including conditional
    branching.
-   Automatic and manual steps.
-   Durable execution state across restarts and pod replacement.
-   Retry and resume from a failed step.
-   Human approval gates.
-   Step-level and workflow-level cancellation.
-   Execution monitoring and audit history.
-   Integration with REST APIs, S3, SFTP, file-processing components,
    and approved business services.
-   Idempotency, duplicate prevention, reconciliation, and safe
    recovery.

**Core principle:** Separate workflow definition, workflow execution,
and workflow monitoring.

## 2. Business scenario and current manual process

Let: - `T` = holiday date. - `T-1` = preceding processing date. -
Regions = the applicable business units. - `FFO day` = an existing business
configuration parameter. - `SFTP flag` = a configuration flag
controlling downstream SFTP delivery (`Y` / `N`).

The normal daily cycle generates downstream files for applicable
regions, persists files in S3, and sends them to downstream systems
through SFTP.

### 2.1 T-1 activities

1.  Update the `FFO day` configuration parameter in the database to
    `T-1`.
    -   An existing API is available for this update.
    -   Call the API rather than directly modifying the database, unless
        the approved integration contract specifies otherwise.
2.  Update regional calendars:
    -   the primary business unit = working day.
    -   one secondary business unit = holiday.
    -   another secondary business unit = holiday.
3.  Read back and verify the calendar states; do not assume that a
    successful update response proves the final state.
4.  Allow the normal daily cycle to complete:
    -   the applicable business units downstream files are generated.
    -   Files are persisted in S3.
    -   Normal downstream processing occurs subject to the SFTP hold.
5.  Hold SFTP delivery for the next day by setting the SFTP flag to `N`.
6.  Verify the effective flag value and its scope.

**Ordering must be confirmed:** Determine whether SFTP must be set to
`N` before the cycle starts, after file generation, or at another point.
If changing the flag triggers a background sender, the workflow must
prevent premature or duplicate delivery.

### 2.2 T-day activities

1.  Confirm `T` is the intended holiday date.
2.  Only the primary business unit is opened for the day.
3.  the primary business unit receives funds and its normal cycle completes.
4.  The cycle generates the current-day the primary business unit downstream file.
5.  Download the previous-day (`T-1`) downstream file containing the
    required one secondary business unit and another secondary business unit data.
6.  Extract or fetch the one secondary business unit and another secondary business unit data from that previous-day
    file.
7.  Append/merge the previous-day one secondary business unit and another secondary business unit data into the
    current-day the primary business unit file according to the agreed file layout and
    business rules.
    -   Preserve current-day the primary business unit data.
    -   the secondary business units sections represent the required previous-day data.
    -   Transformation must be deterministic and auditable.
    -   Do not assume byte concatenation is valid; use format-aware
        parsing and serialization if required.
8.  Validate the combined file.
9.  Pause for a user to inspect and approve the output.
10. Only after approval:
    -   Upload the approved output to S3.
    -   Enable SFTP by setting the flag to `Y`, if that is the confirmed
        release mechanism.
    -   Send the file downstream using SFTP or trigger the existing
        sender.
    -   Verify delivery using an acknowledgement, remote-file check, or
        transfer result.
11. Record outcome and evidence in the workflow audit history.

**Critical release gate:** No downstream release action may execute
before the combined file is validated and approved. Confirm whether
enabling `Y` itself triggers transmission or merely permits a separate
sender.

## 3. Goals and non-goals

### Goals

1.  Create a generic engine reusable by many workflows.
2.  Let authorized users configure workflows without writing Java for
    every new workflow.
3.  Provide a controlled catalogue of action types; developers can add
    reviewed Java implementations for new capabilities.
4.  Support conditions, dependencies, and branching.
5.  Support automatic and manual steps.
6.  Persist execution state durably.
7.  Retry an individual failed step without blindly repeating completed
    steps.
8.  Pause and resume at approval gates.
9.  Provide operational monitoring and intervention controls.
10. Provide complete auditability for sensitive business operations.

### Initial non-goals

-   An unrestricted scripting platform.
-   Replacing existing daily processing, S3, SFTP, or scheduler
    infrastructure.
-   A full BPMN modelling suite.
-   Arbitrary SQL execution from the UI.
-   User-supplied Java, shell commands, or unrestricted SpEL.
-   A new paid infrastructure dependency before existing options are
    assessed.

## 4. Architecture principles

-   Configuration-driven, not hard-coded.
-   Controlled extensibility through registered action types.
-   Durable state before and after meaningful transitions.
-   At-least-once execution with idempotent side effects; do not promise
    exactly-once execution across external systems.
-   Manual approval is a first-class state.
-   Every workflow run uses an immutable snapshot of a published
    definition version.
-   Fail safely: failures must not accidentally release files or enable
    downstream transmission.
-   Least privilege and separation of duties.
-   Full observability and auditability.
-   No hidden side effects; each action declares its inputs, outputs,
    and effects.

## 5. High-level architecture

``` text
 Workflow Configuration UI
            |
            v
 Workflow Definition API
            |
            v
 Workflow Definition Store
 (definitions, versions, steps, rules)
            |
            v
 Workflow Orchestration Engine <---- Scheduler / Calendar Trigger
            ^                      <---- Manual Trigger API
            |
     +------+------------------+
     |      |          |       |
     v      v          v       v
 Rule    Step State  Approval  Recovery/
 Engine  Manager     Manager   Retry Manager
            |
            v
       Action Dispatcher
            |
    +-------+--------+--------+--------+
    |       |        |        |        |
   REST   Calendar  File      S3      SFTP
   APIs   APIs      Engine    Client  Client
            |
            v
    Existing business services

 Durable relational database:
 definitions, versions, workflow runs, step runs, attempts,
 approvals, events, locks, schedules

 Workflow Monitor UI:
 status, progress, failures, retry, approve, resume, cancel, audit
```

### Components

**Workflow Definition UI** - Create workflow, metadata, triggers, steps,
rules, dependencies, modes, retry policies, and approvals. - Validate
and publish definitions. - View version history and compare versions.

**Workflow Definition API** - Validate definition and action
configuration schemas. - Validate step references and dependency
graph. - Reject invalid cycles unless explicitly supported. - Version
and publish definitions. - Enforce permissions.

**Workflow Execution Engine** - Start workflow instances. - Load
immutable definition snapshot. - Resolve eligible steps and
conditions. - Claim and execute steps. - Persist transitions. - Pause
for approval or external events. - Retry, resume, cancel, and recover.

**Rule Evaluator** - Evaluate declarative, typed, allow-listed
conditions. - Distinguish `MATCH`, `NO_MATCH`, and `ERROR`. - Never
treat evaluation errors as a no-match.

**Action Dispatcher** - Resolve configured action types to registered
Java implementations. - Validate configuration before execution. -
Record input/output references and execution result.

**Workflow Monitor** - Show runs, progress, step attempts, failures,
approvals, files, audit events, and permitted operational actions.

## 6. Workflow definition model

A workflow definition is a versioned template. A workflow instance is
one execution of one specific version.

### Workflow fields

  Field                             Meaning
  --------------------------------- --------------------------------------------------
  `workflowKey`                     Stable key, e.g. `HOLIDAY_REGION_PROCESSING`
  `name`                            Display name
  `description`                     Business explanation
  `category`                        Operations, settlement, holiday, file processing
  `version`                         Immutable version
  `status`                          Draft, Published, Deprecated, Disabled
  `triggerTypes`                    Manual, Scheduled, Event
  `timezone`                        Timezone for date/schedule evaluation
  `effectiveFrom` / `effectiveTo`   Optional validity range
  `createdBy` / `createdAt`         Audit metadata
  `publishedBy` / `publishedAt`     Publication metadata

### Step fields

  Field                  Meaning
  ---------------------- -----------------------------------------------------
  `stepKey`              Stable unique key within workflow
  `name`                 Display name
  `description`          User-facing explanation
  `actionType`           Registered action type
  `actionConfig`         Typed action parameters
  `executionMode`        `AUTOMATIC` or `MANUAL`
  `required`             Whether failure blocks workflow
  `dependsOn`            Prerequisite step keys
  `condition`            Condition required to execute
  `onSuccess`            Next-step policy
  `onFailure`            Failure policy
  `retryPolicy`          Attempts, backoff, eligible errors
  `timeoutSeconds`       Maximum duration
  `approvalPolicy`       Role/count/separation requirements
  `compensationAction`   Optional safe compensation
  `displayOrder`         UI ordering only; not a substitute for dependencies

### Execution modes

`AUTOMATIC`: Engine executes when dependencies and conditions are
satisfied and required locks are held.

`MANUAL`: Engine creates a task and waits for a user. Record
assignee/role, requested action, decision, authenticated user,
timestamp, comments, and evidence.

Manual outcomes: - `WAITING_FOR_USER` - `APPROVED` - `REJECTED` -
`RETURNED_FOR_CORRECTION`

A return for correction must route to a defined rework step or
authorized retry. Never silently overwrite an approved artifact.

### Dependencies and branching

Use a directed acyclic graph (DAG) initially: - A step can depend on one
or more other steps. - Conditions can route execution down different
paths. - Optional non-critical steps may fail without blocking a
business path only when explicitly configured.

Do not rely only on numeric step order.

## 7. Rules and conditions

A rule contains: - Name and stable key. - Description and scope
(workflow or step). - Conditions and evaluation mode. - Match
behavior/result route. - Effective dates and enabled state.

Example:

``` json
{
  "operator": "AND",
  "conditions": [
    {
      "field": "businessDate",
      "operator": "EQUALS",
      "valueRef": "workflowContext.holidayDateMinusOne"
    },
    {
      "field": "region",
      "operator": "IN",
      "value": ["configured business unit", "configured business unit"]
    }
  ]
}
```

Allow-listed typed operators: `EQUALS`, `NOT_EQUALS`, `IN`, `NOT_IN`,
`GREATER_THAN`, `GREATER_THAN_OR_EQUAL`, `LESS_THAN`,
`LESS_THAN_OR_EQUAL`, `EXISTS`, `NOT_EXISTS`, `IS_TRUE`, `IS_FALSE`,
`CONTAINS`, `STARTS_WITH`, `ENDS_WITH`.

Support nested AND/OR groups with limits on nesting depth and number of
conditions.

Each evaluation records rule version, redacted input context, result,
timestamp, explanation, and correlation ID. Outcomes are `MATCH`,
`NO_MATCH`, or `ERROR`.

Do not allow arbitrary Java, SQL, shell commands, or unrestricted SpEL
from the UI.

## 8. Good Friday example workflow

Actual API endpoints, request fields, S3 keys, file formats, and
business validation rules must be provided by the application team.

### T-1 steps

  -------------------------------------------------------------------------
                 \# Step          Action        Mode          Expected
                                                              behavior
  ----------------- ------------- ------------- ------------- -------------
                  1 Validate      Validate T    Automatic     Continue
                    holiday       and T-1                     
                    context                                   

                  2 Update FFO    Call existing Automatic     Continue
                    day           API with T-1                

                  3 Verify FFO    Read back and Automatic     Continue only
                    day           compare                     on exact
                                                              match

                  4 Mark configured business unit       Calendar API  Automatic     Continue
                    working                                   

                  5 Mark configured business unit      Calendar API  Automatic     Continue
                    holiday                                   

                  6 Mark configured business unit       Calendar API  Automatic     Continue
                    holiday                                   

                  7 Verify        Read back all Automatic     Continue only
                    calendars     regions                     on exact
                                                              expected
                                                              states

                  8 Wait for      Completion    Automatic     Continue
                    daily cycle   event or                    
                                  status API                  

                  9 Verify T-1    Check         Automatic     Continue
                    files         all applicable business-unit                   
                                  files in S3                 

                 10 Hold SFTP     Set flag to N Automatic     Continue
                                  at confirmed                
                                  point                       

                 11 Verify SFTP   Read back     Automatic     Complete T-1
                    hold          effective                   phase
                                  value and                   
                                  scope                       
  -------------------------------------------------------------------------

### T-day steps

  ----------------------------------------------------------------------------------
                 \# Step          Action                 Mode          Expected
                                                                       behavior
  ----------------- ------------- ---------------------- ------------- -------------
                  1 Validate      Confirm T              Automatic     Continue
                    holiday                                            
                    context                                            

                  2 Open configured business unit       Calendar/region API    Automatic     Continue
                    region                                             

                  3 Verify region configured business unit working; the secondary business units     Automatic     Continue
                    states        holidays                             

                  4 Wait for configured business unit   Cycle status/event     Automatic     Continue
                    cycle                                              

                  5 Verify configured business unit     Confirm current-day    Automatic     Continue
                    file          file complete                        

                  6 Download      Download T-1 from S3   Automatic     Continue
                    prior-day                                          
                    file                                               

                  7 Extract configured business unit   Parse prior-day file   Automatic     Continue
                    and configured business unit                                             

                  8 Merge file    Combine prior the secondary business units   Automatic     Continue
                                  with current configured business unit                      

                  9 Validate      Schema, totals,        Automatic     Continue only
                    output        counts, duplicates,                  on PASS
                                  business checks                      

                 10 Review output Show file and          Manual        Wait
                                  validation report                    

                 11 Approve       Record decision and    Manual        Continue only
                    output        artifact checksum                    if approved

                 12 Upload        S3 upload              Automatic     Continue
                    approved file                                      

                 13 Verify S3     Key, size,             Automatic     Continue
                    artifact      checksum/ETag as                     
                                  appropriate                          

                 14 Enable SFTP   Set flag Y if          Controlled    Continue
                                  confirmed release                    
                                  mechanism                            

                 15 Verify SFTP   Read back              Automatic     Continue
                    enabled                                            

                 16 Send          SFTP or existing       Automatic     Continue
                    downstream    sender trigger                       

                 17 Verify        Remote                 Automatic     Complete
                    delivery      file/acknowledgement                 
  ----------------------------------------------------------------------------------

### File-processing safety

Confirm: - File format and schema. - Header/trailer structure. - Append
versus parse/merge/re-serialize behavior. - Record ordering. -
Business-date rules for configured business unit versus the secondary business units. - Control totals and record
counts. - Duplicate detection keys. - Encoding, delimiters, line
endings, and character set. - Whether original files remain immutable. -
Maximum file size and processing duration.

Create a new output artifact. Never mutate original inputs in place.

Record provenance: - Source S3 keys and versions/ETags/checksums. -
Source business dates. - Transformation version. - Output checksum. -
Validation report. - Approval identity and timestamp. - Final S3 key. -
SFTP transfer reference.

## 9. State machines

### Workflow states

`CREATED`, `VALIDATING`, `RUNNING`, `WAITING_FOR_APPROVAL`,
`WAITING_FOR_EXTERNAL_EVENT`, `PAUSED`, `RETRY_WAIT`, `COMPLETED`,
`FAILED`, `CANCELLING`, `CANCELLED`, `REJECTED`.

Do not collapse paused, waiting for approval, and failed into one state.

### Step states

`PENDING`, `READY`, `CLAIMED`, `RUNNING`, `WAITING_FOR_USER`,
`WAITING_FOR_EXTERNAL_EVENT`, `RETRY_WAIT`, `SUCCEEDED`, `FAILED`,
`APPROVED`, `REJECTED`, `SKIPPED`, `CANCEL_REQUESTED`, `CANCELLED`.

Validate all state transitions. Each retry creates a new attempt record;
never erase prior failure details.

## 10. Retry, resume, idempotency, and concurrency

### Retry

Each step may configure: - Maximum attempts. - Fixed or exponential
backoff. - Initial and maximum delay. - Retryable and non-retryable
error categories. - Manual retry permission. - Timeout.

Do not blindly retry business validation failures. A failed
control-total check normally requires correction.

### Retry from failed step

1.  Persist failure details and attempt number.
2.  Mark step failed.
3.  Determine whether automatic retry is allowed.
4.  If exhausted, expose manual retry to authorized users.
5.  Create a new attempt.
6.  Re-evaluate preconditions.
7.  Execute only the failed step and explicitly invalidated downstream
    steps.
8.  Preserve completed upstream steps unless their outputs are no longer
    valid.

Before retry, show the user which downstream steps will be rerun or
invalidated.

### Idempotency

Every side-effecting action needs an idempotency strategy: - API update:
use API idempotency key if supported; otherwise
read-before-write/read-after-write. - S3 upload: deterministic key and
checksum; do not silently overwrite an approved artifact. - File
transformation: deterministic output identity based on run, source
checksums, and transformation version. - SFTP: unique transfer ID and
remote-file reconciliation before retry. - Flag update: read current
value, update only if needed, record previous and new values.

Use at-least-once execution plus idempotency, reconciliation, and
duplicate detection. Do not promise exactly-once behavior across
external systems.

### Concurrency and locking

Prevent two runs from changing the same business
date/region/configuration simultaneously.

Possible lock key: `workflowKey + businessDate + regionOrScope`

Use durable locks with owner, lease expiry, and heartbeat. Recover
expired locks safely. Use database constraints/optimistic locking. Do
not rely on in-memory locks or `synchronized`.

### Crash recovery

After restart: - Find non-terminal runs. - Reconcile steps left in
`CLAIMED` or `RUNNING`. - Determine whether external side effects
completed. - Use idempotency keys, status checks, checksums, or
reconciliation before retry. - Resume only when safe. - Audit recovery
actions.

## 11. Cancellation and compensation

Support workflow-level and safe step-level cancellation.

-   Pending steps can generally be cancelled.
-   Running actions may only stop at safe checkpoints.
-   Completed external side effects are not assumed reversible.
-   Record cancellation requests and outcomes.
-   Stop scheduling new steps.
-   Request cancellation of running cancellable steps.
-   Preserve completed side effects and audit records.
-   Execute compensation only when an explicit approved policy exists.
-   Mark workflow cancelled only after reaching a safe terminal state.

Compensation is not rollback. A downstream system may already have
consumed a file.

## 12. Approval and security roles

Suggested roles: - `WORKFLOW_ADMIN`: create/edit definitions and
configure action types. - `WORKFLOW_PUBLISHER`: publish definitions. -
`WORKFLOW_OPERATOR`: start, monitor, pause, retry, request
cancellation. - `WORKFLOW_APPROVER`: approve/reject manual steps. -
`WORKFLOW_AUDITOR`: read-only audit access.

Enforce maker-checker for high-risk workflows. Prevent self-approval
where separation of duties is required. Obtain actor identity from
authenticated security context, not a browser-supplied user ID.

Approval record includes run ID, step ID, definition version, artifact
identifier/checksum, decision, authenticated approver, timestamp,
comment, and audit reference.

If the artifact changes after approval, invalidate approval and require
approval of the new checksum.

## 13. Suggested relational data model

Logical starting point; finalize for the actual database.

### Definition tables

**`WF_DEFINITION`** - `id`, `workflow_key`, `name`, `description`,
`category`, `status`, `created_by`, `created_at`

**`WF_DEFINITION_VERSION`** - `id`, `workflow_definition_id`, `version`,
`definition_json`, `status`, `created_by`, `created_at`, `published_by`,
`published_at`, `effective_from`, `effective_to`

**`WF_ACTION_TYPE`** - `action_type`, `description`, `config_schema`,
`enabled`, `implementation_key`

Action type catalogue should be controlled by deployment/admin
governance, not arbitrary Java class names supplied by users.

### Execution tables

**`WF_INSTANCE`** - `id`, `workflow_key`, `definition_version`,
`business_reference`, `business_date`, `status`, `started_by`,
`started_at`, `completed_at`, `correlation_id`, `context_json`,
`version`

**`WF_STEP_INSTANCE`** - `id`, `workflow_instance_id`, `step_key`,
`step_name`, `status`, `attempt_count`, `started_at`, `completed_at`,
`next_retry_at`, `input_reference`, `output_reference`,
`last_error_code`, `last_error_message`, `version`

**`WF_STEP_ATTEMPT`** - `id`, `step_instance_id`, `attempt_number`,
`status`, `started_at`, `completed_at`, `request_summary`,
`response_summary`, `error_code`, `error_details`, `idempotency_key`,
`correlation_id`

**`WF_APPROVAL`** - `id`, `workflow_instance_id`, `step_instance_id`,
`artifact_reference`, `artifact_checksum`, `decision`, `approver`,
`decision_at`, `comments`

**`WF_EVENT`** - `id`, `workflow_instance_id`, `step_instance_id`,
`event_type`, `event_payload`, `actor`, `created_at`, `correlation_id`

**`WF_LOCK`** - `lock_key`, `owner_id`, `lease_until`, `heartbeat_at`,
`created_at`

**`WF_SCHEDULE`** - `id`, `workflow_key`, `enabled`, `schedule_config`,
`timezone`, `next_fire_at`

Use JSON for flexible versioned configuration where useful. Keep
query-critical execution state, IDs, status, and timestamps in
relational columns.

Index workflow key/business date, instance status/start time, step
status/retry time, instance ID/step key, correlation ID, and lock
key/lease expiry. Add uniqueness constraints to prevent duplicate runs
for defined business keys.

## 14. Spring Boot implementation guidance

### Suggested package structure

``` text
com.company.workflow
  ├── api
  │   ├── WorkflowDefinitionController
  │   ├── WorkflowExecutionController
  │   ├── WorkflowMonitorController
  │   └── WorkflowApprovalController
  ├── application
  │   ├── WorkflowDefinitionService
  │   ├── WorkflowOrchestrator
  │   ├── StepExecutionService
  │   ├── WorkflowRecoveryService
  │   ├── WorkflowRetryService
  │   └── WorkflowCancellationService
  ├── domain
  │   ├── model
  │   ├── state
  │   ├── rule
  │   ├── event
  │   └── policy
  ├── engine
  │   ├── RuleEvaluator
  │   ├── DependencyResolver
  │   ├── ActionDispatcher
  │   ├── StepExecutor
  │   └── WorkflowScheduler
  ├── action
  │   ├── WorkflowAction
  │   ├── RestApiAction
  │   ├── CalendarUpdateAction
  │   ├── FileDownloadAction
  │   ├── FileTransformAction
  │   ├── FileValidationAction
  │   ├── S3UploadAction
  │   ├── SftpTransferAction
  │   └── ManualApprovalAction
  ├── persistence
  │   ├── entity
  │   ├── repository
  │   └── mapper
  ├── security
  ├── observability
  └── configuration
```

### Action interface example

``` java
public interface WorkflowAction<C extends ActionConfig> {
    String actionType();
    Class<C> configClass();
    ActionResult execute(ActionContext context, C config);
}
```

``` java
public record ActionResult(
    ActionOutcome outcome,
    String resultReference,
    Map<String, Object> output,
    String message
) {}

public enum ActionOutcome {
    SUCCESS, WAITING, FAILURE, REJECTED
}
```

Validate action configuration against a schema before execution.
Centralize safe deserialization. Avoid unchecked casts scattered through
the engine.

For long-running operations, use asynchronous/polling or event-driven
contracts rather than holding an HTTP request thread open.

### Action context

May contain: - Workflow instance ID and step instance ID. - Workflow key
and definition version. - Business date. - Correlation and idempotency
IDs. - Validated workflow variables. - Authenticated execution
identity/service identity. - Cancellation checkpoint/token. - References
to prior step outputs.

Do not pass unrestricted application container objects or DB connections
into user-configured actions.

### Transaction boundaries

Never hold a DB transaction open while calling REST, S3, or SFTP.

1.  In a short transaction, claim the step and persist `RUNNING`,
    attempt, and idempotency details.
2.  Commit.
3.  Perform external action.
4.  In a second short transaction, persist result and next state.
5.  If the process crashes between external completion and DB update,
    reconcile the external action before retry.

Use optimistic locking or conditional updates for state transitions.

### Scheduling and workers

The scheduler creates durable workflow instances or due-work records.
Workers claim and execute eligible steps.

Do not use an in-memory queue as the only source of truth.

For multiple Kubernetes replicas: - Use DB-backed claiming/locking or
another approved durable coordination mechanism. - Prevent concurrent
claims of the same step. - Recover expired claims. - Use bounded worker
pools and back-pressure. - Set concurrency limits per workflow and
action type.

A first version can use Spring scheduling plus database polling if
durable claiming, locking, and recovery are implemented. Assess existing
infrastructure before adding a broker.

## 15. UI requirements

### 15.1 Workflow Monitor

List columns: - Workflow name and run ID. - Business date. - Trigger
type and started by. - Start time. - Overall status. - Completed steps /
total steps. - Current step. - Last updated. - Actions.

Filters: - Workflow, date range, status, region, started by, trigger
type.

Actions: - View details. - Start workflow. - Pause/resume. - Retry
failed step. - Approve/reject. - Cancel workflow. - View audit history.

### 15.2 Workflow Run Detail

Show: - Workflow metadata and immutable definition version. - Business
context (T, T-1, regions). - Overall progress. - Step
timeline/dependency graph. - Status, duration, attempt count, and last
result per step. - Input/output references. - Error details and retry
eligibility. - Pending approvals. - File references and validation
results. - Audit event timeline.

Step detail should show description, action type, configured mode,
conditions, dependencies, attempts, redacted request/response summaries,
errors, and allowed actions.

### 15.3 Workflow Designer

Sections: 1. General information. 2. Trigger and schedule. 3. Steps. 4.
Rules and conditions. 5. Dependencies/branching. 6. Retry and timeout
policies. 7. Approval policy. 8. Permissions. 9. Validation. 10.
Publish/version history.

The action editor should render fields from the registered action type
schema instead of hard-coding a unique form for each workflow.

### 15.4 Rule Builder

-   Select context field.
-   Select operator.
-   Enter/select typed value.
-   Add AND/OR groups.
-   Preview rule in readable language.
-   Test against sample context.
-   Show MATCH, NO_MATCH, or ERROR with explanation.

### 15.5 Approval Inbox

Show pending task, workflow/step, business date, requester, artifact
name/checksum, validation summary, authorized preview/download, and
Approve / Reject / Return for correction actions. Require a comment for
rejection/return.

### 15.6 Audit History

Append-only, searchable history showing actor, action, time,
workflow/step, old/new state, reason, correlation ID, artifact
references, and redacted request/response summaries.

## 16. REST API sketch

Illustrative endpoints; align with existing API conventions.

### Definitions

``` text
POST   /api/workflows
GET    /api/workflows
GET    /api/workflows/{workflowKey}
POST   /api/workflows/{workflowKey}/versions
POST   /api/workflows/{workflowKey}/publish
POST   /api/workflows/{workflowKey}/disable
GET    /api/workflows/{workflowKey}/versions
```

### Execution

``` text
POST   /api/workflow-runs
GET    /api/workflow-runs
GET    /api/workflow-runs/{runId}
POST   /api/workflow-runs/{runId}/pause
POST   /api/workflow-runs/{runId}/resume
POST   /api/workflow-runs/{runId}/cancel
GET    /api/workflow-runs/{runId}/steps
GET    /api/workflow-runs/{runId}/events
```

### Step operations

``` text
GET    /api/workflow-runs/{runId}/steps/{stepRunId}
POST   /api/workflow-runs/{runId}/steps/{stepRunId}/retry
POST   /api/workflow-runs/{runId}/steps/{stepRunId}/cancel
POST   /api/workflow-runs/{runId}/steps/{stepRunId}/approve
POST   /api/workflow-runs/{runId}/steps/{stepRunId}/reject
POST   /api/workflow-runs/{runId}/steps/{stepRunId}/return
```

Every mutating endpoint must authenticate, authorize, validate the
current state and transition, record actor/reason, use idempotency where
appropriate, and reject stale or invalid requests. The browser must not
be allowed to set status directly.

## 17. Error handling

Example categories: - `CONFIGURATION_ERROR` - `VALIDATION_ERROR` -
`BUSINESS_RULE_FAILURE` - `DEPENDENCY_NOT_READY` -
`EXTERNAL_API_ERROR` - `AUTHENTICATION_ERROR` - `AUTHORIZATION_ERROR` -
`TIMEOUT` - `RATE_LIMITED` - `S3_ERROR` - `SFTP_ERROR` -
`FILE_FORMAT_ERROR` - `FILE_CONTROL_TOTAL_MISMATCH` -
`DUPLICATE_OPERATION` - `LOCK_NOT_ACQUIRED` - `UNKNOWN_ERROR`

For every failure, show human-readable message, code, retry eligibility,
whether correction is required, whether an external side effect may have
occurred, recommended next action, and correlation ID.

Never expose credentials, tokens, private keys, or sensitive payloads in
UI/logs.

Notifications can cover workflow failure, pending approval, retry
exhaustion, completion, cancellation, long-running steps, and SFTP
failure. Notification failure should not block business processing
unless explicitly required.

## 18. Security

-   Integrate with existing authentication/authorization.
-   Store credentials in approved secret management; workflow JSON
    stores only logical secret references.
-   Never log secrets or sensitive full payloads.
-   Enforce backend role checks, not just hidden UI controls.
-   Audit definition changes and operational interventions.
-   Validate and allow-list S3 scopes, SFTP destinations, and API
    targets.
-   Do not permit arbitrary URLs, hostnames, shell commands, SQL, or
    filesystem paths without controlled allow-listing.
-   Validate file size, type, and content.
-   Restrict artifact preview/download.
-   Apply retention policies.

## 19. Observability

Every run and attempt should carry: `workflowRunId`, `stepRunId`,
`attemptNumber`, `correlationId`, `businessDate`, `workflowKey`, and
`definitionVersion`.

Metrics: - Workflow success/failure counts and duration. - Step duration
by action type. - Retry counts. - Pending approval age. - Long-running
steps. - SFTP delivery success/failure. - Recovery count. - Lock
contention.

Use structured correlated logs. Do not log entire financial files or
sensitive payloads. Monitor scheduler, worker pool, DB, S3, SFTP health
where safe, and pending recovery items.

## 20. Testing strategy

### Unit tests

-   Rule evaluation.
-   Dependency resolution.
-   State transition validation.
-   Retry policy.
-   Idempotency key generation.
-   Action configuration validation.
-   File parsing/transformation.
-   Control totals.
-   Cancellation policy.

### Integration tests

-   REST action with mock server.
-   Calendar update/read-back.
-   S3 upload/download/checksum.
-   SFTP transfer with test server.
-   DB locking and concurrent claims.
-   Restart/recovery.
-   Approval/resume.
-   Retry after simulated timeout.

### End-to-end scenarios

1.  Successful T-1 and T-day run.
2.  FFO update succeeds but verification fails.
3.  One calendar update fails.
4.  Daily cycle does not complete before timeout.
5.  Prior-day file missing.
6.  Transformation fails validation.
7.  Approval rejected.
8.  File returned for correction and transformation retried.
9.  S3 upload succeeds but process crashes before recording success.
10. SFTP succeeds but process crashes before recording success.
11. Two replicas try to execute the same step.
12. Workflow cancelled while waiting for approval.
13. Definition changes after a run starts; run retains original version.
14. Unauthorized user attempts approval, retry, or cancellation.

## 21. Non-functional requirements

Agree on measurable targets. At minimum: - Durable state across restarts
and pod replacement. - No duplicate side effects from concurrent workers
or ordinary retries. - Configurable timeouts and retry policies. -
Bounded concurrency and resource use. - Stream large files where
feasible. - Clear diagnostics. - Versioned, backward-compatible
definitions. - Database migration strategy. - Configurable
retention/archive. - Responsive and accessible UI. - No dependence on
one application instance.

## 22. Delivery phases

**Phase 1 --- Foundation** - Agree state model. - Database
schema/migrations. - Definition versioning. - Sequential execution. -
Action registry and initial actions. - Durable transitions and
recovery. - Basic monitor.

**Phase 2 --- Operational controls** - Retry/resume. - Cancellation. -
Audit. - Locking/concurrency. - Role-based permissions.

**Phase 3 --- Rules and approvals** - Condition builder/evaluator. -
Dependencies/branching. - Manual approval. - Approval inbox and artifact
review.

**Phase 4 --- Holiday workflow** - FFO API. - Regional calendar APIs. -
Daily-cycle completion detection. - S3 checks/download/upload. - File
merge and validations. - SFTP control and delivery. - End-to-end
testing.

**Phase 5 --- Generalization** - Additional reusable action types. -
Schedule/event triggers. - Reusable sub-workflows if justified. -
Dashboards/notifications. - Workflow authoring standards.

Do not start by building a large visual workflow builder before
durability, state, idempotency, and recovery are proven.

## 23. Acceptance criteria

1.  Authorized user can create a workflow using registered actions
    without Java changes.
2.  Definition can be validated, versioned, published, disabled, and
    audited.
3.  User can manually trigger a run.
4.  Schedule can trigger a run if scheduling is in scope.
5.  Workflow and step state are durable.
6.  Application restart does not lose or corrupt active runs.
7.  Multiple replicas cannot execute the same claimed step concurrently.
8.  Conditions and dependencies are evaluated correctly.
9.  Automatic steps run without intervention.
10. Manual steps pause and create approval tasks.
11. Approver can approve, reject, or return for correction.
12. Approval binds to the exact artifact checksum/version.
13. Failed step can be retried without blindly repeating completed
    upstream steps.
14. Monitor previews downstream steps affected by retry.
15. Authorized user can cancel and see cancellation outcome.
16. Every state change and intervention is audited.
17. Secrets and sensitive payloads are not exposed.
18. Holiday T-1 and T-day process executes in confirmed order.
19. Combined file is validated and approved before downstream release.
20. S3/SFTP operations are idempotent or reconcilable and have delivery
    evidence.
21. A new workflow can reuse existing action types without changing the
    engine.

## 24. Decisions and information required before implementation

Do not invent these answers. Ask the application/business team.

### Platform and persistence

-   Which database stores definitions and execution history?
-   Can workflow tables be created in the existing application DB?
-   Is Spring Boot deployed as multiple Kubernetes replicas?
-   Which Java and Spring Boot versions are mandated?
-   Is a broker already available, or should the first version use
    DB-backed polling?

### Existing integrations

-   Exact FFO update and read-back API contracts.
-   Exact regional calendar update and verification API contracts.
-   How is daily-cycle completion detected?
-   S3 bucket/key naming and file discovery rules.
-   How are SFTP transfers initiated today?
-   Does SFTP flag `Y` automatically trigger a sender?
-   How is delivery acknowledged?
-   Are all configuration updates exposed through APIs?

### File processing

-   Sanitized sample all applicable business units files.
-   File format/schema.
-   Header/trailer and control-total rules.
-   Exact merge behavior.
-   Duplicate detection rules.
-   File size and processing time.
-   Output naming and S3 location.

### Business controls

-   Who can create, publish, trigger, approve, retry, and cancel?
-   Is maker-checker mandatory?
-   Can an approver approve their own run?
-   What if the holiday calendar changes after publish or start?
-   What is the policy for partially completed workflows?
-   Which steps require approval?
-   Which actions can be compensated?

### Operational policies

-   Retry count/backoff per action.
-   Timeouts and escalation.
-   Audit/file retention.
-   Notification channels.
-   Business timezone and authoritative holiday-calendar source.

## 25. Instructions to the AI copilot / implementation assistant

Act as a senior Spring Boot architect and implementation engineer. Use
this document as the requirements source.

1.  Inspect the repository first: architecture, Java/Spring versions,
    conventions, persistence, security, deployment, and integrations.
2.  Do not assume database, scheduler, cloud SDK, or broker until
    verified.
3.  Reuse existing business services and APIs; do not duplicate business
    logic.
4.  Propose architecture and identify unresolved decisions before
    irreversible choices.
5.  Build a reusable engine, not Good Friday-specific `if` statements.
6.  Use modular registered Java action implementations.
7.  Keep definitions declarative, validated, versioned, and immutable
    after publication.
8.  Use durable state, safe recovery, idempotency, and reconciliation.
9.  Implement explicit state transitions, authorization, audit, retry,
    approval, resume, and cancellation.
10. Do not execute arbitrary code, SQL, shell commands, or unrestricted
    scripts from configuration.
11. Test state transitions, retries, duplicate prevention, concurrency,
    recovery, approvals, and file processing.
12. Use secure secret references, not credentials in workflow JSON.
13. Provide migrations, API documentation, configuration examples, run
    instructions, and deployment notes.
14. Clearly label implemented features, mocked integrations, and pending
    decisions.
15. Do not claim an integration is complete until tested against a real
    or representative test endpoint.

### Expected deliverables

-   Architecture/design document and diagrams.
-   Database ERD and migrations.
-   Workflow definition and rule schemas.
-   Spring Boot source code.
-   Action registry and sample actions.
-   REST API contracts.
-   Workflow Configuration UI.
-   Workflow Monitor UI.
-   Approval Inbox UI.
-   Good Friday sample workflow definition.
-   Unit, integration, and end-to-end tests.
-   Security and operations documentation.
-   Build/run/deployment instructions.

### First implementation milestone: vertical slice

Before implementing the full holiday process, prove this end-to-end: 1.
Create and publish one workflow definition. 2. Start a workflow
instance. 3. Execute two automatic steps. 4. Pause at one manual
approval step. 5. Approve it. 6. Execute the next step. 7. Simulate a
failure and retry only the failed step. 8. Restart the application and
prove recovery. 9. Display complete execution history in the monitor.

Then extend the same engine to the Good Friday T-1/T-day process.

**Do not deliver only a visually impressive UI with mocked buttons. The
durable execution engine and safety properties are the core product.**

## 26. Final recommendation

Build a modular workflow orchestration capability inside the existing
Spring Boot application, backed by durable relational persistence and a
controlled action registry.

For the first release, prefer a database-backed worker/claiming model if
it meets throughput and operational requirements and fits existing
infrastructure. Introduce a broker or dedicated workflow platform only
if measured requirements justify it.

The Good Friday process should be the first end-to-end workflow
implemented on the platform, not the platform's architecture.

**Long-term outcome:** Operations teams configure and monitor new
workflows using reusable capabilities. Developers add a new Java action
only when a genuinely new integration or operation is required.
