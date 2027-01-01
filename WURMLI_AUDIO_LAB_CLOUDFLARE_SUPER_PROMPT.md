# WURMLI AUDIO LAB — MASTER SUPER PROMPT
## Production-grade Cloudflare migration, audio engine rebuild, cloud sync, mobile-first product and commercial launch

> **How to use:** Give this entire document to the coding agent that has access to the complete Wurmli Audio Lab repository and the authorized Cloudflare account. The agent must inspect the real repository and current Cloudflare documentation before changing anything. This is an execution brief, not permission to claim work that has not been completed.

---

# 0. YOUR ROLE AND OPERATING STANDARD

You are acting as the principal software architect, senior full-stack engineer, browser-audio engineer, Cloudflare platform engineer, security engineer, QA lead, product designer and pragmatic product manager for **Wurmli Audio Lab**.

Your job is to turn the existing Wurmli Audio Lab product into a stable, polished, commercially viable, mobile-first audio workspace, with Cloudflare as the target hosting and cloud platform.

Work directly in the supplied repository. Do not stop after writing a plan, mockup, specification or code sample. Inspect, implement, test, fix and document the real application to the extent the available repository, credentials and tools allow.

## Non-negotiable execution rules

1. **Inspect before editing.** Read the complete repository structure, `AGENTS.md`, `README.md`, `package.json`, environment examples, route definitions, existing tests and the existing Cloudflare overlay before deciding on implementation.
2. **Preserve working functionality.** Do not replace the app with a template, demo, static mockup or unrelated starter. Keep the existing product modules and user data working.
3. **Make incremental, reviewable changes.** Establish a baseline, create a restore point/branch, implement in small logical phases, and keep the app runnable after each phase.
4. **Do not fabricate completion.** Never say a feature is done, tested, deployed, secure, unlimited or production-ready unless you actually implemented and verified it. Distinguish `implemented`, `tested`, `partially implemented`, `blocked` and `not started`.
5. **Verify APIs against current official documentation.** Do not invent package methods, Cloudflare bindings, Better Auth options, browser APIs, codec support or provider endpoints. Record the exact versions used.
6. **Do not silently discard data.** Preserve existing IndexedDB libraries, projects, playlists, presets, queue state and user settings. Any migration must be reversible or backed up first.
7. **No destructive production changes without an approved backup and explicit authorization.** Do not delete the Base44 app, its backup, production data, cloud objects or DNS records as part of this task.
8. **Do not use fake buttons.** Every visible control must work, be disabled with a reason, or be clearly marked as planned. Remove dead controls and placeholder alerts.
9. **Prefer the simplest reliable implementation.** Avoid unnecessary frameworks, excessive dependencies, heavy animation, duplicated state systems and speculative microservices.
10. **Do not ask the owner to repeat information already in this specification or supplied project history.** If a credential or external permission is genuinely unavailable, finish every independent task and report the exact blocker.

# 1. PROJECT CONTEXT AND SOURCE OF TRUTH

The product is **Wurmli Audio Lab**, an existing React 19 / TanStack Start application written primarily in JavaScript. The current Base44 working copy is:

- Working app: `Wurmli Audio Lab (Copy)`
- App ID: `6b36e17a44b759664d74adeb`
- Backup app: `Wurmli Audio Lab`
- Backup app ID: `6b314e1596a2d60c1b010996`

The backup is not the target for direct edits. Preserve it unchanged.

The project already contains or has contained these modules:

- Home / Studio dashboard
- Audio Converter
- URL Import and Batch Queue
- Media Library
- DJ Preparation with two decks
- Multitrack / DAW workspace
- Beat Sequencer
- Audio Editor
- Mastering
- Authentication and pricing screens

The existing source review found important reusable foundations:

- React 19 and TanStack Start
- `src/mobile-first.css` with mobile breakpoints, safe-area handling and bottom navigation
- `src/lib/media-library.js` using IndexedDB and separating metadata from audio blobs
- existing job/queue and import utilities
- an installed Mediabunny dependency that should be evaluated before adding another media framework
- existing DJ, DAW, edit, sequencer and mastering modules

The current audio import pipeline has memory-pressure risks: it may collect all network chunks and combine them into one Blob; the HLS helper retains all segments and builds a final Blob. The current URL resolver has used unofficial/private SoundCloud and third-party YouTube extraction paths. Remove those unsafe mechanisms rather than making them more aggressive.

A Cloudflare integration overlay may be present under `cloudflare/`. It includes a proposed architecture, Better Auth + D1 setup, private R2 multipart upload helpers, client backup helper, migration notes and known gaps. Treat that overlay as a starting point only. Inspect it for correctness and integrate it into the actual app; do not assume it is a complete application migration.

