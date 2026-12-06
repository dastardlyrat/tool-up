# dastardlyrat capability catalog

Eleven entries: the account machine interface and ten selected capability records across two reviewed batches. Collection and component entries can overlap; this is not a count of distinct implementations or a complete account inventory. Incoming sources and automated intake remain deferred. Emphasis: flows; other capabilities are welcome.

## Categories

- **tools**: Programs or utilities that perform tasks.
- **skills**: Task guidance packaged for an agent.
- **plugins**: Integration packages exposing capabilities.
- **adapters**: Bridges between interfaces or formats.
- **flows**: Ordered processes connecting activities and capabilities.
- **interfaces**: Entry points and interaction contracts.
- **libraries**: Reusable program components.
- **services**: Capabilities supplied through a service endpoint.
- **templates**: Reusable starting structures.
- **reference_resources**: Material used for orientation or consultation.
- **other**: A source-supported kind outside the current vocabulary; describe it explicitly.

## This Repository Machine Interface

### id

dastardlyrat.this-repository-machine-interface

### name

This Repository Machine Interface

### owner

dastardlyrat

### categories

- interfaces
- reference_resources

### purpose

Orient readers to a standalone repository interface and local request context.

### when_to_use

- When orienting a repository request through this account's machine-interface front door.

### source

- **repository**: dastardlyrat/this-repository-machine-interface
- **revision**: 76e3e4639c591877ba796c6f7b0cafdf32e676c6
- **url**: https://github.com/dastardlyrat/this-repository-machine-interface
- **evidence**: https://github.com/dastardlyrat/this-repository-machine-interface/blob/76e3e4639c591877ba796c6f7b0cafdf32e676c6/README.md ; https://github.com/dastardlyrat/this-repository-machine-interface/blob/76e3e4639c591877ba796c6f7b0cafdf32e676c6/ai.landing.pad.low-mem.json

### usage_entry_point

https://github.com/dastardlyrat/this-repository-machine-interface/blob/76e3e4639c591877ba796c6f7b0cafdf32e676c6/ai.landing.pad.low-mem.json

### prerequisites

- Read the source entry point and resolve the route required for the request.
- Establish applicable authority and local request context before dependent operations.

### related_capabilities

None recorded.

### status

- **source_stated**: reference_only
- **availability**: Public orientation documents are available; listing does not establish an executable service.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 76e3e4639c591877ba796c6f7b0cafdf32e676c6
- **scope**: Source README and compact AI landing record reviewed; source links checked. No runtime admission or execution tested.


## Generic LLM Workspace Bootstrap 0.5.0

### id

dastardlyrat.generic-llm-workspace

### name

Generic LLM Workspace Bootstrap 0.5.0

### owner

dastardlyrat

### categories

- flows
- tools
- templates

### purpose

Preserve intent, task state, observations, actions, errors, and resumable checkpoints with local records and manifested backup and staged restoration.

### when_to_use

- When organizing local continuity records or planning recovery into a separate workspace.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/generic-llm-workspace
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/generic-llm-workspace/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/generic-llm-workspace/README.md

### prerequisites

- Follow the package's original reading order, trust boundary, and bootstrap instructions.
- Use the package's local Python toolset only within a separately authorized operation scope.

### related_capabilities

None recorded.

### status

- **source_stated**: 0.5.0 Hardened filesystem workflow and local Python utility.
- **availability**: No LLM runtime or external-host integration is bundled. Published independent checks covered archive integrity, manifested files, and Python syntax; bundled programs and regression tests were not executed in that review.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Todo Workspace Local 1.0.0-local.1

### id

dastardlyrat.todo-workspace

### name

Todo Workspace Local 1.0.0-local.1

### owner

dastardlyrat

### categories

- flows
- tools
- templates

### purpose

Maintain local task states, source pins, checklist synchronization, checkpoints, and reports.

### when_to_use

- When keeping task records and reviewing checklist drift in a local-only workspace.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/todo-workspace
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/todo-workspace/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/todo-workspace/README.md

### prerequisites

- Python for the supplied workflow and tests.
- Start with the empty shipped workspace in a fresh directory; preserve existing state.

### related_capabilities

None recorded.

### status

- **source_stated**: 1.0.0-local.1 local-only release with blank starter records and 16 supplied tests.
- **availability**: Network/mailbox functionality is excluded. A done state is a completion record, not implementation proof. No project-wide license grant is supplied; public visibility alone adds no permission.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Software Stack Language Example

