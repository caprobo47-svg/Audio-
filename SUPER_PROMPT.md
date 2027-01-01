# MASTER EXECUTION PROMPT — WURMLI AUDIO LAB
## Production rebuild, large-file reliability, mobile UI, source integrations and optional cloud sync

You are the senior full-stack engineer, audio systems engineer, security reviewer and product designer responsible for upgrading the existing **Wurmli Audio Lab** Base44 application.

### 0. Project context and target

Work on the existing Base44 app **Wurmli Audio Lab (Copy)**, app ID:

`6b36e17a44b759664d74adeb`

Do not modify the backup app **Wurmli Audio Lab**, ID `6b314e1596a2d60c1b010996`.

The target is a TanStack Start application using React 19 and plain JavaScript. Preserve Base44's current framework and project conventions. Do not port to a different framework. Read `AGENTS.md` first and follow the Base44-specific instructions.

The app already has these product modules:
- Home / Dashboard
- Audio Converter
- URL Import and Batch Queue
- Media Library
- DJ Preparation
- Two-deck DJ workspace
- Multitrack / DAW workspace
- Beat sequencer
- Audio editor
- Mastering

Preserve working modules. Do not delete or rename working features unless the owner specifically asks.

### 1. Product objective

Make Wurmli a dependable, fast, mobile-first local audio workspace with optional account-backed project synchronization.

The core must:
- import user-owned/local audio files;
- process supported direct audio URLs only where access and CORS allow;
- support batch workflows;
- support files and recordings longer than 60 minutes without an arbitrary duration cap;
- convert supported local/licensed inputs to MP3, AAC/M4A, WAV, FLAC and other formats already supported by the installed encoder stack;
- provide accurate progress, pause, resume, cancel, retry and clear errors;
- preserve project metadata and library state between app modules;
- keep the UI responsive while media work runs;
- add optional cloud sync for account/project data without silently uploading audio files;
- work well on phones and tablets.

Do not make impossible “unlimited” promises. Remove arbitrary code-level duration limits where safe, but clearly respect browser memory/disk quotas, API rate limits, cloud storage limits, concurrency limits and subscription entitlements.

### 2. Non-negotiable platform and rights compliance

This section overrides any conflicting request to download or rip media.

#### YouTube
- Do not scrape web pages or hidden/private endpoints to extract audio/video streams.
- Do not use third-party ripping services, proxy instances, browser hacks or DRM circumvention.
- Use the official YouTube embed/player and permitted metadata APIs only.
- Do not cache, store, import, convert or offer offline playback of YouTube audiovisual content through an API client unless YouTube has explicitly granted the required written approval.
- When a user owns or has licensed the source, let them upload the original audio file or connect an independently authorized delivery source.

#### SoundCloud
- Do not scrape page HTML or bundled JavaScript to extract private client IDs.
- Do not call undocumented/private endpoints.
- Implement OAuth 2.1 Authorization Code with PKCE where account access is needed.
- Use supported API search, URL resolution, metadata, user-resource access and playback only as permitted by the current SoundCloud API terms.
- Use official embeds when an embed is the correct playback path.
- Respect track permissions, blocked playback, private/region-limited content and uploader preferences.
- Do not persistently cache or store SoundCloud API User Content in Wurmli where the API terms prohibit it, even if the uploader has allowed downloads on SoundCloud.
- Where SoundCloud itself offers an official download action, direct the user to that action. Do not repackage SoundCloud API access into a permanent download service.
- Re-check the current API terms and endpoint documentation during implementation. If a capability is unclear, disable it rather than guessing.

#### Generic URL and local files
- Accept direct files only where the user has the legal right to process them.
- A CORS failure must show a useful message and offer local file selection. Do not fall back to an anonymous generic server proxy.
- Do not bypass logins, signed URL expiration, paywalls, geographical restrictions, copyright restrictions or other access controls.
- Add an honest rights confirmation for files imported from user-supplied URLs.

### 3. Start with a source audit and baseline

