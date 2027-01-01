# sizeof.ai Project Notes

## Product

sizeof.ai is a fast, public reference tool for estimating LLM memory requirements across quantizations and context sizes, and for finding models that fit a given VRAM budget.

## Architecture

- React + TypeScript + Vite
- Cloudflare Worker with Static Assets
- Curated catalog data and gated-model fallbacks are versioned in the repository; public Hugging Face model metadata is fetched live
- Calculator logic stays framework-independent and has unit tests

## Current Status

- 2026-08-18: Initial calculator, URL sharing, VRAM recommendations, catalog, methodology, responsive UI, and Cloudflare configuration implemented.
- 2026-08-18: Production deployment is live on `https://sizeof.ai` and `https://www.sizeof.ai` through Cloudflare Workers Static Assets.
- Cloudflare production version: `1900429f-6b77-47d5-a9f8-f7cfc86ea337`.
- Browser QA covers 1280px desktop and 390px mobile; local artifacts remain ignored under `output/playwright/`.
- 2026-08-18: Hugging Face-compatible `/{owner}/{repo}` detail routes are live with a revision-locked public metadata API, hybrid-attention-aware VRAM estimates, edge caching, and private/not-found normalization.
- 2026-08-18: MLA and KDA hybrid configs now preserve published facts and expose explicit expanded-versus-latent cache modes; Kimi-K3 regression coverage and production browser verification passed.
- 2026-08-18: Hugging Face trending Top 100 production audit completed: all 100 API lookups returned 200 with matching ids. Safe VRAM estimates improved from 38 to 63; metadata-only results fell from 62 to 37. Of 27 repository names containing GGUF, 23 now have safe estimates. GGUF base-config inheritance is revision-locked and parameter-count-gated; sidecar, MTP, LoRA, PEFT, and adapter artifacts remain metadata-only when a full-model estimate cannot be trusted.
- 2026-08-19: Model detail pages now expose modality-aware resource profiles for language, vision-language, image, video, audio, embedding/retrieval, adapter, workflow, and other repositories. Published tensor footprint and total repository storage are shown independently from runtime estimates.
- 2026-08-19: Hugging Face trending ranks 101–200 audit rerun completed against the live integration: 100/100 lookups succeeded, 61 expose safe VRAM estimates, 39 remain metadata-only, and 50 expose detected repository variants. Metadata-only reasons were 28 modality-specific, 3 missing-parameters, 3 adapter-only, 3 workflow-artifact, and 2 encoder-model.
- 2026-08-19: Multi-artifact repositories now expose selectable GGUF, MLX, EXL2/EXL3, NInfer, and packed safetensors variants using revision-locked file sizes. Sharded GGUF files are grouped, built-in MTP variants are labeled, and projectors remain support artifacts.
- 2026-08-19: Declared metadata lineage takes precedence over repository naming. Directory artifact manifests and NInfer manifests can supply base relationships; repositories without a declared base are treated as self-contained when their own config or bounded GGUF metadata supplies safe architecture facts. True MTP sidecars are modeled as base weights plus addon weights.
- 2026-08-20: Non-text-generation pages now use static published-weight profiles rather than LLM KV-cache calculations. Vision, video, audio, VAE, and encoder pages hide autoregressive context and KV fields; unknown workflows ask for artifact identification instead of inventing a VRAM figure.
- 2026-08-20: VAE profiles combine a declared, verified base plus VAE weights when available (including canonical-ID casing differences), otherwise report the VAE artifact alone. Kijai/MiniMax-H3-TAE, Wan-AI/Wan2.2-Animate-2-14B, Inner-Reflections/MiniMax-H3-Looping-Sketch-Anime, LiquidAI/LFM2.5-Encoder-350M, and workflow artifacts were verified locally and on the public API.
- 2026-08-20: Base-model pages now prefer verified quantizations from trusted community publishers, led by unsloth, and use published artifact sizes. Pages explicitly distinguish community artifacts from hypothetical bit-per-weight fallback estimates.
- 2026-08-20: Community quantizations are integrated into the original Memory profile button grid instead of a separate artifact section, so quantization, context, KV precision, and VRAM remain adjustable together.
- 2026-08-20: Community artifact selection now uses a Hugging Face-style bit-grouped chip browser inside Memory profile, exposing every detected full-model quantization and its published GiB size while preserving context controls.
- 2026-08-20: Memory profile now defaults to the original hypothetical bit-per-weight estimate and offers publisher tabs for verified community artifacts. Unsloth, bartowski, and mlx-community variants remain separated by source; MLX precision and OptiQ labels are derived from their declared repository names.
- 2026-08-20: Community source tabs are capped at four and ordered by current ecosystem priority: Unsloth, LM Studio Community, mlx-community, then Bartowski. Other legacy quantization publishers are no longer discovered as source tabs.
- 2026-08-20: Estimated weight controls use neutral bit labels from 16bit through 1bit instead of GGUF-specific names. The existing effective-bit assumptions remain unchanged, with an explicit 1 bit/weight extreme-compression estimate added.
- 2026-08-20: Context controls now use 1024-token spinner boundaries, expose quick selections through 256K, and compare used memory with the selected VRAM capacity. The used bar keeps its weight/KV/runtime detail, leaves unused capacity grey, and applies a gradual orange warning tint from 80% usage upward.
- 2026-08-20: Hugging Face model detail calculators now use the same 1024-token context controls and full-VRAM memory chart as the home calculator, including gradual risk tinting above 80% usage.
- 2026-08-20: Context arrow controls now continue midpoint-aware dynamic context levels beyond 256K, so 256K increases through 384K to 512K and reversing direction returns to the matching neighboring level.
- 2026-08-20: Memory bars now keep the model weights, KV cache, and runtime buffer visually readable even when context usage dominates; the used region receives a full orange risk tint above 80%, unused VRAM remains grey, and over-capacity states show the offloaded GiB amount at the bar's top right.
- 2026-08-20: The over-capacity `OFFLOAD` label now uses the same 12px text size as the memory breakdown values.
- 2026-08-20: Memory-bar calculations normalize invalid or missing numeric inputs to finite values so shared chart helpers cannot emit `NaN%` widths or warning states.
- 2026-08-20: Memory weights retain the original acid-green base at safe usage; only the gradual orange risk overlay changes the bar and matching breakdown swatches as VRAM usage rises.
- 2026-08-20: Model weights now gain a dedicated progressive red tint only after VRAM capacity is exceeded, while safe usage retains the original acid-green color.
- 2026-08-21: Model-weight bars and their breakdown swatches now use the same warning and offload overlay stack, producing pixel-identical colors in safe and over-capacity states.
- 2026-08-22: Homepage examples now track current popular Hugging Face text-output models with only estimator-safe cache layouts. Qwen3.8-27B is the default demonstration as the current Base-only trending leader below 40B; hybrid and local/sliding cache exclusions are disclosed in the methodology.
- 2026-08-22: Frontier architecture support now separates MoE total and active parameters, identifies integrated and sidecar MTP, models DFlash/EAGLE draft pair static weights, and exposes full/sliding/linear/KDA/recurrent/SSM topology without presenting runtime-specific state as a safe fit estimate.
- 2026-08-22: Speculative target lookups use canonical Hugging Face ids and revision-locked artifact sizes, degrade safely to draft-only profiles, and remain excluded from ordinary community quantization discovery.
- 2026-08-22: Model API responses now use version-isolated Cloudflare Workers Caching with a 24-hour fresh window and seven-day stale refresh/error fallback. Browser caching remains five minutes, failed API responses are never cached, and the legacy per-data-center `hf-model-v24` Cache API layer has been removed.
- 2026-08-22: A free-plan Workers KV model cache now sits between Workers Caching and Hugging Face. Successful model responses are retained for 30 days, refreshed after 24 hours, and may serve as stale fallback for transient failures only until the response is eight days old; missing or private models never use stale data.
- 2026-08-22: Homepage Hugging Face search now submits only on Search or Enter/Return, prioritizes exact and official-author matches, supports author and model-type filters, and loads cursor-paginated results in 12-model batches with cross-page deduplication and re-sorting. The built-in Model Index remains independently visible.
- 2026-08-22: Hugging Face search and model-detail requests now authenticate with the `HF_TOKEN` Cloudflare secret. Public endpoints explicitly reject private top-level repositories and exclude private community, VAE-base, speculative-target, and quantized/adapter-base metadata from public estimates and caches.
- 2026-08-22: Homepage and Hugging Face model-detail calculators now default to 32 GiB VRAM while preserving all selectable VRAM capacities.
- Cloudflare production version: `39c0e2ac-1a85-4cc4-8978-7cd0b741382b` (deployed 2026-08-22).
- 2026-08-30: Frontend redesigned around a slogan-free search-first model explorer and a three-panel model workspace. The shared palette now uses graphite, steel, cool white, and cobalt; fit status remains green, while memory weights, KV cache, and runtime use cobalt, violet, and teal. Desktop, tablet, and mobile layouts preserve DOM reading order and avoid horizontal overflow.
- Cloudflare production version: `25edd26f-8409-42ad-9afc-ea300a21d669` (deployed 2026-08-30).
- 2026-08-30: Homepage model rows now update the selected calculator in place, while `SIZE IT` opens the matching model detail page in a new tab. Model detail facts, resource profile, artifacts, and architecture now share the redesigned panel system without legacy full-width sections.
- Cloudflare production version: `e91a536b-c318-432d-98dc-8484b52e19be` (deployed 2026-08-30).
- 2026-08-30: Model detail pages now use the selected three-panel tool layout: identity and published facts on the left, configuration with compact architecture key/value rows in the center, and the memory result on the right. The legacy lower-page architecture tile grid was removed, and short desktop viewports keep each panel independently scrollable.
- Cloudflare production version: `abf5f10c-b797-4971-a400-b597209fbca4` (deployed 2026-08-30).
- 2026-08-30: The model-detail configuration column now removes spacer-driven gaps and uses compact desktop controls so the full default Qwen3.8-27B configuration and architecture fit without scrolling at 1280x800. Detail-page VRAM choices now include 8, 12, 36, 96, 128, 192, 256, 384, and 512 GiB alongside the existing presets.
- Cloudflare production version: `f70d2b73-1661-4c3b-a83f-a33b082c47d8` (deployed 2026-08-30).
- 2026-08-30: Model-detail configuration spacing was relaxed to a middle-density rhythm after visual review: controls, section gaps, and architecture rows use more vertical space while the default Qwen3.8-27B view still fits without center-column scrolling at 1280x800.
- Cloudflare production version: `de0a98ce-49b3-4047-8dce-5fe0d93fc845` (deployed 2026-08-30).
- 2026-08-30: Community quantization source tabs and artifact buttons now use the redesigned graphite, steel, cool-white, and cobalt palette for idle, hover, selected, and size-label states; the legacy olive button colors were removed.
- Cloudflare production version: `7e7535b5-bc9f-4cc8-bfa4-f994fd7d03f9` (deployed 2026-08-30).
- 2026-08-30: Quantization source changes now animate the Estimated grid and community artifact tiers with a short staggered reveal. Memory-bar used, remaining, weight, KV, runtime, warning, and offload visuals transition smoothly when quantization or capacity changes, while `prefers-reduced-motion` disables all motion.
- Cloudflare production version: `3ee16a8b-47ce-496e-ba40-7c2166ef4749` (deployed 2026-08-30).
- 2026-08-30: Lower-bound model detail estimates now show the same device-fit status as ordinary estimates while retaining the lower-bound warning. The homepage selected-model result now includes the animated memory bar directly below total GiB without the detailed breakdown rows.
- Cloudflare production version: `fd5491ea-0fe7-4f32-9f35-a4fdb6e9f567` (deployed 2026-08-30).
- 2026-08-30: Short desktop and narrow mobile homepage layouts now compact only the calculator's vertical spacing so the animated memory bar remains visible directly below the total GiB without scrolling the sticky result column.
- Cloudflare production version: `eee51d69-eed7-48e8-9705-6dbbd89a11da` (deployed 2026-08-30).
- 2026-08-30: The homepage calculator now stretches to the exact height of the adjacent Model Index on desktop. Compact control and result spacing keeps the memory bar, configuration preset, Copy Link action, and estimate note visible without an inner scroll area at 1024–1505px desktop widths.
- Cloudflare production version: `6d8d533b-fa70-4f5e-8b9a-19ab6f294f79` (deployed 2026-08-30).
- 2026-08-30: Homepage calculator spacing was relaxed without breaking exact Model Index alignment. The shorter estimate disclaimer now sits at the bottom of the result panel with preserved padding, while all controls, the memory bar, configuration, and Copy Link remain visible without internal scrolling.
- Cloudflare production version: `a1d8b665-1115-4f4a-be20-fc154344c2e2` (deployed 2026-08-30).
- 2026-08-30: Homepage and model-detail calculators now share one VRAM capacity list. The homepage calculator and VRAM fit strip include workstation and multi-GPU capacities through 512 GiB, while the 32 GiB default remains unchanged.
- Cloudflare production version: `f92be8ce-1399-4318-b912-230a7ac1aa5b` (deployed 2026-08-30).
- 2026-08-30: The obsolete lime bracketed-S favicon was replaced with the selected cobalt VRAM-frame mark. Browser-tab assets now include dedicated 16px and 32px PNGs plus a 180px Apple touch icon, and the old SVG is no longer referenced by the page.
- Cloudflare production version: `3d4e767d-bdaa-4402-842b-f687ac5b4cfa` (deployed 2026-08-30).
- 2026-08-31: Six-phase planning preview deployed only to `https://testnet.sizeof.ai` as the isolated `sizeof-ai-testnet` Worker. It includes evidence-aware fit planning, local hardware profiles, 2–4 model comparison, exports/share/indexing, conservative engine serving scenarios, and the testnet API/CLI/Action/MCP ecosystem. Public API, badge/embed, robots/sitemap, desktop 1280×800, mobile 390×844, CLI, and MCP checks passed; production remained on its existing Worker version and API response.
- Cloudflare testnet version: `6ce49d13-e0c7-4502-a3e7-c40fd15cd23d` (deployed 2026-08-31).
- 2026-09-01: Testnet comparison UX now uses compact hover labels on homepage compare icons, accepts curated choices plus Hugging Face or sizeof.ai model URLs, restores top navigation, provides per-model quantization, context, and VRAM bars, removes card-order arrows, and uses a valid Qwen/Ornith recommendation. Muse-Glimmer-30B now retains revision-checked hybrid-attention facts through a versioned cache fallback and exposes a runtime-specific lower bound. Desktop 1280×800, mobile 390×844, public API, and production-isolation checks passed.
- Cloudflare testnet version: `e5fe9a24-dd40-4c95-b3c3-04739e917c66` (deployed 2026-09-01).
- 2026-09-03: Testnet Hugging Face lookups can rotate across multiple API keys. The four enterprise keys remain disabled behind `HF_ENTERPRISE_KEYS_ENABLED=false` and were not uploaded or called. Existing production `HF_TOKEN` was not changed. Desktop/API checks passed on testnet; production Worker version and homepage/API hashes were unchanged.
- Cloudflare testnet version: `8bc80fc9-2d61-4b01-ac0c-4186cbf3ee0a` (deployed 2026-09-03).
- 2026-09-03: Finance approved the four enterprise Hugging Face keys. They are stored only on `sizeof-ai-testnet`, `HF_ENTERPRISE_KEYS_ENABLED=true`, and live testnet search plus uncached model lookups succeeded. Direct key checks confirmed four distinct valid accounts. Production still uses only the original `HF_TOKEN` and was not deployed.
- Cloudflare testnet version: `8d5a89e9-f897-4ede-ad9b-94541dbdc964` (deployed 2026-09-03).
- 2026-09-03: Homepage Hugging Face search updates as you type. One-character queries are allowed, previous name/link result pages are cached in the browser session, and architecture/spec details still load from the existing model API. A full Hub name dump is not stored locally because the Hub has 2M+ models. Desktop typeahead on testnet and production isolation checks passed.
- Cloudflare testnet version: `ea6ce05b-47b3-4aa4-8ad5-64b8fca371ad` (deployed 2026-09-03).
- 2026-09-03: Testnet search races Osaka and San Jose name indexes and uses the first successful response, with Hugging Face as fallback. The public site stays on Cloudflare. Live testnet queries returned the Osaka index; San Jose is indexing in parallel. Production was unchanged.
- Cloudflare testnet version: `67f8a69f-635b-491d-b147-7447f97ff73e` (deployed 2026-09-03).
- 2026-09-05: Osaka and San Jose each store about 3.04 million public model names on disk (~875 MB). Search was slow because every query scanned the full list (3–5 s locally, which exceeded the Worker wait and fell back to Hugging Face). Prefix indexes now answer in milliseconds; testnet `Qwen`/`Q` queries return the Osaka index.
- 2026-09-05: Search edge-case tests cover one-character ranking, owner/name exactness, filters, pagination, empty indexes, token pooling, and Worker race/fallback. Full `owner/name` queries now match through the owner index as well as the name index. Osaka and San Jose search APIs were rebuilt; Cloudflare testnet Worker was not redeployed. Production homepage hash remained `c6900a49382143aede43fcdf74203f15ad073211232d0286afc1dbddb1d7ddeb`.
- 2026-09-05: Short prefixes no longer promote exact two- or three-character names over popular matches, and `owner/name` queries use the author list directly. Index refreshes now update top downloads, then ingest newly created Hugging Face models instead of stopping after the first 5,000 popular rows. Live testnet `Qw`/`Qwen/Qwen3` queries return Osaka in about 1 ms locally; Osaka ingested 1,166 new names on the first created-at pass.
- Cloudflare testnet version: `c42a50e5-4f44-4c60-a833-46ef6116a07f` (deployed 2026-09-05).
- 2026-09-05: Index backfill now walks Hugging Face downloads, createdAt, and lastModified lists to the end once, then keeps all later models by created time regardless of popularity. Osaka and San Jose indexers were rebuilt to start that backfill.
- 2026-09-08: Search-list reconciliation replaces independent crawlers with Osaka as the sole publisher and San Jose as a verified snapshot replica. Both APIs serve completed generations; `/health` exposes `generation`. Replica checks every minute and retains its previous data on errors. Publication, transfer, and memory reload cause a short convergence window, not simultaneous switching. Snapshot routes require the existing search bearer token. Use `services/search-index/compose.primary.yml` with profile `primary` on Osaka and `compose.replica.yml` with profile `replica` on San Jose; do not restart the old San Jose indexer. Current source is `https://ccsearch.0ruka.dev/__sizeof_index`; production Worker and testnet Worker code are unchanged.
- Network/page failures now retry with bounded backoff, then retry the crawl after five minutes; repeated cursors never count as completed backfills. Only successful crawls update the success timestamp or publish. The existing five-known-pages discovery cutoff is still heuristic: two matching replicas do not prove full live-Hub completeness or automatic removal of every deleted/private/renamed model. Pre-reconciliation database backups are retained on both VPS hosts under `/data/before-reconciliation-20260908.sqlite`.
- Verification covers 392 website tests, 52 search-index/snapshot tests, build/typecheck, authenticated replica downloads, unauthenticated snapshot rejection, and real primary-to-replica refreshes. Search tests use fresh Response objects per fetch and wait for asynchronous URL serialization to avoid false failures.

