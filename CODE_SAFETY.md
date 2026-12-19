# Vaccovecrana cross-repository code safety

Checks for an agent or reviewer looking at several repositories at once. Every
item below is a failure that actually happened in an organization, the reason
it stayed invisible, and one command or question that finds it.

Adapted from ZT `CODE_SAFETY.md` (companion to Org Governance v4.10.0,
https://git.vacco.io/ztr41t/zt-governance/src/branch/main/CODE_SAFETY.md) for
GitHub and the mixed-language repositories in `vaccovecrana`. The rule
references in parentheses point to `AGENTS.md` in this repository.

Apply these to a repository you are asked to review; report findings per
repository, with the check that found each one. Never fix across a repository
boundary — raise a `TECHNICAL OBJECTION` (VACCO-3.2) instead.

## 0. Review output

- Work read-only. Clone into a scratch directory or use `gh api`; do not push
  branches, open PRs in sibling repositories or edit files as part of the
  review.
- Report per repository. For each finding give: check number, file or symbol,
  the command or question that exposed it, and the smallest owning action
  (issue in this repository, or a `TECHNICAL OBJECTION` to another owner).
- Use stable identifiers (path plus symbol name), not line numbers, in the
  report and in issues (VACCO-5.10).
- Absence of a finding is not proof of safety; state which checks ran and which
  were skipped with a reason.

## 1. Pins and locks point at commits that exist

A consumer pinning a producer by commit SHA breaks when the producer
squash-merges: the branch commit never lands on the default branch.

- **Check:** the pinned commit is an ancestor of the producer's default branch,
  and the recorded manifest or content hash matches the merged tree.
  ```sh
  git -C <producer> fetch origin
  git -C <producer> merge-base --is-ancestor <pinned> origin/main
  git -C <producer> rev-parse origin/main
  ```
- **Why it hides:** the consumer's CI passed against the branch commit before
  the merge, so nothing failed at merge time.

## 2. Generated manifests and hash rows match the files

One stale row rejects the whole document, not just the file it describes.

- **Check:** after the last edit to any file, recompute every row from disk and
  verify the entire manifest. Do not verify only the rows you believe changed.
- **Why it hides:** the row was correct when written, then the file changed.

## 3. No schema class is copied between repositories (VACCO-3.8)

A local copy drifts until a strict parser rejects a document its owner accepts.

- **Check:** no schema or model type name appears in two repositories' source
  trees.
  ```sh
  rg -g '*.java' -l '^(public )?(final )?(class|record|interface) <Name>' */src
  ```
  For other languages, search the equivalent type declaration, or use
  `gh search code --owner vaccovecrana '<Name>'`.
- **Check:** one document is parsed by one model. A lenient parser and a strict
  parser must not read the same file.
- **Why it hides:** the copy compiles, and the divergence only appears when the
  producer's document grows a field.

## 4. Version bumps are forward and match published artifacts

Plans drift stale: a proposed `0.1.3` against a published `0.2.0` is a
downgrade, and VACCO-3.5 forbids re-tagging to repair it.

- **Check:** read the published versions before proposing a bump.
  ```sh
  gh release list -R vaccovecrana/<repo> --limit 20
  gh api repos/vaccovecrana/<repo>/tags --jq '.[].name'
  curl -fsSL https://repo1.maven.org/maven2/<group-path>/<artifact>/maven-metadata.xml
  ```
  Use the release list and tags for non-JVM repositories; the Maven Central
  metadata is authoritative for published JVM artifacts.
- **Check:** the proposed version is greater than every published tag, and the
  module's own convention (minor per change, patch only for hotfixes) is
  stated.

## 5. Architectural claims are tested, not inherited

"Module A cannot depend on module B, that would be a cycle" was believed for
weeks and was false: the edge existed only at test scope, the build tool
accepted the reverse dependency in every configuration tried, and a whole
proposed module was designed around a non-problem.

- **Check:** any claim that blocks a design gets one build or one read behind
  it. Add the dependency in a scratch copy and run the compile.
- **Check:** a named hook or extension point is looked up in the generator
  before it is relied on. Confirm the mechanism by symbol name, not by a line
  anchor or an assumption about what a nearby function does.

## 6. One authority per constant, and a boundary that compares them

Three texel-size tables disagreed in both directions; the failure mode was a
wrong byte count written silently, not an error.

- **Check:** a value deciding a byte count, stride or offset exists once. If a
  second copy is unavoidable, the boundary that consumes both must compare them
  and fail naming both values.
- **Check:** a documented cross-check is real. A comment claiming "the caller
  must verify this" without a verifier is worse than no claim.

## 7. Goldens and tolerances only move with owner approval (VACCO-5.5)

A near-match invites widening the tolerance, which destroys the only signal the
golden carries.

- **Check:** no golden, tolerance, capture payload or expectation manifest
  changes in the diff without an approval recorded on the issue.
- **Check:** when a fresh capture nearly matches, stop and report the deltas and
  the generated outputs.

## 8. Captured evidence is deterministic and gated on readiness

Intermittently blank frames came from capturing before the upscaling pipeline
compiled, not from an unarmed effect.

- **Check:** two separate processes produce byte-identical output.
- **Check:** the capture waits on pipeline or service readiness and completion,
  not on a fixed frame count or a fixed sleep alone.
- **Check:** a "not reproducible this run" result is recorded as such, never
  smoothed into "fixed".

## 9. Every pin, lock or version change ships with a green run

A lock repin committed before the golden tier ran produced an unmergeable PR
and a false start.

- **Check:** the PR that changes a pin, lock or version also shows a green run
  of the tier that pin affects — the same PR, before review.
- **Check:** a tier that cannot run locally (missing assets, wrong host or
  device) is reported as blocked, not skipped silently.

## 10. Removed public API is grepped across siblings first

`RwProjectInstance.frame(int)` looked test-only, had three external callers in
a sibling repository, and needed an aligned train rather than a patch.

- **Check:** every removed public member is grepped in all sibling repositories
  before deletion.
  ```sh
  rg '\.frame\(' */src
  gh search code --owner vaccovecrana '\.frame\('
  ```
- **Check:** a removal that touches another repository is a train (VACCO-3.2),
  and the consumer migrates in the same train, not "next version".
