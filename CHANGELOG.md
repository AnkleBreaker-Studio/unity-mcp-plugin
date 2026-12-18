# Changelog

All notable changes to this package will be documented in this file.

## [2.42.0] - 2026-12-18

### Added
- A batch-mode editor launched with `-mcpBatchMode` starts the MCP bridge, so a headless server clone (`-batchmode -nographics`) can be driven like a windowed editor. Without the switch nothing changes: batch-mode editors and asset import workers never start the bridge.

## [2.41.5] - 2026-11-21

### Removed
- The Welcome's Studio tab no longer embeds a game that has left the studio's catalogue: its card, cover, logo and "Used in" badges are gone from the package, as they already were from the online catalogue.

### Changed
- Welcome updated from the studio's canonical template: a settings menu next to the version badge (documentation, bug report, feature request, Discord, copy version info for support, and the machine-wide "Recommendation popups" switch shared by every AnkleBreaker package).
- The background catalogue check for news runs at most once every 14 days, popup or not.
- Version labels use a middle dot instead of a dash.

### Fixed
- Two UAC0005 warnings of the Welcome under Unity 6.6 are gone (loaded assemblies are read through the Unity 6.5+ API).
- The Welcome no longer warns about a menu item that does not exist in the project.
- No change to Welcome preferences, the CLICKME hub or the MCP bridge.

## [2.41.4] - 2026-10-09

### Fixed
- Products on sale now appear in the Welcome Get started recommendations whatever their category (a 3D pack on sale was left out, the shelf only took Tools).
- No change to Welcome preferences, the CLICKME hub or the window layout.

## [2.41.3] - 2026-10-09

### Fixed
- Download the Welcome catalogue images several at a time instead of one by one: the Welcome fills its cards faster on first open.
- No change to Welcome preferences, the CLICKME hub or the window layout.

## [2.41.2] - 2026-10-06

### Fixed
- Update the Studio tab Nodary card to the approved blue/cyan identity with the official logo and versioned cover.
- Correct the Nodary signup link to `/sign-up` and point the demo button to `/demo`.
- Preserve the existing card layout, copy, Welcome preferences and CLICKME behavior.

## [2.41.1] - 2026-10-06

### Fixed
- Update the Welcome window and hosted CLICKME inspector from the canonical templates.
- Share catalogue requests and image ownership between visible consumers, cache project lookups, and refresh media without rebuilding the entire window or inspector.
- Reuse tab panels and build optional content incrementally to reduce editor work while preserving existing Welcome and review preferences.

## [2.41.0] - 2026-10-06

Companion to server **2.36.0**. Includes the Unity 6.6 modernization and the maintenance audit fixes below; older servers keep working through capability negotiation.

### Category toggles and bridge reliability
- The prefs, project settings, prefab asset and memory profiler toggles now block `editorprefs/*`, `playerprefs/*`, `settings/*`, `prefab-asset/*` and `profiler/memory-*`; memory profiler routes are also blocked when Profiler is off. Users who had already turned these toggles off will see those routes refused.
- Initialize HTTP diagnostics, action history and settings on the main thread before the listener starts, and answer 500 instead of hanging when diagnostics fail.
- Seed ticket numbers from the wall clock so unscoped polling cannot match another request after a domain reload.
- Measure large results exactly instead of charging them the whole retention budget, so one large read no longer evicts every unpolled result.
- Read context categories whose names contain spaces or non-ASCII characters.

### Command correctness
- Prefab variant apply, revert and compare work on the variant's contents, honour component and GameObject filters and include added or removed components and children. Override transfer matches overrides by target object and requires variants of the same base.
- Revert and unpack of prefab instances are recorded in Undo. Apply results state that the asset write cannot be undone.
- Create, instantiate and reparent return an error for a parent that cannot be resolved instead of using the scene root.
- Object-reference setters convert or validate the assigned object against the field type and verify that Unity stored it. Component removal reports when Unity refused it and refuses Transform and RectTransform, which Unity would otherwise silently replace.
- Scene save and prefab variant creation refuse to overwrite a different existing asset without `overwrite`.
- NavMesh bake applies agent radius, height, slope and climb. ScriptableObject reads tolerate flag and unnamed enum values. UI creation uses the built-in font available in each supported Unity version.
- Material creation applies `properties` and lists the properties it could not apply. Animation tools accept `typeName`, `blendTreeName` and 2D blend positions; Frame Debugger and Profiler accept `eventIndex` and `deepProfile`.
- Keyframe tools with a `typeName` act only on that component's curve (or its only subtype, such as RectTransform for Transform) and report an ambiguity instead of editing another component's curve. 1D blend trees keep the thresholds given by the caller.

### Editor performance
- Scene statistics and the memory breakdown count triangles from index counts, once per mesh, instead of copying index buffers.
- Variant lookup filters candidates through the dependency database before loading prefabs.
- Cache component type resolution and avoid building hierarchy paths for objects whose name cannot match.
- Cap `selection/find-by-type` at 500 results by default and report `totalFound`, `returned`, `limit` and `truncated`.
- Captures import only the written file when it lies inside the project's Assets folder instead of refreshing the whole AssetDatabase.

### Package contents
- Move README images to `Documentation~/media` so Unity no longer imports about 11 MB of GIFs, and remove the orphan `Editor/Testing.meta`.

### JSON parser
- Return the existing empty-input result at end of input instead of throwing while checking whitespace; preserve normal values and trailing-whitespace handling.

### Toolbar and menu access
- Show the native MCP status element on first use even when the saved Unity toolbar layout hides it. Preserve a subsequent Hide choice and offer Show Toolbar Status in both menu roots.
- Share the complete MCP dropdown between the main toolbar, Dashboard navigation, Action History navigation and the Window/Tools menus. Add direct Welcome, history, settings, documentation and Dashboard-section links.
- Keep the canonical Welcome from main, restore the old Window entry as an alias, and resolve the Asset Store CLICKME Dashboard path without adding a second Welcome implementation.
- Recover legacy toolbar injection after delayed startup or layout replacement; add keyboard activation, avoid duplicate controls and refresh native tooltips after port-mode changes.

### Test result pagination
- Add optional `resultOffset`/`resultLimit` detail pages while preserving unpaged responses, filtered result ordering and native completeness semantics.
- Expose page counts, continuation and stability; construct only requested result dictionaries and use direct indexing for unfiltered pages.
- Validate eight controlled checks, measured allocation-event scaling, existing Test Runner regressions and native EditMode results across current/released servers and script reloads.

### Recent agent-session retention
- Bound recently completed identities to 1,024 sessions without outstanding work, with oldest-completion eviction and constant-time list updates. Keep queued/executing agents protected and preserve the existing 256-inactive-session policy.
- Isolate pending history by session generation without retaining evicted session objects. Returning identities start fresh counters and logs while global history, terminal results and protected retries remain intact.
- Expose idle capacity/count and pressure evictions in queue diagnostics. Add nine native checks, existing queue/health/monitoring/Dashboard regressions and four current/released-server Node 18/22 runs with real script reloads.

### Action History drawing and resource cleanup
- Draw only the visible fixed-height rows while preserving full scroll range, row identity, target links and details. Clamp scrolling after filters shrink.
- Replace the generated selection texture with direct rectangle drawing; release cached records/styles on disable. Sixteen baseline textures survived window destruction; the corrected window creates none.
- Add native GUI sampling and interaction validation across current/released servers on Node 18/22, with minimum-version API compilation.
- Correct allocation instrumentation: use GC.Alloc sample Count for events, expose raw Value with UnitType, and stop reporting nanosecond marker values as allocated bytes.

### Action history persistence
- Validate complete snapshots before replacing history, apply retention during load/save and preserve the highest action ID. Normalize invalid negative preferences without changing valid positive limits or zero retention.
- Bound input/output to 32 MiB and align save/load JSON value budgets. Preserve old field names, numeric target identities, Unicode and Undo metadata.
- Write a complete temporary snapshot before replacement; preserve failed-load sources until recovery or explicit Clear. Expose warnings, counters and load statistics through `historyPersistence`.
- Add eighteen controlled checks, existing monitoring/queue/observer regressions and real current/released-server Undo/reload runs on Node 18/22. The 77-source Unity 2021 API compiler check passes; older-editor execution remains deferred.

### Action history observers and window updates
- Replace per-record `delayCall` closures with deferred editor-update delivery only when observers exist. Retain at most 10,000 notifications, drain up to 100 per update, and report pressure drops through `historyNotifications`.
- Cancel pending delivery on clear/reload/quit, release unsubscribed backlogs, and isolate subscriber exceptions. Preserve the public event signature and ordered asynchronous delivery within capacity.
- Refresh the Action History lists by revision while retaining periodic repaint and immediate filter/search changes. Preserve selected filters and record identity as older entries expire.
- Validate thirteen controlled checks, weak-reference release, measured burst costs, existing queue/monitoring regressions and four live current/released-server runs on Node 18/22.

### ParrelSync identity
- Use the native `.clone` file instead of a folder-name guess, preserving normal projects named `_clone_<index>` and recognizing renamed clones.
- Resolve `mainProjectPath` to a verifiable sibling Unity project using ParrelSync's final suffix convention; leave renamed/orphaned parent identity unknown.
- Display unknown clone indices without `#-1` in the Dashboard and toolbar. Keep ParrelSync optional and existing public method signatures intact.
- Add twelve controlled identity checks, real Unity 6.6 lifecycle runs with the current server, and separate released-server read checks on Node 18/22.

### Completed results and history snapshots
- Bound the polling cache to 4,096 terminal tickets and 256 MiB of weighted result cost, with oldest-first pressure eviction, age cleanup and additive queue metrics. Preserve synchronous/native result references and protected retry identities.
- Remove full result graphs from pending history. Capture bounded scalar target metadata without custom conversions/comparers; retain editor-thread insertion, Undo behavior and raw ticket diagnostics.
- Add fourteen controlled checks, weak-reference release evidence, existing queue/monitoring/serialization regressions and real current/published-server workflows on Node 18/22. Accounting is not a total heap quota.