Before changing code:
1. Read `AGENTS.md`, `README.md`, `package.json` and route conventions.
2. Inspect `src/lib/media-import.js`, `src/lib/media-resolve.server.js`, `src/lib/hls.js`, `src/lib/media-library.js`, `src/lib/audio-import.js`, `src/lib/download.js`.
3. Inspect `src/routes/api/public-routes/media-resolve.js` and `media-stream.js`.
4. Inspect `src/routes/convert.jsx`, `src/components/UrlImportPanel.jsx`, `src/components/BatchQueue.jsx`, `src/mobile-first.css`, `src/lib/AuthContext.jsx`, all existing DJ/DAW routes and `src/routes/pricing.jsx`.
5. Inventory current working features and existing tests.
6. Create a checkpoint named `pre-long-file-pipeline-and-mobile-refresh`.
7. Record baseline lint/build output and known failures.

Do not make speculative broad rewrites.

### 4. Fix long-file processing and memory pressure

The current HLS implementation stores all segments as Blob objects and combines them into one large Blob. The generic media import also gathers every network chunk into an array. Replace this architecture.

#### Required pipeline
Use a job-oriented media pipeline:

`Source -> Inspect -> Read -> Decode -> Process -> Encode -> Output Sink -> Save/Download`

Use the installed Mediabunny dependency and existing MP3/AAC/FLAC encoder dependencies before adding new libraries. Consult current Mediabunny documentation for exact APIs and output sink capabilities. Do not invent unsupported package methods.

#### Bounded-memory rules
- Never assemble a full one-hour source into one giant in-memory Blob as the default path.
- Never allocate a full-duration decoded PCM AudioBuffer just to display a waveform or run analysis.
- Use lazy/partial file reading where possible.
- Configure Mediabunny `UrlSource` cache size and parallelism deliberately; start with a small cache such as 16–32 MiB, then measure and tune.
- Prefer one worker on constrained mobile devices and one or two workers on normal phones. Allow higher desktop concurrency only after capability checks.
- Use incremental writing to OPFS or a writable file stream where browser support permits. Provide a safe fallback when unavailable.
- Maintain a clear memory and temporary-disk budget.
- Avoid retaining duplicate copies of source buffers, decoded frames, output chunks and waveform arrays.
- Reuse buffers and promptly dispose of input/output objects.
- Revoke object URLs when no longer needed.
- Do not keep a 60+ minute decoded source in React state.

#### Web Workers
Move CPU-heavy work away from the UI thread:
- waveform peak generation;
- beat/BPM analysis;
- loudness and peak analysis;
- codec conversion;
- DSP calculations that can run off the main thread.

Use dedicated workers and transferable buffers where appropriate. Do not try to use DOM APIs inside workers. Feature-detect WebCodecs and each codec. Provide a fallback for unsupported browsers.

Long-form playback should use a media element or another seekable streaming playback path rather than building a huge AudioBuffer. Short preview fragments may use AudioBuffer.

#### Job manager
Create one reusable job manager for import/convert/analyze/render jobs. Required states:

`queued`, `inspecting`, `reading`, `decoding`, `processing`, `encoding`, `writing`, `paused`, `cancelled`, `completed`, `failed`.

Each job must track:
- ID;
- source name and source type;
- source size and fingerprint;
- source duration (if known);
- target format and settings;
- progress percentage plus bytes/frames/time range;
- current stage;
- pause/resume/cancel capability;
- retry count;
- last error and recoverable status;
- local checkpoint/output location;
- created/updated time.

Persist only job metadata and resumable checkpoints, not unsupported remote platform content. Resume only when source fingerprint still matches. Where a codec/container cannot safely resume, restart encoding but retain earlier analysis.

#### Reliability
- Exponential backoff for transient network errors only.
- Do not retry permanent 4xx or unsupported codec errors.
- Add cancel propagation through fetch, decoder, encoder and file writer.
- Support app reload recovery.
- Provide a clear “free storage / manage local cache” UI.
- Give a helpful error for quota exhaustion, storage permission denial, CORS, corrupt input and unsupported codec.

