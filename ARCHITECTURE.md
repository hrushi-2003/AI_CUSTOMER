# AI Voice and Customer Engagement Platform

[Build roadmap](ROADMAP.md) · [Implementation guide and code examples](IMPLEMENTATION_GUIDE.md)

## Product and first release

Build a configurable B2B SaaS that takes a company from a customer list to an auditable business outcome. A company connects its own telephony and AI accounts, uploads customer data, publishes a voice agent, starts an authorized campaign, reviews feedback, and works a follow-up checklist. The core uses configurable fields, prompts, feedback schemas, and rules. The first template is post-purchase feedback and support.

**Pilot acceptance scenario.** A tenant administrator connects a Twilio account and an OpenAI project, maps a CSV or Excel file, previews eligible contacts, publishes a feedback agent, and launches a capped campaign. An operator sees call progress, reviews evidence for extracted feedback, assigns the generated follow-up tasks, and downloads an Excel report. A second tenant runs the same flow with independent credentials and data. The automated staging run uses simulated contacts and provider callbacks. Any real staging calls use an explicitly authorized allowlist.

| Area | Pilot release | Expansion |
| --- | --- | --- |
| Voice | Authorized test and outbound campaign calls, bounded live media, disclosure, interruptions, opt-out, voicemail outcome, graceful hangup | Inbound routing, human transfer, permitted recording, callback and conference legs, browser calling, LiveKit SIP, multilingual and cascaded speech |
| Providers | Twilio Voice, OpenAI Realtime and a separate text extraction adapter, one active connection per capability per tenant | Telnyx, Exotel, custom SIP, GPT-Live as a separate protocol, Gemini and Anthropic text, Deepgram and Whisper STT, ElevenLabs, Cartesia and Sarvam speech where supported |
| Data | Excel and CSV, mapped JSONB fields, consent evidence, staging and errors, source-key deduplication, exported workbook | Approved REST and webhooks, Google Sheets, Shopify, Salesforce, HubSpot, Dynamics, managed connections or agents for PostgreSQL and MySQL, then Snowflake and Databricks |
| Agent builder | Draft and publish, greeting, supported language and voice, structured feedback schema, tool allowlist, test call, rollback for new attempts | Versioned retrieval collections, more live tools, multilingual switching and escalation policies |
| Workflows | Versioned rules that create internal tasks and callback requests for review | React Flow editor, approved email, SMS and WhatsApp templates, CRM or spreadsheet writes, scheduled triggers, durable timers and approvals |
| Intelligence | Call and campaign reports, rubric scores from sampled calls, human-reviewed prompt proposals | Cohort analysis, broader evaluation sets, synthetic conversations and controlled experiments |
| Billing and operations | BYOK and an internal usage ledger, operator provisioning and caps, audit, tenant and campaign stop controls | Self-serve subscriptions through Stripe, managed provider usage, enterprise SSO, isolation and retention tiers, regional deployments |

## Architecture decisions