## Current review release (2026-09-08)

- Testnet Worker `9d76eb15-ff4b-43cf-a8d7-e60420b4599a` contains the comprehensive correctness/error-visibility review. Production is unchanged. Full findings and remaining boundaries are in `REVIEW.md`.
- Model KV namespace v4 rejects earlier partial-artifact results. Upstream bodies/deadlines/redirects are bounded; cross-origin artifact redirects strip credentials. Incomplete listings/shards and imatrix calibration data cannot produce full-model weight estimates. Configured index outages return explicit 503 rather than HF fallback; invalid requests fail before network/cache access.
- Interactive stale metadata is visibly labeled, no-store, and permitted only for transient upstream failures. Public estimate/badge/embed reject stale results. Invalid calculations are not relabeled as missing metadata. Runtime-specific models show lower bounds with no safe-fit claim; copied/saved/exported actions report actual failures.
- Osaka and San Jose run reviewed service code: one shared ranking order, incremental SQLite row loading, explicit reload/sync health, validated cursors and continuation links. Verified both served generation `fa0beb204b96a19a7fff5578d671ec93f2e39151375a7fbdfef87021dd9cb27f`, 3,054,836 models at review time. Existing old-model completeness limitations remain.
- Verification: 462 JS/TS tests and 61 Python tests, Node 24.10.0 build/typecheck, local Worker smoke, desktop/mobile browser search/detail/comparison and simulated failure feedback, live public API/CLI, and unchanged production homepage hash. Browser artifacts remain ignored under `output/playwright/`.