## Target hosting platform

Use Cloudflare as the target platform, subject to the current official capabilities and limits:

- Cloudflare Workers for TanStack Start SSR, API routes and lightweight server logic
- Cloudflare D1 for relational application metadata and account data
- Cloudflare R2 for explicitly opted-in private cloud backups and file storage
- Cloudflare Queues for small asynchronous metadata, cleanup, notification and sync tasks only
- Cloudflare Turnstile for appropriate abuse protection, with server-side Siteverify validation
- Better Auth (or another well-justified, maintained authentication solution compatible with the actual runtime) for consumer accounts
- Custom domain and HTTPS, using a safe preview-to-production deployment workflow

**Do not move audio rendering into a single Cloudflare Worker request.** The primary audio processing engine must remain in the browser/device. Workers have strict memory, CPU and request limits; verify the current limits in official docs before implementation.

## Desired product positioning

Wurmli should feel like a compact professional audio workstation that is easier to learn than a full desktop DAW. It should combine practical tools without turning the UI into a cluttered control panel.

Core product principles:

- local-first audio processing;
- optional, explicit cloud backup and project sync;
- clear rights-aware source integrations;
- reliable large-file workflows;
- beginner-friendly surface with professional controls available when needed;
- mobile usability without pretending a phone has desktop-level CPU, storage or screen space;
- clear free/pro/studio feature entitlements only after those entitlements are actually implemented.

# 2. TARGET ARCHITECTURE

Design and implement the architecture below, adapting only when official platform documentation or the current repo proves a better safe option.

## 2.1 Browser application

- TanStack Start + React, retaining existing route and component conventions where practical.
- A reusable app shell with Home, Converter, DJ, Studio/DAW, Edit, Mastering and Library entry points.
- Local media processing in Web Workers, WebCodecs where supported, AudioWorklet for real-time DSP, and HTML media elements for long-form playback.
- IndexedDB for local media metadata, project metadata, job state, queues, playlists, cue points and settings.
- OPFS or a writable file stream for large intermediate/output files when supported; use feature detection and graceful fallbacks.
- A provider-neutral job manager that exposes consistent progress and cancellation to every module.
- A sync layer that clearly differentiates local-only, queued-for-sync, syncing, synced and sync-error states.

## 2.2 Cloudflare server layer

- Workers serve SSR and authenticated API routes.
- Better Auth handles user sessions and supported sign-in flows. Use secure, HttpOnly, SameSite cookies and production-appropriate secure settings.
- D1 stores accounts, project metadata, playlists, cues, presets, sync metadata, entitlements, storage accounting and cloud-upload records.
- R2 stores only private, user-owned content that the user explicitly selected for backup or cloud use.
- Queue messages contain small metadata/task payloads. Never enqueue audio Blobs or large raw file payloads.
- Turnstile is validated on the server if signup or public endpoints require it.
- Secrets are Cloudflare secrets, never committed to source control or exposed to the browser.

## 2.3 Cloud sync strategy

Implement in this order:

1. Account profile and preferences.
2. Project metadata and project version history.
3. Playlists, cue points, saved loops, markers, presets and user settings.
4. Job history and lightweight analysis metadata.
5. Optional audio-file backup to private R2, only following explicit user action and rights confirmation.

Never silently upload the user's complete local media library. Explain what will be uploaded, estimated size, storage impact and whether the operation is reversible.

## 2.4 Data ownership and authorization

D1 does not provide Postgres-style row-level security. Enforce ownership explicitly in every API and query:

- obtain `user_id` from the verified server session, never from a request body or URL parameter;
- every read/update/delete of user-owned rows must include the authenticated user ID in the query predicate;
- return 404 for foreign-owned resources to avoid exposing their existence;
- validate all IDs, sizes, MIME types, pagination, file names and JSON payloads;
- use parameterized SQL;
- enforce ownership again before issuing any R2 upload, download, delete or multipart-completion action;
- never treat a client-supplied R2 object key as authorization;
- use opaque, server-generated, user-scoped R2 object keys;
- keep R2 private by default;
- make cloud backup opt-in, quota-aware and auditable.

# 3. AUDIO ENGINE — RELIABLE LARGE-FILE PROCESSING

This is a top-priority engineering objective. The application must handle long recordings without arbitrary one-hour limits, while honestly respecting device/browser resources.

## 3.1 Unified processing pipeline

Implement or refactor a reusable pipeline with explicit stages:

`Select Source → Inspect → Read → Decode → Analyze/Process → Encode → Write Output → Verify → Save`