| Decision | What it buys you |
| --- | --- |
| Next.js with TypeScript, Django with DRF, FastAPI with Uvicorn | Use the skills you already have. Django owns business writes and permissions. FastAPI owns two long-lived sockets per conversation and scales on active sessions. Next.js owns the product UI and uses a generated OpenAPI client. |
| One Python control-plane codebase with separate API and worker processes | Django commands, models, migrations, and rules are shared. Deploy dashboard, control plane, job workers, and gateway independently. |
| PostgreSQL 17, private S3, Secrets Manager and KMS | PostgreSQL holds application state and constraints. S3 holds files and large artifacts. Secrets Manager holds credential versions. Start with a supported PostgreSQL patch for the chosen AWS region. [RDS PostgreSQL releases](https://docs.aws.amazon.com/AmazonRDS/latest/PostgreSQLReleaseNotes/postgresql-versions.html) |
| PostgreSQL outbox and job leases first | A business write and its event commit together. Workers can catch up after a crash. Add Temporal when customer workflows need durable timers, approvals and multi-day coordination. Temporal owns those workflow runs once introduced. Redis can later serve cache, ephemeral rate limits and fanout. [PostgreSQL locking clauses](https://www.postgresql.org/docs/17/sql-select.html) · [Temporal Python guide](https://docs.temporal.io/develop/python) |
| Twilio bidirectional Media Streams and OpenAI Realtime | Own the adapter, session lifecycle and audio bridge. Use managed carriers and models for the live media endpoints. The initial path uses G.711 μ-law end to end. Confirm the model, region, voice and data controls for each account. Add a LiveKit SIP transport when transfers, browser media or a second carrier justify it. [Twilio Media Streams](https://www.twilio.com/docs/voice/media-streams) · [OpenAI Realtime WebSockets](https://developers.openai.com/api/docs/guides/voice-websockets) · [LiveKit telephony](https://docs.livekit.io/telephony/) |
| ECS Fargate with Terraform, GitHub Actions, OpenTelemetry | Ship a small number of process types with repeatable networking, releases and metrics. Keep staging and production AWS accounts and provider credentials separate. |

~~~mermaid
flowchart LR
    Users["Tenant staff and platform operators"] -->|HTTPS| UI["Next.js dashboard"]
    UI -->|HTTPS and OpenAPI| API["Django control plane"]
    API --> PG[("PostgreSQL")]
    API --> S3[("Private S3")]
    API --> SM["Secrets Manager and KMS"]
    Jobs["Django job workers"] -->|leases and transactions| PG
    Jobs -->|provider HTTPS APIs| Providers["Twilio, extraction model, connectors"]
    Phone["Customer phone"] <-->|PSTN| Twilio["Twilio Voice"]
    Twilio -->|signed HTTPS callbacks| API
    Twilio <-->|signed WSS and PCMU| Gateway["FastAPI voice gateway"]
    Gateway <-->|WSS and PCMU| Model["OpenAI Realtime"]
    Gateway -->|authenticated admission and batched events| API
    Gateway -->|scoped key resolution| SM
    Jobs --> S3
~~~

The voice gateway can continue moving audio after session setup during a brief dashboard slowdown. It resolves an immutable session bundle at admission and persists batches of finalized transcript and usage events with stable IDs. It closes the call safely when its bounded persistence buffer or policy lease cannot be maintained. The gateway uses a dedicated workload identity and a per-session authorization scope on internal endpoints. Keep dashboard requests, embeddings, file parsing, report queries, and provider status reconciliation off the audio path.

## Repository and ownership

~~~text
apps/
  dashboard/                  # Next.js, TypeScript, generated API client, Playwright
  control_plane/
    config/                   # Django settings, routes and process entry points
    tenancy/                  # OIDC, memberships, roles and session context
    integrations/             # connections, capability approval and secret references
    agents/                   # draft, publish, retrieval and tool policies
    contacts/                 # sources, mapping, imports, consent and suppression
    campaigns/                # audiences, dispatch decisions, budgets and quotas
    calls/                    # call attempts, provider callbacks and transcripts
    feedback/                 # extraction, evidence, evaluation and proposals
    workflows/                # versions, runs, tasks and action ledger
    reporting/                # projections, exports, usage and billing
    jobs/                     # outbox, queues, leases and retries
  voice_gateway/              # provider admission, pacing, interruption and teardown
packages/
  contracts/                  # Python DTOs and event JSON Schemas
  providers/                  # telephony, duplex voice, transcription, TTS and extraction
  api_client/                 # generated TypeScript client
infra/
  compose.yaml                # local services
  terraform/                  # dev, staging and production environments
tests/
  contracts/  integration/  e2e/  load/  evaluation/
~~~

Use a Python workspace with `uv` and a TypeScript workspace with `pnpm`. Commit locks, generate the OpenAPI client in CI, and fail on schema drift. One worker build can run independently sized dispatch, feedback, ingestion and export queues. Put provider request signing, wire shapes and retry classifications in adapters. Provider capabilities such as call correlation, AMD, transfer, region, G.711 support and playback acknowledgment each need contract tests.

## Protocols and trust boundaries

| Boundary | Protocol and contract | Controls |
| --- | --- | --- |
| Dashboard to API | Same-origin HTTPS, `/api/v1` JSON, OpenAPI, cursor pagination, RFC 9457 problem details | Secure HttpOnly session cookie, CSRF for writes, membership on every request, role and object permission checks, response projection |
| Identity provider | OIDC Authorization Code with PKCE, discovery and signed ID tokens | Maintained client library, issuer, audience, nonce and state checks, rotated session, MFA at IdP, stable identity `(issuer, subject)` |
| Provider control | HTTPS to configured provider endpoints; Twilio POST form fields; XML TwiML answer; callbacks can arrive out of order | Twilio SDK signature verification from the exact configured public URL and all signed parameters, account binding, inbox deduplication, TLS, credential isolation |
| Carrier to gateway | RFC 6455 over TLS. Twilio `connected`, `start`, `media`, `mark`, `dtmf`, `stop`; gateway `media`, `mark`, `clear` | Validate the upgrade, consume a short-lived stream ticket, bind call and account IDs, frame and queue limits, monotonic deadlines |
| Gateway to model | Server-side WSS, `/v1/realtime`, Bearer auth, GA Realtime JSON events, base64 G.711 PCMU at 8 kHz mono | Credential scoped to approved provider connection, exact format negotiation, output pacing, model timeout, server-side tool authorization, no raw audio logs |
| Gateway to control plane | Internal HTTPS authenticated with workload credentials and session-scoped authorization | Narrow admission, transcript, usage and tool endpoints; replay-safe write IDs and deadlines |
| Future SIP and browser media | SIP signaling and RTP or SRTP for carrier legs; WebRTC with ICE, STUN/TURN and DTLS-SRTP for browser legs | Use LiveKit or a managed SIP edge. Require provider-supported SIP TLS/SRTP configuration, validate trunk identity, allowlist regions and destinations, and configure media and signaling ranges deliberately. PSTN reach constrains end-to-end media privacy. |
| Asynchronous events | JSON schema version, event UUID, tenant UUID, aggregate ID, occurrence time and trace correlation | Outbox in the business transaction, idempotent consumers, bounded retries, durable quarantine, redacted payloads and no media |
| External connectors | OAuth 2.0 with scoped grants where available, HTTPS, signed inbound webhooks | Separate egress worker, fixed provider base URLs or explicitly approved destinations, disable redirects or revalidate every hop, quotas, idempotency and audit |

Official protocol references. [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html) · [OAuth 2.0 Security BCP](https://www.rfc-editor.org/rfc/rfc9700.html) · [HTTP Problem Details](https://www.rfc-editor.org/rfc/rfc9457.html) · [WebSocket](https://www.rfc-editor.org/rfc/rfc6455.html) · [SIP](https://www.rfc-editor.org/rfc/rfc3261.html) · [RTP](https://www.rfc-editor.org/rfc/rfc3550.html) · [WebRTC overview](https://www.rfc-editor.org/rfc/rfc8825.html) · [Twilio request security](https://www.twilio.com/docs/usage/security)

### API surface

Tenant resources use `/api/v1/workspaces/{slug}/...`. The slug selects a workspace after authentication. The API resolves the user's membership and sets the tenant context server-side. Return `404` for resource lookups outside the caller's scope and `403` for a denied operation on a visible resource.

| Interface | Typical operations |
| --- | --- |
| Platform | Create tenant, invite user, view aggregate provider health and usage, suspend tenant, manage jurisdiction activation, review audit |
| Integrations | `POST /integrations`, `POST /integrations/{id}/test`, `POST /integrations/{id}/rotate`, `GET /integrations` |
| Agents and knowledge | `POST /agents`, `PATCH /agents/{id}/draft`, `POST /agents/{id}/publish`, `POST /agents/{id}/test-call`, `POST /knowledge/uploads` |
| Customers | `POST /imports`, `POST /imports/{id}/commit`, `GET /imports/{id}`, `GET /customers`, consent and suppression commands |
| Campaigns and calls | Campaign create, eligibility preview, start, pause, resume and cancel. Call list, detail, transcript, feedback and authorized recording access. |
| Work and analytics | Workflow design, publish, run history, tasks, report exports, evaluations, proposals, approval and rollout |
| Twilio | `POST /webhooks/twilio/{connection_id}/{attempt_id}/answer`, `POST /webhooks/twilio/{connection_id}/{attempt_id}/status`, `WS /ws/voice/{connection_id}/{attempt_id}/`. Add a distinct inbound number route later. |
| Live dashboard | Poll call summaries and deltas in the pilot. Add authenticated, tenant-scoped server-sent events with reconnect cursors when polling is insufficient. |

Use `Idempotency-Key` for launch, test call, import commit, and other commands that create effects. Scope it to the tenant, actor, and operation. In the same transaction, store the normalized request digest and stable response or job ID. A replay with the same digest returns that result. A different digest yields `409`. Recheck authorization before replay. Return `202` and an operation URL for asynchronous work. Use `If-Match` or a revision field for draft edits. Provide signed, expiring, ownership-checked download URLs for generated files.

## Tenancy and data model

Put `tenant_id NOT NULL` on tenant tables. Keep UUID row IDs and add `UNIQUE (tenant_id, id)` where referenced. Use composite foreign keys on tenant-owned relationships so even a privileged writer cannot associate rows across tenants. Apply RLS `USING` and `WITH CHECK`, force it on tenant tables, and run requests and workers using non-owner roles without `BYPASSRLS`. Set context transaction-locally after membership or workload authorization. Migrations use a separate role. Keep identity bootstrap, global scheduler hints, and provider routing registries small and give them narrow access paths. Tenant transactions still govern resource reads and writes after bootstrap. [PostgreSQL row security](https://www.postgresql.org/docs/17/ddl-rowsecurity.html)

| Tables | Important keys and data |
| --- | --- |
| `tenants`, `users`, `tenant_memberships`, `tenant_call_guards` | Unique identity `(issuer, subject)`, unique membership per tenant and user, active state, region, enforceable kill switch and caps |
| `provider_connections`, `provider_credential_versions`, `provider_routes` | Provider account, verified numbers, capabilities, region, public route ID, secret ARN and version. Resolve only an approved account or subaccount for a tenant. An account used for webhook signing belongs to one tenant. |
| `agents`, `agent_versions`, `feedback_schema_versions`, `knowledge_releases` | Draft revisions, immutable published config, dependencies and content digest. Keep invocation metadata and the actual provider model ID so versions are comparable. |
| `customers`, `contact_points`, `data_sources`, `import_jobs`, `import_rows` | Unique source plus external customer ID, tenant custom fields in validated JSONB, tenant-wide normalized destination fingerprint, encrypted E.164, mapping versions and row results |
| `consent_events`, `suppression_entries`, `compliance_decisions` | Append-only evidence including source, scope, channel and purpose, jurisdiction policy version, recorded time and expiration. Keep a current suppression projection keyed by tenant and contact point. |
| `campaigns`, `campaign_contacts`, `call_attempts`, `call_reservations` | Frozen audience, unique scheduled attempt number per campaign contact, one active attempt per tenant destination, call and spend reservation, immutable agent version and provider connection ID |
| `call_events`, `call_transcript_segments`, `call_recordings`, `stream_tickets` | Unique provider event identity, unique provider CallSid per connection, durable stream SID admission, ordered transcript item IDs and completeness, private artifact metadata only |
| `customer_feedback`, `workflows`, `workflow_versions`, `workflow_runs`, `workflow_step_runs`, `tasks` | Feedback uniqueness per call, extractor version and transcript revision. Workflow event and version dedupe. One task or external effect per stable step key. |
| `knowledge_documents`, `knowledge_chunks`, `agent_evaluations`, `optimization_proposals` | Document content revisions, embedding model, collection membership, rubric version, evidence, approval history and activation policy |
| `usage_records`, `subscriptions`, `audit_logs`, `idempotency_records`, `outbox_events`, `jobs` | Unique usage source ID and metric, integer quantities or fixed-precision money, append-only audit, stable event UUID, job lease and attempt count |

Index the tenant-leading filter and sort used by each view, such as `(tenant_id, created_at DESC, id DESC)` for call lists, and `(tenant_id, state, next_attempt_at)` for ready work. Keep analytics projections rebuildable from retained source events. Keep potentially identifying phone fingerprints pseudonymous with tenant-scoped keyed HMACs, explicit key versioning, and controlled reindexing during rotation. Use a separate, authorized path for any support access, and audit it.

## Call orchestration and media

### Outbound call lifecycle

~~~mermaid
sequenceDiagram
    participant Staff
    participant Django
    participant Worker
    participant Twilio
    participant Gateway
    participant Model
    Staff->>Django: Launch capped campaign with an idempotency key
    Django->>Django: Save active run and outbox event
    Worker->>Django: Check current policy and reserve one attempt
    Worker->>Twilio: Create call with attempt-specific callback URLs
    par Direct response
        Twilio-->>Worker: CallSid when acknowledged
    and Signed callback
        Twilio->>Django: Answer request or progress with CallSid
    end
    Django-->>Twilio: Approved disclosure and stream ticket in TwiML
    Twilio->>Gateway: Signed WebSocket upgrade and start
    Gateway->>Django: Redeem ticket and obtain pinned session config
    Gateway->>Model: PCMU input
    Model->>Gateway: PCMU output and conversation events
    Twilio->>Django: Terminal transport status
    Gateway->>Django: Transcript segments and stream finalization
    Worker->>Django: Validate feedback, create tasks, update reports
~~~

| Concern | Example progression |
| --- | --- |
| Dispatch | `queued → submitting → accepted`. Transport ambiguity becomes `unknown` and enters reconciliation. Definite refusal becomes `rejected`. Policy can mark a queued attempt `blocked`. |
| Carrier transport | `pending → initiated → ringing → in_progress → completed`, with terminal alternatives `busy`, `no_answer`, `failed`, and `canceled`. Store evidence for jumps, stale events and conflicts. |
| Media and processing | `pending → open → finalized` or `partial`. Post-call job moves `waiting → extracting → validated` or `review_required`. |
| Business outcome | `unknown`, `feedback_collected`, `follow_up_requested`, `opted_out`, or another configured outcome. An answered call can be a machine or a human. |

Generate the attempt UUID before making the provider request. Include it in both signed callback paths and use first-writer-wins SID binding under a row lock. An inconsistent SID is quarantined. Persist provider events before replying and deduplicate Twilio progress by connection, call SID and sequence number. Retain a terminal state against late progress. Resolve conflicting terminal signals and missing callbacks with reconciliation. The voice gateway's stream stop is media evidence. Finalize after carrier terminal state plus committed transcript end, or a bounded finalization deadline that marks incomplete data for review. [Twilio Calls resource](https://www.twilio.com/docs/voice/api/call-resource)

The dispatcher commits `submitting`, a policy snapshot, and a reservation before making the network call. A timeout or worker crash can occur after Twilio accepted the call. A recovered worker processes callbacks and reconciles known provider identities. Time or phone number proximity alone is insufficient evidence for binding. An unresolved attempt blocks redial to that contact point and escalates for operator reconciliation. Keep the spend reservation until provider usage is available or an operator resolves it.

Apply tenant concurrency, campaign fairness, provider calls-per-second, daily attempts and currency budget independently. Schedule in UTC and interpret rules in the contact's verified IANA zone. Use bounded scheduling batches with fair sharing by tenant. Pause stops new admissions. Cancel also marks remaining queued contacts and applies the configured action to active legs. Recheck live safety state immediately before submission and at media admission. In-flight carrier requests cannot be rolled back transactionally, so block their conversation at admission when required, and request hangup for known calls after an emergency stop.

### Audio and session behavior

1. Verify the Twilio upgrade using the account signing token and the exact deployed WSS URL. Require a valid Twilio `start` message with the expected account, call, stream and media format. Atomically redeem the short-lived ticket after verifying those bindings.
2. Open the allowlisted model session and wait for the session configuration acknowledgment. The Twilio input is raw, base64 G.711 μ-law at 8,000 samples per second, mono. Pass it through with OpenAI Realtime format `audio/pcmu` on both directions. Forward `input_audio_buffer.append` and `response.output_audio.delta`. Twenty milliseconds of audio is 160 raw bytes. [Twilio media message schema](https://www.twilio.com/docs/voice/media-streams/websocket-messages) · [Realtime client events](https://developers.openai.com/api/reference/resources/realtime/client-events) · [Realtime server events](https://developers.openai.com/api/reference/resources/realtime/server-events)
3. Serialize playback state, keep short audio and control queues, and measure actual backlog in bytes and time. Tag each emitted frame or short group with a unique Twilio mark. Use natural playback acknowledgments for a conservative played-through watermark. On barge-in, retire pending marks and stale model deltas, clear Twilio's playback, cancel an active model response if the gateway owns cancellation, and truncate the assistant item to the acknowledged duration. A mark returned after a clear does not prove play-out. Keep Twilio media timestamps distinct from model and host clocks. [Realtime interruption handling](https://developers.openai.com/api/docs/guides/realtime-conversations) · [Twilio mark and clear](https://www.twilio.com/docs/voice/media-streams/websocket-messages)
4. Define separate deadlines for provider connect and session ack, valid first frame, idle socket, conversational silence, tool calls and full call. Use an approved, short reprompt on conversational silence, then end the call. Tune voice activity detection with noisy and multilingual fixtures. Bound queue depth and prefer a controlled end over drifting seconds behind the caller. Simulate disconnections and never redial solely because a socket failed.
5. Use a provider-supported AMD mode when enabled. Treat `unknown` defensively and require the call policy to authorize any voicemail disclosure or message. The pilot skips voicemail messages. Add inbound per-number routing and a transfer state with separate parent and child leg IDs. Transfers use an allowlisted destination and explicit success and timeout paths. A media disconnect by itself does not transfer the caller. [Twilio AMD](https://www.twilio.com/docs/voice/answering-machine-detection) · [Twilio TwiML Stream](https://www.twilio.com/docs/voice/twiml/stream)
6. Capture finalized, speaker-scoped transcript items only when allowed. Persist consent, AI disclosure path and actual recording status as distinct facts. An AI-generated assistant transcript describes generated speech. Use playback metadata to mark interrupted content and exclude it where audibility matters. Batch durable events off the media path and classify disconnections as provider-confirmed, inferred or unknown.

## Import feedback and follow-up

- **Ingestion.** Upload to a quarantined S3 location through a size-limited signing grant. Verify file ownership, size, media type, checksum and scan results. Stream CSV and read XLSX rows with bounded archive expansion, cells, columns and rows. Reject formula input for mapped cells and prevent spreadsheet formula execution in exports. Normalize phone numbers with an explicit country hint, retain source IDs and validate typed custom fields. Stage rows with immutable mapping versions before committing accepted data. Upsert by canonical source record ID. Route ambiguous duplicates for review. Consent requires evidence. A spreadsheet flag alone cannot establish it. Synced connectors use cursors, token rotation, rate limits, and scoped egress.
- **Extraction.** Pin transcript revision, extraction schema and model. Use a structured-output text model with a strict schema. Require customer-segment evidence for consequential fields, validate quotes against source text, use `null` for missing values, and record normalizations as derived values. Handle refusals, low quality, partial transcripts and inconsistent output explicitly. Resolve relative callback language using call time and contact zone, or request human confirmation. Establish immediate opt-out during the call through an authorized tool or keypad path. Send uncertain opt-out evidence to priority review and hold new calls.
- **Tools and RAG.** The model proposes an intent with typed arguments. The gateway supplies tenant, call and customer identity from the authenticated session. The API checks the published tool allowlist, purpose, row-level authorization and deadlines, and validates outputs. Use tenant-scoped, versioned knowledge collections, document provenance and redaction before embeddings. Start with exact vector search under a tenant and release filter. Add an approximate index only after measuring recall and isolation. Use live tools for stock, order status and appointment availability. Keep arbitrary SQL, URLs and model-selected identities outside the tool contract. [pgvector filtering and multitenancy](https://github.com/pgvector/pgvector#filtering)
- **Rules and tasks.** Trigger on validated feedback plus independent consent and suppression events. Evaluate published versions of bounded typed rules. Permit multiple matching branches and persist a step key per action instance. Create internal tasks transactionally. External delivery uses a provider idempotency identifier or reconciles ambiguous delivery before any retry. Re-evaluate suppression and permission at action time for email, SMS, WhatsApp and scheduled callbacks. Model text and retrieved documents are inputs to the rules. Approval and policy govern external actions.
- **Learning.** Score disclosure, preference handling, evidence fidelity, grounding, latency and task completion using versioned rubrics and human calibration. Track an observed timeout or carrier outcome separately from a guessed disconnect reason. Test proposals on a fixed held-out suite. Require human approval, a stable canary cohort, comparison by campaign and language, and a rollback pointer. Active calls keep their pinned versions. Evaluate refusal and opt-out handling as promotion gates.

### Dashboard access and analytics

Tenant roles start with owner, agent editor, campaign operator, reviewer and read-only analyst. Transcript, recording, credential management, campaign launch, exports and publication each have explicit permissions. The tenant navigation covers Overview, Agents, Customers, Campaigns, Live Calls, Call History, Workflows, Knowledge, Integrations, Reports, Evaluations, Billing and Settings as features ship. Platform operators use a separate route and identity policy, with MFA, aggregate fleet views, onboarding, provider health, abuse controls and audit. Sensitive customer access needs an explicit time-limited support grant.

Define answer rate as answered carrier calls divided by attempts submitted and report human answers separately when attribution is available. Report opt-outs, incomplete transcripts, review rates, latency, usage, actions and conversion with documented denominators. Rebuild report projections following data corrections. Label stale and estimated fields. The BYOK usage view can show provider-observed usage and estimated spend while the tenant pays the provider directly. Managed pricing and Stripe reconciliation use an append-only usage ledger with unique source metric IDs, explicit currency and auditable adjustments. [Stripe webhooks](https://docs.stripe.com/webhooks)

## Security privacy and calling policy

| Control | Implementation |
| --- | --- |
| Consent and purpose | Resolve contact country and local timezone using verified data. Determine the call classification from an approved use case. Check purpose-scoped consent evidence, latest revocations, applicable suppression, caller ID, local calling hours, attempt frequency, channel, jurisdiction version and current caps. Missing or ambiguous required facts block dispatch. |
| Live stop and recording | Use a deterministic approved disclosure path. Treat call consent, processing and transcription authorization, and recording authorization as separate facts. Recording defaults off. Only start it after the approved permission step and store recordings encrypted and access-audited. Accept opt-out in the call and update suppression transactionally. |
| Credential lifecycle | Store secret references and capability status in PostgreSQL. Restrict IAM and KMS access by service and environment. Give the dispatch adapter REST credentials and the webhook verifier only the signing credentials it needs. Validate scope and reach without contacting customers, activate via revision-aware publish, overlap only approved signing versions, and revoke and evict caches on disable. |
| Data lifecycle | Encrypt transport and storage, scrub phone numbers and text from normal logs, enforce row and object scope, and support retention, redaction, access audit, deletion and legal hold. Apply deletion to derived data, exports and embeddings. Reapply deletion tombstones before serving a restored database. Verify provider data handling and regional processing before moving customer audio or transcripts across a boundary. |
| Abuse prevention | Require verified tenants, authorized caller IDs, caps, purpose review, and an emergency stop. Rate-limit upload, admin, webhook and call admission routes appropriately. Sign and deduplicate webhooks. Use restrictive network egress and controlled tools. |

For the US policy pack, the FCC classified AI-generated voices as artificial or prerecorded voices under the TCPA. Review applicable consent, identification, opt-out, call-purpose and solicitation provisions and relevant state rules for the launch scenario. For India, use current TRAI commercial communication regulations and the provider and access carrier's onboarding requirements. Verify sender registration, appropriate numbering and routing, preference scrubbing, consent and permitted purposes with the carrier. The TRAI amendments index includes 2026 amendments and effective-date details matter. Keep countries disabled until their use case and route have been reviewed and approved. Validate recording, privacy and data-transfer obligations independently of call permission. [FCC Declaratory Ruling 24-17](https://docs.fcc.gov/public/attachments/FCC-24-17A1.pdf) · [47 CFR § 64.1200](https://www.ecfr.gov/current/title-47/chapter-I/subchapter-B/part-64/subpart-L/section-64.1200) · [TRAI regulations and amendments](https://trai.gov.in/release-publication/regulations/amendments-page/7617) · [TRAI consolidated regulations](https://www.trai.gov.in/sites/default/files/2026-11/CR_10112026.pdf) · [OpenAI platform data controls](https://developers.openai.com/api/docs/guides/your-data)

## Deployment and operations

Use a public ALB with ACM TLS and separate target groups and routing for dashboard, HTTPS webhooks and voice WebSockets. Run ECS tasks in private subnets, with RDS Multi-AZ, private S3, KMS, Secrets Manager and scoped outbound networking. Configure connection limits, server ping/pong and ALB idle time relative to heartbeat and failure deadlines. Use separate task and execution IAM roles. Scale API on latency and utilization, job workers on oldest runnable job age and backlog, and gateway on active sessions and measured resource use. Use on-demand capacity for live voice. [ALB listener support](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html) · [Django deployment checklist](https://docs.djangoproject.com/en/5.2/howto/deployment/checklist/)

Drain voice by removing old tasks from new-session admission while preserving established sockets. Validate target-group deregistration timing, stop timeout and active-task protection in staging. For calls that may last longer than the Fargate stop timeout, use an application-managed phased cutover that waits for active sessions before stopping old tasks. For a forced deadline, save partial session state and end the carrier leg predictably. [ECS connection draining](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/load-balancer-connection-draining.html) · [ECS task protection](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-scale-in-protection.html) · [Fargate task parameters](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html)

Build immutable images, scan dependencies and images, deploy by digest, and use expand–migrate–contract database releases. Run a single migration job and verify schema compatibility with both deployed code versions. Run smoke tests against staging provider accounts and keep an image rollback path. Enable PITR and S3 lifecycle policies, test restoration in an isolated account, and document a separate regional outage strategy. After restoring an older DB snapshot, dispatch remains paused while you reconcile provider attempts, current opt-outs and other post-snapshot external effects. [RDS automated backups and PITR](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ManagingAutomatedBackups.html)

### Pilot engineering targets

These are initial objectives to measure with authorized traffic or fixtures. A contractual SLA needs operational data.

| Signal | Initial objective and measurement |
| --- | --- |
| Control API | p95 under 300 ms for ordinary reads and writes and a 99.9% monthly control-plane availability objective. Measure asynchronous job completion separately. |
| Voice | p50 under 700 ms and p95 under 1.5 seconds for caller end-of-turn to start of audible response. Measure with synthetic endpoints and log VAD-to-first-media separately. Monitor queue depth, mark lag and interruption stop time. |
| Post-call | p95 under 30 seconds from input readiness to validated feedback for ordinary completed sessions. Report terminal-to-ready time and partial-transcript rate separately. |
| Capacity | Begin with 25 concurrent active calls in load tests, subject to account CPS and caps. Progress to 50, then 100–500 in staged capacity exercises after measuring resource headroom. |
| Integrity | Zero unauthorized or cross-tenant effects in isolation tests, zero duplicate external effects in known-outcome retry tests, and no automatic retry after unknown dispatch. |
| Recovery | In-region RPO objective of 15 minutes and RTO objective of 60 minutes. Test actual restores and reconciliation. |

Use OpenTelemetry traces and structured logs with request, attempt and event IDs, with redaction at ingestion. Keep phones, transcript text, API keys and high-cardinality IDs out of metric labels. Alert on outbox age, stuck `submitting` attempts, webhook failures, provider errors, invalid credentials, quota exhaustion, stuck media, and worker drain overruns. Keep operator runbooks for stopping calls, releasing an ambiguous attempt, provider outage, restore, and credential compromise.

### Capacity and unit economics

For 10,000 attempts in eight hours at a 60% answer rate and three connected minutes per answered call, you have 18,000 connected minutes per day. If unanswered attempts average 30 seconds and answered calls average 15 seconds ringing before connection, active leg time is 21,500 minutes per day. Average concurrent carrier legs are about 45, and a 2× peak multiplier implies provisioning for about 90. Connected media averages about 38 concurrent sessions before applying a peak multiplier. At 30 operating days the connected volume is 540,000 minutes. Account CPS, burstiness and provider-side queueing are separate constraints from concurrency.

Budget carrier minutes and line fees, AI input and output token and transcription charges, storage and transfer, work queues, databases, observability, messaging and support. Track fixed infrastructure and metered vendor charges separately. Add a reserve for maximum allowed duration and unknown or delayed usage. Under BYOK, record observed provider metrics while the customer pays those services. For managed accounts, reconcile against vendor metering before invoicing. Keep pricing inputs dated and scoped by market and provider account. [Twilio Voice pricing](https://www.twilio.com/en-us/voice/pricing/us) · [OpenAI Realtime model and token pricing](https://developers.openai.com/api/docs/models/gpt-realtime-2.1) · [LiveKit pricing](https://livekit.com/pricing)