## Current platform release (2026-09-08)

- Testnet version `e155c3a2-5c4b-48cb-9fa1-824f479a6bda` adds `/start`, `/deploy`, `/hardware`, `/library`, `/docs` and shared navigation. Production remains unchanged. New workspaces are lazy-loaded; model-detail pages can seed a deployment or save a model.
- Deployment workbench generates reviewed local-only llama.cpp/MLX/vLLM templates with platform checks, validation, startup checklist, API probes, sharing and Markdown export. It does not execute commands or verify arbitrary runtime/model compatibility. Hardware worksheets cover dedicated/unified/multi-device reserves, storage/download time and user-priced electricity/API cost comparisons, not speed predictions.
- Model library is browser-local, capped at 200 models and 4 MB backups; notes/tags, comparison selection, export/merge, undo and corrupted-storage recovery are included. Never store credentials there. Imports merge against current stored data and preserve existing notes.
- Independent `sizeof-ai-docs` Worker version `e936a57a-3e3b-48d5-8ce1-e12e2255b142` serves `https://docs.sizeof.ai` using `wrangler.docs.jsonc`, with no HF credentials or model KV binding. Sixteen reviewed guides live in `src/docs/content.ts`; the same registry drives searchable UI, HTML without JavaScript, `.md` articles, sitemap and llms.txt. Mobile guide navigation collapses by default.
- Static resource exclusions are enabled only for testnet/docs (`run_worker_first` negative asset rules), preserving main production config. Platform/docs deployment commands are distinct; do not deploy production without explicit permission.
- Verified 552 JS/TS tests + 61 Python tests, Node 24 build/typecheck and both deployment dry-runs. Live checks include docs HTML/Markdown/404, search, deployment templates, model prefill, library reload, desktop/mobile layouts and unchanged production homepage hash. Runtime inference for generated runbooks is not tested on every target platform.