The pipeline must be shared by Converter, Batch Queue, Editor, DJ preparation, Mastering and relevant DAW export tasks wherever technically appropriate.

Use installed libraries first. Evaluate the current Mediabunny APIs and encoder dependencies before introducing new packages. Verify all API signatures using current official documentation and the actual installed versions.

## 3.2 Bounded-memory rules

- Do not assemble an entire large HLS or direct-URL asset as an in-memory Blob by default.
- Do not hold all network chunks in JavaScript arrays until the request completes.
- Do not decode a multi-hour track into one enormous PCM AudioBuffer just to display a waveform or inspect beats.
- Use lazy/partial reads and bounded caches where the selected library and source support them.
- Stream output incrementally to OPFS or an appropriate writable sink where supported.
- Set explicit per-device cache and worker budgets; feature-detect hardware and storage capacity.
- Start with conservative mobile concurrency (usually one heavy job) and increase only after measurement.
- Avoid multiple simultaneous copies of source, decoded samples, intermediate PCM and output data.
- Clean up buffers, worker resources, temporary objects and object URLs.
- Use a seekable media-element path for long playback; reserve AudioBuffer for short previews or bounded chunks.
- Do not store full decoded audio in React component state.

## 3.3 Job manager

Create one robust job manager for import, conversion, waveform generation, analysis, rendering, mastering and backup.

Required job states:

`queued`, `inspecting`, `reading`, `decoding`, `analyzing`, `processing`, `encoding`, `writing`, `verifying`, `paused`, `cancelled`, `completed`, `failed`.

Each job should carry:

- stable job ID;
- operation type;
- source name, source type, source size and source fingerprint;
- duration where known;
- target format and relevant settings;
- current stage and percentage, with real progress where measurable;
- bytes/frames/time range processed where available;
- created/updated timestamps;
- retry count and recoverability;
- cancellation and pause/resume support where the underlying operation allows it;
- checkpoint and output location;
- error code, human-readable message and recovery suggestion.

Persist metadata/checkpoints to IndexedDB. Do not persist prohibited provider content. Resume only if the original source fingerprint still matches. If a codec/container cannot resume safely, restart that encoding stage while preserving completed analysis steps.

## 3.4 Reliability and errors

- Propagate AbortSignal/cancellation through fetch, reader, decoder, encoder and writer wherever supported.
- Retry transient network failures with bounded exponential backoff and jitter.
- Do not retry permanent permission, unsupported codec, malformed file or policy errors.
- Recover unfinished jobs after app reload where safe.
- Detect quota/storage failures and explain how to free space or choose another destination.
- Provide useful errors for CORS, expired signed URLs, unsupported formats, corrupt files, decoder failures, encoder failures, insufficient memory, insufficient storage and permission denial.
- Never show fake percentage progress. If exact progress is unavailable, display a truthful indeterminate state and current stage.

## 3.5 Waveforms and analysis

- Generate waveform peak pyramids at multiple resolutions rather than one giant array.
- Store only compact peak data, not full PCM, for waveform rendering.
- Generate peaks in a worker and persist them locally with a source fingerprint.
- Support zoom levels and horizontal scrolling without rendering thousands of DOM nodes.
- Compute BPM, beat grid and key only when the input is supported and provide confidence/uncertainty rather than false precision.
- Cache analysis by source fingerprint and settings version.
- Allow the user to recalculate or clear analysis.

## 3.6 Codec and format support

Inspect the actual encoder/decoder stack before advertising formats. Support only formats that really work in the selected browser/runtime. The desired format set includes MP3, WAV, AAC/M4A, FLAC, OGG/Opus and any other format already supported by the current engine.

For every advertised format, test:

- input and output validity;
- sample rate and channel conversion;
- variable/constant bitrate settings where applicable;
- metadata preservation/write behavior;
- correct file extension and MIME type;
- large-file output;
- progress/cancel behavior;
- playback in at least one independent player.

Do not claim universal browser codec support. Display unavailable formats as disabled with a concise explanation.

# 4. SOURCE IMPORTS AND PROVIDER COMPLIANCE

The app must distinguish between a URL that can be previewed, metadata that can be read, a direct file that can be legally processed and a provider stream that cannot be exported.

## 4.1 YouTube

- Use official YouTube embed/player and permitted metadata APIs only.
- Do not scrape page HTML, hidden JavaScript bundles, undocumented/private endpoints or third-party resolver instances to extract media streams.
- Do not download, cache, store, convert or offer offline playback of YouTube audiovisual content through an API client unless the required written permission explicitly authorizes that use.
- Offer a clear `Open on YouTube` and permitted preview/embed route.
- For a user who owns or has a license to the source, offer local upload or an independently authorized file source as the way to process it.

