# Vaccovecrana Org Governance

Version: 1.0.0 (2026-12-18)

Canonical: https://github.com/vaccovecrana/org-config/blob/main/AGENTS.md

This file defines the cross-cutting rules for repositories in the
`vaccovecrana` GitHub organization. Each repository's `AGENTS.md` adds its own
boundaries, commands and workflow labels.

It is adapted from ZT Org Governance v4.10.0
(https://git.vacco.io/ztr41t/zt-governance) for a GitHub-hosted, mixed-language
OSS organization. Rule numbers follow the upstream numbering where a rule is
derived from it; see the appendix for what was adapted or not adopted.

## 0. How to apply this file

- 0.1 Fetch it before starting work; do not work from memory or a stale copy.
- 0.2 Precedence: a repository `AGENTS.md` wins on repository specifics
      (paths, commands, labels). This file wins on cross-cutting rules. A
      repository MUST NOT weaken a rule stated here.
- 0.3 If the two conflict, stop and ask the owner; do not pick one.
- 0.4 Cite rules as `VACCO-x.y` in reviews and objections.
- 0.5 Changes land by PR approved by the org owner, with a version bump in
      this file. Agents MUST NOT edit it as part of an unrelated task.
- 0.6 An agent performing a cross-repository safety review MUST read
      `CODE_SAFETY.md` and apply its checks to every repository it reviews.
      Report findings per repository, naming the check that found each one, and
      raise a `TECHNICAL OBJECTION` (3.2) rather than fixing across a boundary.

## 1. Keywords

MUST / MUST NOT / REQUIRED / SHALL / SHALL NOT are absolute.
SHOULD / SHOULD NOT / RECOMMENDED allow a documented exception.
MAY / OPTIONAL are genuinely optional. This document follows RFC 2119.

## 2. Conduct

- 2.1 One repository per task. Never edit a sibling repository in the same
      change, even to "make it compile".
- 2.2 Never force-push, rewrite published history or re-tag a released version.
      Fix forward.
- 2.3 Never expose tokens, keys or environment secrets in code, commits,
      issues, PR bodies, logs or chat.
- 2.4 Never bypass a gate: no disabled or skipped tests, no weakened
      assertions, no widened tolerance, no CI workaround smuggled into a
      feature PR.
- 2.5 If the work needs another module, stop. Do not improvise around a
      boundary (see 3.2).
- 2.6 Never commit, amend, push or merge code on your own initiative unless you
      are executing an assigned issue. Human review is a quality gate, not a
      formality: show the diff and wait. Agents work on task branches and open
      PRs; they never push to a protected branch.
- 2.7 Only the owner or a maintainer explicitly granted merge rights merges
      into a protected branch (`main`, release branches, `v*` tags). Everyone
      else opens a PR and stops.
- 2.8 Do not present unverified work as done. If you did not run it, say so.

## 3. Dependencies and releases

- 3.1 Consume published artifacts only. No local-path dependency swaps, no
      copies of sibling source, no vendored forks to dodge a release. An
      unpublished snapshot MAY be used for local or internal testing, but a PR
      or a released module MUST NOT pin one.
- 3.2 A cross-repository change is a `TECHNICAL OBJECTION`: open an issue in the
      owning repository and ship an aligned version train. It is never one PR.
- 3.5 A released version is immutable. A defect ships in the next version.
- 3.6 Asset version locks — for example a lock file pinning a data repository
      commit — are allowed where a verification task needs them to run. That is
      the only exception `3.1` permits.
- 3.7 Releases are created on GitHub from an immutable tag. JVM repositories
      publish through the Sonatype Central Portal profiles in this repository
      (`vacco-oss*.json`); other repositories use the release workflow
      documented in their own repository. Creating a release publishes one
      artifact version and does not permit re-tagging (3.5).
- 3.8 A consuming repository MUST NOT copy an upstream schema or model class,
      in production or in test support. A local copy drifts from its owner in
      schema and accuracy, and a strict parser will eventually reject a document
      the owner accepts. Stop and raise a `TECHNICAL OBJECTION` (3.2) asking
      for the change upstream, then consume the released artifact. Generated
      artifacts consumed as dependencies are not copies under this rule. This
      is the cross-repository form of `4.1`.
- 3.9 A change to a lock-pinned repository MUST re-pin every consumer of that
      lock in the same aligned train, and the change MUST name the consumers it
      re-pins. A lock names a commit and a content hash, so the moment the pinned
      repository moves, every consumer's parity tier fails at the lock check
      before any spec runs — including consumers the change never touched and
      whose authors cannot see the merge. The repository that merges first
      carries the pull request that lists them; each consumer re-pins to the
      squash commit, not to the branch head.

## 4. Code

- 4.1 One authoritative model per concept. If a rule is implemented twice,
      delete the duplicate in the same change or record why it must remain.
- 4.2 Keep units small. Above 300-500 LOC a class, module or file is presumed
      to do too much and the PR must justify it.
- 4.3 Use enums or named constants instead of string constants and magic
      numbers, following the idioms of the language.
- 4.4 No dead code, unreachable branches, unused fields, fixtures or assets.
- 4.5 Fail fast with an actionable message. No silent fallback, empty catch,
      or default-to-success path.
- 4.6 No ceremony: factories, DI containers and indirection layers that only
      forward calls are prohibited unless the issue asks for them.
- 4.7 Public API changes are additive unless the owner approved a breaking
      change. Keep existing callers compiling.
- 4.8 Comments explain why, not what. No commented-out code.
- 4.9 No compatibility constructors, overloads or aliases kept only to spare
      the caller. Change every caller in the same change and let a missing
      argument fail. Where a breaking change is not approved under `4.7`, keep
      the existing surface working without adding a parallel old/new shape for
      new work unless the owner approved a deprecation window.
- 4.10 A `require*()` validator MUST take only the values it validates, and its
      human-readable message MUST live in a centralised validation class — an
      existing one, or a new one when none fits. A call site stays one line:
      prose is never passed in from the caller and never built at the call site.
- 4.13 Validation messages live in a per-concept validation class. One class
      covers one concept and names it — for example `TextureValid`,
      `StagingValid` or `LoadingValid` — with its messages held as named
      constants. A call site passes values only and never builds or forwards
      prose (see `4.10`), and no single class becomes the authority for every
      concept: split it when it would cross the size budget in `4.2`. The class
      name rather than a stack trace should tell a reviewer which rule rejected
      the value.
- 4.14 SHOULD avoid creating packages with fewer than 5 classes. A
      single-class package is permitted only in a small library where further
      splitting would be artificial, or with a recorded owner exception.

## 5. Tests

- 5.0 Each repository states its test framework in its own `AGENTS.md`. Do not
      introduce a second test framework into an existing repository without
      owner approval. Where a repository adopts J8Spec, the org profiles in
      `vacco-oss*.json` pin its version.
- 5.1 Tests are the specification. One behavior per spec, no duplicated tests,
      fixtures, shaders or golden assets across modules.
- 5.2 Tests MUST be deterministic: no sleeps, no wall-clock reads, no network,
      no ordering assumptions. Inject time, IO and randomness.
- 5.3 A fix or feature needs RED, GREEN and MUTATION evidence: the failing run,
      the passing run, and the same failure after reverting only the production
      change. Report the exact commands and counts you ran and paste the failing
      test names. Attach the evidence to the PR; the reviewer verifies it
      against the current head. Stale evidence is not evidence. Do not claim
      unverified work. When a result depends on the device, driver, runtime or
      host it ran on, the evidence names them, because such a result without
      them is not reproducible.
- 5.4 Never delete or weaken an assertion because an API moved. Port it, or
      raise a `TECHNICAL OBJECTION`.
- 5.5 Golden, reference-image, tolerance and allowlist changes require explicit
      owner approval. Never widen a tolerance to make a suite pass.
- 5.6 A green suite is not acceptance on its own.
- 5.7 Integration tiers (GPU, UI, process, compositor or loopback boundaries)
      MAY use real time, loopback I/O and spawned processes. To stay compliant
      they MUST:
      - run under a separately named task documented in the repository
        `AGENTS.md`; they MAY run inside the default check only if they fail
        fast and skip with a named reason when prerequisites are absent;
      - use bounded waits with a deadline; a fixed sleep is allowed only where
        the platform exposes no completion signal, and MUST be justified at the
        call site;
      - be isolated: ephemeral ports, temporary directories, no dependence on
        pre-existing processes or user state, cleanup on failure;
      - assert deterministically: visual comparisons declare their tolerance
        policy, and changes to it still require owner approval (`5.5`);
      - capture diagnostics (logs, frame or screenshot) on failure and reference
        them in the report;
      - run on at least one designated host per release. A tier that never runs
        is not evidence.
- 5.8 An intermittently failing test MUST be quarantined with an issue. Retrying
      until green, or widening a tolerance to hide it, is prohibited.
- 5.9 Benchmarks are measurements, not gates. Report them as trends.
- 5.10 Do not encode volatile coordinates — line numbers, byte offsets, file
      sizes — in tests or fixtures. Identify the subject by a stable name
      (class#method, id, canonicalised content). Historical provenance from an
      external pinned revision MAY record a line anchor as archival data, but
      the suite MUST NOT re-verify it.
- 5.11 Respect the repository's declared license. Cite file paths or URLs where
      third-party code or assets were obtained, and do not copy code whose
      license is incompatible with the consuming repository.
- 5.12 Where a repository has a parity demo or golden harness, it is validated
      through one shared harness. Loading the fixture, preparing and recording
      the frame, capturing named outputs, comparing against the golden and
      guarding the device or runtime MUST come from the shared path; a demo
      MUST NOT re-implement that loop. A genuine difference is expressed as
      data — stages, captures, expectations — never as a second copy of the
      loop with a different name. A spec MUST NOT build its own version of the
      harness's fixed surfaces or add an environment variable that moves or
      renames one. A run shape the harness or project document cannot express
      is a missing capability: stop and raise a `TECHNICAL OBJECTION` (3.2)
      naming the field it lacks, rather than forking the run (2.5).
- 5.13 One assertion, one owner. An invariant a spec states in one repository
      MUST NOT be restated in another repository's test tree; the owning
      repository states it and consumers cite it. This is the cross-repository
      form of `4.1`, and it applies across repositories as well as inside one.
- 5.14 No permanently red gate. A parity spec that cannot pass against its
      fixture MUST be retired, or quarantined with an issue under `5.8`, and its
      evidence kept somewhere a reviewer can read. Leaving it failing, widening
      a tolerance or skipping it is prohibited by `5.5` and `5.8`.
- 5.15 A test class above 500 LOC requires a recorded exception, as `4.2`
      requires for production classes. A helper that exists for one spec is
      duplication; a helper shared by several belongs in the common test
      support. The second near-copy of a helper, guard or fixture block is the
      finding: N copies of the same assertions across demo or spec classes MUST
      become one shared helper in that change, and a copy that has already
      drifted is evidence the rule was needed, not an exception to it.
- 5.16 A golden claim is established across separate processes, because driver
      caches, shader caches and process state can make a warm run reproduce a
      golden a cold run does not. A single-process determinism check MAY be
      accepted, but only as a recorded exception naming its risk and the work
      that would remove it.
- 5.17 A test class MUST NOT depend on another test class's static state,
      registration or read order. Shared fixtures, demo data and expected
      values live in a plain holder that any test may read, never in a class
      that also registers tests. A spec MUST produce the same result run alone
      as run with the whole suite, so a failure that appears only when a class
      is added, renamed, isolated or reordered is a defect in the test tree and
      is fixed there, not worked around in the runner or by pinning an order.
- 5.18 A gate whose last stage is threshold-nonlinear — an edge detector, a
      temporal accumulator, a histogram — MUST NOT be asserted at a
      zero-pixels-over bound against a reference its upstream stages do not
      reproduce byte-exactly. Such a row carries a small isolated-pixel budget,
      and the review states the measured amplification and the ablation that
      still fails the row. This is not a tolerance widening under `5.5`: it
      applies only to the nonlinear stage, never to one whose output is a
      continuous function of its input.
- 5.19 Evidence that reports a residual over a named region MUST state how the
      region was derived and give the count for every region it names. A
      bounding box over an object has left out pixels a later check counted as
      absent, and a count is only reusable if the mask that produced it is
      reproducible.
- 5.20 A test MUST read authored data from the document the product consumes
      and MUST NOT restate it. Pass order and enablement, extents, formats,
      layer counts, projection values and tolerance rows come from the graph,
      scene, timeline or golden manifest, never from a literal list in test
      support. The check keeps its value only while the two sources differ, so
      a spec compares the authored document against the product's compiled
      output and never the compiled output against itself. A run shape the
      document cannot express is a missing capability in the authoring schema:
      stop and raise a `TECHNICAL OBJECTION` (3.2) asking for the field, rather
      than disabling it in the spec or adding a local override (2.5). A test
      that deliberately exercises an override — one pass toggled to prove the
      toggle works — asserts the effect it caused, and never becomes the way a
      demo selects its own shape. This is `4.1` in data form.

## 6. Change process

- 6.1 Issue first. Restate the invariant or user outcome before coding; if the
      issue names a symptom, derive the boundary cases yourself.
- 6.2 One invariant cluster per PR. No opportunistic refactors. Adjacent
      cleanup becomes a separate `cleanup/emergent` issue.
- 6.3 A `TECHNICAL OBJECTION` states: owning repository/module, required
      classes/API, the behavior change, the blocked files, and why a local
      workaround is unacceptable.
- 6.4 Design and schema changes need an owner decision before implementation.
- 6.5 Finish with: TASK, BRANCH, PR, TESTS, RESULT. Report what you ran, not
      what you assume.
- 6.6 Documented solutions to past problems — bugs, best practices and workflow
      patterns — may live in `docs/solutions/`, organised by category with YAML
      frontmatter (`module`, `tags`, `problem_type`) where a repository adopts
      that convention; they are worth searching when implementing or debugging
      in a documented area.
- 6.9 A change whose acceptance is a count MUST measure the surface it names —
      a package, a module, a repository — in one pass, state the method so
      another can reproduce it, and paste the before and after numbers. When
      the work spans several PRs, the last one re-measures: the sum of per-diff
      counts is progress, not acceptance. This is the count-shaped form of
      `6.5`; `5.3` still governs behavioural evidence.

## 7. Toolchain and build

- 7.1 Use the language and toolchain version declared by the repository. The
      Java org profiles in this repository declare the supported baselines
      (`vacco-oss-java-21.json`, `vacco-oss-java-22.json`,
      `vacco-oss-java-25.json`); do not change the baseline in a feature PR.
- 7.2 Use the build command documented by the repository. Do not introduce a
      wrapper or alternate build tool without owner approval.
- 7.3 Do not upgrade build tooling or pin new tool versions in a feature PR.
- 7.4 CI is authoritative. A local green run is a hypothesis until CI agrees.

## 8. Repository-specific addenda

Domain rules for a particular project belong in that repository's `AGENTS.md`.
A repository may add stricter rules; it MUST NOT weaken this file.

## Appendix: provenance and upstream mapping

Adapted from ZT Org Governance v4.10.0
(https://git.vacco.io/ztr41t/zt-governance/src/branch/main/AGENTS.md) and its
companion `CODE_SAFETY.md`. This file is vacco-owned policy, not a copy of the
upstream document; upstream changes do not automatically apply here.

Adapted or replaced for vacco:

- 3.7: Gitea/`tea`/CrowCI release flow replaced with GitHub releases and the
  Sonatype Central Portal profiles in this repository.
- 5.0: J8Spec-only test policy replaced with per-repository framework
  ownership.
- 5.11: research-project licensing note replaced with OSS license and
  provenance obligations.
- 7: Java 25-only and `gradle`-without-wrapper rules replaced with
  per-repository toolchains and documented build commands.
- 4.14: single-class package ban softened to SHOULD with exceptions for small
  libraries.
- 4.9: clarified against 4.7 so approved additive public API work does not
  require parallel old/new shapes.

Not adopted:

- 4.11 and 4.12 (Vulkan constants and pinned Vulkan specification corpus).
- 6.7 and 6.8 (tool-specific `ce-compound` and `ce-noslop` workflows).
- 8.1 through 8.8 (zt-gfx Stage/Scene/Vulkan and Wutai demo-port rules).