## Current workflow release (2026-09-08)

- Testnet version `70a30a91-0936-43de-8ac1-4a986e5c39ac`; docs version `e03158d1-bcec-4b48-a86a-2e6cb7d578c9`. Production untouched; existing deployment/domain boundaries remain.
- `/deploy` now has user-triggered public single-file GGUF selection using the existing metadata API. It validates identity, full-model classification, actual publisher/path/revision/size, bounds responses and rejects stale data. Split GGUF variants are explained and omitted; no weights are downloaded. Selecting a file updates the actual repository and filename, with observed revision disclosed separately from unpinned commands.
- `/runs` adds browser-local deployment records (100 entries, 2 MB backups): immutable configuration snapshots, observed artifact facts, user-entered environment/version/outcome/notes. Merge/import preserves existing content, recovery is explicit, and reopened commands are regenerated rather than claimed to be version-pinned. Changes to settings or observed revision reset unsaved record form state.
- `/troubleshoot` adds 6 stages/12 symptom paths, evidence checks and safe next actions without inference calls or command execution. Notes are page-memory only and never appear in share links or exported checklists. New routes are lazy-loaded and linked in platform navigation.
- Docs figures in `src/docs/figures.ts` render on both the client and documentation HTML/Markdown. (Superseded by the testnet2 redesign: the AI-generated `local-workstation.png` was removed; see below.) Prompt/provenance: `src/docs/IMAGE-SOURCES.md`.
- Verified 644 JS/TS tests plus 61 Python tests, Node 24 build/typecheck, local Worker smoke, live artifact selection to saved record, diagnostics, desktop/mobile visuals, figure assets/Markdown, matching deployed asset builds, and unchanged production homepage hash. No model inference, driver installation or claimed hardware benchmark was performed.

## Current reproducibility release (2026-09-08)

- Testnet Worker `4f9dcee9-e095-4528-8b56-fdf87bad07a1`; docs Worker `cc7f8c8d-c529-4092-bf87-eb662db300c2`. Production unchanged.
- `/benchmarks` adds a lazy, browser-local manual measurement notebook (200 rows/2 MB): real prompt counts, matching decode counts/times, TTFT/total/peak memory, failures, import/export/recovery and same-recorded-condition medians. Unknown version/prompt fields isolate samples; failed attempts never yield success metrics. Canonical `loadState` accepts legacy cold/warm `temperature` imports. This is not an inference runner or verified benchmark service.
- `/deploy` accepts a full immutable model revision; picker selection fills it automatically. Pinned mode emits an official HF CLI download step and local-path-only launch for llama.cpp/MLX/vLLM. Full-repo downloads can be large; pinned GGUF supports single files only. Runtime/driver/dependency versions remain unpinned and local contents must not be modified.
- Pinned plan links use v2 and require a revision; v1 retains unpinned compatibility and rejects revision fields. Run backups now write v2 and read legacy unpinned v1, preserving requested/observed revisions distinctly and rejecting mismatches. Old clients fail closed instead of dropping pinning.
- `/runs` compares two selected snapshots, separates metadata from meaningful changes, warns that outcome changes do not imply performance gains, and links settings into measurements. Exports remain private user-initiated files. Docs include a 17th guide, `reproducible-deployments`.
- Verified 715 JS/TS + 61 Python tests, Node 24 build/typecheck, isolated shell-command harness using dummy local downloader/server fixtures (no network/inference), live picker-to-pin-to-record/reopen/diff/measurement prefill, synthetic measurement import statistics, desktop/mobile layouts, docs HTML/Markdown and unchanged production homepage hash. No real model weights were downloaded or inference benchmarks claimed.

## Current evidence release (2026-09-08)

- Testnet Worker `0b011b8a-384f-4b1c-af63-d585d8b9d314`; docs Worker `e2d05767-87bd-4fa6-8484-22c42d779c76`. This release supersedes earlier single-file/cache/backup limitations above. Production is unchanged.
- `/status` and `/api/status` expose allowlisted JP/US health, freshness, counts, generation alignment and backfill evidence with bounded checks. Both local databases served 3,055,452 names at verification; the San Jose public ingress remains unreliable from Cloudflare and is correctly shown as unreachable/unknown. No ingress migration was performed. Initial backfill completion does not prove complete Hub coverage; historical completion timestamps remain null. JP publisher and both APIs run the new health fields.
- `/compatibility` separates OS/backend/format/family evidence with primary sources, reviewed dates and explicit unknown states; it never guarantees arbitrary model compatibility. `/context` validates integer token allocations for seven categories, computes remaining/overflow and supports share/export without tokenizing user text.
- `/benchmarks` imports local detailed vLLM or generation-only llama-bench JSON through preview and explicit confirmation. Limits remain 2 MB/200 rows; llama requires explicit zero prompt/depth and raw samples; vLLM requires coherent per-request arrays. Aggregate-only/mixed results are rejected, unavailable metrics remain unknown, and response/error content is not retained.
- `/deploy` now accepts complete verified GGUF shard manifests and pins all filenames to one revision before opening the first shard. v3 plan links require a revision and complete list (64 files, 6,000-character manifest, 8,192-character URL limits); older links reject shard fields. Run backups write v3 and read v1/v2. Artifact records preserve actual file sizes and reject mismatched lists/totals. Model KV namespace is v5 so pre-manifest cached responses cannot bypass these facts.
- `/model-changes` and `/api/model-changes` verify current public visibility before comparing immutable revisions, complete sibling manifests, selected config facts and license declarations. Upstream JSON is bounded to 1 MB and listings to 1,000 files; incomplete/invalid results fail explicitly. Missing blob evidence stays unknown. Full config values are compared before display truncation; license declarations are not a legal-text diff. Saved runs link to this checker.
- Docs remain 17 guides with tool links and updated shard/import instructions. Verified 868 JS/TS tests plus 61 Python tests, Node 24 build/typecheck, local Worker smoke and live desktop/mobile flows: status, compatibility, context overflow, real two-shard command generation, revision LICENSE addition and synthetic import confirmation. Both public sites serve the same final asset build. Production homepage hash remains `c6900a49382143aede43fcdf74203f15ad073211232d0286afc1dbddb1d7ddeb`. No weights were downloaded and no real inference or hardware benchmark was performed.