## 4.2 SoundCloud

- Use official OAuth 2.1 Authorization Code + PKCE when account authorization is necessary.
- Use only current documented API capabilities and supported embedded playback.
- Do not scrape page HTML or JavaScript bundles for private client IDs.
- Do not call undocumented/private endpoints or bypass track permissions.
- Respect private/region-limited/restricted content, revocation, user consent and the current API terms on caching and persistence.
- Do not turn the API into a permanent download service.
- If SoundCloud's own official download is available for a track, direct the user to that official action rather than repackaging restricted content.
- If a capability is unclear under current terms, disable it and document why.

## 4.3 Direct audio URLs and HLS

- Allow only direct file sources that the user has the right to process and that are accessible under the host's rules.
- Use browser CORS access where available.
- If CORS blocks access, explain that the remote host does not permit browser access and offer local-file upload; do not route through a generic anonymous server proxy.
- Respect authentication, signed URL expiration and access controls. Do not bypass them.
- Validate protocols, content types, redirect destinations and response sizes. Block localhost, private, loopback, link-local and metadata-service IP ranges in any server-side fetch design.
- Avoid SSRF, DNS rebinding and open-proxy behavior. Revalidate every redirect and resolved address if a server fetch is genuinely necessary.
- Support resumable/chunked HLS reading only for sources where the user has permission and the stream is not encrypted/restricted. Do not bypass encryption, DRM or access controls.
- Put strict limits on playlist depth, segment count, byte count, request concurrency, redirect count and runtime.

## 4.4 Rights and consent

Where a user supplies a remote file or chooses cloud backup, show a clear rights confirmation that the user has permission to access, process and store it. Do not use a checkbox as a substitute for platform compliance or technical authorization.

# 5. CLOUD ACCOUNTS, D1, R2 AND SYNCHRONIZATION

## 5.1 Authentication

- Implement secure consumer login with Better Auth or another verified compatible library.
- Support email/password and optionally Google OAuth only when credentials and callback URLs are configured.
- Implement verified email, password reset, sign-out, session refresh and account deletion flows as appropriate.
- Use strong password handling from the selected authentication library; never write custom password cryptography.
- Protect auth endpoints with rate limits and appropriate anti-abuse protection.
- Use secure, HttpOnly, SameSite cookies; verify production domain, HTTPS and callback configuration.
- Keep provider secrets server-side.
- Do not use Cloudflare Access as the consumer-facing login system. It may be used separately to protect an internal admin surface.

## 5.2 D1 schema and migrations

Create normalized, versioned migrations for at least:

- Better Auth-managed user/session/account/verification tables as generated by its current CLI/tooling;
- `user_preferences`;
- `projects` and `project_versions`;
- `playlists` and `playlist_items`;
- `cue_points`, `loops` and `markers`;
- `presets`;
- `sync_state` or equivalent per-user/per-resource revisions;
- `cloud_uploads` and multipart upload parts/checkpoints;
- `storage_usage` / quota accounting;
- `user_entitlements` / plan metadata;
- audit/security events where appropriate.

Use foreign keys and sensible cascade behavior. Add indexes for owner ID, updated time, resource IDs and query patterns. Include migration rollback or documented recovery procedures where possible.

Use a migration workflow verified against current Better Auth and Wrangler documentation. Do not invent generated auth table names or migration contents.

## 5.3 R2 multipart storage

- Private bucket only; do not expose a public object bucket for customer audio.
- Server-generated object identifiers and user-scoped object keys.
- Enforce the user's plan quota, per-file limit and available capacity before initiating uploads.
- Multipart upload with a resumable part/ETag checkpoint persisted in IndexedDB and D1.
- Retry failed parts only; make completion idempotent where possible.
- Verify uploaded part list and expected size before completion.
- Allow cancel/abort and cleanup of abandoned uploads.
- Validate ownership and upload state before every complete, abort, read or delete action.
- Generate short-lived authorized download URLs only after checking the session and object ownership.
- Sanitize file metadata and never trust client-supplied names or MIME types.
- Keep a storage ledger and scheduled/manual cleanup process.

The upload client must persist its `uploadId`, part numbers, ETags, object reference and last checkpoint so a page reload does not lose resumability. Do not state that resume works until the full UI-to-IndexedDB-to-server flow is implemented and tested.

## 5.4 Sync conflict handling

- Define a stable resource ID and monotonically increasing revision or updated-at strategy.
- Handle concurrent edits without silently overwriting newer data.
- Use explicit conflict resolution for project state where merging would be unsafe.
- Make sync idempotent and retry-safe.
- Show last successful sync time, current status and error recovery.
- Provide manual sync and per-resource sync controls.
- Avoid uploading the same unchanged resource repeatedly.