### id

dastardlyrat.software-stack-language

### name

Software Stack Language Example

### owner

dastardlyrat

### categories

- flows
- templates
- reference_resources

### purpose

Describe software intent, components, constraints, workflows, and declared coverage through a human-readable specification method.

### when_to_use

- When authoring a software specification or inspecting the library-checkout example and its structural coverage.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/software-stack-language
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/software-stack-language/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/software-stack-language/README.md

### prerequisites

- Read the controlling software stack specification and authoring guide.
- Python standard library for the optional bounded structural validator.

### related_capabilities

None recorded.

### status

- **source_stated**: Reusable software-only specification example; not MAGE Core canon.
- **availability**: Structural checks do not establish implemented behavior, exact-code reconstruction, or behavioral equivalence. No license is supplied.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Omnifact Reference v0.8.0

### id

dastardlyrat.omnifact

### name

Omnifact Reference v0.8.0

### owner

dastardlyrat

### categories

- flows
- tools
- reference_resources

### purpose

Explore an artifact lifecycle around native payloads, including planning, staged construction, generations, provenance, validation, migration, and bounded recovery.

### when_to_use

- When studying or evaluating evidence-bearing artifact lifecycle operations in a disposable research workspace.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/omnifact
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/omnifact/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/omnifact/README.md

### prerequisites

- Python 3.11 or newer.
- Use a fresh extraction and disposable workspace; inspect source profiles, recipes, requests, and grants before operations.

### related_capabilities

None recorded.

### status

- **source_stated**: v0.8.0 reference implementation; research prototype.
- **availability**: Published tests are scoped historical results. Independent attestation, strong arbitrary-code sandboxing, and full reconstruction/transmigration are not established. Planning can create local bookkeeping. No additional license grant is asserted by the guide.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Forensic Image Reconstruction

### id

dastardlyrat.graphic-media.forensic-image-reconstruction

### name

Forensic Image Reconstruction

### owner

dastardlyrat

### categories

- flows
- tools
- templates

### purpose

Preserve an authorized image, record source-pixel observations, generate study views, and recover the exact input file from a JSON archive.

### when_to_use

- When preparing an evidence-linked 2D image study or restoring its original file container.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/graphic-media/forensic-image-reconstruction
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/graphic-media/forensic-image-reconstruction/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/graphic-media/forensic-image-reconstruction/README.md

### prerequisites

- Python 3.10 or newer; Pillow for building studies.
- Use an authorized single-frame source image, a copy of the blank study template, and a new output folder.
- Restore uses the Python standard library and the original file extension.

### related_capabilities

None recorded.

### status

- **source_stated**: Reusable generic 2D workflow with a blank template and local tool.
- **availability**: The archive embeds the full original file, including metadata. Derived views and annotations are separate interpretations. Exact file recovery does not establish interpretive correctness.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Documentation and source-reference verification only: package README reviewed and matched to the pinned revision. Historical test claims are source-reported; no packages installed or programs executed in this review.


## Generic Data Acquisition Workflow

### id

dastardlyrat.data-acquisition

### name

Generic Data Acquisition Workflow

### owner

dastardlyrat

### categories

- flows
- templates

### purpose

Define bounded acquisition jobs and preserve source, capture, transformation, exception, and validation records.

### when_to_use

- When preparing an evidence-bearing handoff for an approved capture.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/data-acquisition
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/data-acquisition/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/data-acquisition/README.md

### prerequisites

- Define source access, handling, capture rules, exclusions, destinations, and acceptance criteria.
- Copy blank templates; preserve originals and transform separate copies.
- Obtain explicit batch clearance before acquisition.

### related_capabilities

None recorded.

### status

- **source_stated**: Instructions and seven blank records; templates and procedure.
- **availability**: Does not connect to sources or enforce permissions. Null and empty template fields are placeholders. Recorded validation covered package properties, not acquisition or source-code execution.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.


## Callable Registry

### id

dastardlyrat.callable-registry

### name

Callable Registry

### owner

dastardlyrat

### categories

- flows
- tools
- reference_resources

### purpose

Provide separate routes for exact registered-source extraction and a local callable creation, cloning, and rebuilding example.

### when_to_use

- When checking registered source identity or studying the specific callable-state fixture as separate evidence questions.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/callable-registry
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/callable-registry/README.md ; https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/callable-registry/extraction/README.md ; https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/callable-registry/integration/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/callable-registry/README.md