## Current San Jose ingress repair (2026-09-08)

- Testnet Worker `4626f99f-9b24-49ab-a3d5-131319e1e295` uses `https://sizeof-search-us.0ruka.dev` for the US search source. Production and docs were not deployed. This supersedes the public-US-route warning in the evidence release above.
- Root diagnosis: the configured Tailscale Funnel public IPs timed out before TCP connection from JP/US and the Worker failed its health check, while MagicDNS/private requests and localhost were healthy. Public-relay failure is isolated from database health; its provider/network-level cause remains unproven. DERP wildcard port 443 also produces Tailscale listener warnings and was left untouched.
- Activated the previously disconnected dedicated `sizeof-search-us` tunnel (`a6b59d6b-b12a-4130-811e-0c3435a957b6`) on A1-US with `cloudflared-sizeof-search.service`; checked-in config/service templates live in `services/search-index/`. Credentials are root-only under `/etc/cloudflared`, not in the repository; only loopback API and metrics ports are used. Existing Tailscale and unrelated tunnels were not restarted. The new DNS record points only to this US tunnel.
- Verified 868 JS/TS tests and build/typecheck, systemd/ingress validation, local Worker smoke, four active SJC tunnel connections with zero origin proxy errors, eight consecutive live status checks with both regions healthy/aligned (3,055,452 names), five authenticated direct US searches, and five public testnet searches from A1-US returning `X-Sizeof-Search-Source: us` (148–410 ms in this sample). Unauthenticated search/snapshot requests return 401. Browser status shows both lists ready. Production homepage hash is unchanged. These checks establish current recovery, not a permanent uptime guarantee.

## Multilingual testnet preview (2026-09-14)

- Testnet supports English, Simplified/Traditional Chinese, Japanese, Spanish, Russian, German, French, Portuguese, Korean, Arabic (RTL), Hindi, and Indonesian across UI, documentation, errors, accessibility labels, human-readable exports, and documentation diagrams. Model identities, technical units, executable commands, user observations, and JSON/CSV backup schemas stay unchanged.
- The footer selection is retained in `lang` URL parameters, browser-local storage, and a shared `sizeof-language` cookie. Language parameters are separated from strict calculator/runbook schemas. Locale packs load on demand; failed switches preserve the previous language and configuration.
- Documentation links from testnet remain under `https://testnet.sizeof.ai/docs`, including localized server-rendered HTML and `.md` articles. The existing `docs.sizeof.ai` and production Workers are not deployed by this stream.
- English source copy is canonical. `scripts/i18n-jsx.cjs` compiles each complete React message, including rich inline elements, into one explicit key with opaque placeholders rather than translated fragments. `src/i18n/messages.json` and twelve locale catalogs contain 2,814 matching messages; `npm run i18n:extract` and `npm run i18n:generate` maintain them. Build regenerates localized SVG assets. New public copy requires matching catalog entries before release; see `src/i18n/README.md` for provenance and checks.
- Locale catalogs contain explicit complete-message translations. The former reviewed-overlay and character/glossary substitution path has been removed, and runtime lookup never synthesizes prose from character replacements. Dynamic errors with values use complete-message templates before inserting opaque values. Identifiers, technical units, executable commands, and user data remain unchanged.
- Testnet Worker version `8f5be36e-8eda-4bc2-8d32-328680ac9348` completes the full-message migration across the application, all 17 guides, generated documentation surfaces, accessibility copy, exports, and runtime feedback. Verified all 2,814 messages in 13 languages, 913 JS/TS tests, build/typecheck, testnet deployment dry-run, every Traditional Chinese application route and guide, all twelve non-English guide locales, Arabic RTL, and language persistence across navigation. `64L / 4 KVH`, `256K`, parameter counts, model identifiers, and capacity values remain exact. Production remains on `3d4e767d-bdaa-4402-842b-f687ac5b4cfa`; the standalone docs Worker was not deployed. Cloudflare analytics beacon requests were blocked in the QA browser; application resources and workflows passed.

## Testnet2 redesign preview (2026-09-27)

- The whole frontend was redesigned as a "measuring instrument / engineering datasheet": paper, ink and tape-measure yellow, light by default with `prefers-color-scheme` dark tokens. Type: Martian Mono (numbers, identifiers, `sizeof(ai)` wordmark), Schibsted Grotesk (UI), Newsreader (docs prose). Memory composition is encoded by pattern (solid weights, hatched KV cache, dotted runtime) rather than colour alone.
- Shared tokens and components live in `src/styles.css`; page CSS files use tokens only. `src/platform/PlatformNav.tsx` is the single masthead (primary links plus an "All tools" index built from `src/platform/tools.ts`); `src/i18n/LanguageFooter.tsx` is the single site footer. `src/components/MemoryGauge.tsx` is the shared capacity bar with a ruler scale.
- Home: `sizeof( … )` hero search, calculator bench, and the curated index drawn as one ruler against the selected capacity (largest verified fit called out). Detail: datasheet header, configuration column, sticky readout with fit planner, evidence and serving scenario. All platform tools and the docs follow the same system; docs figures are hand-authored SVGs (`memory-budget.svg`, restyled `memory-pools.svg`) localized by `scripts/localize-diagrams.mjs`.
- Cloudflare testnet2 version: `b9c0bc1b-a24a-43a6-a3e7-285179dce21a` (deployed 2026-09-27). Translation corrections passed the full 933-test suite and Node 24 build/typecheck. A subsequent hardware-field localization fix passed all 21 affected tests, including one new regression test, and a fresh build. Local Worker and live mobile checks cover corrected Indonesian capacity, Chinese payback, French weighted-price guidance, Hindi storage, Russian MoE documentation and Portuguese compatibility evidence. Earlier unchanged desktop, RTL and language-persistence evidence remains applicable. Production, original testnet and standalone docs homepage hashes remain unchanged.
- Cloudflare testnet2 version: `11597773-230f-4437-88cc-99284e648f8a` (deployed 2026-09-27). Post-retranslation check: Simplified Chinese had left the rendered fragments `capacity`, `verified` and `derived` in English, and Hindi rendered the `ON` connector in fit pills as a power-switch word. Both were fixed; coverage now asserts that single-word fragments rendered through `translate()` differ from English. Most other untranslated lowercase catalog keys are class names, option values or HTTP header names that are never passed to `translate()`. Full suite and build passed; live locale packs match the local build and the production homepage hash is unchanged.
- Cloudflare testnet2 version: `dba03f32-3036-4af0-b0fa-d724b52b1302` (deployed 2026-09-28). Includes the merged PR #4 glossary retranslation plus the earlier zh-CN fragment fix (the Hindi `ON` connector key no longer exists after the complete-message refactor). 941 tests passed; live zh-TW `未驗證能否放下`, es `Su VRAM` and zh-CN homepage checked; production homepage hash unchanged.
- Hosted only at `https://testnet2.sizeof.ai` (the earlier `testnet2.0ruka.dev` custom domain was removed) by the `sizeof-ai-testnet2` Worker (`wrangler.jsonc` env `testnet2`, `npm run deploy:testnet2`). It holds no Hugging Face or search secrets and no KV binding: `/api/*`, `/badge/*` and `/embed/*` go through the `UPSTREAM_API` service binding to `sizeof-ai-testnet`; `PUBLIC_ORIGIN` sets canonical, robots, sitemap and docs links. Production, `testnet.sizeof.ai` and `docs.sizeof.ai` were not redeployed by this stream.
- Localization: all 2,765 messages in each of twelve non-English catalogs have completed full-message AI retranslation from the canonical English source, preserving the completed Claude work and finishing remaining chunks with GPT-6 Sol. Localized documentation SVGs are regenerated from these catalogs. Brands, model identifiers, commands, units and opaque placeholders remain protected; coverage tests explicitly preserve HTTP, MIME, CSP and cookie literals instead of requiring their translation. The footer navigation accessibility label now uses an existing translated key. This is not an independent native-speaker review of every message.
- A subsequent full-catalog GPT-6 Sol audit produced 62 accepted corrections, all applied as explicit complete-message values. Coverage also protects the `Vary` header name. Hardware field labels and hints explicitly translate their authored catalog keys so corrected pricing guidance reaches the UI; input values remain opaque. These corrections do not establish that every translation is flawless.