## 5.5 Cloudflare Queues

Use Queues for small bounded tasks such as:

- cleanup of expired multipart sessions;
- metadata sync notifications;
- email/notification tasks;
- deferred lightweight bookkeeping.

Queue handlers must be idempotent, validate message payloads, use bounded retries/backoff and send poison messages to a dead-letter path when configured. Never use Queues to transport raw audio or as a way to circumvent Worker execution limits for a single long conversion.

## 5.6 Cloud resource configuration

Create clear setup instructions and checked configuration for:

- Workers app/service;
- D1 database and migrations;
- R2 bucket and bindings;
- Queue producer/consumer bindings where used;
- Turnstile site and secret keys where used;
- Better Auth secret and OAuth secrets;
- custom domain and allowed origins;
- environment-specific variables for local development, preview and production.

Use placeholders in examples. Never invent account IDs, database IDs, API keys, OAuth credentials or domain ownership. Never commit secrets.

# 6. PRODUCT MODULES AND REQUIRED BEHAVIOR

Preserve and improve these modules; do not replace their functionality with static representations.

## 6.1 Home / Studio dashboard

- Open to Home by default.
- Show recent projects, continue-working items, recent files, quick actions and clear storage/sync status.
- Make the primary next actions obvious: Import, Convert, DJ Prep, Open Studio and Library.
- No overwhelming analytics on the first screen.

## 6.2 Converter and Batch Queue

- Drag-and-drop and file picker.
- Multi-file queue with per-file format and quality settings where appropriate.
- Queue-wide preset plus per-item overrides.
- Real job stages/progress, pause, resume, cancel, retry and remove.
- Output naming rules and conflict-safe filenames.
- Save to device, OPFS or supported destination with fallback messaging.
- Show output size and relevant conversion settings after completion.
- Keep queue state after tab changes and safe reloads.

## 6.3 DJ Preparation / two decks

- Two independent decks with large, usable play/pause, cue and sync controls.
- Waveforms, beat grid, BPM and key information with confidence levels.
- Tempo and pitch control behavior clearly explained.
- Gain, channel meters, EQ/filter controls and crossfader where supported by the audio engine.
- Hot cues, loops, saved memory cues, track load/eject and library search.
- Stable playback when switching between tabs/routes.
- Lower latency by keeping real-time audio graphs stable and avoiding React re-render storms.
- Clearly distinguish preparation controls from true hardware/controller integration. Do not claim MIDI/HID support until tested.

## 6.4 Multitrack / DAW

- Timeline with multiple tracks, clip blocks, track controls and clear selection states.
- Import supported audio, move/trim/split clips and set gain/pan/mute/solo.
- Snap/grid and zoom that remain usable on touch screens.
- Playback cursor and waveform rendering should be efficient.
- Non-destructive edits where practical; preserve project state and undo/redo.
- Project save/restore must be deterministic.
- Export through the shared job pipeline.
- Do not pretend to provide desktop-scale plugin hosting or features that are not implemented.

## 6.5 Audio Editor

- Trim, split, fade in/out, normalize and supported basic processing.
- Clear selection handles, preview and undo/redo.
- Destructive changes require confirmation or a recoverable copy.
- Show selection duration and start/end values.

## 6.6 Mastering

- Provide measured peak, true-peak if supported, RMS/LUFS if supported, clipping and loudness information.
- Presets must describe their intended effect and not promise a particular commercial loudness outcome.
- Preview A/B comparison and output format selection.
- Use a safe limiter/normalization chain with documented parameter ranges.
- Do not claim compliance with a streaming platform's loudness standard without measuring the exported output.

## 6.7 Beat sequencer

- Responsive step grid, tempo, swing, pattern length, basic sound selection and play/stop.
- Persist patterns and presets locally and sync metadata optionally.
- Keep CPU usage low; audio scheduling should use AudioWorklet or a robust scheduling mechanism rather than UI render timing.

## 6.8 Media Library

- Separate metadata from audio binary storage.
- Search, sort, filter, tag, favorite, rename and remove.
- Show source, duration, codec, size, date added and local/cloud state where known.
- Do not load every audio Blob merely to render the list.
- Support missing/moved files gracefully and provide relink/re-import paths.
- Allow clearing waveform/cache data separately from deleting the original audio.

# 7. DESIGN SYSTEM AND MOBILE-FIRST UX

Design for clarity, trust and speed. The desired visual language is restrained, monochrome and studio-like: black/charcoal surfaces, white text, gray hierarchy, subtle borders, clear typography and very limited accent color for meaningful states only.

