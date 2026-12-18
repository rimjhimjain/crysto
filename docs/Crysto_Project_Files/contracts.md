# Crysto Integration Contracts

**Status:** Draft for discussion (updated after the 18 Dec 2026 team
meeting)\
**Purpose:** Agree the shared database, API, queue-job, and
environment-variable interfaces used by the Crysto server, Vericon
integration, and Crysto UI.

> This is an initial working draft based on the current
> implementation-plan summary. Items marked **TBD** or **Proposed** must
> be confirmed with Rimjhim, Haseeb, and Sujan before implementation. Do
> not treat proposed names or fields as final until the team agrees.
>
> Items marked **Discussed 18 Dec** were talked through by Vishalli,
> Rimjhim, and Haseeb on 18 Dec 2026. They are the working direction,
> not yet **Agreed**.

## 1. System boundaries

-   **Vericon application:** User-facing screens and integration points.
-   **Crysto API/server (`crysto-prod`):** Accepts uploads and
    processing requests, manages job lifecycle, and exposes
    status/results.
-   **Worker:** Processes audio using the selected engine and returns
    the cleaned output.
-   **Database and queue:** Persist Crysto records and coordinate
    asynchronous processing.

The production environment is currently described as CPU-only, with 16
vCPU and 32 GB RAM. Engine selection and performance assumptions must
therefore be validated on CPU.

## 2. Shared terminology

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Run                                 A user-requested audio-cleaning
                                      operation. Exact lifecycle and
                                      ownership: TBD.

  File                                An uploaded original or generated
                                      audio file. Exact storage metadata:
                                      TBD.

  Job                                 An asynchronous unit of
                                      audio-processing work placed on the
                                      queue.

  Engine                              The processor selected for a job,
                                      such as DeepFilterNet3, Inworld,
                                      ClearerVoice, or ElevenLabs.

  Preset                              A named set of processing options.
                                      Supported values: TBD.
  -----------------------------------------------------------------------

## 3. Database contract

**Owner for schema/migration implementation:** Rimjhim\
**Consumers:** Crysto API, worker, and Vericon integration

The following is a checklist of entities/fields to agree, not a final
schema.

**Discussed 18 Dec:**

-   Database: Supabase.
-   Rimjhim maps the Crysto tables onto the existing Vericon schema and
    naming conventions. The Day 1 proposal is a starting point, not the
    final schema.
-   Vericon is used only by MindLabz. Retailers (for example Alinta
    Energy) are records inside Vericon, not separate tenants, so a
    `tenant_id` column may not be needed. Follow whatever identity
    tables Vericon already has.
-   A run can link to a Vericon sale through its SFID (and optionally a
    recording ID).

### 3.1 Run record

Agree the table name and exact columns for:

-   Primary identifier (`id` or `run_id`) --- TBD
-   Tenant/account and user ownership --- TBD (Discussed 18 Dec:
    follow Vericon's existing user tables; tenant may not apply)
-   Optional link to a Vericon sale (SFID) --- Discussed 18 Dec
-   Original file reference --- TBD
-   Selected engine and preset --- TBD
-   Processing status --- TBD
-   Created, updated, started, and completed timestamps --- TBD
-   Error code/message, if processing fails --- TBD

### 3.2 File record

Agree how the database represents:

-   Original audio file
-   Cleaned/generated audio file
-   Storage location/key and file name
-   MIME/content type, file size, duration, and audio properties
-   Relationship between original and derived files
-   Retention/deletion state and timestamps

**Discussed 18 Dec:** one run has exactly one original file and may have
several derived files: a cleaned version per engine (for example engine
1 and engine 2 on the same recording) and rendered (edited) outputs.
File metadata includes storage ID, duration, created and deleted
timestamps.

The original recording must remain unchanged and continue to be the
official source record. A cleaned file may be linked to a Vericon
recording or sale, but must not replace the original.

### 3.3 Job record

Agree the job identifier, associated run/file identifiers, engine,
preset, status, retry count, timestamps, and failure details. Confirm
whether job state is stored in a dedicated table, in the queue backend,
or both.

**Discussed 18 Dec:** one run may have several jobs, for example an
initial cleaning job and a later render job. Each job references its
input file and, on success, its output file. Jobs record start time,
finish time, and error message.

### 3.3a Job events (optional)

**Discussed 18 Dec:** a job-events table is optional for v1.

### 3.4 Status vocabulary

**Proposed only:** `queued`, `processing`, `succeeded`, `failed`,
`cancelled`.

Confirm the exact allowed values and transitions. In particular, decide
how retries are represented and whether a retry reuses the same job ID
or creates a new attempt.

## 4. Crysto API contract

**API base path:** `/v1` (confirm)\
**API owner:** Vishalli\
**Consumer/integration owner:** Haseeb

### 4.0 Endpoints discussed 18 Dec

**Discussed 18 Dec:** the team walked through this route list. It
replaces `POST /v1/jobs` (4.1) as the main entry point; whether a
separate jobs-create route is still needed is open.

-   `POST /v1/files`: register or upload the original audio file.
-   `POST /v1/runs`: create a cleaning run and enqueue processing.
-   `GET /v1/runs/{id}`: run details and processing state.
-   `GET /v1/jobs/{id}`: job status (including queued state and queue
    messages).
-   `GET /v1/files/{id}`: file metadata (duration, playback details).

Error responses carry an error code, message (for example "requested
file not found"), and request ID. Exact payloads will change once the
schema is agreed.

The implementation plan gave this earlier illustrative starting point:

### 4.1 Create a processing job

`POST /v1/jobs`

**Proposed request shape:**

``` json
{
  "runId": "string",
  "fileId": "string",
  "engine": "string",
  "preset": "string"
}
```

**Expected behaviour to agree:**

-   Validate the caller's permission to access the run and file.
-   Validate that the file exists and is eligible for processing.
-   Validate the requested engine and preset against the applicable
    engine policy.
-   Enqueue the job and return an asynchronous acknowledgement.
-   Do not keep the HTTP request open while audio processing runs.

**Illustrative response (202 Accepted):**

``` json
{
  "jobId": "string",
  "runId": "string",
  "status": "queued"
}
```

Confirm whether the API should return `jobId`, a status URL, or
additional fields, and agree the error response format.

### 4.2 Remaining endpoints to define

These are required design questions, not confirmed routes. Upload,
job status, and run details now have proposed routes in 4.0.

Still open after 18 Dec:

-   Does audio upload go through the Crysto API or a signed storage
    upload?
-   Which service owns run/job state and how it is updated (database
    consistency)?
-   Which routes Vericon proxies and which are called on the Crysto
    service directly, plus ownership and authentication for each.

  -----------------------------------------------------------------------
  Capability              Route/method            Decision needed
  ----------------------- ----------------------- -----------------------
  Upload or register an   TBD                     Confirm whether upload
  audio file                                      is direct to Crysto or
                                                  via signed storage URL.

  Get job status          TBD                     Agree response fields
                                                  and polling behaviour.

  Get run details         TBD                     Confirm whether the API
                                                  exposes run-level
                                                  state.

  Download/stream output  TBD                     Agree authorization and
                                                  file-delivery
                                                  mechanism.

  Cancel a job            TBD                     Confirm whether
                                                  cancellation is in
                                                  scope for v1.

  Edit/render output      TBD                     Agree how cut, mute,
                                                  and keep-only edits are
                                                  submitted and tracked.
  -----------------------------------------------------------------------

### 4.3 API conventions to agree

-   Authentication mechanism and service-to-service credentials.
-   Authorization checks for tenant, user, run, and file.
-   Request/response error shape and HTTP status codes.
-   Idempotency behaviour for duplicate job submissions.
-   Request size limits and upload limits.
-   API versioning and compatibility expectations.
-   Correlation/request IDs for tracing across Vericon, API, queue, and
    worker.

## 5. Queue job payload

**Queue/database implementation owner:** Rimjhim\
**Producer:** Crysto API\
**Consumer:** Crysto worker

**Proposed minimum payload:**

``` json
{
  "jobId": "string",
  "runId": "string",
  "fileId": "string",
  "engine": "string",
  "preset": "string"
}
```

Confirm whether the payload also needs:

-   Tenant/account ID and requesting user ID.
-   Input storage key or another secure file reference.
-   Processing options and engine-specific configuration.
-   Callback/event destination, if any.
-   Correlation ID and schema version.
-   Attempt number or retry metadata.

Do not place long-lived secrets or unnecessary personal data in queue
messages. The worker should obtain authorized access to the input file
using the agreed server-side mechanism.

### 5.1 Queue behaviour to agree

**Discussed 18 Dec:** uploads are processed in batches through the
queue. Example: 10 recordings uploaded, 5 processing, 5 waiting.

-   Queue technology and queue name.
-   Acknowledgement and visibility/lock timeout.
-   Retry policy, maximum attempts, and backoff.
-   Dead-letter handling.
-   Duplicate delivery and idempotent processing.
-   How the worker reports progress, success, and failure.
-   How job status in the database stays consistent with queue state.

## 6. Environment variables and configuration

The plan mentions these example names. Confirm exact names, ownership,
and where each is configured.

  -----------------------------------------------------------------------
  Variable                Purpose                 Status
  ----------------------- ----------------------- -----------------------
  `CRYSTO_API_URL`        Base URL used by a      Mentioned in plan;
                          service to call the     confirm consumers
                          Crysto API              

  `CRYSTO_API_TOKEN`      Service authentication  Mentioned in plan; auth
                          credential, if token    method TBD
                          auth is chosen          

  Database connection     Database connection for TBD
  variable(s)             API/worker              

  Queue connection        Queue connection for    TBD
  variable(s)             API/worker              

  Storage configuration   Audio storage location  TBD
                          and credentials/role    
                          configuration           

  Engine configuration    Engine-specific paths,  TBD
                          URLs, or credentials    
  -----------------------------------------------------------------------

Secrets must be stored in the approved secrets manager/environment
configuration and must not be committed to source control or written
into logs.

## 7. Engine policy and processing constraints

The current plan identifies DeepFilterNet3, Inworld, and ClearerVoice as
local-engine candidates, with ElevenLabs as a paid API option. Phase 0
is intended to compare the engines on the same 30 real calls and inform
the default-engine decision.

**Discussed 18 Dec:** test a local engine on CPU first, then
ElevenLabs. Results go in a shared comparison sheet. Haseeb sends 2-3
noisy recordings on Monday 21 Dec for the first worker test. Engine
permissions follow the existing Vericon policy (admin access).

Agree:

-   Exact engine identifiers used in API and queue payloads.
-   Which presets/options are supported per engine.
-   How admin policy determines whether a user/group can use local
    engines, ElevenLabs, or both.
-   What happens when an engine is unavailable or a user is not
    permitted to use it.
-   CPU performance limits and measurement method for the production
    server.
-   How engine choice and test results are recorded.

## 8. Audio and file lifecycle

Confirm the following behaviours:

-   The original audio file is never overwritten.
-   Cleaned audio is stored as a separate derived file.
-   Editing operations (cut, mute, keep-only) produce a rendered output
    without altering the original.
-   Storage: **Discussed 18 Dec:** use S3, since Vericon recordings
    already live there. This replaces the earlier plan of server disk
    first with a move to S3 after about seven days. Confirm retention
    and bucket layout.
-   Access to original and cleaned files is checked against the same
    tenant/user permissions as the associated run.
-   Linking a cleaned file to a Vericon recording or sale does not
    replace the original official record.

## 9. Security, access, and audit

Agree the exact implementation for:

-   Crysto role and permission checks.
-   Tenant isolation on every API, database, queue, and file operation.
-   Service-to-service authentication.
-   Audit events for uploads, processing, downloads, edits, links, and
    administrative engine-policy changes.
-   Log redaction: no tokens, credentials, or unnecessary sensitive
    audio metadata.
-   File retention and deletion requirements.

## 10. Decisions to close in the Day 1 session

  --------------------------------------------------------------------------
                     \# Decision           Lead(s)          Outcome
  --------------------- ------------------ ---------------- ----------------
                      1 Table names,       Rimjhim +        TBD
                        columns, keys, and Vishalli +       
                        relationships      Haseeb           

                      2 API                Vishalli +       TBD
                        request/response   Haseeb           
                        schemas and                         
                        endpoint list                       

                      3 Job payload and    Rimjhim +        TBD
                        queue              Vishalli         
                        lifecycle/retry                     
                        behaviour                           

                      4 Authentication and Vishalli +       TBD
                        authorization      Haseeb           
                        between services                    

                      5 Environment        Vishalli +       TBD
                        variable names and Haseeb + Sujan   
                        secret handling                     

                      6 File upload,       All              TBD
                        storage, download,                  
                        and retention flow                  

                      7 Engine             All              TBD
                        identifiers,                        
                        presets, and                        
                        policy                              
                        representation                      

                      8 Status vocabulary, All              TBD
                        error format, and                   
                        idempotency                         
  --------------------------------------------------------------------------

### 10.1 Progress from the 18 Dec meeting

-   Decision 1 (tables): direction set (Supabase, map to Vericon
    schema, run/file/job relationships in 3.2-3.3). Rimjhim to confirm
    identities, relationships, and existing schema.
-   Decision 2 (API): route list proposed in 4.0. Haseeb to confirm
    endpoint ownership and permissions.
-   Decision 6 (storage): S3. Upload path (direct vs signed URL) still
    open.
-   Decision 7 (engines): test order set (local CPU, then ElevenLabs).
-   Decisions 3, 4, 5, 8: not discussed in detail.

**Next steps (18 Dec):**

-   Rimjhim: identity tables, relationships, existing Vericon schema,
    then migrations.
-   Haseeb: endpoint ownership, permissions/roles in Vericon, queue
    integration, screens.
-   Vishalli: share this file, the run command, and the comparison
    sheet; build the API once tables are agreed.
-   Monday 21 Dec: first worker test on Haseeb's 2-3 recordings.

## 11. Definition of done for this document

This contract is ready to be treated as agreed when:

-   All TBD items needed for the first implementation are resolved.
-   Example request, response, and queue payloads match the agreed
    schemas.
-   Database names and fields are confirmed by the schema owner.
-   Authentication, authorization, and file access responsibilities are
    clear.
-   Rimjhim and Haseeb confirm that their components can build against
    these interfaces.
-   The agreed version is committed to the repository and changes are
    reviewed by the relevant owners.

------------------------------------------------------------------------

## Notes

-   Keep this document as the shared source of truth for integration
    details.
-   Update it when the team changes an agreed interface.
-   Mark decisions as **Agreed** only after the relevant owners confirm
    them.