## Production promotion of the testnet2 redesign (2026-09-29)

- The `claude/testnet2-redesign` build (same assets as testnet2, `index-DLSHdbzI.js`) is now production on `https://sizeof.ai` and `https://www.sizeof.ai` via the existing `sizeof-ai` Worker, which keeps its own `HF_TOKEN` and production `MODEL_CACHE` KV. It does not proxy through testnet.
- Production now sets `PUBLIC_ORIGIN=https://sizeof.ai` and the JP/US search-index URLs, and holds the `SIZEOF_SEARCH_TOKEN` secret. Enterprise Hugging Face keys stay off in production. `/docs` is now rendered by the Worker on every platform deployment, not only testnet.
- Verified 941 tests, build, dry-run and live 200s for home, www, model detail, model/search/estimate/status APIs, docs HTML/llms.txt, `/start` and robots; search answered from the US index. Browser checks covered the homepage, zh-TW docs and a model detail page.
- Cloudflare production version: `dc6a6300-ecc4-457d-8022-612665f4f438` (deployed 2026-09-29). Previous version for rollback: `3d4e767d-bdaa-4402-842b-f687ac5b4cfa`. New production homepage hash: `3c0920a1f8ddca4459a40f0aac5bdbbae1adee0b114e9c014584a9ddc6c8915f`; earlier notes citing the old hash as "unchanged production" are historical.

## Production enterprise keys and URL cutover (2026-09-29)

- Enterprise Hugging Face keys are approved for production: `HF_TOKEN_ENTERPRISE_1`–`4` are production secrets and `HF_ENTERPRISE_KEYS_ENABLED=true` is set in the top-level `wrangler.jsonc` vars, alongside the original `HF_TOKEN`. This supersedes the earlier testnet-only restriction.
- Public defaults now point to `https://sizeof.ai`: CLI, MCP server, GitHub Action, README examples, docs API guide, the no-JavaScript `docs.sizeof.ai` workspace links, docs-host navigation and the estimate API detail URL fallback. `localizeHref` rewrites `docs.sizeof.ai` links to `/docs` on any platform host (production, www, testnet, testnet2). Three API-guide messages were rewritten in all 13 catalogs.
- Verified 942 tests, build, six uncached production model lookups (including a gated model), US-index search, CLI default, docs.sizeof.ai links and the updated zh-TW API guide.
- Cloudflare production version: `a0ed7d67-b817-4806-a5e5-3c10263229cc`; docs Worker version: `7e704ef9-ba19-4f77-9fa1-81181c1025b9` (deployed 2026-09-29).

## Dependency update release (2026-09-29)

- Merged Dependabot PRs #8–#13 into `claude/testnet2-redesign`: actions/checkout and setup-node v7, React 19.3 and the minor/patch group, Vitest 5, jsdom 30 and Babel 8. The Node baseline is now 24.15.0 (`.nvmrc`, `engines`) because jsdom 30 requires `^24.15.0`; use `nvm use` before `npm ci`.
- Babel 8 adaptations: `vite.config.ts` passes the Babel source map to Vite as JSON, and `@babel/parser`/`@babel/traverse` are declared directly because `scripts/i18n-usage.mjs` imports them (mixing parser 7 with traverse 8 changed `usage-notes.json`).
- Verified with Node 24.15.0: clean `npm ci`, typecheck, 941 tests, build, dry-run, local Worker smoke, branch CI and live production routes, with the live asset build matching the local build.
- Cloudflare production version: `2b199f5d-3b22-42ed-987f-011c11745bc1` (deployed 2026-09-29).

## Commands

- `npm run dev`: local Vite development server
- `npm test`: unit and component tests
- `npm run test:search-index`: VPS model-name index unit tests
- `npm run build`: production build
- `npm run deploy`: deploy the Worker and static assets
- `npm run deploy:testnet`: deploy the isolated `sizeof-ai-testnet` Worker to `testnet.sizeof.ai`
- `npm run deploy:testnet2`: deploy the redesigned frontend preview Worker `sizeof-ai-testnet2` to `testnet2.sizeof.ai`
- `npm run deploy:docs`: build and deploy the isolated documentation Worker to `docs.sizeof.ai`
- `npm run cf:check:docs`: documentation deployment dry-run
- `npx wrangler dev --port 8790`: run the complete Worker, API, and static site locally when 8787 is occupied by Executor

## Working Agreements

- Keep README.md in English.
- Treat VRAM values as estimates and expose assumptions and formulas.
- Cite primary model sources in catalog data.
- Never commit Cloudflare credentials or local Wrangler state.
- After every website feature or fix, deploy the current changes to Cloudflare production and verify the public domains and visible production page; a commit or push alone is not completion. Record the deployed Cloudflare version in this file.
- Validate on `testnet.sizeof.ai`/`testnet2.sizeof.ai` first; production deployment is approved as part of delivery.
- Hugging Face requests rotate across the active API key pool. Enterprise keys (`HF_ENTERPRISE_KEYS_ENABLED=true` plus `HF_TOKEN_ENTERPRISE_1` through `HF_TOKEN_ENTERPRISE_4`) are enabled on testnet and, since 2026-09-29, production.
- Run tests, build, and a real local smoke test before declaring completion.