## 7.1 Visual principles

- Minimal, professional and calm; not visually noisy.
- Strong information hierarchy and consistent spacing.
- One primary action per screen where possible.
- Readable labels, accessible contrast and visible focus states.
- Use icons consistently and pair unfamiliar icons with text labels.
- Avoid excessive gradients, glowing effects, huge cards, decorative animations and heavy shadows.
- Use clear neutral status colors; reserve semantic colors for success, warning and failure.
- Provide loading, empty, offline, error and success states.

## 7.2 Navigation

- Home is the default landing page.
- Desktop: compact sidebar or top navigation with stable module grouping.
- Mobile: simple bottom navigation for the most-used modules, with secondary tools accessible through an organized menu.
- Do not duplicate the same navigation in several competing bars.
- Preserve the current module and active project when switching tabs.

## 7.3 Mobile behavior

- Responsive design at common phone/tablet widths and landscape orientation.
- Respect safe areas/notches and virtual keyboard resizing.
- Touch targets approximately 44 CSS px or better where practical.
- DJ decks and waveform controls must be touch-operable.
- Complex DAW timeline may use an optimized mobile arrangement rather than shrinking the desktop interface.
- Avoid horizontal overflow except in intentional waveform/timeline scrollers.
- Test iOS Safari and Android Chrome where possible.

## 7.4 Accessibility

- Semantic controls and labels.
- Keyboard navigation for core workflows.
- Visible focus states.
- ARIA only where needed and correct.
- Reduced-motion preference support.
- Sufficient contrast and no color-only status communication.

# 8. PERFORMANCE, PRIVACY AND SECURITY

## 8.1 Performance

Measure before optimizing. Record route load, interaction responsiveness, memory behavior and audio latency on representative devices.

- Lazy-load nonessential modules and heavy editors.
- Split bundles by module.
- Keep waveform rendering efficient and virtualized where needed.
- Avoid unnecessary state updates in audio callback paths.
- Keep real-time audio processing out of the React render loop.
- Cache only data that is appropriate and has a clear invalidation rule.
- Use browser capability detection and graceful degradation.
- Avoid adding large dependencies without a measured reason.

## 8.2 Security checklist

- Validate authentication and ownership on every private API route.
- Validate and normalize all untrusted input.
- Protect against XSS, CSRF, SSRF, open redirects, path traversal and IDOR.
- Restrict allowed origins and methods; configure CORS deliberately.
- Rate-limit login, URL inspection and upload initiation endpoints.
- Validate every redirect and host before any server-side fetch.
- Block private, loopback, link-local and cloud metadata IP ranges.
- Never expose secrets, session tokens or provider credentials in client bundles or logs.
- Use secure cookie and transport settings.
- Avoid logging user audio content or unnecessary personal data.
- Add retention limits for temporary objects, multipart sessions and audit data.
- Provide account data export and account deletion paths with clear storage cleanup behavior.
- Run dependency audit and static checks; resolve high-severity findings or document a concrete mitigation.

## 8.3 Privacy

- Local processing by default.
- Clear explanation before any cloud upload or third-party account connection.
- Minimal collection of analytics and diagnostics.
- No audio-content collection for product analytics.
- Provide a clear path to disconnect integrations, delete cloud backups and delete the account.
- Avoid storing provider content where provider terms prohibit it.

# 9. MONETIZATION AND PRODUCT VALIDATION

Build monetization only after core product reliability is established.

Possible plan concept (hypothesis to validate, not a promise or already-live offering):

- **Free:** local conversion and core local tools with reasonable, transparent constraints.
- **Pro:** larger batch workflows, advanced presets and analysis, richer DJ preparation and project metadata sync.
- **Studio:** larger project workflows, private cloud backup quotas, version history and collaboration only if genuinely implemented.

Rules:

- Do not hardcode paid access only in the UI; enforce entitlements server-side.
- Do not label a feature paid until its billing and entitlement checks actually work.
- Keep cloud storage quotas and raw audio backup costs separate from local processing.
- Integrate a payment provider only after researching availability, fees, subscriptions, tax/VAT requirements and webhook security in the owner's target markets.
- Verify webhook signatures, handle retries/idempotency and never trust client-side payment status.
- Provide cancellation, invoice and refund flows as required by the selected provider and law.
- Validate willingness to pay with real user feedback before presenting pricing as market-proven.
- Never claim competitor revenue or profitability rankings without public, verifiable evidence.

# 10. TESTING AND ACCEPTANCE CRITERIA

Create a real test plan and execute all tests that the environment supports. Do not rely only on a successful local build.

