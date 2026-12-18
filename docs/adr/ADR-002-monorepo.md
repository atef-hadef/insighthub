# ADR-002: Monorepo (backend + frontend + infra in one repo)

- **Status:** Accepted (2026-12-17)
- **Deciders:** Atef (decision), Claude (advisor)
- **Related:** ADR-001 (Modular Monolith)

## Context (chnoua l wad3iya)
- Developer wa7ed + Claude Code.
- Produit wa7ed: backend, frontend w infra yetbaddlou barcha marrat m3a ba3dhhom (mathalan: endpoint jdid + page jdida).
- Repo **public** (`insighthub`) bech ykoun fel portfolio.

## Decision
Repo wa7ed `insighthub`:
```
insighthub/
  src/insighthub/   ← backend (Python)
  tests/
  web/              ← frontend (React + TS), Phase 10
  infra/            ← Terraform, Phase 12
  docs/adr/
```

## Alternatives considered
| Option | Pour | Contre |
|---|---|---|
| **Monorepo** | PR wa7ed ybaddel API + frontend m3a ba3dhhom; CI wa7ed; tools mochtarka; recruteur ychouf l projet lkol fi blasa wa7da | CI ychaghel kol chay → lazem `paths` filters ba3d; repo ykbar |
| Polyrepo | Kol partie 3andha versions w permissions wa7adha | 3 repos, 3 CI, tabdil wa7ed = 2-3 PRs; synchronisation s3iba l developer wa7ed |

## Consequences
- (+) Tabdil "full-stack" = PR wa7ed, ynajjem yet9ra w yetrajja3 kemel.
- (-) Ki nzidou `web/` w `infra/`, CI lazem ychaghel ken l partie eli tbadlet (`paths` filter) — Phase 10-11.
- (!) **Repo public** → 7atta secret ma yod5ol l Git: `.env` fi `.gitignore` (P0-01), gitleaks fi pre-commit (P0-03) w fi CI (P11).

## Revisit when
- Team kbira b équipes mfar9in (frontend team / backend team) 3andhom cycles de release mokhtalfin.