## Private Swift chat (2026-10-18)

- Owner-only standalone chat is live at `https://sizeof.ai/chat/` and
  `https://www.sizeof.ai/chat/`. Cloudflare Access gates the page and API;
  `worker/swift-chat.ts` independently verifies the RS256 assertion, audience,
  issuer, owner and lifetime before serving assets or forwarding requests.
  Keep encoded asset aliases behind the same check and private responses uncached.
- `public/chat/index.html` is generated from the original Swift notebook UI by
  `/Users/jamie/Google Colab/swift-flash-next/web/export.py`. Preserve its English
  copy, bundled libraries, original palette and opaque/network-denying preview
  sandboxes. This private app is outside the public calculator's i18n catalogs.
- Browser routes: `GET /chat/api/instance`, `POST /chat/api/instance/start`,
  `POST /chat/api/instance/shutdown`, and `POST /chat/api/rpc`. POST requires a
  same-origin JSON request. Do not add arbitrary Python/command execution.
- `SwiftChatBridge` uses a hibernatable Durable Object and an authenticated
  outbound controller WebSocket at `/_swift/controller`; `SWIFT_CONTROLLER_TOKEN`
  is an environment-specific secret. Keep Google OAuth and notebook credentials
  outside Cloudflare. No conversations or commands are persisted by the bridge.
- The official Colab CLI controller runs on A1-JP as the boot-enabled systemd
  service `swift-flash-controller.service` under `ubuntu`, with source/notebook/
  venv in `/opt/swift-flash-next` and external 0600 config at
  `/home/ubuntu/.config/swift-colab/controller.json`. Google OAuth was authorized
  independently on A1-JP. The Mac LaunchAgent is disabled/unloaded, with its
  config/plist retained for rollback; never run both production controllers.
  Mac power and home connectivity are no longer dependencies. The controller
  manages G4 session `swift-flash-next-web` or `deepseek-v41-flash-web`, with
  one serving allocation at a time. Offline means allocation unknown,
  not stopped; reconnect retains the kernel. Shutdown verifies saves/Drive flush
  and actual assignment disappearance. Operation and notebook details are in
  the Swift project's `docs/REMOTE.md`.
- A1-JP handoff passed production G4 start, restored history, real chat, service
  restart/reconnect to the same kernel, and safe shutdown with zero assignments
  while the Mac relay was off. This host-only migration did not change Worker
  code/assets or require redeployment.