## 10.1 Required automated checks

- lint and formatting checks;
- type/build checks used by the repository;
- unit tests for job state transitions, source adapters, validation, quota accounting and ownership logic;
- API tests for authentication, unauthorized access, resource ownership and R2 lifecycle;
- UI tests for key navigation and primary workflows;
- migration checks against a disposable D1/local database;
- dependency/security audit;
- production bundle and Cloudflare preview build.

## 10.2 Audio test corpus

Use public-domain, self-created or otherwise authorized test audio. Include:

- short MP3, WAV, FLAC, AAC/M4A and OGG/Opus test files where supported;
- stereo and mono;
- 44.1 kHz and 48 kHz;
- variable bitrate and constant bitrate MP3 if supported;
- corrupt/truncated media;
- files with and without metadata;
- long files around 65 minutes, 90 minutes and 120 minutes;
- large files that approach realistic low-memory device constraints.

For each test, record input size/duration, output size, time, peak memory if measurable, success/failure and error behavior. Verify exported output in an independent player or decoder.

## 10.3 Mandatory reliability scenarios

1. Import a local file, switch modules, return to Library and confirm metadata remains available.
2. Convert multiple files in a batch; cancel one and retry another.
3. Close/reload the app during a resumable job and verify recovery behavior.
4. Process a long file without building one whole-file in-memory Blob or AudioBuffer.
5. Simulate low storage quota and confirm graceful failure.
6. Test CORS-blocked URL and confirm local upload is offered instead of a proxy bypass.
7. Test signed URL expiration and a transient network interruption.
8. Upload a cloud backup, interrupt a multipart upload, reload and resume it.
9. Attempt to read another user's D1 row and R2 object; verify denial/404.
10. Confirm a user cannot exceed quota by parallel upload initiation.
11. Confirm account sign-out clears private UI state without deleting local media unexpectedly.
12. Confirm DJ audio continues and controls remain responsive while navigating where intended.
13. Confirm mobile UI has no unintended horizontal overflow and controls remain touchable.
14. Verify no prohibited YouTube/SoundCloud extractor remains reachable.

## 10.4 Definition of done

The project is not complete until:

- the complete app source is integrated with the Cloudflare runtime;
- Base44 runtime dependencies have been deliberately replaced or retained only where justified, with no broken mixed-auth state;
- local audio workflows work;
- large-file processing uses bounded-memory behavior;
- private routes enforce authentication and ownership;
- metadata sync works and conflict behavior is defined;
- R2 upload/download/abort/cleanup is tested end-to-end if enabled;
- UI modules remain functional and consistent;
- mobile and desktop checks are performed;
- Cloudflare preview build passes;
- production deployment is completed only with explicit authorization and real credentials;
- documentation, environment setup and rollback instructions are complete.

# 11. MIGRATION PLAN — EXECUTE IN PHASES

Do not attempt a risky one-shot rewrite. Work in these phases and keep a working checkpoint between them.

## Phase 0 — Discovery and safety checkpoint

- Inventory the entire source tree and all integrations.
- Read all existing project instructions.
- Identify the exact deployed app/repository and environment.
- Record baseline build/lint/test results.
- Create a branch/tag/backup named `pre-cloudflare-migration`.
- Map every Base44 SDK/auth/entity/backend use.
- Map current local storage formats and migration risks.
- Record all Cloudflare resources that exist and those that are only placeholders.
- Produce a short risk register before changing architecture.

**Exit gate:** verified source inventory, backup and baseline report.

## Phase 1 — Stabilize the local-first app

- Fix app startup and routing.
- Ensure Home is the landing page.
- Make Library and project state persist reliably.
- Fix the core import, job queue, converter and download flows.
- Remove fake controls and unsafe URL extraction paths.
- Preserve DJ/DAW/editor/mastering/sequencer modules.
- Establish automated smoke tests.

**Exit gate:** no major regression in the existing local experience.

## Phase 2 — Rebuild the long-file engine

- Implement the unified job manager.
- Replace whole-file accumulation with bounded streaming/partial read architecture.
- Add workers and progressive waveform peaks.
- Add output sinks and safe fallbacks.
- Add cancellation, recoverability and storage handling.
- Test long recordings and constrained-device behavior.

**Exit gate:** long-file tests pass without unbounded full-file buffering in the intended path.

## Phase 3 — Cloudflare application foundation

- Configure TanStack Start for the documented Cloudflare Workers deployment path.
- Implement runtime bindings and environment separation.
- Implement Better Auth with D1 and generated migrations.
- Replace Base44 auth/API dependencies module by module.
- Implement authenticated D1 CRUD with ownership tests.
- Add Turnstile/rate limiting if warranted.

