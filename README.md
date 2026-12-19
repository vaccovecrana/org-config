# vaccovecrana/org-config

Shared configuration and governance for the `vaccovecrana` GitHub organization.

## Contents

| Path | Purpose |
| --- | --- |
| `AGENTS.md` | Org-wide agent and contributor governance |
| `CODE_SAFETY.md` | Cross-repository code safety review checks |
| `vacco-oss*.json` | Sonatype Central Portal publishing and dev profiles for vacco OSS JVM repositories |
| `ops/` | Port allocations used by org tooling |
| `assets/` | Stylesheets and fonts for org docs sites |

## Adopting the governance in a repository

Add this to each repository's `AGENTS.md`:

```markdown
## Org governance

Cross-cutting rules: https://raw.githubusercontent.com/vaccovecrana/org-config/main/AGENTS.md
Safety review checks: https://raw.githubusercontent.com/vaccovecrana/org-config/main/CODE_SAFETY.md

Fetch before starting work:

    curl -fsSL https://raw.githubusercontent.com/vaccovecrana/org-config/main/AGENTS.md
    curl -fsSL https://raw.githubusercontent.com/vaccovecrana/org-config/main/CODE_SAFETY.md

If either fetch fails, stop and report; do not proceed from memory.
```

A repository's `AGENTS.md` wins on repository specifics (paths, commands,
labels). The org documents win on cross-cutting rules; a repository must not
weaken them. If the two conflict, stop and ask the owner.

Org-wide GitHub templates are intentionally not in this repository yet.