- 2026-10-18: Added dark mode toggle and custom system prompt controls to `/chat/`.
  Dark mode uses neutral dark/gray palette (#0d0f12, #14161a, #22252c) with progressive width and height adaptations (100dvh, flexible breakpoints <=768px drawer and <=760px/600px height compacting).
  System prompt field supports per-chat settings, default fallback, and reset.
  Standalone UI export regenerated and verified via JSDOM.
- Pre-start browsing reads the last saved Drive manifest through the controller's
  read-only `history` RPC, without allocating Colab or storing conversations in
  localStorage. Runtime status contains metadata plus active messages only;
  replies over 8 MiB fail explicitly without disconnecting the controller.
- System Prompt drafts are per-chat and survive polling; model preferences remain
  pending until applied. Offline New/select is synchronized before a queued send.
  Send starts Colab with the chosen model settings and dispatches once the model
  and target chat are ready; its stop button cancels the queue. Failed/ambiguous
  sends retain drafts and are never replayed automatically. Reconnect keeps the
  existing runtime's settings, applying a queued differing selection by reload.
  Operation errors remain visible across status polls until dismissed or retried.
- The notebook keeps a 600px host while standalone uses the viewport. Expanded
  model settings scroll independently so the composer remains reachable on short
  mobile screens. Runtime/controller contract is v11.
- Production version: `89abb74c-ef29-4335-ba3a-f08993d77783`; testnet version:
  `b39cf966-afc0-43e4-a759-364f5403389e`. Review repair passed 62 Python tests,
  15 UI state regressions, 10 Worker tests, Node 24 typecheck/build, local Worker
  smoke and desktop/390x600/320px browser checks. Live testnet confirmed stopped
  Drive history, 32K/CUDA/MTP-off startup, real replies, retained context errors,
  relay restart on the same assignment/kernel, synchronized New chat plus exactly
  one queued send, and verified save/flush/shutdown with zero assignments.
  Production owner page loads Drive history while stopped; public API/home and
  unauthenticated isolation passed. Both original private notebook IDs were
  updated in place and read back with metadata, cell IDs and sharing retained.

## Private Swift inference API (2026-10-18)

- Production base URL is `https://sizeof.ai/v1`, models `swift-flash-next`
  (legacy default) and `deepseek-v4.1-flash`.
  `worker/swift-api.ts` handles Responses, Chat Completions and Anthropic
  Messages, plus both native token counters. `GET /v1/models` and `/v1/status`
  do not allocate Colab. Routes require the separate `SWIFT_API_KEY` secret,
  using Bearer authorization or `x-api-key`; browser Access credentials do not
  authorize the API. API data is never persisted by the Worker or web history.
- `SwiftApiRelay` keeps only bounded in-flight state and native SSE streams.
  Startup/download/loading progress uses SSE comments, not model text; standard
  clients may ignore those comments. Disconnect/cancel never replays inference.
  Busy requests fail explicitly; tool execution stays in the calling client.
- The A1-JP controller and UI-free notebook now use remote API version 2.
  API-created runtimes safely release after 300 idle seconds following request
  completion, never during initialization or generation. Manual web starts keep
  manual shutdown. Save/flush failures retain the VM; lease ownership survives
  controller restart. The Mac production relay remains disabled.
- The A1-JP controller recognizes exact `PERMA-ON`/`PERMA-OFF` substrings in the
  latest user text or current system/developer/instructions. `PERMA-ON` extends
  the current API-owned instance's idle timeout to 1,800 seconds, retained across
  requests/controller restarts until unassignment. `PERMA-OFF` bypasses inference
  busy rejection, cancels active API work and safely saves/flushes/releases the
  instance; it never starts a stopped VM. Old user turns, assistant/tool data and
  token counters do not trigger controls. Both present means OFF wins. Native
  JSON/SSE acknowledgements use zero model tokens; `/v1/status` exposes the
  timeout and pending shutdown. This controller-only change keeps the existing
  Worker version and API notebook; see the Swift project's `docs/API.md`.
  A1-JP release `d7e0624` passed 57 focused tests and live cold generation,
  restart/lease retention, more than five idle minutes without release, and
  cancellation plus verified save/Drive flush/unassignment on OFF. All three
  protocols acknowledged OFF in JSON and SSE without allocating a stopped VM.
  Receipts are in `outputs/perma-controls-20261018/` under the Swift project;
  the service remains enabled and its final assignment inventory is empty.
- Protocol/usage details and per-invocation Codex/Claude launchers live in
  `/Users/jamie/Google Colab/swift-flash-next/docs/API.md` and `API_PROTOCOLS.md`.
  Credentials stay outside Git; the Mac key is in its owner-only
  `~/.config/swift-colab/api-key` file.
- Production version: `e380c1b7-9b75-40df-a4a9-a34e7c491e62`; testnet version:
  `fd540868-3f5a-433c-a22b-951d14d4cfde`. Focused validation passed 16 Worker
  tests, 25 protocol tests, five API lifecycle tests and 17 controller tests;
  Node 24 typecheck/build and local Worker smoke also passed.
- Live testnet acceptance covered cold-start/download status, all three native
  tool-result roundtrips, namespace/custom tools, both token counters, real Codex
  read/write and full Claude Code Read/Write, cancellation, concurrent rejection,
  and actual 300-second idle release with zero assignments. Production passed
  private authorization on both domains, A1-JP cold startup with real generation,
  and full Claude Code Read/Write while the Mac test relay was off. The public
  homepage and authenticated private chat control panel render normally; an
  unauthenticated browser remains behind Access. Receipts are ignored under the
  Swift project's `outputs/v1-acceptance-20261018/`.
  Production then passed the same real 300-second idle release: Drive flush and
  credential cleanup were observed before stopped status, with no server
  assignments remaining and the A1-JP service still connected.
- Cloudflare can temporarily run a previous Durable Object version after Worker
  deployment. Before cold inference, validate the new route using a nonstream
  Responses request with `store: true`: the expected explicit 400 stateless
  rejection must occur without allocation. A legacy relay 504 is not an
  inference result; wait for version propagation and reconnect the controller.

## Swift Chat multi-model serving (2026-10-21)

- The standalone model selector supports `swift-flash-next` and
  `deepseek-v4.1-flash`. Selecting only changes the viewed model/history; Start,
  Send or Switch & load performs a save/flush/verified-release transition before
  allocating the selected G4 notebook. Busy work blocks switching. Drafts,
  System Prompts, hardware settings and sampling controls remain model-specific.
- DeepSeek uses the dedicated owner-only notebook
  https://colab.research.google.com/drive/1387jtEcmL5xUptQO6WF_U_671q6CzXTg and
  the fixed `g4-ultra896` profile, not an experimental engine. Its default
  temperature is 0.6 in either thinking mode; Swift keeps its original recipe.
  DeepSeek hardware controls are fixed at 256K/CPU Engram/MTP off.
- `worker/swift-api.ts` advertises both public IDs and forwards the selected ID
  for all existing protocols. Discovery/status remain allocation-free; unknown
  models fail before forwarding. The original Swift default/client entry points
  and private Access/API-key boundaries remain unchanged.
- Production version: `abfd83f7-d6a4-4e3d-b34e-6be24fc70b1c`; testnet version:
  `e0b75f13-57b8-4304-9f93-27944f81e83a`. Node 24 typecheck/build and 16 affected
  Worker tests passed. The final source/export each passed 21 UI regressions;
  actual export rendering covered desktop and 390px mobile. Live integration
  receipts belong in the source project's ignored `outputs/multimodel-20261021/`.

- Production G4 integration passed DeepSeek Chat SSE, Responses, Messages, both
  token counters and a function/result roundtrip. The shared controller completed
  a save/flush/verified-unassignment switch to original Swift before its real
  reply, then PERMA-OFF ended with zero assignments. DeepSeek history was read
  back after release. Native Safari input/capture was unavailable; live web chat
  used official RPC, while actual export rendering and 21 UI state tests provide
  frontend evidence. The native browser-button send trial remains unverified.

## Qwen Swift Chat catalog (2026-11-15)

- Private API discovery/routing now includes `qwen3.8-27b` (Qwen3.8 27B) and
  `qwen3.8-flash-next` (Qwen3.8 Flash Next), alongside the unchanged Swift default
  and DeepSeek entry. Both Qwen models have fixed 262144-token context and
  hardware profiles; thinking and sampling remain adjustable.
- The generated chat page uses the controller's dynamic model catalog. The
  prepared startup progress, history-during-load, queued shutdown, persistent
  errors, streaming renderer and mobile fixes are included in this release.
- Production Worker version: `b5325669-9d61-41d8-bfaa-907f090aaf53`.
  Node 24.15 typecheck, 71 test files / 957 tests, build and Wrangler dry-run
  passed. Public homepage/model API and authenticated four-model discovery
  returned 200. Runtime acceptance is recorded in the Swift source project's
  ignored `outputs/qwen-models-20261115/`.
- Owner Access remains required. Fresh unauthenticated navigation reaches the
  Access login; live owner-browser interaction is currently limited by an
  unavailable Safari window/extension and Cloudflare login in the fresh browser.
  The actual export passed 27 UI state checks and desktop/390px/320px rendered
  layout checks locally; do not present those as authenticated live UI evidence.

- Final integration passed six streamed tool/result roundtrips, thinking on/off
  web RPC replies for both new models, four native token-counter calls, and exact
  post-release Drive readback of both four-message histories. Original Swift
  started and returned `SWIFT_READY`; safe shutdown completed in 7.16 seconds
  with zero official assignments and the A1-JP controller active/enabled.
- A measured SGLang 0.5.23 Responses-converter failure prompted temporary Worker
  rollback to `abfd83f7-d6a4-4e3d-b34e-6be24fc70b1c`. The adapter now initializes
  its required `qwen3_coder` parser; after direct RPC verification, version
  `b5325669-9d61-41d8-bfaa-907f090aaf53` was restored to 100% and all native API
  surfaces passed. The controller retained the same single VM during repair.

## Attention-profile fix and deferred i18n/RTL review merge (2027-01-02)

- Merged the four deferred September 2026 review branches (`validate-other-locales`,
  `validate-cjk`, `validate-european`, and `validate-site`), regenerated localized
  docs diagrams (`memory-budget.zh-TW.svg`, French SVGs), and preserved the
  `sizeof.ai` production API-guide messages across all 13 locales.
- `deriveAttentionProfile` now ignores `sliding_window` when `use_sliding_window`
  is `false` (e.g. Qwen2/Qwen2.5) and derives global/sliding layer counts from
  `sliding_window_pattern` or `gemma2`/`gemma3` defaults when `layer_types` is
  omitted. Bumped Worker model KV cache to `model-response-v6` (`MODEL_CACHE_VERSION = 6`)
  and client model API query to `?schema=14`.
- Verified with Node 24.15.0: `npm run typecheck`, 71 test files / 959 tests,
  `npm run build` (2,766 messages in 13 languages), and `wrangler deploy --dry-run`.
- Live production verification passed: `https://sizeof.ai/` (new bundle
  `index-BkQVkKai.js`), `https://docs.sizeof.ai/`, `memory-budget.zh-TW.svg`,
  `/api/models/Qwen/Qwen2.5-7B-Instruct?schema=14` (`fullLayers: 28, slidingLayers: 0,
  slidingWindow: null`), plus fresh browser checks on `/?lang=ar` (RTL gauge bounds),
  `/Qwen/Qwen2.5-7B-Instruct`, and `/docs/?lang=zh-TW` with zero first-party errors.
- Cloudflare production version: `eef218c2-ab48-4f40-95d2-f46641e31681`;
  docs Worker version: `06d1d180-a47a-4f0f-a8da-e238611e8110` (deployed 2027-01-02).
