# vaccovecrana/org-config

Shared configuration and governance for the `vaccovecrana` GitHub organization.

## Contents

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Org-wide agent and contributor governance, adapted from ZT Org Governance v4.10.0 |
| `CODE_SAFETY.md` | Cross-repository code safety review checks, adapted from the ZT `CODE_SAFETY.md` |
| `vacco-oss*.json` | Sonatype Central Portal publishing and dev profiles for vacco OSS JVM repositories |
| `ops/` | Port allocations used by org tooling |
| `assets/` | Stylesheets and fonts for org docs sites |

## Adopting the governance in a repository

Add this to each repository's `AGENTS.md`:

```markdown
## Org governance

Cross-cutting rules: https://github.com/vaccovecrana/org-config/blob/main/AGENTS.md
Safety review checks: https://github.com/vaccovecrana/org-config/blob/main/CODE_SAFETY.md

Fetch before starting work:

    curl -fsSL https://raw.githubusercontent.com/vaccovecrana/org-config/main/AGENTS.md
    curl -fsSL https://raw.githubusercontent.com/vaccovecrana/org-config/main/CODE_SAFETY.md

If either fetch fails, stop and report; do not proceed from memory.
```

A repository's `AGENTS.md` wins on repository specifics (paths, commands,
labels). The org documents win on cross-cutting rules; a repository must not
weaken them. If the two conflict, stop and ask the owner.

## Provenance

The governance documents are vacco-owned adaptations of the ZT Org Governance
v4.10.0 and its companion code safety checks
(https://git.vacco.io/ztr41t/zt-governance). Org-specific ztr41t rules that do
not apply here (Gitea/`tea`/CrowCI, Vulkan/zt-gfx, J8Spec-only testing and
tool-specific workflows) were replaced or dropped; see the appendix in
`AGENTS.md`.

Org-wide GitHub templates are intentionally not in this repository yet.
