# ADR-001: Modular Monolith (not Microservices)

- **Status:** Accepted (2026-12-17)
- **Deciders:** Atef (decision), Claude (advisor)

## Context (chnoua l wad3iya)
- Team = 1 developer + Claude Code.
- Budget sghir, w l objectif lowel howa t3allom.
- L platform 3andha modules barcha (auth, data, analytics, ml, rag, agents), ama kollhom yseru l nafs l produit.
- Fama jobs tqal (ETL, training, indexing) ma lazemhomch y3attlou l API.

## Decision
- **Une seule app FastAPI**, m9assma l modules nodhaf: `auth`, `data`, `analytics`, `ml`, `rag`, `agents`, `observability`.
- Kol module 3andou `domain / application / infrastructure / api`.
- Module ma yemchich l database ta3 module e5er direct: yesta3mel l `application` layer mte3ou (public interface).
- **Exception wa7da:** process `worker` separé (nafs l code, nafs l repo) lel jobs tqal.

## Alternatives considered
| Option | Pour | Contre |
|---|---|---|
| Classic monolith (bla modules) | Asra3 fel bdeya | Ywalli "spaghetti", s3ib tfahmou w tbaddlou |
| **Modular monolith** | 1 deploy, 1 DB, debugging sahel, 7oudoud wadh7a | Lazem discipline bech l modules ma yetkhaltouch; l app lkol tscale m3a ba3dhha |
| Microservices | Kol service yscale w ydeploy wa7dou | Network calls, barcha deploys, monitoring s3ib, cost a3la — overkill l developer wa7ed |

## Consequences
- (+) Deploy wa7ed, CI wa7ed, cost sghir.
- (+) Debugging sahel: function call, mouch network call.
- (-) Lazem tests/linter (ex: `import-linter`) bech nthabtou eli modules ma ykasrouch l 7oudoud.
- (-) Ken module wa7ed yest7a9 scale kbir (ex: `rag`), nejmou nkharjouh service wa7dou **ba3d**, khater l 7oudoud deja wadh7a.

## Revisit when
- Team > 5 developers, wala module wa7ed y7taj scaling mokhtalef barcha 3al be9i.