### Retained HTTP commands
- Bound admitted HTTP commands to 256 outstanding tickets and 256 MiB of accounted argument cost across queued, legacy and deferred dispatch. Refuse before ticket creation with `command_queue_busy` and `requestAccepted: false`.
- Keep protected replay/polling available at capacity and release admission once on terminal completion. Report current/peak counters and refusals in queue info; accounting is not a total managed-memory quota.
- Add fifteen Unity admission checks and current/released-server live saturation coverage. Preserve native C# submission APIs and repair the package validation fixture's outdated dispatcher argument type.

### Mesh and renderer metadata
- Honor documented `objectPath` for mesh and renderer inspection while retaining the legacy `gameObjectPath` and asset lookup precedence.
- Count all eight UV channels. Read vertex attributes and submesh metadata without copying geometry buffers; preserve triangulated quad counts and empty-layout semantics.
- Preserve ordinary C# integer results and shared mesh/material references; avoid duplicate bone-array reads.
- Add twenty batch checks and live current/released-server coverage on Node 18/22, with minimum-version API compilation and local allocation/timing evidence.

### Responsive asset previews
- Replace main-thread sleeps on all four preview routes with deferred polling: 50 ms per preview, four polls per update, a soft 5 ms allowance and at most 64 pending operations. Drop expired work and detach callbacks on reload/quit.
- Honor asset/prefab sizes, material `includePreview` and texture `previewSize`; retain native dimensions when omitted. Support documented material `objectPath` alongside legacy `gameObjectPath`, and refuse invalid indices.
- Share preview encoding with render-target restoration, texture cleanup and no redundant GPU upload. Preserve metadata when optional previews fail.
- Retain synchronous C# signatures as immediate cached-preview/thumbnail lookups; MCP callback overloads preserve the bounded wait for full previews.
- Add 26 functional/scheduler checks and live current/released-server fixtures. Keep all 17 capture regressions and minimum-version API compilation passing.

### Inline graphics captures
- Explicit missing cameras previously fell back to `Camera.main`; return a camera error while retaining the default when no name is supplied.
- Refuse invalid dimensions before rendering: whole pixels, 1-8192 per side within the device limit, at most 33,554,432 pixels. Preserve 512-square defaults and successful result fields.
- Restore borrowed camera and active render targets for Game/Scene captures and asset previews. Avoid uploading CPU-only PNG textures back to the GPU.
- Add `-Suite GraphicsCapture`: seventeen checks for decoded pixels, dimensions, render state and texture cleanup. Validate direct MCP calls with current/released servers on Node 18/22; rendering evidence uses Built-in/Direct3D12 on Unity 6.6.

### HTTP body completion and admission
- Truncated HTTP bodies containing valid JSON could create a ticket. Check declared lengths and Mono chunk completion before parsing/dispatch; preserve fragmented final chunks and trailers.
- Bound active body readers to eight and reserve at most 64 MiB of declared input, using 32 MiB per unknown-length body. Refuse excess admission with HTTP 503 and explicit non-acceptance.
- Enforce an absolute 30-second body deadline, including stalled and trickling uploads. Close early-refused connections without draining unread input; release reservations on success, failure and worker interruption.
- Add reader/reservation gauges, peaks and refusal/timeout counters to `queue/info.http` and the Dashboard. These limits exclude queued arguments, native buffers and total editor memory.
- Add `-Suite RequestBody` with twelve controlled checks. Retain the 35 input, 14 HTTP, Dashboard and shutdown regressions, minimum-version compilation and current/released-server compatibility on Node 18/22.

### Docked capture and Dashboard rendering
- Docked captures included the tab strip and cut off the bottom of the content. Resolve the host's content rectangle from its actual borders; return an error if the bounds are unavailable.
- Wrap Project Context explanations so help text remains inside the Dashboard at its 360 px minimum width.
- Add owned floating/docked rendering fixtures for UI Toolkit, IMGUI and Dashboard review, with foreground/tab checks and cleanup on completion or assembly reload.

### Editor-window capture
- Remove keyboard-focus changes from captures. Refuse inactive/unshown views by default; optional `activateTab` selects an existing tab and restores its predecessor on success or failure.
- Refuse duplicate full type names and return candidate `id:` selectors backed by string object IDs. Preserve existing type/title matching priority.
- Bound the full native bitmap as well as the crop to 33,554,432 pixels before GDI allocation.
- Add 17 controlled selection, tab restoration, native pixel, resource cleanup and size-bound checks. Retain the existing Windows capture backend and unsupported-platform responses.

### HTTP activity and Dashboard refresh
- Expose aggregate HTTP status, active/peak requests, body bytes, handler timings, input rejections, serialization failures and interruptions in `queue/info.http` and the Dashboard's HTTP Activity section.
- Record domain reload count, hook-to-initialization duration and active requests at reload through editor SessionState. Keep HTTP and command outcomes distinct; retain no per-request payloads or identities.
- Read typed queue snapshots in the Dashboard and reuse comparison buffers. Unchanged queue/HTTP sections allocate nothing in the warmed-up fixture; total idle refresh allocation events fall from 33,700 to 30,400 per 100 refreshes.
- Add controlled HTTP checks, interrupted-worker counter validation and Dashboard label/control/persistence checks. Preserve existing queue fields, routes and tool schemas.

### Request input validation
- Enforce the existing 32 MiB inbound limit on actual bytes before decoding, including chunked bodies and BOMs. Close oversized uploads without draining them for connection reuse.
- Reject malformed/non-object JSON before ticket creation or execution; bound request parsing to 64 container levels and 1,000,000 values/property names. Preserve valid number/container shapes and existing asset-file readers.
- Parse queue envelopes and embedded arguments before dispatch, then pass dictionaries to synchronous and deferred commands. Return input-specific error codes and non-acceptance; advertise the body limit for companion-server preflight checks.
- Add 35 controlled input checks, with guarded retry, native HTTP and byte-boundary coverage; retain generated routes and existing public tool schemas.

### Native Undo state and cascade protection
- Check retained MCP groups against Unity's actual Undo stack, editor-session identity and native entry signature. Reflect native Undo/Redo, clearing and external group changes instead of trusting historical group numbers.
- Refuse newer native groups as well as newer MCP actions unless `force: true`; retain legacy MCP counts and add native-group details. Verify the resulting stack before reporting success.
- Close synchronous groups before later editor work can join them. Keep deferred and execute-code targeting behavior unchanged.
- Persist additive identity fields across script reload; keep old records readable without claiming that unverified groups can still be reverted.
- Route the Action History window through the shared preview/revert checks, describe the cascade and lack of Redo, and reject stale confirmations. Add 18 controlled checks and a live multi-agent/reload fixture.

### Result serialization
- Emit valid JSON for non-finite floating-point values, culture-independent integers and unpaired UTF-16 surrogates. Preserve ordinary numeric/list shapes and getter-failure nulls.
- Detect cycles and bound generic traversal to 64 container levels / 1,000,000 values. Propagate nested serialization errors instead of returning partial JSON.
- Enforce the existing 16 MiB HTTP limit while serializing; return bounded 413/500 diagnostics without replay. Mark early size measurements as lower bounds.
- Limit execution-result conversion to 100,000 values across the whole graph, preserving existing per-container caps. Result-limit and iterator errors identify that the snippet already executed.
- Add sixteen controlled serialization/HTTP checks and real-server no-replay fixtures.

### Test job persistence
- Save versioned per-job SessionState snapshots with available results, failure diagnostics, all filters and current-test timing; reuse unchanged snapshots. Keep existing summary fields readable.
- Replace age-based failure with native serialized run identity checks; expose uncertain recovery and damaged snapshots without hiding other valid jobs or replaying tests.
- Retain at most 128 jobs for 30 minutes, evict old completed snapshots under a 32 MiB serialized-data budget, and expose retention diagnostics. Protect active/newest oversized results and report the soft-budget exception.
- Preserve progress when native RunStarted repeats after reload. Add twelve controlled persistence checks and an actual native reload fixture.
- Let normal HTTP-worker thread aborts propagate without logging a Unity error or sending a 500 response. Add an owned-worker reproduction.

### Test discovery and results
- Exclude empty suites from discovery, progress and result entries; use Unity's suite classification for parameterized tests. Report truncation only when another matching test exists.
- Validate discovery limits as integers from 1 to 10,000, preserving the default of 200 and the returned-count meaning of `totalTests`. Stop collecting at the first matching overflow.
- Reconcile completed jobs with Unity's aggregate counts and final result tree after missed or duplicated intermediate callbacks. Reuse existing result records and preserve suite-level failures.
- Add `resultsComplete` to identify missing detailed results without changing job status or the legacy skipped/inconclusive count. Add `-Suite TestResults` and real parameterized/mixed/setup-failure fixtures.
- Invalidate the affected Test Framework assembly cache before PlayMode execution when its private subsystem reset hook exists. The inspected 1.8 implementation otherwise keeps an empty initialized cache and runs zero tests on later entries without domain reload; the inspected 1.1.31 implementation is unaffected.

### Test Runner lifecycle
- Restore Play Mode settings and release callbacks after startup exceptions, framework errors and forced clears. Bind callbacks to their job so a stale callback cannot mutate its replacement.
- Retain native run IDs and request cancellation when the installed Test Framework exposes it. Reject new jobs while native execution or cleanup remains active; report unavailable state detection explicitly.
- Make clearing an absent job a no-op instead of starting all EditMode tests. Preserve existing fields and add native cancellation diagnostics.
- Unregister callbacks and release the owned API before reload/shutdown. Restore persisted dates as UTC so older jobs do not sort ahead of newer jobs after reload.
- Add `-Suite Testing` and intentional live test fixtures. The minimum-version API check covers 70 sources; older-editor execution remains deferred. See the companion server's `docs/testing.md` for real-editor evidence and limitations.

