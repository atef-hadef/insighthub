# PLAN — Phase 0: Foundations (Git, Python env, Quality, CI)

> **Status:** ⏳ yestanna l mowef9a mte3ek. Ma famma 7atta code.
> **Machine check (2026-12-17):** git 2.54 ✅ · Python 3.13 ✅ · uv 0.13.5 ✅ · gh 2.106 (logged in) ✅ · Docker 29.4 ✅

## Objectif mta3 Phase 0
Ki tekmel Phase 0, 3andna **repo GitHub professionnel**: structure ndhifa, tools mta3 quality, tests, w CI ychaghel wa7dou 3la kol PR.
L platform ma fiha 7atta feature. Hedha normal: nebniw l asasat bark.

## Les cartes (micro-tasks)

### P0-01 — GitHub repo + README + .gitignore
| | |
|---|---|
| Objective | Na3mlou l repo local w 3la GitHub, w awel commit |
| Explanation | **Repo** = dossier l projet + historique kemel mta3 kol tabdil. Kima "save points" fi jeu vidéo. |
| Files | `README.md`, `.gitignore` |
| Dependencies | ADR-002 (monorepo wala le), esm l repo, public/private |
| Expected result | Repo yodhher 3la GitHub fih awel commit |
| Acceptance criteria | (1) `.gitignore` ykhabbi `.venv/`, `__pycache__/`, `.env` (2) README fih esm l projet + objectif fi 3 stoura (3) `git log` fih commit wa7ed |
| Tests | `git status` ndhif · na3mlou fichier `.env` test → `git status` ma ychoufouch |

### P0-02 — Python project b uv + structure `src/`
| | |
|---|---|
| Objective | Projet Python b dependencies mthabta (lockfile) |
| Explanation | **uv** y7adher Python w les libraries. **Lockfile** = liste exacte mta3 les versions, bech l projet yekhdem kif kif 3and kol wa7ed. Kima wasfa fiha l mizan exact mouch "chwaya melh". |
| Files | `pyproject.toml`, `uv.lock`, `.python-version`, `src/insighthub/__init__.py` |
| Dependencies | P0-01 |
| Expected result | `uv run python -c "import insighthub"` yekhdem |
| Acceptance criteria | (1) Python 3.12 mthabbet (2) structure `src/` (3) `uv.lock` fi Git |
| Tests | `uv run python -c "import insighthub; print(insighthub.__version__)"` |

### P0-03 — ruff + mypy + pre-commit
| | |
|---|---|
| Objective | Code style w types yetthabtou automatiquement 9bal kol commit |
| Explanation | **ruff** = correcteur d'orthographe lel code. **mypy** = ythabbet l types (str, int...). **pre-commit** = 3assas 3al bab: ychaghel les checks 9bal ma ykhalli l commit yet3adda. |
| Files | `pyproject.toml` (config), `.pre-commit-config.yaml` |
| Dependencies | P0-02 |
| Expected result | Commit fih code mouch ndhif yetrfedh |
| Acceptance criteria | (1) `uv run ruff check .` ✅ (2) `uv run mypy src` ✅ (3) pre-commit installé (4) gitleaks fi pre-commit (secrets) |
| Tests | Na3mlou fichier fih import ma yesta3melch → commit yetrfedh. Na7iwh → commit yet3adda |

### P0-04 — Awel test + pytest
| | |
|---|---|
| Objective | Infrastructure mta3 tests jahza |
| Explanation | **pytest** ychaghel functions esmhom `test_...` w y9ollek chkoun nja7 w chkoun fchel. |
| Files | `tests/test_smoke.py`, config pytest fi `pyproject.toml` |
| Dependencies | P0-02 |
| Expected result | `uv run pytest -q` → `1 passed` |
| Acceptance criteria | (1) test ythabbet `__version__` (2) coverage report yekhdem |
| Tests | Nkassrou l test 3amdan → `1 failed`, nraj3ouh → `1 passed` |

### P0-05 — Awel GitHub Actions workflow (CI)
| | |
|---|---|
| Objective | Kol push / PR ychaghel lint + types + tests 3la GitHub |
| Explanation | **CI** = mra9eb automatique 3la serveur GitHub. Ythabbet l code 9bal ma yod5ol l `main`. |
| Files | `.github/workflows/ci.yml` |
| Dependencies | P0-03, P0-04 |
| Expected result | ✅ a5dhar 3la GitHub |
| Acceptance criteria | (1) ydour 3al push w PR (2) yfachel ken test fachel (3) < 2 d9aye9 |
| Tests | PR fih test mkasser → ❌ a7mar; nsalla7ouh → ✅ a5dhar |

### P0-06 — Branch protection + awel PR kemel
| | |
|---|---|
| Objective | Ta3mel l cycle kemel: branch → commit → PR → review → merge |
| Explanation | **Branch** = nos5a mta3 l code tekhdem fiha bla ma tmass `main`. **PR** = talab "a9ra tabdili 9bal ma yod5ol". **Branch protection** = `main` ma ya9belch push direct. |
| Files | (settings GitHub) + tabdil sghir fi `README.md` |
| Dependencies | P0-05 |
| Expected result | PR merged, CI a5dhar, `main` m7miya |
| Acceptance criteria | (1) push direct l `main` yetrfedh (2) PR ma ynajjemch yetmerga ken CI a7mar (3) **enti** ta3mel l PR wa7dek (ana nwarrik les commandes, enti tchaghelhom) |
| Tests | Njarbou `git push origin main` → refused |

### P0-07 — PROJECT_MAP.md + docs/adr
| | |
|---|---|
| Objective | Carte 7ayya mta3 l projet + ADRs fi Git |
| Explanation | **PROJECT_MAP** = l kharita: chnoua kol fichier ya3mel w chkoun y3ayyet l chkoun. |
| Files | `PROJECT_MAP.md`, `docs/adr/ADR-001-...md`, `docs/adr/ADR-002-...md`, `BLUEPRINT.md` |
| Dependencies | P0-06 |
| Expected result | Docs lkol fi repo |
| Acceptance criteria | PROJECT_MAP fih 4 sections (but, dictionnaire, fichiers, qui appelle qui) |
| Tests | Teach-back: tfasserli l structure mta3 l repo bla ma tchouf l fichier |

## Tartib
```
P0-01 ─▶ P0-02 ─┬─▶ P0-03 ─┐
                └─▶ P0-04 ─┴─▶ P0-05 ─▶ P0-06 ─▶ P0-07
```

## Ta9yim Phase 0 (ekher l phase)
- Ta3mel PR kemel wa7dek, bla AI.
- Tfasser l far9 bin `merge` w `rebase`.
- Nkassrou CI 3amdan, w enti tsalla7ou.

## Understanding debt
(fergha — mode Learning)