### prerequisites

- Extraction: Python 3.10+, registered source profile, and fresh output directory; no JavaScript execution.
- Integration: Node.js and application-registered factories; recorded checks used v24.14.0.
- Validate descriptor version, shape, and allowed type separately before external acceptance.

### related_capabilities

None recorded.

### status

- **source_stated**: Two research routes with separate saved extraction and integration evidence.
- **availability**: Extraction verifies registered bytes, not authorship or fitness to execute. Integration is a local fixture, not a general descriptor-safety proof. Metadata forwarding, accessor behavior, and some shared-reference cases remain unresolved.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.


## Three-Structure Generative Build

### id

dastardlyrat.three-structure-generative-build

### name

Three-Structure Generative Build

### owner

dastardlyrat

### categories

- flows
- tools
- templates

### purpose

Separate Scaffold requirements, Shadow-derived planning, and future accepted Building outputs.

### when_to_use

- When deriving a normalized model, blueprint, and blocked queue from explicit project declarations.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/three-structure-generative-build
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/three-structure-generative-build/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/three-structure-generative-build/README.md

### prerequisites

- Python 3.10+ standard library.
- Populate the declaration explicitly; use a fresh output directory outside controlled structures.
- Follow the master guide and authority/correction routing.

### related_capabilities

None recorded.

### status

- **source_stated**: v1.0 planning bootstrap; documentation refresh.
- **availability**: Emits planning records and blocked work. Does not generate, run, promote, or roll back product code. Future Building acceptance requires separate implementation, evidence, and authorization.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.


## Same-view Fidelity Workflow

### id

dastardlyrat.graphic-media.same-view-fidelity-workflow

### name

Same-view Fidelity Workflow

### owner

dastardlyrat

### categories

- flows
- tools
- templates

### purpose

Compare a redraw with a canonical image using source-frame geometry measurements, detail checks, and difference overlays.

### when_to_use

- When checking framing, silhouette, or selected detail survival in the same source view.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/graphic-media/same-view-fidelity-workflow
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/graphic-media/same-view-fidelity-workflow/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/graphic-media/same-view-fidelity-workflow/README.md

### prerequisites

- Python 3.10+ and package-declared dependencies.
- Use a source-specific profile with exact-copy and deliberate-regression controls.
- Silhouette detection targets a dominant connected subject on a near-white or transparent field.

### related_capabilities

None recorded.

### status

- **source_stated**: Reusable workflow with synthetic fixtures, verifier, profile, and overlays.
- **availability**: Passing supports only named checks in the source view, not unseen-angle fidelity or overall artistic quality. Incorrect control results require profile or input-pairing repair before candidate evaluation.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.


## Knowledge Core Alpha 0.3.0a1

### id

dastardlyrat.knowledge-core

### name

Knowledge Core Alpha 0.3.0a1

### owner

dastardlyrat

### categories

- tools
- flows

### purpose

Catalog file occurrences separately from byte identity, search metadata, opt into content operations, and export, verify, or restore snapshots.

### when_to_use

- When maintaining a local file-observation catalog with explicit content-retention choices.

### source

- **repository**: dastardlyrat/workflows
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **url**: https://github.com/dastardlyrat/workflows/tree/6296d94a1b9550eea64c4d3ca4135ec75bad6511/knowledge-core
- **evidence**: https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/knowledge-core/README.md

### usage_entry_point

https://github.com/dastardlyrat/workflows/blob/6296d94a1b9550eea64c4d3ca4135ec75bad6511/knowledge-core/README.md

### prerequisites

- Python 3.11+ with SQLite FTS5; no third-party package required.
- Keep a fresh database outside the scanned tree; restore into a fresh database.
- Hashing, extraction, retained text, and content export require their respective explicit controls.

### related_capabilities

None recorded.

### status

- **source_stated**: 0.3.0a1 local catalog alpha.
- **availability**: No semantic synthesis, inferred relationships, multiwriter operation, signed provenance, or production crash-durability proof. Recorded runtime results are historical; Windows was not exercised. Snapshot consistency is not historical authenticity.
- **runtime_validation**: not_performed

### verification

- **date**: 2026-12-06
- **revision**: 6296d94a1b9550eea64c4d3ca4135ec75bad6511
- **scope**: Source documentation reviewed and matched to the pinned revision; references checked. Historical validation is source-reported. No installations, runtime tests, acquisition, or database creation performed in this review.