### 5. Provider/source adapter redesign

Remove the current unofficial scraping paths from `src/lib/media-resolve.server.js`.

Create a provider registry so UI and backend know what each source can do. A source adapter must declare its available capabilities instead of making the UI assume every URL is downloadable.

#### YouTube adapter
- metadata and official embed only;
- no audio download, no hidden stream resolution, no file conversion from API audiovisual content;
- show “Open on YouTube” or “Preview”;
- if the user wants to convert content they own, instruct them to add the original file from device/cloud source.

#### SoundCloud adapter
- OAuth 2.1 PKCE with secure token handling;
- public/authorized metadata and supported playback;
- embedded player or approved API playback;
- follow the current terms on caching, persistence, download and revocation;
- when a track cannot be played or downloaded, explain that the uploader/provider restricts it;
- offer the official SoundCloud track page.
- Do not persist API User Content after the session where the current terms disallow it.

#### Direct audio adapter
- inspect URL with safe client-side requests where possible;
- verify CORS and audio MIME/extension;
- support HTTP Range only when the resource and server permit it;
- do not route unknown destinations through an open proxy;
- if CORS blocks it, offer “Choose file from device”.

#### Remove the public proxy risk
Review `src/routes/api/public-routes/media-stream.js`.
- Prefer deleting the generic anonymous stream proxy if it is no longer required.
- If a narrowly scoped stream relay remains necessary, require authenticated access or a short-lived signed grant.
- Validate every redirect destination.
- Reject localhost, private, loopback, link-local, multicast, metadata service and IPv6 private targets.
- Protect against DNS rebinding and redirect-to-private-host attacks.
- Enforce MIME, byte-size, content-range and time limits.
- Apply rate limits.
- Never forward incoming Base44 platform credentials.
- Never create a proxy that can fetch arbitrary user-selected URLs.

### 6. Local Media Library

Preserve the existing IndexedDB approach and separate metadata from audio Blob storage.

Add:
- explicit library quota readout;
- storage estimate where the browser supports it;
- local/cloud status;
- folders, tags, BPM/key/energy summaries;
- source metadata;
- saved export metadata;
- project references and cue points;
- backup/export of metadata;
- cache cleanup distinct from source deletion.

Never delete originals when clearing caches. Do not store provider content against source API terms.

### 7. Login and cloud synchronization

The app already includes Base44 auth context. Reuse it. Do not introduce a separate password/session system unless required by the platform.

#### Default sync
After sign-in, sync only account/project metadata:
- project names and structure;
- track ordering and edits;
- DJ cue points, loops, beat-grid metadata and playlist structure;
- preferences and conversion presets;
- library folders and metadata;
- recent project list.

#### Optional audio backup
- default OFF;
- show destination, storage usage, estimated size, upload status and retention;
- ask for explicit confirmation before each first upload or enablement;
- upload only user-owned/licensed files;
- do not upload SoundCloud API content or YouTube content in conflict with platform terms;
- use private object storage and short-lived signed URLs;
- use resumable or multipart upload if the supported storage provider offers it;
- pause/retry uploads;
- show a deletion and export path.

#### Data model
Create owner-scoped entities only as needed:
- `UserProfile`;
- `AudioProject`;
- `ProjectTrack`;
- `LibraryAsset`;
- `Playlist`;
- `CuePoint`;
- `ConversionPreset`;
- `SyncOperation`.

Use RLS rules requiring the authenticated owner. Never accept a client-supplied owner ID as authorization. Server functions must validate schema and use authenticated middleware. Use service-role access only after verified authentication and ownership/role checks.

#### Cross-device behavior
- When a user signs in on a second device, load project metadata, not large audio blobs by default.
- Mark missing local media clearly and show “Download backup” only for assets the user deliberately backed up.
- Handle sync conflicts with timestamps/version numbers and a user-visible resolution flow. Never silently overwrite a newer project.

### 8. Mobile UI redesign

Preserve the dark, monochrome Wurmli identity and simplify mobile layouts.