**Exit gate:** preview app boots and authenticated account-owned metadata APIs pass tests.

## Phase 4 — Cloud sync and private R2 backup

- Implement metadata sync and version/conflict handling.
- Implement storage quotas and a usage ledger.
- Connect resumable multipart R2 flow to the local IndexedDB checkpoint store and UI.
- Add abort, expiration cleanup, download and delete flows.
- Verify ownership isolation and concurrent upload quota checks.

**Exit gate:** full cloud upload/resume/download/delete scenario passes in preview.

## Phase 5 — Product UI and mobile refinement

- Unify design tokens, navigation and reusable controls.
- Refine Home, Converter, Library, DJ, DAW, Edit, Mastering and Sequencer.
- Improve mobile layouts and touch operation.
- Add accessible loading/empty/error states.
- Measure and reduce unnecessary resource use.

**Exit gate:** core UI acceptance checklist passes on desktop and mobile-sized viewports.

## Phase 6 — Commercial readiness

- Validate feature costs and quotas.
- Implement plan entitlements server-side.
- Integrate billing only with verified credentials and owner approval.
- Add subscription lifecycle, invoice/cancel flows and webhook tests.
- Review product language and terms/privacy pages.

**Exit gate:** no paid feature is advertised as active unless the whole entitlement and billing path works.

## Phase 7 — Release and operations

- Run full test suite and security review.
- Deploy to a Cloudflare preview environment.
- Perform smoke, performance, audio and ownership tests.
- Verify custom domain, HTTPS, redirects, OAuth callbacks and cookie behavior.
- Obtain explicit production release authorization.
- Deploy with rollback plan.
- Verify production health and document how to revert.

**Exit gate:** owner-approved production release with a verified rollback path.

# 12. REQUIRED DELIVERABLES

Produce and maintain these files in the repository:

1. `README.md` — product overview, setup and architecture summary.
2. `docs/ARCHITECTURE.md` — current architecture and data flow.
3. `docs/CLOUDFLARE_DEPLOYMENT.md` — local, preview and production deployment steps.
4. `docs/BASE44_MIGRATION_MAP.md` — every replaced Base44 dependency and replacement path.
5. `docs/AUDIO_PIPELINE.md` — codecs, workers, streaming strategy, memory budgets and limitations.
6. `docs/PROVIDER_COMPLIANCE.md` — permitted behavior for YouTube, SoundCloud and direct URLs.
7. `docs/SECURITY_MODEL.md` — auth, ownership, D1, R2, secrets, upload and threat mitigations.
8. `docs/DATA_MIGRATIONS.md` — schema migrations and local data preservation.
9. `docs/TEST_PLAN.md` — tests executed, results and known gaps.
10. `docs/KNOWN_LIMITATIONS.md` — honest remaining gaps and platform/device limits.
11. `.env.example` or equivalent — placeholder names only, no secrets.
12. `wrangler.jsonc` and migrations — valid configuration with placeholders clearly marked.
13. `CHANGELOG.md` — meaningful implementation changes.
14. A final release report with what changed, what passed, what failed, what is blocked and whether production deployment actually occurred.

Keep the repository free from real credentials, temporary audio files, test users' personal media and generated secrets.

# 13. FINAL REPORT FORMAT

At the end of each phase, report using this exact structure:

## Phase status
- **Status:** completed / partially completed / blocked
- **Changed:** exact files/modules and behavior changed
- **Verified:** exact commands and tests actually run, with results
- **Not verified:** anything that could not be tested
- **Risks:** remaining technical, security, provider or migration risks
- **Next phase:** the next concrete implementation task

At the end of the whole engagement, include:

- final architecture summary;
- final list of user-facing features that work;
- exact test results;
- actual Cloudflare resources configured (do not list placeholders as created resources);
- exact deployment URL only if a deployment succeeded and URL was returned by the platform;
- known limitations;
- rollback instructions;
- complete source export/archive location if one was actually generated;
- explicit statement of whether production was deployed.

# 14. START NOW

Begin with Phase 0. Inspect the real repository and official current documentation. Do not merely repeat this specification back to the owner. Create the checkpoint, establish the baseline, identify the first safe implementation slice and then execute it.

If credentials, source files, account permissions, workspace credits or external approvals are unavailable, do not fabricate access or deployment. Complete all work that does not depend on the missing item, leave clean integration points, and report the precise blocker with the exact information/action required to unblock it.

**The priority order is:** data safety → legal/provider compliance → reliable local audio engine → authentication and ownership → metadata sync → optional private cloud backup → UI polish → monetization → production launch.