### Package Manager
- Replace main-thread sleep loops in all five package commands with sequential requests observed on editor updates. Preserve tool arguments and successful result payloads.
- Skip pending requests whose tickets expire; let started Unity requests retain their slot until completion without overwriting timed-out outcomes. Unsubscribe polling when idle and clear it before reload/shutdown.
- Preserve legacy synchronous responses by waiting on the HTTP worker, including deferred test discovery. Apply category settings to deferred handlers and map package routes to the Package Manager setting.
- Use registered packages for synchronous Dashboard self-tests. Add `-Suite Packages` and legacy HTTP checks; live list/info/search/local-add/local-remove checks pass on Node 18 and 22 with current and released servers, the latter sequentially. The 70-file Unity 2021.3 API compiler check passes; actual older-editor execution remains deferred.

### Dashboard
- Reuse agent cards and typed display snapshots instead of rebuilding the entire agent section and transport dictionaries on every metric change. A local 100-refresh workload with one changing agent among twenty records 34,800 allocation events, down from 210,000; layout/rendering costs are excluded.
- Fix duplicate controls and refresh schedules when Unity recreates the interface. Replace the prior news subscription and pause the old schedule.
- Fix context actions overflowing the 360 px minimum width. Truncate long agent/request text with full-value tooltips and wrap statistics.
- Remember section choices per project path, ignoring bubbled events from nested toggles. Put operational monitoring first, identify the project/version and initially collapse news.
- Label the latest submitted request accurately instead of implying that it is currently executing. Preserve public session fields and queue behavior.
- Add `-Suite Dashboard` for measured refreshes, agent lifecycle, interface reconstruction and saved preferences. Attached-window geometry and actual script-reload checks pass on Unity 6.6, alongside monitoring regressions and compiler-only Unity 2021.3.18f1 compatibility.

### Code execution
- Reuse unchanged Roslyn metadata references with file timestamp/size invalidation and bounds of 512 entries / 128 MiB of source images. A local twenty-call workload drops from 15.85 s to 1.01 s; project workloads vary.
- Emit generated code in memory, fixing DLL leftovers after compilation errors and user exceptions. Report source lines relative to the submitted snippet.
- Use Unity's assembly enumeration/loading/path APIs on 6.6+, with version-gated older runtime APIs. Actual 6000.6.2f1 validation runs on Mono; CoreCLR editor execution remains unverified.
- Add compiler-cache and loaded-snippet counters to editor state. Preserve fresh compilation/execution semantics and existing result/error shapes.
- Add `-Suite Execution` covering failures, cache reuse/invalidation/limits, execution after eviction and fixture cleanup. The minimum-version API compiler check now passes with 70 source files.