#### Design tokens
- background: near-black / graphite;
- panels: charcoal;
- text: off-white and cool gray;
- single signal accent: restrained mint/green for active state/progress;
- thin borders and low visual noise;
- technical labels in a monospaced font;
- no excessive animation or high GPU effects.

#### Mobile bottom navigation
Five primary destinations:
1. Home
2. Convert
3. DJ
4. Studio
5. Library

A “More” menu opens Edit, Master, Sequencer, Account and Pricing. Respect safe-area insets. Minimum touch targets 44px. Avoid horizontal scrolling on core task screens.

#### Home
- brand header and sync indicator;
- one primary action “Import audio”;
- quick links for DJ and last project;
- active job status;
- recent media rows;
- module cards lower on page;
- storage/sync state visible but unobtrusive.

#### Converter
- tabs for Device / Direct audio URL / SoundCloud / YouTube;
- clearly distinguish permitted actions on each provider;
- large drop/file-select area;
- format chips/dropdown with codec settings;
- compact batch queue;
- progress plus pause/resume/cancel;
- explicit output location;
- no hidden cloud upload.

#### DJ
- Deck A and Deck B switcher on phone rather than squeezing two desktop decks side-by-side;
- large play/cue buttons;
- broad crossfader;
- pitch and sync controls;
- compact playlist with BPM/key/energy;
- waveform overview and separate detail editor.

#### Studio / DAW
- timeline scroll and zoom;
- collapsible tracks;
- contextual editing menu;
- sticky transport controls;
- downsampled waveform on mobile;
- expensive rendering/analysis in workers.

#### Library
- search, filter and folders;
- local/cloud badge;
- file size/duration/source;
- import/export/delete actions;
- clear cache separate from delete.

### 9. Performance acceptance requirements

Measure, do not merely claim speed.

Targets:
- no long synchronous CPU task on the main thread during background conversion;
- no whole-file decoded PCM buffer for long-file preview/analysis;
- bounded network cache and worker concurrency;
- progress UI updated at a sensible interval, not every packet;
- controls remain responsive while a job is running;
- cancel releases active resources;
- app reload restores job metadata and valid checkpoints;
- 60-minute and 120-minute user-owned test files complete on supported test devices without tab crash.

Record baseline and after-change results.

### 10. Accessibility, privacy and product polish

- keyboard navigation and focus visibility;
- proper labels and screen-reader status for progress;
- color is never the only status indicator;
- reduced-motion support;
- no autoplay with sound;
- privacy explanation for local files and optional cloud upload;
- user can export and delete their data;
- clear errors, not generic “failed” notices;
- explain provider restrictions honestly.

### 11. Monetization readiness

The current pricing page shows FREE plus proposed PRO (€5.99/month) and STUDIO (€11.99/month) targets; checkout is not connected. Keep them as “planned” until actual billing exists.

Design feature entitlements around real costs:
- conversion minutes / compute;
- batch concurrency;
- cloud project count;
- cloud backup storage;
- team seats;
- advanced analysis;
- premium export presets.

Enforce all entitlements server-side. Never represent provider limitations as Wurmli bugs or promise a prohibited download feature.

### 12. Build and QA process

Work in stages:
1. baseline / checkpoint;
2. source policy and security;
3. long-file pipeline;
4. local library reliability;
5. auth + metadata sync;
6. mobile UI;
7. billing readiness;
8. release.

After each stage:
- run lint;
- run build;
- run route smoke tests;
- inspect preview;
- test in real mobile browsers;
- record known limitations;
- checkpoint working state.

Do not claim completion if tests were skipped. Provide exact files changed, commands run and test results.

### 13. Final deliverable

Return:
- updated code and checkpoint;
- preview link;
- list of source adapters and allowed capabilities;
- performance test report for 5, 60 and 120 minute files;
- mobile screenshots at 390px and 768px;
- cloud sync and RLS report;
- security findings and resolutions;
- release notes;
- list of remaining platform/plan limitations.

If you encounter a platform credit block or missing API approval, stop and report the exact blocker. Do not fake a completed integration.