### UMA compatibility and asset preservation
- Move optional UMA assembly references out of the main bridge. Keep all 16 public handlers/routes available with explicit installation/define diagnostics when the integration is unavailable. Addresses [#25](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/issues/25).
- Adapt the UMA 3 slot-builder result, read-only logical names, removed slot material fields and changed library API. Use the existing JSON parser instead of requiring Newtonsoft. The official UMA V3.1f1 archive reproduced 42 compiler errors before these changes. Addresses [#27](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/issues/27).
- Stop slot, wardrobe and race creation from deleting unrelated `Assets` folders. Check generated asset moves and preserve remaining files after a collision; post-process only newly generated slots.
- Propagate slot/overlay renames through wardrobe recipe JSON v1/v2/v3 and refresh cached name hashes. Validate destinations and perform the file rename before applying dependent changes, preserving references on a rejected collision.
- Add `tools~/validate-uma.ps1` and a real-editor fixture covering creation, verification, library registration, race changes, legacy recipe references, collisions and cleanup. Passed on Unity 6000.6.2f1 with UMA V3.1f1; the minimal-project health suite and all 16 missing-UMA facade checks also pass. UMA 2 execution and rendered/runtime avatar behavior remain unverified.

### Improved
- Add explicit `{enumValue:int}` writes and enum metadata while retaining existing numeric-index writes and named-value reads. Combined flags and unknown stored values remain inspectable.
- Expose MPPM parent-project/virtual-player identity in ping and registry records, player IDs in player listings, and installed package/workflow/role diagnostics. Preserve ParrelSync metadata meanings.
- Bound inactive agent sessions to 256, expire them after 30 idle minutes, release excess dictionary storage, and expose policy/eviction counters. Preserve outstanding work and use monotonic activity deadlines; the recent-session limit above additionally covers completed identities.
- Reuse cleanup scratch lists. The isolated empty queue loop records zero allocation events after warmup, down from 3,000 per 100,000 updates.
- Advertise protocol 3, retaining protocol-2 protected submission and scoped polling while adding managed build variants. Agent/request IDs recover one ticket within a bounded monotonic retry window; session changes, conflicting payloads and expired results cannot silently admit the operation again.
- Index pending tickets by ID so status polling does not scan every agent queue as queue depth grows.
- Add monotonic `queueWaitMs` and `processingTimeMs` plus `startedAt` to ticket status. Keep the existing `executionTimeMs` field and meaning for old servers and dashboards.
- Add per-session failure/timeout counters and average wait/processing times. The dashboard displays these separately and reports running work even when no request is pending.

### Fixed
- Component property reads threw for combined enum flags, and invalid enum names reported success. Read unnamed values safely and reject invalid writes before applying them.
- Asset listing ignored `maxResults`. Enforce the documented default of 500, accept 1-10,000, report total matches/truncation and skip metadata work beyond the result limit.
- Scene captures replaced existing render targets and retained capture textures when file writing failed. Restore prior bindings and release owned textures in `finally`; validate image dimensions before allocation.
- Dashboard `IntegerField` did not compile against the declared Unity 2021.3.18f1 minimum. Use the older editor namespace conditionally.
- Adapt MPPM to Unity 6.6's native instance settings and Play Mode scenario manager. Retained legacy fields and runner-only selection could leave the requested client unconfigured or the Default scenario selected. Keep the older reflection path and read the actual stored role enum type.
- Resolve CurrentPlayer in Unity's native module as well as the older package. Read registered package metadata for core/embedded packages, and native scenario status fields for progress.
- Refuse scenario asset overwrites and reject invalid paths, roles and virtual-player counts before creating assets.
- Write the instance registry as UTF-8 without a BOM so existing servers can parse it outside the fallback scan range.
- Recognized handler errors appeared successful in plugin monitoring. Add `commandErrors`, ticket diagnostics and a history outcome flag while preserving existing statuses, raw results and exception counts. Dashboard and history now distinguish these failures.
- Deferred completion and queued timeouts were absent from action history. Record every winning terminal transition once, drain a bounded history buffer on the editor thread, report dropped entries, and flush before optional reload/quit persistence. Preserve synchronous undo behavior and old saved records; explicit history/undo queries drain pending history, and clearing history includes the buffer.
- Profiler/debugger mutations were batched as reads; replace route-name heuristics with an explicit read policy. Unknown routes stay serialized as writes, and compilation-error reads can batch.
- Agents waiting over five minutes disappeared from active-session monitoring; keep sessions with outstanding work visible.
- Restore Unity 6.6 Development diagnostics with the Checked managed code variant; default other builds to Release, accept an explicit variant, and restore the project's previous setting after success or failure. Older Unity versions retain the existing build path and reject the new optional argument explicitly.
- Register legacy synchronous waiters before a ticket can complete and remove them before disposal, under the queue lock, to avoid lost wakeups and signaling disposed waiters.
- Declare the uGUI and Test Framework dependencies already used by the command assembly. A minimal project could fail compilation because template-installed packages had hidden those requirements.
- Finalize tickets atomically so duplicate callbacks, callbacks after expiration and synchronous timeout races cannot overwrite terminal results or count completion twice. Release work closures, remove expired pending work, and account for deferred exceptions and timeouts consistently.
- Keep expired deferred tickets queryable as `TimedOut` until retention cleanup instead of dropping them immediately. Execution deadlines start when work begins; deadlines and retention use monotonic time.

### Documentation
- Rebuild the README around installation, multiple projects, fair scheduling, optional integrations and observable behavior; add a vector architecture visual and remove unsupported competitor/zero-editor-impact claims.

### Validation
- Add `tools~/check-unity2021-api.ps1` for compilation against installed minimum-version assemblies. The check passes with 69 source files after isolating UMA; it excludes optional UMA/ProBuilder code and does not run the editor or resolve packages. Actual older-editor execution is deferred.
- Exercise real scene/component/reference/prefab/asset/screenshot workflows through the companion server on Unity 6.6, including failure-state preservation and fixture restoration.
- Exercise a real MPPM 3.0 Host/Client scenario on Unity 6000.6.2f1, per-agent routing across both processes and a shared script recompilation. The companion server includes a repeatable opt-in suite, raw evidence and restored-fixture checks. Older MPPM and ParrelSync lifecycle remain unverified.
- Add `-Suite Monitoring`: reproduce seven missed command errors and missing callback history, then verify 15 result shapes, concurrent callbacks, old/new persistence, bounded diagnostics/backlog, dashboard state, history endpoint and create/undo behavior. Extend the real 30-second timeout suite with exactly-once history checks.
- Add `-Suite Health` for synthetic session retention, returning agents, scheduling and controlled allocation measurements. Validate the read policy against the generated route registry.
- Live Windows Mono builds verify all four managed variants and setting restoration; two real editors exercise concurrent routing, four Play Mode configurations and actual script reload. Reproducible suites and reports live in the companion server repository.
- Add `tools~/validate-unity.ps1` and an isolated editor runner covering object identity, agent FIFO and round-robin writes, read batching, deferred completion, synchronous completion and deep-queue polling.
- Verified with the actual package on Unity 6000.6.2f1. Older Unity versions and optional multiplayer packages still require validation.
- Reproduced duplicate callback result replacement before the fix. Added concurrent duplicate callbacks, late callbacks after expiration/eviction, execution deadlines after a long queue wait, real synchronous timeout races and dashboard label checks.
- Add 40-way concurrent submission retries, cache-capacity checks and a real HTTP dispatcher test that creates one GameObject for repeated protected submissions and verifies existing queue/synchronous calls.

## [2.40.1] - 2026-10-01

### Added
- **Review and discovery prompts in the AnkleBreaker Welcome.** A small window asks for a review three days after the plugin's first use on this machine (Rate / Later / "I already rated it"; asked twice at most, 30 days apart), and another one shows what is new in the AnkleBreaker catalogue when something really is (a release since your last look, or a sale you have not seen). Every AnkleBreaker package on the machine shares one slot: at most one such window every 14 days, never at launch, never in Play mode or while compiling. Nothing opens a web page by itself: the store only opens from a click.

### Changed
- The Welcome footer's "Leave a review" button stands out (filled, with a star) until you have rated, then steps back.
- The review card in the Welcome and in `CLICKME` follows the same three-day rule instead of counting window openings, and remembers a review for the whole machine rather than per project.
- The Welcome's Studio tab takes the order and visibility of its blocks from the online catalogue, and presents Nodary next to the studio's games.

## [2.40.0] - 2026-09-29

### Changed
- **The AnkleBreaker Welcome window is the studio's canonical one, and now lives here.** The plugin's own welcome window (`1-Scripts/Editor/WelcomeWindow/`, menu `Window/AB Unity MCP/Welcome`) is replaced by the Welcome every AnkleBreaker package uses: getting started (install the MCP server, connect your AI client, check the bridge in the Dashboard), the AnkleBreaker catalogue, and the studio tab. Menu **`Tools/AnkleBreaker/Unity MCP/Welcome`**; it opens by itself once per project, never in batch mode, and waits for Unity to be the active application. Its own assembly `UnityMCP.Editor.Welcome` references nothing, so it draws whatever the plugin's main assembly does. The version it shows is read from this package's `package.json`.
- The free Asset Store package *MCP For Unity* no longer ships a Welcome of its own: it installs this plugin, and its `CLICKME.asset` draws the hub stamped here (`UnityMcpWelcome.ClickMe.cs`, `MCPForUnity.clickme.json`). Before the plugin is installed, `CLICKME` says what to install instead. One Welcome for everyone, GitHub users included.
- The Dashboard's brand sheet moved out of the old welcome folder: `Editor/MCPBrandTheme.uss` (content unchanged), loaded by `MCPTheme`.

### Removed
- `Window/AB Unity MCP/Welcome` and its "Don't show again" preference, with the old welcome's GitHub Sponsors and review sections.

## [2.39.7] - 2026-09-24

### Fixed
- **The dashboard had no working menu entry.** It was registered at `Window/AB Unity MCP`, the same path as the `Welcome` and `Action History` submenu, so Unity turned the path into a submenu and hid the leaf: the dashboard could not be opened from the menu, and `EditorApplication.ExecuteMenuItem("Window/AB Unity MCP")` failed with a console error. It now lives at **`Window/AB Unity MCP/Dashboard`**, first in that submenu. The toolbar button is unchanged, and the "Enable it in Window > AB Unity MCP" messages now name the Dashboard entry.

## [2.39.6] - 2026-09-24

### Fixed
- **The welcome window pulled a background editor to the front.** It opens on the first Unity start of a project, and on every start until "Don't show again" is ticked. When Unity was launched in the background (by an agent, a script, a CI helper), the first thing that drained the editor's `delayCall` queue (an MCP request, typically) opened it, and creating a window brings the editor to the front even when it is not asked for focus. The auto-open now runs only while Unity is the active application; otherwise it waits for `EditorApplication.focusChanged` and opens when the user comes back to Unity. It never opens in batch mode. Opening it from the menu is unchanged.
- Verified on Unity 6000.0.68f1 with Unity launched in the background: after the queue drains, including through a real MCP call, no window opens and nothing comes to the front. Opening on return was confirmed by hand on the AnkleBreaker package welcome window, which uses the same code. Compiles with 0 errors and 0 warnings against Unity 2022.3.

## [2.39.5] - 2026-07-27

Community-reported fixes. Each claim was verified against the shipped Unity assemblies before being acted on — two held up, one did not (documented below).

### Fixed (ShaderGraph — community PR #23 by @mrooney)
- **`get_edges` reported every edge with blank ids.** The `m_OutputSlot`/`m_InputSlot` patterns used `.*?` **without** `RegexOptions.Singleline`, so `.` could not cross the newline between the key and the nested `m_Id` — and a `.shadergraph` writes one field per line. Every id came back `""` and every slot `0`, while the on-disk edges were perfectly correct (read-only path, nothing was ever corrupted). Verified live: `connect` → `get_edges` now returns the real objectId and slot.
- **Property nodes were still added unbound (issue #18 bug 3).** The `GraphData` rewrite fixed the other three bugs but added Property nodes type-only, so they serialized with an empty `m_Property` and no slots and the next import threw in `PropertyNode.AddOutputSlot`, failing the whole asset. `add_node` now accepts `propertyId` (alias `property`) and binds through `PropertyNode.property`, which rebuilds the output slot from the property's concrete type. An unbound or unknown Property node is now **refused before anything is written** — verified live, target graph intact.
- **The version-mismatch guard now names names.** It reported "One or more ShaderGraph API methods not found", which made any report against this path unfalsifiable in both directions. It now lists exactly which members are missing and asks for the Unity + ShaderGraph versions.
- **`AddNode` accepts either arity.** PR #23's premise was that ShaderGraph 17.3.0 only exposes `AddNode(node, bool)`, disabling the whole suite on Unity 6.3. Reflecting the shipped `Unity.ShaderGraph.Editor` on 17.3.0 shows the opposite — only the 1-arg `AddNode(AbstractMaterialNode)` exists — so we could not reproduce it. Accepting both shapes costs nothing and removes the question. Property-binding members are resolved **optionally**, so a build lacking `PropertyNode` can never disable the entire ShaderGraph surface (the all-or-nothing brittleness the PR would otherwise have introduced).

### Fixed (community PR #19 by @JetNik)
- **`execute_code` still failed on macOS.** Unity 6000.3+ re-roots the scripting assemblies under `Contents/Resources/Scripting`, and probing only that bare folder missed the nested `MonoBleedingEdge/…` and `DotNetSdkRoslyn` layout inside it. Each Roslyn subpath is now mirrored there. Inert off macOS — the existing `Directory.Exists` guard skips absent paths — and `execute_code` verified still resolving Roslyn on Windows.

### Added (issue #30 by @VM233 — 2D sprite animation)
- **`animation/set-object-reference-curve`** — object-reference (PPtr) curves, the type Unity uses for `SpriteRenderer.m_Sprite`. `clip.SetCurve`/`AnimationCurve` can only express **float** curves, so sprite-frame animation had no route through the MCP at all and had to be hand-written as `.anim` YAML (version-fragile, and it produced `curve type is invalid` import errors). Routes through `AnimationUtility.SetObjectReferenceCurve` + `EditorCurveBinding.PPtrCurve` so Unity writes the binding itself. Keyframes take an asset path plus an optional sub-asset `name` to select one sprite from a sliced sheet, and the call **fails closed** if any keyframe is unresolvable rather than leaving a clip animating to the wrong frames.
- **`animation/clip-info` now reports object-reference curves.** `GetCurveBindings` returns only float bindings, so a correct sprite clip reported `curveCount: 0` and looked empty — the reporter had no way to verify their own work. Adds `objectReferenceCurves` with binding path, property, type, and each keyframe's time + resolved asset path.
- Verified end to end: a 3-frame sprite clip built through the real MCP tool, read back correctly, and re-imported by Unity with **0 console errors** and all references resolved. Route registry 337 → 338.

## [2.39.4] - 2026-07-24

Findings from a 33-dimension + 10-blind-spot audit (127 + 40 agents, every CRITICAL/HIGH adversarially verified). The recurring pattern: a correct pattern existed but was never propagated, and guards failed OPEN.

### Security
- **CRITICAL — arbitrary `.md` file read over an unauthenticated GET.** `MCPContextManager.GetContextByCategory` fed the raw URL segment into `Path.Combine`, so `GET /api/context/..%2f..%2f..%2fsecret` escaped the context folder (and an absolute path replaced it outright). Category names are now allowlisted to a plain filename, optionally under `Custom/`. Live-verified: six traversal/absolute/NUL payloads all blocked while plain, `Custom/`-prefixed and bare-name lookups still resolve.
- **Browser-reachable dispatch closed.** The Origin check only ran when an Origin was *present*, but a no-cors subresource load (`<img>`, `<iframe>`) sends none — so a page a developer merely visited could reach the bridge. Requests carrying browser `Sec-Fetch-Site`/`Sec-Fetch-Mode` metadata are now refused (page script cannot forge those headers), and every non-read-only route requires **POST**, which a no-cors GET can never be.
- **Inbound request bodies are bounded (32 MB).** The read was an unbounded `ReadToEnd`; any local process could drive the editor into an OOM with one request. Oversized bodies get a 413, including chunked bodies with no declared length.

### Fixed — data safety
- **`asset/delete` is no longer a silent, permanent, unconfined delete.** It now resolves through `MCPAssetSafety`, refuses a FOLDER unless `recursive:true` (reporting how many assets it would take), and defaults to the OS trash (`permanent:true` restores the hard delete). Asset deletion registers nothing on the undo stack, so `unity_undo_last` could never bring it back.
- **`scene/new` no longer discards unsaved work silently.** It replaced the current scene with no check while `scene/open` twenty lines above had one. Both now refuse when ANY loaded scene is dirty (multi-scene setups included) unless `saveFirst` or `discardUnsavedChanges` is passed.
- **No more modal dialogs inside the request pump.** Three separate paths could raise a dialog that blocks the editor on a human click — and blocks *forever* on an unattended/CI editor:
  - `scene/open` called `SaveCurrentModifiedScenesIfUserWantsTo()`; the decision now comes from the arguments.
  - The new guard's own `saveFirst:true` escape hatch called `SaveOpenScenes()`, which raises the native **Save Scene** panel for a scene that has never been saved — reintroducing the exact modal the guard was written to remove. It now refuses when any dirty scene has no asset path, naming those scenes. (Caught by the follow-up audit reviewing the guard added minutes earlier in this same wave.)
  - `scene/save` raised the same panel on a never-saved scene with no way to avoid it. It now accepts an optional `path` (which doubles as Save-As, confined via `MCPAssetSafety`) and returns `requiresPath` instead of blocking when neither the scene nor the caller supplies one.
- **`asset/create-prefab` got the missing overwrite guard** that `create-material` in the same file already had. Overwriting a prefab kept its `.meta` GUID, so every scene reference silently re-bound to the new asset.

### Fixed — reliability
- **The bridge no longer unregisters from the instance registry on domain reload.** It deleted its entry on every recompile — exactly the window the MCP server's compile-resilience logic depends on — which made a routine recompile look like the project had gone away and pushed the server onto another project's port.
- **ProBuilder gate corrected to `5.1.0`.** `MakeUnique()` (used by the PB-safe duplicate) only exists from 5.1.0, but the versionDefine accepted 4.0.0+, so ProBuilder 4.x–5.0.x failed to compile the whole assembly — not a degraded feature, a dead plugin.
- **License metadata corrected** — `package.json` declared `MIT` while the shipped LICENSE is the AnkleBreaker Open License v1.0 (attribution required, resale prohibited).

## [2.39.3] - 2026-07-23

### Fixed (Discord ProBuilder report — "shared-mesh hazards + 8 tool traps")
- **A1 — `unity_gameobject_duplicate` is now ProBuilder-safe.** `Object.Instantiate` of a ProBuilder object made the clone's MeshFilter share the source's *runtime* mesh; deleting either object later ran `ProBuilderMesh.OnDestroy`, which destroys that mesh — blanking every copy at once (the report's "delete 3 chairs → 21 remaining chairs invisible"). Each cloned `ProBuilderMesh` is now given its own independent mesh via ProBuilder's `MakeUnique()`, so the duplicate is a fully independent, still-editable object. Live-verified: source and clone no longer share a mesh, and destroying the source leaves the clone's mesh intact (24 verts). Response reports `proBuilderMeshesIsolated`.
- **A1 — `unity_gameobject_delete` guards the shared-mesh hazard.** Deleting an object whose runtime (non-asset) mesh is still referenced by MeshFilters outside its subtree (clones) is now refused with `requiresForce`/`sharedWith` instead of silently blanking the others; pass `force:true` to override. The external-sharer scan **includes inactive objects** (`FindObjectsInactive.Include`) — a toggled-off sibling was the one blind spot that would otherwise let the exact hazard through silently. Only runtime meshes are scanned, and only when the target actually has one, so normal asset-mesh deletes stay on the fast path. Live-verified with both active and inactive siblings; `force:true` deletes.
- **B2 — material lookup is consistent and never fails silently.** `create_shape`'s `material` accepted a bare name but, when it didn't resolve, fell back to the default with `success:true` and no signal; `set_face_material` demanded a full asset path. Both now share one resolver that accepts a full path OR a bare name (exact AssetDatabase match). `create_shape` surfaces `materialWarning` + echoes `appliedMaterial` when a requested material can't be found, so the fallback is never silent. A bare name that matches **more than one** material (common with asset packs / generic names) is resolved deterministically and disclosed — `materialWarning` names the ambiguity and `appliedMaterialPath` echoes exactly which asset was applied — rather than silently picking an arbitrary one. This also resolves **B1** (combine "losing" per-piece materials): with real materials actually applied, `CombineMeshes.Combine` preserves the submeshes — the previous single-submesh result came from every piece silently sharing the default (live-reproduced: two cubes with distinct materials combine to 2 submeshes `[MAT_A, MAT_B]`).
- **B3 — `bevel_edges` reports no-ops.** Bevel silently does nothing on some configurations (coplanar/interior faces left by a CSG cut); the response now includes `changed` (vertex/face-count delta) and a `note` when nothing moved.
- **B5 — MeshCollider stays in sync after every rebuild.** A `MeshCollider` on a ProBuilder object kept stale cooked collision after combine/boolean/any edit; the shared rebuild path now re-points it (null-then-set forces a re-cook). Live-verified after an extrude (24→40 verts, collider matches).
- **B8 — `create_shape` takes `layer`, `addCollider`, and `parent`.** Created objects landed on the Default layer, with no collider, at the scene root — forcing a follow-up call each time. All three are now applied at creation (layer by name or index; a MeshCollider matching the mesh; reparent by path), with `layerWarning`/`parentWarning` on an unknown layer/path. The response echoes `layer` and `hasCollider`.

Inherent ProBuilder behavior, surfaced rather than "fixed": **B6** (a `set_face_material` submesh on a shared mesh doesn't sync sibling renderers — now mitigated by the A1 independent-mesh duplicate) and **B7** (structural ops renumber faces — re-enumerate before the next op). **C** (the five 2026-07-22 battle-test bugs) re-verified still fixed.

## [2.39.2] - 2026-07-23

### Security / Fixed (pre-merge multi-expert audit)
- **CRITICAL — asmdef commands now confined to the project.** Every `asmdef/*` handler (`create`, `info`, `add-references`, `remove-references`, `set-platforms`, `update-settings`, `create-ref`) took the caller's raw `path` straight into `File.ReadAllText`/`WriteAllText` — the one asset-writing surface the data-safety wave hadn't retrofitted. A `../../` or absolute `path` could read/write outside the project. All seven now resolve through `MCPAssetSafety.TryResolveProjectPath` (traversal + absolute rejected); live-verified that `../../…/hosts` and `C:/Users/Public/evil.asmdef` are refused while a normal `Assets/…​.asmdef` create/info/reference still works.
- **CRITICAL — legacy synchronous endpoint no longer self-deadlocks on deferred routes.** A direct (non-`queue/submit`) POST to a deferred route (`testing/list-tests`) blocked the editor for the full sync timeout (the main-thread pump can't drain while the same update tick is blocked). Such routes now return a clear 409 directing to `queue/submit`; the orphaned `ExecuteOnMainThreadDeferred` deadlock primitive is removed. The async queue path (what the server uses) is unaffected.
- **`probuilder/combine` is now fully undoable** — it didn't record the surviving target before merging, so `undo/last`/Ctrl+Z restored the consumed sources but left the target merged (partial undo). Verified: after undo the target returns to its pre-merge face count AND the sources come back.
- **Deferred tickets no longer open an undo group** — their collapse fires an arbitrary number of frames later and could fold a concurrent agent's undo group into theirs, corrupting per-action undo. Deferred actions (already excluded from history) now never open a group.
- **`shadergraph/set-node-property` no longer reports success when it changed nothing** — a missing property now returns a clear error instead of `success:true` on an unchanged file; the value is written through a literal `MatchEvaluator` so a `$`/`$1` in the value can't splice in captured regex text.
- **ProBuilder null-arg hardening** — explicit-JSON `null` for `name`/`material`/a `faceIndices` element now yields a clear validation error instead of a `NullReferenceException`; `execute-code` dictionary results are item-capped like lists; toolbar dot textures are freed before domain reload (no per-recompile native-texture leak); dead local removed from `translate-faces`.

## [2.39.1] - 2026-07-23

### Security (merge-readiness audit of the news feature)
- **News feed links are now confined to http/https before reaching the OS shell.** `MCPNewsService` parsed the devlog RSS `<link>` and handed it verbatim to `Application.OpenURL` (which routes through the OS shell, i.e. any registered URI-scheme handler, `file://`, UNC paths). A spoofed/compromised feed could have turned one click in the News panel into a file/handler open. Links are now validated (`Uri` absolute + `http`/`https` only) at parse time — a bad-scheme item never becomes a clickable post — with a defense-in-depth re-check in `OpenPost`. Verified live: `file://`, `javascript:`, `steam://`, `ms-msdt:`, UNC and `vscode://` links are all dropped; a crafted `file://` item with a disguised `<color>` title is discarded while legit posts survive.
- **Feed text can no longer inject UI markup.** Titles/categories are stripped of `<`/`>` (UI Toolkit labels render rich text by default) and `/` (a `GenericMenu` submenu separator) at parse; the dashboard news labels also set `enableRichText = false`. Prevents a compromised feed from styling an entry to impersonate official plugin UI.
- **Bounded feed ingestion** — responses over 1 MB are rejected and at most 50 posts are parsed, so an oversized/malicious response can't drive unbounded allocation or a giant EditorPrefs write on the main thread.
- **Seen-set integrity** — `;` (the EditorPrefs delimiter) is stripped from slugs so a crafted slug can't corrupt the read-state store.

### Fixed
- **Self-test resume after domain reload** — a mid-battery domain reload resumed via `EditorApplication.delayCall`, which can be dropped during `InitializeOnLoad`; it now resumes on the first `EditorApplication.update` (always fires). New **ProBuilder self-test probe** (creates/verifies/destroys a cube when ProBuilder is installed, passes through when absent).

## [2.39.0] - 2026-07-22

### Fixed (Discord battle-test report — "floats silently dropped + 4 more bugs")
- **BUG 1 (MAJOR): non-integer numeric parameters were silently dropped on decimal-comma locales.** Root cause: handlers read numbers via `value.ToString()` (current culture: `18.8` → `"18,8"` on e.g. fr-FR) then parsed with InvariantCulture — fail → silent fallback to the default. Integers and strings were unaffected, which is why it looked like "floats rejected". New shared `MCPArgs` reads the boxed `double`/`long` MiniJson actually delivers **typed-first** (no string round-trip); ProBuilder's `GetFloat`/`GetInt`/`GetBool` and UMA's `GetOptionalFloat` now delegate to it. Reproduced and verified under a forced `fr-FR` culture; the reporter's exact case (a 1.4 × 0.72 × 0.7 cube) now applies verbatim, and float `translate_faces` genuinely moves vertices.
- **Design rule from the report — no silent fallback, no silent success:** a parameter that is present but not interpretable now **throws a clear error** (`Parameter 'width' is not a valid number: 'abc'`) instead of defaulting, and `create-shape` echoes the **actually applied** `appliedSize`/`appliedPosition` so a dropped value is visible in the response.
- **BUG 2 (create-shape "race"): same root cause as BUG 1** — the "lost" positions (12.8 / 15.2) were non-integer and got dropped; the queue serializes writes one per frame and `CreateShape` reads only its own arguments. Verified: 3 concurrent creates with float positions all land exactly where requested.
- **BUG 3: `probuilder/info` bounds unreliable** — local mesh bounds are now recalculated before reporting (stale after vertex edits), and the response adds **`worldBounds`** (renderer AABB — reflects transform scale/rotation/position, which is what placement logic actually needs). Verified: a 2×-scaled cube reports local 1.4×0.97×0.7 and world 2.8×1.94×1.4.
- **BUG 4: `probuilder/boolean` left both operands overlapping the result** — sources are now **deleted by default** (Undo-tracked, one undo restores everything); pass `deleteSources:false` to keep them. New `name` parameter for the result; the response reports `sourceInstanceIds` + `sourcesDeleted`.

## [2.38.0] - 2026-07-19

### Added (studio news notifications)
- **Mobile-style devlog notifications** — the plugin now surfaces new posts from the AnkleBreaker devlog (`anklebreaker-studio.com/devlog`): the MCP toolbar element shows an unseen badge (`MCP ●1`; a real accent-orange badge pill on the pre-6000.3 fallback toolbar), the toolbar dropdown gains an **AnkleBreaker News** section (latest 5 posts, unseen marked, click opens + marks read, Mark All Read, Open Devlog Page), and the dashboard gains a full **News panel** (all posts with category chips + dates, unseen highlighted in the brand accent).
- `MCPNewsService`: polls the devlog RSS feed at most every 6 hours (plain GET, nothing sent), caches posts across domain reloads, and tracks read state **per user** (global EditorPrefs — reading a post once clears it in every project). First run seeds the backlog as read except the newest post, so a fresh install shows a single gentle "1", not six. Fully opt-out via Settings → News Notifications (toolbar menu or dashboard).

### Changed (dashboard reworked in UI Toolkit, studio branding)
- **The dashboard (Window → AB Unity MCP) is rebuilt in UI Toolkit** on the AnkleBreaker theme — the deep warm-brown + molten-orange palette of the studio website, shared with the welcome window's brand stylesheet (new `MCPTheme` loads it cross-assembly + `MCPDashboardStyles.uss`). Every capability of the old IMGUI window is preserved: connection status, server controls, request queue with per-agent depth, project context management, active agent sessions, recent actions, feature categories with self-test status/details/toggles, settings (auto-start, manual port, MPPM, reset), version + update check.
- Dynamic sections refresh on a 750 ms schedule but only rebuild when a content signature changes; each section refreshes in isolation (one failing data source can't blank the others) and self-heals if the layout-restore path stomps its content (first population is deferred one frame past Unity's view-data restore).

## [2.37.1] - 2026-07-19

### Fixed (found by the live ProBuilder level-build test scenario)
- **ProBuilder shapes were created with a NULL material** — they rendered with the magenta missing-material look and crashed boolean CSG ("Value cannot be null. Parameter name: key", CSG keys a dictionary by material). `create-shape` now always ends with a real material (the explicit `material` arg, else ProBuilder's default), and `boolean` pre-flights both operands, assigning the default to any null slot (Undo-tracked, disclosed as `materialsDefaulted: true` in the result).
- **`boolean` results were double-offset** — CSG output vertices are in world space, but the result object was also placed at the target's position, pushing the mesh a full offset away (a carved wall landed outside the level). The result now sits at the identity transform, then gets its pivot centered on the geometry so it behaves like a normal object for later transforms.
- **`graphics/scene-capture` captured a stale camera** — a backgrounded editor never repaints the SceneView, so its camera lagged behind code-driven `LookAt`/focus changes and captures showed the old view. The render camera is now synced to the view's pivot/rotation/size before rendering, so captures always reflect the requested view.

## [2.37.0] - 2026-07-19

### Changed (context efficiency)
- **`scene/hierarchy` is dense by default** — per-node fields carrying their default value are omitted, and an absent field means the default: `active` (true), `tag` (Untagged), `layer` (Default), `position` (origin; Unity's approximate `Vector3 ==` treats float noise as origin), the universal `Transform` component entry, and `childCount` when a complete `children` array already implies it. Non-default information is always emitted. Measured **43% smaller** on a representative 221-node hierarchy (42.3KB → 24.4KB); scenes with many empty organizer objects cut more. **Behavior change:** consumers that require the old always-present per-node shape pass `verbose:true` (the server companion 2.35.0 declares the parameter).

## [2.36.0] - 2026-07-18

### Added (per-action / per-agent Undo)
- **`undo/last` — revert the most recent undoable MCP action as a whole.** Each write action now reverts cleanly as one step (a whole create/edit/boolean, not one internal operation). With `agentId`, targets that agent's most recent action. Honest about Unity's LINEAR undo: if newer actions are stacked on top of the target, `undo/last` refuses to cascade and lists exactly which actions would also be reverted unless `force:true` is passed.
- **`undo/history` is now a real per-agent action log** — returns recent MCP actions (newest first, optional `agentId`/`count` filters) with per-agent attribution, target object, an `undoable` flag, and the current Unity undo group — instead of only the current group name.

### Changed (multi-agent queue — each action is now independently revertable)
- **The queue wraps every WRITE action in its own named, collapsed Undo group** (`MCPRequestQueue`). Previously the recorded undo group used a `GetCurrentGroup()` before/after diff that missed most real edits (e.g. `RegisterCreatedObjectUndo` doesn't advance the group), so per-action undo was effectively unavailable. Now each agent's action is a clean, named entry in Unity's Undo history and a precise revert target for `undo/last`.
- **Undoability is detected from the actual undo stack**, not guessed: an action is only marked undoable if it genuinely registered an undo op (measured via the internal `Undo.GetRecords`), so reads that slip past the read classifier — and `execute-code`, whose temp-host churn registers incidental undo — never become misleading `undo/last` targets. Reads, undo/redo ops, empty groups and failures stay non-undoable. Fails open if the internal API is ever unavailable.

## [2.35.0] - 2026-07-18

### Added (ProBuilder integration — `com.unity.probuilder`)
- **Full ProBuilder command surface** (`MCPProBuilderCommands`, 14 handlers under the `probuilder/*` routes) — create parametric shapes and edit real, still-editable ProBuilder meshes through ProBuilder's public API:
  - `create-shape` — cube, plane, cylinder, prism, stair, cone, door, pipe, arch, sphere (icosphere), torus, with per-shape parameters (sides, steps, thickness, angle, subdivisions, …).
  - Geometry edits — `extrude-faces` (face/individual/vertex-normal), `bevel-edges`, `subdivide`, `delete-faces`, `translate-faces`, `flip-normals`.
  - Materials — `set-face-material` (per-face submesh assignment).
  - Boolean CSG — `boolean` (union / subtract / intersect); the result is a new editable ProBuilder object.
  - `combine` (merge ProBuilder meshes), `probuilderize` (convert a plain mesh to ProBuilder), `center-pivot`, `export-mesh` (bake to a `.asset`, guarded by the shared overwrite check).
- **Tolerated-when-missing integration** — the whole surface is gated on `PROBUILDER_INSTALLED` (asmdef `versionDefines` on `com.unity.probuilder >= 4.0.0`); when ProBuilder is absent every handler returns a clear "not installed" message instead of failing to compile, matching the existing UMA pattern. New `probuilder` capability category in `MCPSettingsManager`.
- Every mutation registers Undo (`Undo.RegisterCompleteObjectUndo` / `RegisterCreatedObjectUndo`), so ProBuilder edits compose with the multi-agent queue's per-action undo tracking. `export-mesh` uses `outputPath` (distinct from the `path`/`instanceId` used to resolve the source object) and confines writes under `Assets/` via `MCPAssetSafety`.

## [2.34.0] - 2026-07-18

### Fixed (data safety — several handlers could silently destroy user assets)
- **`script/create` and `script/update` no longer write outside the project or destroy source files** — the project root was computed with `dataPath.Replace("/Assets","")`, which strips **every** `/Assets` occurrence, so a project under a path containing `/Assets` resolved to the wrong root and writes landed outside the project (the import then silently no-oped). Root is now `Path.GetDirectoryName(Application.dataPath)`. `update` with missing **or empty** content used to truncate the target script to zero bytes — empty content is now rejected. `create` no longer silently overwrites an existing script. All paths are canonicalized and confined under `Assets/`/`Packages/` (traversal and absolute-path escapes rejected).
- **Asset creators no longer silently overwrite existing assets** — `AssetDatabase.CreateAsset` on an existing path destroys the asset and every reference to it (the GUID is reused). ScriptableObject, Terrain (`create`), Animator Controller, Animation Clip, Material, and `asset/import` now refuse to replace an existing asset unless `overwrite: true` is passed. The overwrite check tests the canonical on-disk path **and** the AssetDatabase, so a non-canonical spelling (`Assets//X`, `Assets/./X`) or a not-yet-imported file can't slip past it. New shared `MCPAssetSafety` helper centralizes root resolution, path confinement, and the overwrite guard.
- **Queue double-execution** — a request whose 30s sync waiter already gave up (`TimedOut`) stayed in the queue and still executed later, so a client retry ran a non-idempotent action (create, package add, import) twice. Timed-out tickets are now dropped before execution (race-safe under the queue lock).
- **`component/set-property` reported success without applying the value** — Color/Vector2/3/4/Rect branches silently did nothing when the value wasn't an object (e.g. an agent passing `"1,0,0,1"` or an array); they now return a clear error.
- **`asmdef` remove-references removed the wrong reference** — a substring `Contains` match removed `Unity.InputSystem.ForUI` when asked to remove `Unity.InputSystem` (breaking compilation while reporting success); now an exact name/GUID match, and a no-match is reported rather than churning a recompile.

### Fixed (ShaderGraph — all four asset-corruption bugs in [#18](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/issues/18))
- ShaderGraph create/add-node/connect/disconnect/remove-node now go through ShaderGraph's real `GraphData` model (new `MCPShaderGraphApi` reflection wrapper over `GraphData` / `MultiJson` / `FileUtilities`) instead of regex/JSON string surgery, so the serialized `.shadergraph` is **always** a valid, importable asset:
  - `create` built an identical invalid 809-byte graph for every template (no target, dangling `m_OutputNode`, failed import); it now builds a real URP Lit/Unlit graph with its default surface/vertex blocks (or a valid target-less graph for `blank`), and refuses to silently downgrade an explicit URP template to blank when URP isn't installed.
  - `add-node` produced empty-slot nodes that broke import and dropped the requested position; nodes now get their real slots and the position is honored (`positionX`/`positionY` or `x`/`y`).
  - `disconnect` matched by output slot only (dropping sibling edges) and blanked surviving multi-line edges to `m_Id:""`; it now removes exactly the tuple-matched edges, survivors untouched.
  - `remove-node` had the same edge-blanking corruption; it now uses `GraphData.RemoveNode`.
  - `connect` validates slot compatibility and refuses cycles instead of blindly inserting edge JSON.
  - Fail-closed: if the ShaderGraph API can't be resolved (version drift), these handlers return a clear error instead of corrupting anything.

### Changed
- **`overwrite: true` opt-in** on the asset-creator handlers is the escape hatch for the new overwrite guards (see the companion `unity-mcp-server` 2.32.0 schema additions). `editor/state` and `project/info` now report the project path via the corrected root helper.

## [2.33.0] - 2026-07-18

### Fixed
- **`/api/context` always returned HTTP 500** — `GetContextResponse` reads `EditorPrefs` (main-thread-only) but ran on the HTTP ThreadPool thread, so every Project Context call threw; both context routes now run through `ExecuteOnMainThread` like every other synchronous route. Root cause + fix per PR [#17](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/pull/17) by @rcasaleiro.
- **`GetRegisteredRoutes` drift** — the hand-maintained route list had drifted to ~150 of 321 routes with several wrong names (e.g. `editor/undo` vs the real `undo/perform`), silently breaking the server's dynamic tool discovery. The list is now **generated from the dispatch switch** into `MCPBridgeServer.Routes.g.cs` by `tools~/generate-routes.mjs`; a CI workflow fails on drift.
- **`editor/execute-code` returned numbers as strings** — result serialization ToString'd every reflected property and list element (`42` became `"42"`, nested objects flattened to type names). New depth-capped recursive serializer preserves primitive types, recurses dicts/lists/anonymous objects (depth 4, 1000-item cap), and renders `UnityEngine.Object` graphs compactly instead of exploding their property trees.
- **Action history truncated 64-bit ids** — `MCPActionRecord.TargetInstanceId` was `int` but Unity 6.5 EntityIds are 64-bit opaque strings; the field is now a string end to end (record, persistence DTO, history window, select-target). Old persisted entries lose only this field on first load.
- **Error responses leaked exception stack traces to the wire** — traces now go to the editor log only.
- **macOS: ExecuteCode could not find Roslyn** — added `Contents/Resources/Scripting` to the assembly search paths, per PR [#19](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/pull/19) by @JetNik.

### Added
- **Browser CSRF / DNS-rebinding guard** — the bridge can execute arbitrary editor code but accepted any local HTTP request; requests with a non-loopback `Host` or any non-loopback `Origin` (browser pages always attach one on cross-origin fetches) are now rejected with 403 before touching editor state. Local tools (no Origin header) are unaffected.
- **Capability handshake (plugin half)** — `/api/ping` advertises a monotonic `protocolVersion` (1) and `pluginVersion` (from PackageInfo); unknown routes return HTTP 404 on the legacy path so servers can distinguish "feature missing" from "call failed" and degrade gracefully across version drift. Pairs with `unity-mcp-server` 2.31.0. Re-implementation of PR [#20](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/pull/20) by @D3vCrow.

## [2.32.0] - 2026-06-02

### Added
- **`screenshot/editor-window` command** — `MCPScreenshotCommands.CaptureEditorWindow` captures any EditorWindow (Inspector, Project, Console, custom windows) to a PNG via the Win32 `PrintWindow` API (`PW_RENDERFULLCONTENT`), occlusion-proof (the window renders itself offscreen — no raise or focus-steal). Docked windows are captured by PrintWindowing the main window and cropping the panel rect; floating windows by resolving their own HWND (exact title match) and capturing the whole window. Defaults to `Assets/Screenshots/`, honours any user-chosen `.png` path; bounds dimensions against `SystemInfo.maxTextureSize`, all GDI handles + the `Texture2D` released in `try/finally`. **Windows editor only** (`#if UNITY_EDITOR_WIN`) — returns a clear unsupported-platform error on macOS/Linux (no `PrintWindow` equivalent); use `screenshot/scene` / `screenshot/game` (camera-based) there. Companion to the `unity-mcp-server` 2.30.0 change.

### Changed
- **Welcome window reworked into a modular, themed system** — the single-file `Editor/MCPWelcomeWindow.cs` is replaced by `1-Scripts/Editor/WelcomeWindow/` (own assembly `UnityMCP.Editor.Welcome`, namespace `UnityMCP.Editor.Welcome`): a USS theme, Welcome + Studio tabs, auto-open on first load with per-project detection, a config-driven content seam (custom sections / buttons, cross-sell entries via `welcome.gen.json`), a devlog fetcher, and bundled icons.

## [2.31.2] - 2026-05-21

### Changed
- **Settings panel grouped into labelled sections** — the Dashboard's *Settings* foldout now has three bold sub-headers (**General**, **Port**, **Multiplayer Play Mode (MPPM)**) instead of an unlabelled flat list. The *Start on Virtual Players* toggle is now under the explicit **MPPM** header so its scope is clear, and it was moved below the Port settings. UI-only change, no behaviour difference.

## [2.31.1] - 2026-05-21

### Fixed
- **MPPM scenario commands now work on MPPM 2.0 (Unity 6)** — the 2.31.0 Unity 6 port resolved the scenario types under the wrong names. In MPPM 2.0 the scenario "config" ScriptableObject was renamed `OrchestratedScenario` (from `ScenarioConfig`) and the status struct `ScenarioStatusData` (from `ScenarioStatus`); `MCPScenarioCommands` now resolves both. `create_scenario` no longer requires the removed `RemoteInstanceDescription` type (remote instances were dropped in MPPM 2.0), and `list_scenarios` reads instance counts from `OrchestratedScenario`'s fields. All MPPM tools verified end-to-end on Unity 6000.5.0b8 + MPPM 2.0.2.

## [2.31.0] - 2026-05-21

### Added
- **MPPM Virtual Player management** — new commands `mppm/list-players`, `mppm/activate-player`, `mppm/deactivate-player` to list and activate/deactivate Multiplayer Play Mode virtual players by 1-based index.
- **`scenario/create`** — create an MPPM `ScenarioConfig` asset programmatically (one Main Editor instance + N Virtual Editor instances with configurable Host/Client/Server roles).

### Changed
- **MPPM scenario commands now work on Unity 6** — `MCPScenarioCommands` resolves the MPPM scenario types from both the legacy package assembly (`Unity.Multiplayer.PlayMode.Scenarios.Editor`, pre-Unity-6) and the built-in `UnityEditor.MultiplayerModule` introduced in Unity 6; previously all `mppm/*` commands returned "MPPM is not installed" on Unity 6. `scenario/start` / `scenario/stop` also enter/exit Play mode so virtual-player launch hooks fire.

## [2.30.0] - 2026-05-21

### Changed
- **MCP settings are now scoped per project / per instance** — `EditorPrefs` is global to the machine, so settings were previously shared across every Unity project and instance (e.g. one project's manual port leaked to all others). `MCPSettingsManager` now namespaces keys into two tiers: **instance-scoped** (`Port`, `UseManualPort`, `AutoStart` — keyed by project path, unique per main Editor / ParrelSync clone / MPPM virtual player) and **project-scoped** (`StartOnVirtualPlayers`, project context, action-history and category settings — keyed by `PlayerSettings.productGUID`, shared by a project and its clones / virtual players). Existing settings are migrated to the new keys automatically on first load.

## [2.29.1] - 2026-05-21

### Fixed
- **MPPM Virtual Player detection on Unity 6** — `MCPScenarioCommands.IsVirtualPlayer()` (the gate behind the 2.29.0 "Start on Virtual Players" setting) only resolved the pre-Unity-6 type `Unity.Multiplayer.Playmode.CurrentPlayer`. On Unity 6 that API moved to `Unity.Multiplayer.PlayMode.CurrentPlayer` in the built-in `UnityEngine.MultiplayerModule`, so detection always returned false and the gate never engaged. It now resolves both locations (Unity 6 first, pre-6 fallback). Verified live on Unity 6000.5 with MPPM.

## [2.29.0] - 2026-05-21

### Added
- **"Start on Virtual Players" setting** — new MCP settings toggle controlling whether the bridge auto-starts on Multiplayer Play Mode (MPPM) virtual players. Previously every virtual player launched its own MCP bridge, which is usually unwanted noise. Default is **on** (behaviour unchanged); turn it off so only the main Editor runs a bridge. Virtual players are detected via `Unity.Multiplayer.Playmode.CurrentPlayer.IsMainEditor`; manual start on a virtual player still works. Addresses [unity-mcp-server#21](https://github.com/AnkleBreaker-Studio/unity-mcp-server/issues/21).

## [2.28.1] - 2026-05-21

### Fixed
- **Manual (fixed) port not reclaimed after a domain reload** — with a manual port configured, `MCPBridgeServer.Start()` bound the port directly and gave up permanently on the first failure. Right after a domain reload the port can be briefly unbindable while the previous listener's socket is released; auto-port mode already survived this (it probes and falls back) but manual mode had neither probe nor retry. `Start()` now retries the same manual port up to 10 times on a 0.5s delay before giving up. Addresses [unity-mcp-server#10](https://github.com/AnkleBreaker-Studio/unity-mcp-server/issues/10).

## [2.28.0] - 2026-05-21

### Added
- **Unity 6.5 (6000.5) compatibility** — The plugin compiles and runs on Unity 6.5. The InstanceID APIs deprecated as compile errors in 6.5 (`Object.GetInstanceID`, `EditorUtility.InstanceIDToObject`, `SerializedProperty.objectReferenceInstanceIDValue`, `AssetPreview.IsLoadingAssetPreview(int)`) are now routed through a version-gated `MCPObjectId` shim — it uses `EntityId` with `EntityId.ToULong`/`FromULong` on 6.5 and the classic APIs on 2021.3–6.4. Fixes [#14](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/issues/14) and [unity-mcp-server#24](https://github.com/AnkleBreaker-Studio/unity-mcp-server/issues/24).

### Changed
- **`instanceId` is now a string** — Unity 6.5 entity ids are 64-bit values that exceed JavaScript's safe-integer range (2^53), so as JSON numbers they were rounded crossing the Node MCP server and object-by-`instanceId` resolution failed. The JSON `instanceId` field is now a decimal string on every Unity version (opaque, lossless). Requires `unity-mcp-server` ≥ 2.28.3.

## [2.27.2] - 2026-05-21

### Fixed
- **Roslyn assemblies not found on macOS** — `MCPEditorCommands.TryLoadRoslyn()` assumed the Windows/Linux `Data/` editor layout; on macOS the assemblies live inside `Unity.app/Contents/`, so `unity_execute_code` always failed with "Roslyn is not available". The lookup now detects the `.app` bundle and adds `Unity.app/Contents` as a data root, plus `Tools/ScriptUpdater`. Contributed by [@dougfy](https://github.com/dougfy) in [#13](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/pull/13).

## [2.27.1] - 2026-05-21

### Fixed
- **UPM install compile failure (`CS0103` cascade)** — `MCPPrefsCommands`, `MCPConstraintCommands` and `MCPProfilerCommands` shipped `.cs.meta` files with hand-typed placeholder GUIDs. Under a UPM git install (`Library/PackageCache/`), Unity 6 silently skipped indexing those scripts, cascading into `CS0103` errors. The three GUIDs were regenerated with proper random values. Fixes [#11](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/issues/11). Contributed by [@BadranRaza](https://github.com/BadranRaza) in [#12](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/pull/12).

## [2.27.0] - 2026-04-22

### Fixed
- **Path-based lookup for inactive GameObjects** — `MCPGameObjectCommands.FindGameObject` now passes `FindObjectsInactive.Include` to `FindObjectsByType<GameObject>`. Every tool routed through path-based lookup (`prefab_info`, `set_active`, `info`, `delete`, `set_transform`, `reparent`, etc.) now works correctly on inactive GameObjects, whereas they previously failed with "GameObject not found". Fixes [unity-mcp-server#16](https://github.com/AnkleBreaker-Studio/unity-mcp-server/issues/16). Contributed by [@BadranRaza](https://github.com/BadranRaza) in [#8](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/pull/8).
- **Prefab-instance detection on scene instances** — `MCPPrefabCommands.GetPrefabInfo` now uses `PrefabUtility.IsPartOfPrefabInstance` instead of `PrefabUtility.GetPrefabInstanceStatus == NotAPrefab`. This eliminates known false-negative cases (non-root children, instances with missing nested assets) where scene GameObjects that are valid prefab instances were reported as "not a prefab instance". Contributed by [@BadranRaza](https://github.com/BadranRaza) in [#8](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin/pull/8).
- **Bridge server started in AssetImportWorker subprocesses** — Unity spawns batch-mode `AssetImportWorker` subprocesses for parallel asset import, and these were running the plugin's `[InitializeOnLoad]` constructor and claiming ports in the 7890-7899 range on top of the main Editor. A single user with a few projects open could easily exhaust the range, blocking legitimate editor instances. `MCPBridgeServer` now early-returns when `Application.isBatchMode` is true.
- **Infinite retry loop on port exhaustion** — When no port was available, `MCPInstanceRegistry.FindAvailablePort()` returned `PortRangeStart` (7890) by default; `MCPBridgeServer.Start()` then retried via `EditorApplication.delayCall`, hit the same default, and looped forever, spamming `Failed to start on port 7890`. `FindAvailablePort()` now returns `-1` when nothing is free, and `Start()` gives up cleanly. Fixes [unity-mcp-server#10](https://github.com/AnkleBreaker-Studio/unity-mcp-server/issues/10).

### Changed
- **Declared minimum Unity version corrected** — `unityRelease` bumped from `0f1` to `18f1`. The plugin has been using `Object.FindObjectsByType` (introduced in Unity 2021.3.18) for several releases, so the declared minimum was inaccurate. No effective support window change.

## [2.26.0] - 2026-04-02

### Added
- **SpriteAtlas management** — 7 new HTTP endpoints for Unity SpriteAtlas workflow (contributed by [@zaferdace](https://github.com/zaferdace)):
  - `spriteatlas/create` — Create a new SpriteAtlas asset
  - `spriteatlas/info` — Get SpriteAtlas details (packed sprites, packing/texture settings)
  - `spriteatlas/add` — Add sprites or folders to a SpriteAtlas
  - `spriteatlas/remove` — Remove entries from a SpriteAtlas
  - `spriteatlas/settings` — Configure packing, texture, and platform-specific settings
  - `spriteatlas/delete` — Delete a SpriteAtlas asset
  - `spriteatlas/list` — List all SpriteAtlases in the project
- New `MCPSpriteAtlasCommands.cs` — Dedicated SpriteAtlas command handler
- **Self-test system overhaul** — Probes for all 43 command modules (18 new categories), robust test runner with domain reload resume and timeout handling

### Fixed
- **Unity 2023+ / Unity 6 compatibility** — Resolved 43 `CS0618` deprecation warnings across the codebase
- **Self-test conditional compilation** — UMA probe wrapped in `#if UMA_INSTALLED`, Scenario probe handles missing MPPM package gracefully

## [2.25.0] - 2026-03-25

### Added
- **UMA (Unity Multipurpose Avatar) integration** — 13 new HTTP endpoints for the complete UMA asset pipeline:
  - `uma/inspect-fbx` — Inspect FBX meshes for UMA compatibility
  - `uma/create-slot` — Create SlotDataAsset from mesh data
  - `uma/create-overlay` — Create OverlayDataAsset with texture assignments
  - `uma/create-wardrobe-recipe` — Create WardrobeRecipe combining slots and overlays
  - `uma/create-wardrobe-from-fbx` — Atomic FBX-to-wardrobe pipeline (inspect → slot → overlay → recipe in one call)
  - `uma/wardrobe-equip` — Equip/unequip wardrobe items on DynamicCharacterAvatar
  - `uma/list-global-library` — Browse the UMA Global Library contents
  - `uma/list-wardrobe-slots` — List available wardrobe slots
  - `uma/list-uma-materials` — List UMA-compatible materials
  - `uma/get-project-config` — Get UMA project configuration
  - `uma/verify-recipe` — Validate a WardrobeRecipe for missing references
  - `uma/rebuild-global-library` — Force rebuild the Global Library index
  - `uma/register-assets` — Register Slot/Overlay/Recipe assets in the Global Library
- New `MCPUMACommands.cs` — Dedicated UMA command handler with conditional compilation (`UMA_INSTALLED`)
- UMA routes wired into `MCPBridgeServer.cs`

## [2.24.0] - 2026-03-25

### Added
- **Unity Test Runner integration** — Run and manage tests directly from AI assistants
  - `testing/run-tests` — Start EditMode/PlayMode test runs, returns job ID for async polling
  - `testing/get-job` — Poll test job status and results (passed/failed/skipped counts, duration)
  - `testing/list-tests` — Discover available tests with names, categories, and run state
  - Async job-based pattern with deferred execution on Unity main thread
  - Supports filtering by test name, category, assembly, or group
- **Compilation error tracking via CompilationPipeline** — Dedicated error buffer independent of console log
  - `CompilationPipeline.assemblyCompilationFinished` captures errors/warnings per assembly
  - `CompilationPipeline.compilationStarted` auto-clears buffer on new compilation cycle
  - Thread-safe with lock-based synchronization
  - Not affected by console `Clear()` or Play Mode log flooding
  - Returns file, line, column, message, severity, assembly, and timestamp
  - Supports filtering by severity (`error`, `warning`, `all`) and count limit
  - Includes `isCompiling` flag in response
- **HTTP route `compilation/errors`** — New endpoint on the bridge server for the MCP server's `unity_get_compilation_errors` tool

### Fixed
- **Unity 2021.3 LTS compilation compatibility** — Replaced `string.Contains(string, StringComparison)` with `IndexOf` for .NET Standard 2.0 compatibility
- **Operator precedence bug** — Fixed `!IndexOf >= 0` (CS0023) to `IndexOf < 0` in test name filtering

## [2.9.1] - 2026-02-26

### Changed
- **MCP connector renamed to `unity-mcp`** for better Cowork discovery (technical name only)
  - AnkleBreaker branding preserved in all user-facing UI (menu, dashboard, logs, tooltips)
  - Menu item remains: `Window > AB Unity MCP`
  - Log prefix remains: `[AB-UMCP]`
- Updated README with clear two-part installation instructions and Cowork setup guide
- Added Project Context to dashboard documentation

## [2.9.0] - 2026-02-26

### Added
- Project Context System — auto-inject project documentation to AI agents
- MCPContextManager for file discovery and template generation
- Context endpoints on HTTP bridge (direct read-only, bypasses queue)
- Context UI foldout in dashboard window

## [2.8.0] - 2026-02-25

### Added
- Multi-agent async request queue with fair round-robin scheduling
- Agent session tracking and action logging
- Read batching (up to 5/frame) and write serialization (1/frame)
- Queue management API endpoints
- Dashboard with live queue monitoring and agent sessions
- Self-test system for verifying all 21 categories
- Toolbar status element with server controls

## [1.0.0] - 2026-02-25

### Added
- Initial release
- HTTP bridge server on localhost:7890
- Scene management (open, save, create, hierarchy)
- GameObject operations (create, delete, inspect, transform)
- Component management (add, remove, get/set properties)
- Asset management (list, import, delete, prefabs, materials)
- Script operations (create, read, update)
- Build system (multi-platform builds)
- Console log access
- Play mode control
- Editor state monitoring
- Project info retrieval
- Menu item execution
- MiniJson serializer (zero dependencies)
