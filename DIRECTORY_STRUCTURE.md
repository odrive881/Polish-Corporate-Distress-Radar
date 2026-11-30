# Polish Corporate Distress Radar — Directory Structure

Companion to `AGENT_SPEC.md`. That document specifies what to build; this one specifies where every file goes. When in doubt about placement, this document wins. Do not invent new top-level directories without recording the decision in `docs/adr/`.

---

## 1. Full tree

Root holds the documents an agent reads on every task: `CLAUDE.md`, `AGENT_SPEC.md`, `DIRECTORY_STRUCTURE.md`. `docs/` holds reference material read for context rather than on every task: the business overview, the tool-selection rationale, ADRs, per-stage specs, and the glossary.

This is the authoritative tree. `AGENT_SPEC.md` §7 and `docs/TECHNICAL_ARCHITECTURE.md` §6 carry abridged copies for context; where they disagree with this file, this file wins.

```
.
├── AGENTS.md                          # one-line pointer to CLAUDE.md, for tool compatibility
├── CLAUDE.md                          # agent entry point — read first
├── AGENT_SPEC.md                      # what to build — read before implementing any stage
├── DIRECTORY_STRUCTURE.md             # where files go — read before creating any file
├── README.md
├── pyproject.toml
├── uv.lock
├── docker-compose.yml
├── .env.example
├── .github/
│   └── workflows/
│       └── ci.yml                     # lint, type-check, tests, leakage test, the offline extraction-eval gate (plan 0013)
│
├── docs/
│   ├── PROJECT_OVERVIEW.md            # functional view, numbered stages 1–12
│   ├── TECHNICAL_ARCHITECTURE.md      # tool selection and rationale
│   ├── adr/                           # architecture decision records, one file per decision
│   │   └── 0001-record-title.md
│   ├── plans/                         # numbered, per-stage build plans, written by /plan
│   │   └── 0001-short-title.md
│   ├── specs/                         # per-stage functional specs, one file per stage group
│   │   ├── acquisition.md
│   │   ├── parsing.md
│   │   ├── extraction.md
│   │   ├── features.md
│   │   └── models.md
│   └── glossary.md                    # Polish accounting/legal terms, PL/EN
│
├── prompts/
│   ├── extraction/
│   │   ├── going_concern_uncertainty_v1.md   # one per signal_type a model reads (plan 0013 step F)
│   │   ├── covenant_breach_v1.md
│   │   └── post_balance_sheet_event_v2.md    # a second version: dated and valued (decision 9)
│   └── CHANGELOG.md                   # what changed between prompt versions and why
│
├── evals/
│   └── text_signals/
│       ├── labelling_guide.md         # what each signal_type means to the labeller (plan 0013 step E)
│       ├── pages.jsonl                # the labelled pages' masked text, once (`make label-export`)
│       ├── rechecks.jsonl             # second, blind labellings of a share of pages: the labeller's consistency (plan 0013 decision 22)
│       ├── going_concern_uncertainty.jsonl   # hand-labelled golden set, one label per page
│       ├── covenant_breach.jsonl
│       └── results/                   # per signal: <prompt>__<model>.json or <rules>__rule.json; masking/ (plan 0013 step G)
│
├── config/
│   ├── segments/
│   │   ├── construction_sme_v1.yaml   # declarative universe spec
│   │   ├── construction_sme_v1_draw_v1.yaml  # list v3's draw: frame, runs, log hashes (plan 0019)
│   │   ├── construction_sme_v1_seed.yaml  # the hand-picked 17-entity seed, with status hints
│   │   ├── left_out_entities_v1.yaml  # entities the owner left out, with reasons: never imported, population `left_out` (plan 0014)
│   │   └── left_out_entities_v2.yaml  # v1 plus 0000924557 (PESEL in its notes, 2026-10-28); the current one
│   ├── alerts/
│   │   ├── alert_rules_v1.yaml        # L: alert thresholds and flags, versioned; the version is in every alert id (plan 0018 step D)
│   │   └── alert_rules_v2.yaml        # v1 with `filing_overdue` looking back one cycle only (owner, 2026-10-17); the current one
│   ├── mappings/
│   │   ├── canonical_chart.yaml       # the canonical chart of accounts
│   │   ├── msig_vocabulary.yaml       # procedural terms kept from MSiG notice text (ADR 0009)
│   │   ├── msig_notice_kinds.yaml     # rules typing a reduced MSiG notice (plan 0008 step F)
│   │   ├── pkd_crosswalk.yaml         # PKD 2007 <-> PKD 2025
│   │   ├── rdf_document_types.yaml    # observed RDF document types, A3 download scope
│   │   ├── size_class_inputs_v1.yaml  # which filed lines bound each size-class criterion (plan 0020)
│   │   ├── statement_introduction.yaml  # going-concern flags, employment, audit: where and how read (plan 0013)
│   │   ├── structure_catalog.yaml     # versions recognised but not mapped yet
│   │   ├── xsd_tolerances_v1.yaml     # XSD violations C1 tolerates outside what it reads (plan 0017 step E)
│   │   ├── unit_corrections_v1.yaml   # files reviewed as filed in the wrong unit, and the unit check's thresholds (plan 0023)
│   │   ├── sign_check_v1.yaml         # the balance-sheet lines that may be below zero; any other flags its file
│   │   └── structures/                # one file per XML structure version
│   │       ├── bodies/                # statutory element paths shared by versions
│   │       │   ├── jednostka_inna.yaml
│   │       │   ├── jednostka_mala.yaml
│   │       │   ├── jednostka_mikro_v1_2.yaml
│   │       │   └── jednostka_mikro_v1_3.yaml  # 1-3 and wariant 2 drop the G block
│   │       ├── full-2018-v1-0.yaml
│   │       ├── full-2018-v1-0-tys.yaml  # thousands twins: plan 0017 step D
│   │       ├── full-2018-v1-2.yaml
│   │       ├── full-2018-v1-2-tys.yaml
│   │       ├── full-2025-v1-3.yaml
│   │       ├── full-2025-v1-3-tys.yaml
│   │       ├── full-2025-w2-v1-0.yaml
│   │       ├── full-2025-w2-v1-0-tys.yaml  # CRWDE 13810
│   │       ├── micro-2018-v1-0.yaml
│   │       ├── micro-2018-v1-0-tys.yaml
│   │       ├── micro-2018-v1-2.yaml
│   │       ├── micro-2018-v1-2-tys.yaml
│   │       ├── micro-2025-v1-3.yaml
│   │       ├── micro-2025-w2-v1-0.yaml
│   │       ├── small-2018-v1-0.yaml
│   │       ├── small-2018-v1-2.yaml
│   │       ├── small-2018-v1-2-tys.yaml
│   │       ├── small-2025-v1-3.yaml   # a spec may bind more than one body (plan 0005 step D)
│   │       └── small-2025-w2-v1-0.yaml  # CRWDE 13818 (plan 0017 step B)
│   ├── xsd/                           # official MF/CRWDE XSDs, vendored (catalog.yaml)
│   ├── extraction/                    # text-signal engineering config (plan 0013)
│   │   ├── eval_gate_v1.yaml          # how far a change may fall below the accepted scores: 0, hold or improve (the default, EVAL_GATE_VERSION)
│   │   ├── eval_gate_v2.yaml          # v1 at 10 points, plus a paired test on the same pages (kept, not in use: owner, 2026-11-06)
│   │   ├── extractor_v1.yaml          # model, effort, prefilter, and the method (llm + prompt, or rule) per signal_type
│   │   ├── extractor_v2.yaml          # v1 with rules_v2 and prefilter_v2
│   │   ├── extractor_v3.yaml          # v2 with rules_v3
│   │   ├── extractor_v4.yaml          # v3 with post_balance_sheet_event_v2: dated and valued (decision 9)
│   │   ├── extractor_v5.yaml          # v4 with rules_v4
│   │   ├── extractor_v6.yaml          # v5 with prefilter_v3
│   │   ├── extractor_v7.yaml          # v6 with prefilter_v4 (the default, EXTRACTOR_VERSION)
│   │   ├── golden_sample_v1.yaml      # which pages go to the labeller: all selected, a fixed rejected sample
│   │   ├── golden_sample_v2.yaml      # the auditor reports' pages: whole reports, every modified opinion and a fixed draw
│   │   ├── golden_sample_v3.yaml      # the notes targeted at covenant_breach and key_customer_loss, and a hashed share of rejected pages (shelved)
│   │   ├── golden_sample_v4.yaml      # list v3's draw, the notes: stratified by extractor_v7's answers, labelled in draw order (plan 0013 K4)
│   │   ├── golden_sample_v5.yaml      # list v3's draw, the auditor reports: the same, modified opinions oversampled
│   │   ├── masking_exceptions_v1.yaml # evidence spans the owner cleared after `evidence_masked` flagged them, by hash only (2026-11-09)
│   │   ├── masking_exceptions_v2.yaml # v1 plus the 5 cleared after text run 070d4ea5 (2026-11-30)
│   │   ├── prefilter_v1.yaml          # lemma terms per signal_type; the file name is the prefilter_version
│   │   ├── prefilter_v2.yaml          # v1 with every page naming an opinion selected for opinion_type
│   │   ├── prefilter_v3.yaml          # v2 + the opinion sentence's own words ("zdaniem … sprawozdanie") for opinion_type
│   │   ├── prefilter_v4.yaml          # v3 + a continuation resolution ("uchwała … dalszej działalności") for continued_existence_vote (extractor_v7)
│   │   ├── rules_v1.yaml              # lemma rules for standard wording (opinion_type)
│   │   ├── rules_v2.yaml              # opinion_type from the auditor's report's section headings (KSB 700/705)
│   │   ├── rules_v3.yaml              # v2 + the audit firm's list number, for auditor change (never stored)
│   │   └── rules_v4.yaml              # opinion_type from the sentence stating the opinion, not headings; v3's audit_firm
│   ├── features/                      # feature-set definitions (plan 0010, ADR 0012)
│   │   ├── feature_set_v1.yaml        # features, families, inputs; the file name is the feature_set_version
│   │   ├── feature_set_v2.yaml        # v1 + the classical models' ratios (plan 0012)
│   │   ├── feature_set_v3.yaml        # v2 over line_items_v3
│   │   ├── feature_set_v4.yaml        # v3 + the statement's disclosures and the notes' signals (plan 0013)
│   │   ├── feature_set_v5.yaml        # v4 + the auditor reports: opinion, auditor change, emphasis (plan 0013)
│   │   ├── feature_set_v6.yaml        # v5 + the latest auditor report's age (plan 0013)
│   │   ├── feature_set_v7.yaml        # v6 + the statutory size class, `size_class` (plan 0020 decision 9)
│   │   ├── feature_set_v8.yaml        # v7 with the Art. 233 tripwire read from equity, ksh_tripwires_v2 (plan 0023)
│   │   ├── line_items_v1.yaml         # ratio inputs → chart code, per form and income-statement variant
│   │   ├── line_items_v2.yaml         # v1 + the result on sales
│   │   ├── line_items_v3.yaml         # v2 + the 2025 calculation-variant revenue line
│   │   └── line_items_v4.yaml         # v3 + the revaluation reserve and the write-offs from net profit
│   ├── models/                        # classical models' published coefficients, cited (plan 0012)
│   │   ├── altman_z2_2000.yaml        # Altman Z'', from Altman (2000)
│   │   ├── backtest_v1.yaml           # inputs pinned by hash, horizons, test years, minimum events
│   │   ├── backtest_v2.yaml           # v1 on feature_set_v4, plus the going-concern flag (plan 0013)
│   │   ├── backtest_v3.yaml           # v2 on feature_set_v5, the regression unchanged (plan 0013)
│   │   ├── backtest_v4.yaml           # v3 on feature_set_v6 (plan 0013)
│   │   ├── backtest_v5.yaml           # generation 3 and the acquisition-complete population (plan 0015)
│   │   ├── backtest_v6.yaml           # v5 on the 2026-10-13 label set and population (plan 0014)
│   │   ├── backtest_v7.yaml           # v6 on the statements plan 0017 made readable
│   │   ├── backtest_v8.yaml           # v7 on the 2026-10-16 label set and population (plan 0014)
│   │   ├── backtest_v9.yaml           # v8 on label v3 and the 2026-10-19 population (plan 0022)
│   │   ├── backtest_v10.yaml          # v9 weighted over list v3's draw, on feature_set_v8; pins unset (plan 0019 step G)
│   │   └── poznan_2004.yaml           # the Poznań model, Hamrol, Czajka, Piechocki (2004)
│   ├── labels/
│   │   ├── outcome_labels_v1.yaml     # label parameters; the file name is the label_version
│   │   ├── outcome_labels_v2.yaml     # v1 + lag allowance, petition expiry (plan 0009)
│   │   ├── outcome_labels_v3.yaml     # v2 over taxonomy v2 and notice kinds v2, which it names (plan 0022)
│   │   └── outcome_labels_v4.yaml     # v3 over taxonomy v3 and notice kinds v3: art. 25a initiations (plan 0024)
│   └── statutory/
│       ├── size_thresholds.yaml       # UoR size-class thresholds per regime, dated, each value cited (plan 0020)
│       ├── ksh_tripwires.yaml         # Art. 233 / Art. 397 ratios, dated (version 1: feature sets v1–v7)
│       ├── ksh_tripwires_v2.yaml      # version 2: a negative equity triggers, a negative capital nulls
│       ├── filing_deadlines.yaml      # UoR approval + filing deadlines, COVID-era extensions, dated
│       └── procedure_taxonomy.yaml    # source event → event type → §4.6 class, dated by statute
│
├── src/
│   └── distress_radar/                # the installable package — see §2
│       ├── __init__.py
│       ├── settings.py                # typed runtime settings (.env)
│       ├── errors.py                  # L: Sentry, off without SENTRY_DSN; events scrubbed to a whitelist (plan 0018 step H)
│       ├── warehouse.py               # Parquet datasets under WAREHOUSE_DIR (ADR 0008)
│       ├── reproducibility.py         # layout-independent dataset digests, compared by `make reproduce` (plan 0021)
│       ├── labels.py                  # label config, label sources, the label-set freeze (plan 0008)
│       ├── transform_project.py       # runs/audits the SQLMesh project from Python (ADR 0010)
│       ├── methodology.py             # K: the methodology report's figures, from the publish database (plan 0016 step G)
│       ├── publish.py                 # K: the publish boundary: aggregates, small cells suppressed, no identifier (plan 0016 step F)
│       ├── acquisition/
│       ├── parsing/
│       ├── extraction/
│       ├── features/
│       ├── models/
│       ├── alerts/
│       ├── monitoring/
│       ├── api/
│       └── explorer/
│
├── transform/                         # SQLMesh project (ADR 0010)
│   ├── config.py                      # gateways (local: DuckDB + Postgres state; test: in-memory)
│   ├── external_models.yaml           # columns of the ext.* views over Parquet and Postgres
│   ├── models/
│   │   ├── staging/                   # parsed_documents_current, legal_events_canonical, outcome_label_grid
│   │   ├── marts/                     # dq_mart, dq_mart_coverage, outcome_labels (+ exclusions, event coverage)
│   │   └── quarantine/                # quarantine — the current set, not the log
│   ├── audits/                        # custom SQLMesh audits, non-blocking (Dagster reports them)
│   └── tests/                         # SQLMesh unit tests, YAML fixtures (make transform-test)
│
├── dagster_defs/
│   ├── __init__.py
│   ├── assets/                        # one module per stage group, mirrors src/
│   │   ├── acquisition.py
│   │   ├── legal.py                   # plan 0008: A4 sources → legal_events
│   │   ├── labels.py                  # plan 0008: SQLMesh label models, audits, frozen label set
│   │   ├── parsing.py
│   │   ├── dq.py                      # E3/F: SQLMesh DQ models, audits as asset checks
│   │   ├── extraction.py              # plan 0013: notes and auditor reports → text_signals, text_coverage; its own job
│   │   ├── features.py
│   │   ├── models.py                  # plan 0012: the backtest asset, its own job, run by hand; scores and score_intervals (plan 0021)
│   │   ├── alerts.py                  # plan 0018 step D: the alerts asset; the alerting job follows features and scoring
│   │   ├── monitoring.py              # plan 0018 steps F and G: drift and realised calibration; plan 0021: score shift; the monitoring job follows scoring
│   │   └── publish.py                 # plan 0016 step F: the public site's database, its own job, run by hand
│   ├── checks/                        # asset checks — accounting identities, leakage guard
│   ├── partitions.py
│   ├── jobs.py                        # plan 0018 step C: every job, so sensors can name them
│   ├── schedules.py                   # plan 0018 step C: the nightly registry check, the RDF re-search queue; all ship stopped
│   ├── sensors.py                     # plan 0018 step C: registry check or import → features → scoring; the retry after a maintenance page; all ship stopped
│   ├── definitions.py                 # Dagster Definitions entry point
│   ├── reproduce.py                   # plan 0021: `make reproduce`, the offline chain run twice into scratch copies, compared
│   └── dagster.yaml                   # plan 0018 step B: the instance's settings, copied into DAGSTER_HOME by `make orchestrate`
│
├── notebooks/                         # marimo, .py format only
│   ├── exploration/
│   └── labelling/
│       └── golden_set.py              # the owner labels the local queues, one per golden sample (plan 0013 step E)
│
├── app/                                # Streamlit internal explorer, local only (`make app`; plan 0016 step E)
│   ├── Home.py                         # served models, the latest month-end's counts
│   └── pages/
│       ├── 1_Company.py                # profile, scores, out-of-time history, source-linked statements
│       ├── 2_Peers.py                  # probabilities by PKD division, as distributions
│       ├── 3_Watchlists.py
│       └── 4_Alerts.py                 # plan 0018 step E: open alerts, watchlists first; acknowledge
│
├── site/                               # Evidence public dashboard: aggregates only (`make site`; plan 0016 step F)
│   ├── package.json                    # Evidence pinned; package-lock.json from the first `make site`
│   ├── evidence.config.yaml
│   ├── pages/                          # index, data-quality, coverage, backtest
│   └── sources/
│       └── publish/                    # connection.yaml and one query per table; publish.duckdb built, never committed
│
├── report/                             # Quarto methodology report (`make report`; plan 0016 step G)
│   └── methodology.qmd                 # rules in prose; figures included from _figures/, generated, never committed
│
└── tests/
    ├── acquisition/
    ├── parsing/
    ├── extraction/
    ├── features/
    │   ├── test_feature_config.py      # feature set and line-item map load checks
    │   ├── test_statutory.py           # KSH tripwires, filing deadlines across their dates
    │   ├── test_panel.py               # filed-wins, corrections, fills, quarantine switch
    │   ├── test_feature_definitions.py # each family on hand-computed values
    │   ├── test_asof_assembly.py       # the grid, the pivot, the contract, equal bytes
    │   ├── test_asof_assembly_integration.py  # the build against a real manifest schema
    │   ├── test_coverage.py            # the row's form, shares by family and form
    │   ├── test_feature_assets.py      # the features group, job and checks
    │   └── test_leakage.py             # §9.1 of AGENT_SPEC.md — blocking
    ├── models/
    │   ├── frames.py                   # synthetic feature_store and label-set frames
    │   ├── test_dataset.py             # the join, the target, censored rows counted, regime not a feature
    │   ├── test_splits.py              # purged folds, labels settled by each test year — blocking
    │   ├── test_classical.py           # complete cases, fold-fitted ranks, a score mapped to a probability
    │   ├── test_baselines.py           # published coefficients and zones; a model its feature set can't feed
    │   ├── test_gbm.py                 # nulls never filled, the inner year inside training, the gates
    │   ├── test_survival.py            # the target agrees with the labels, purged by month, 1 − ∏ survival
    │   ├── test_explain.py             # values sum to the score, importance, nothing per-row in the report
    │   ├── test_champion.py            # synthetic results that pass, fail each condition, or fall short
    │   ├── test_report_generation3.py  # the entity-disjoint run, events per list, the report's new sections
    │   ├── test_population.py          # the acquisition-complete rule, its pin, the report's section
    │   ├── test_weighted_backtest.py   # weights from a draw, weighted metrics, the stratified bootstrap, every basis
    │   ├── test_evaluation.py          # hand-computed metrics, bootstrap, the report's bytes
    │   ├── test_weights.py             # an integer weight is a repeated row: metrics, reliability, the regression
    │   ├── test_registry.py            # the four identifiers, a dirty tree refused
    │   ├── test_registry_generation3.py  # generation 3's parameters, tuning child runs, versions and aliases
    │   ├── test_serving.py             # the alias rule, a loaded version reproduces its fold, drivers, predictions written
    │   ├── test_scoring.py             # population, risk set, incomplete inputs, exclusions, metadata, in-sample refused
    │   ├── test_scores_store.py        # a rerun adds nothing, not-scored rows, exclusions, the training eve (integration)
    │   └── test_backtest_asset.py      # the models group and its hand-run job
    ├── api/
    │   └── test_api.py                 # envelope and disclaimer, localhost, a stale version refused, each route
    ├── explorer/
    │   ├── sources.py                  # synthetic explorer sources
    │   ├── test_data.py                # history out-of-time, status, peers as distributions, documents
    │   └── test_pages.py               # every page runs (AppTest) and carries the disclaimer
    ├── transform/                      # SQLMesh boundary and Dagster DQ wiring (pytest side)
    ├── fixtures/                       # golden XML/PDF documents for mapping tests
    │   └── legal/                      # redacted KRS extracts, reduced MSiG notices (plan 0008)
    ├── test_methodology.py             # figures from the publish database, printed as the backtest report prints them
    ├── test_publish.py                 # suppression, pooled cells as the backtest builds them, nothing identifying, the pages' queries
    └── conftest.py
```

---

## 2. `src/distress_radar/` in detail

```
src/distress_radar/
├── acquisition/
│   ├── base.py                 # shared rate limiter, hishel cache config, tenacity policy
│   ├── models.py                # Pydantic models for raw source responses
│   ├── raw_store.py             # B1 — content-addressed object store, sidecars
│   ├── manifest.py              # B2 — Postgres manifest (filing_index, quarantine_events, ...)
│   ├── universe_discovery.py    # A1
│   ├── sampling.py              # A1: a list's draw from its spec (permutation of a frame, or a checked systematic run log) and each company's π (plan 0019)
│   ├── regon_client.py          # A2 — zeep SOAP wrapper, session/token handling
│   ├── document_retrieval.py    # A3
│   ├── har_import.py            # A3, manual tier (HAR captures)
│   ├── report_import.py         # A3, manual files tier: hand-downloaded auditor reports, listed dates
│   ├── script_import.py         # A3, scripted downloads tier: the PAD script's listings and ZIPs (plan 0014; inbox RDF_SCRIPT_INBOX, gitignored)
│   ├── rdf_queue.py             # A3: the re-search queue for the owner's script, KRS numbers only (plan 0018 step C; RDF_QUEUE_DIR, gitignored)
│   ├── redaction.py             # invariant 6: signer data, file names, PDF metadata out before storing (ADR 0009)
│   ├── office_metadata.py       # invariant 6: the people office files' metadata names (OOXML, ODF, RTF, OLE), out (ADR 0009 fourth addendum)
│   ├── redaction_migration.py   # re-store objects under the current redaction; the store-wide scan
│   ├── personal_data_scan.py    # pre-commit scan of staged files (`make hooks`)
│   ├── krs_extract.py           # A4 — full KRS extracts (open KRS API), redacted, content-addressed
│   ├── msig_client.py           # A4 — MSiG notices, reduced to person-free records at fetch time
│   ├── availability.py          # A4 — probes whether the KRS API and MSiG answer again, person-free (plan 0018)
│   └── reference_data.py        # A5
│
├── parsing/
│   ├── containers.py            # C1 — unwrap stored downloads (ZIP, signature envelopes)
│   ├── version_detection.py     # C1
│   ├── xsd_validation.py        # C1 — offline, against config/xsd/
│   ├── xsd_tolerances.py        # C1 — which violations a file may carry and still parse
│   ├── unit_plausibility.py     # E2 — files whose balance sheet, reported twice, is about 1,000 off (plan 0023)
│   ├── sign_plausibility.py     # E2 — files with a balance-sheet line below zero the forms allow none on
│   ├── xsd_inventory.py         # statutory line items an XSD declares (coverage tests)
│   ├── canonical_schema.py      # typed canonical chart, mirrors config/mappings/canonical_chart.yaml
│   ├── legal_taxonomy.py        # typed config/statutory/procedure_taxonomy.yaml, dated lookups
│   ├── msig_notice_kinds.py     # types reduced MSiG notices (config/mappings/msig_notice_kinds.yaml)
│   ├── legal_events.py          # KRS extracts + MSiG notices → legal_events, linking, dedup groups
│   ├── legal_acceptance.py      # seed acceptance: each status hint found in legal_events
│   ├── mapping_engine.py        # C2 — reads config/mappings/structures/*.yaml
│   ├── statements.py            # C1 + C2 for one stored download, no I/O
│   ├── statement_introduction.py  # the introduction's disclosures → statement_disclosures (plan 0013)
│   ├── accounting_identities.py # E2 — identity rules and grading, pure functions
│   ├── restatements.py          # restatement_events from the facts; a copy built from older facts is stale
│   ├── size_class.py            # entity_size_class_history: the statutory size class, exact where decidable (plan 0020)
│   ├── contracts.py             # E1 — Pandera schemas for C2 output
│   ├── manifest.py              # parsed_documents (Postgres)
│   └── pdf/
│       ├── router.py            # C3 tier selection
│       ├── pymupdf_extractor.py
│       ├── docling_extractor.py
│       └── vision_llm_extractor.py
│
├── extraction/
│   ├── page_text.py             # G1 — embedded attachments, PDF text layer per page (plan 0013)
│   ├── masking.py               # G1 — person names, PESEL, contacts masked (ADR 0009, third addendum)
│   ├── preprocessing.py         # G1 — spaCy sentences and lemmas, lemma prefilter (config/extraction/)
│   ├── golden.py                 # G3 — labelling queues (notes; whole auditor reports), golden rows, export, masking check of evals/
│   ├── label_queue.py            # G3 — builds every sample's queue from the stores, exports them to evals/, reviews a stratified queue (make label-*)
│   ├── schemas.py                # G2 — output schemas and response models, kept and discarded answers
│   ├── rules.py                  # G2 — lemma or heading rules (config/extraction/rules_*.yaml)
│   ├── response_store.py         # G2 — responses stored by request hash, replayed (decision 3)
│   ├── extractor.py              # G2 — constrained LLM call, evidence check, sync and batch transports
│   ├── text_signals.py           # G — the text_signals and text_coverage datasets, the masking check
│   ├── auditor_reports.py        # G — auditor_reports: each report's opinion, and whether its firm changed
│   ├── contracts.py              # Pandera contracts for all three
│   ├── manifest.py               # text_extractions (Postgres): first run per file and pipeline
│   ├── eval_harness.py           # G3 — scores against evals/text_signals/, the gate in make check
│   └── eval_run.py               # G3 — make eval (runs the extractors on the golden set), make eval-accept, make eval-errors
│
├── features/                     # H, in Python with in-process DuckDB (ADR 0012)
│   ├── config.py                 # typed config/features/ (feature set, line-item map), cross-checked
│   ├── statutory.py              # typed KSH tripwires and filing deadlines, dated lookups
│   ├── panel.py                  # point-in-time financial panel: filed-wins rule, quarantine switch
│   ├── asof_assembly.py          # H1 — the grid, assembly, the feature_store dataset
│   ├── contracts.py              # Pandera contract for feature_store, built from the feature set
│   ├── coverage.py               # non-null shares by family and statement form (asset check)
│   ├── leakage.py                # H2 — §9.1 check and the per-family truncation check
│   └── feature_definitions.py    # one function per feature family, §6H
│
├── models/
│   ├── dataset.py                 # feature_store joined to one frozen label set, the binary target
│   ├── splits.py                  # purged expanding-window folds and their per-fold report
│   ├── population.py              # entities whose acquisition is complete (plan 0015 decision 10)
│   ├── weights.py                 # a weighted backtest's 1/π and bootstrap strata, from universe_draws (plan 0019 step D)
│   ├── baselines.py               # Altman, Polish discriminant models: config/models/ loader
│   ├── classical.py               # logistic regression
│   ├── evaluation.py              # metrics, entity bootstrap, reliability, the n/a rule per cell
│   ├── backtest.py                # every model on every fold, horizon and run (main, no_regime, entity_disjoint)
│   ├── report.py                  # the backtest report as generated Markdown
│   ├── gbm.py                     # LightGBM: nulls kept, inner validation year, gated Optuna, Platt
│   ├── survival.py                # discrete-time hazard model, survival forest, IPCW metrics
│   ├── explain.py                 # SHAP per fold: global importance; per-row values to model_explanations/, local only
│   ├── champion.py                # the champion rule: paired entity bootstrap, AUC margin, event floor
│   ├── registry.py                # MLflow runs with the four identifiers; registered versions per horizon
│   ├── serving.py                 # the served version (champion, else incumbent), a scorer per kind, top_drivers
│   ├── scoring.py                 # the latest month-end: who is scored, why the rest are not, each row's metadata
│   ├── drivers.py                 # how a score's drivers moved since the version's previous score (plan 0021)
│   ├── intervals.py               # 90% score intervals: entity-bootstrap refits of the served regression (plan 0021)
│   └── scores_store.py            # Postgres scores_history, scoring_exclusions, score_intervals and watchlists
│
├── alerts/                        # L: what changed, for whom (plan 0018 step D); local only
│   ├── rules.py                   # the five rules over point-in-time scores, features and searches; deterministic ids
│   └── store.py                   # Postgres alerts: idempotent inserts, acknowledgements kept
│
├── monitoring/                    # L: the served model's drift and calibration (plan 0018 steps F and G); local only
│   ├── drift.py                   # Evidently, telemetry off; reference = the served fold's training rows; ids normalised
│   ├── score_shift.py             # the latest month-end's scores against the previous one's: PSI, KS, quartiles (plan 0021)
│   └── realised.py                # stored scores against outcomes, once each cohort is settled; Brier, reliability
│
└── api/                           # J: read-only scores API, 127.0.0.1 only (plan 0016 step D)
    ├── main.py                    # app factory; served versions resolved at startup; `make api`
    ├── routes/
    │   ├── companies.py
    │   ├── scores.py              # also /meta
    │   ├── watchlists.py
    │   └── alerts.py              # plan 0018 step E: GET /alerts, read-only
    ├── schemas.py                 # the envelope: data, served versions, disclaimer
    ├── deps.py                    # per-request connection, served versions, envelope
    └── db.py

src/distress_radar/explorer/       # K: what the Streamlit pages show, as frames, testable without Streamlit
└── data.py                        # sources, out-of-time score history, current status, peers, documents
```

Subfolder names match the stage groups in `AGENT_SPEC.md` §6 exactly (acquisition = A, parsing = C, extraction = G, features = H, models = I, api = J, alerts and monitoring = L). This is intentional and must be preserved: an agent implementing a stage should never need to guess which folder it belongs in.

Two modules sit at the package root because every stage uses them: `settings.py` (typed runtime settings from the environment) and `warehouse.py` (derived Parquet datasets under `WAREHOUSE_DIR`, ADR 0008). `errors.py` sits there for the same reason: the pipeline's runs and the API both report through it. `labels.py` sits there too: outcome labels are built in SQLMesh (stage F), so there is no stage folder for their parameters and the label-set freeze (plan 0008).

---

## 3. Placement rules

Use this table before creating any new file. If a file doesn't clearly fit one row, stop and ask rather than guessing.

| If the file... | Goes in | Not in |
|---|---|---|
| Calls an external HTTP/SOAP source | `src/distress_radar/acquisition/` | `dagster_defs/` |
| Parses or validates a document format | `src/distress_radar/parsing/` | `transform/` |
| Calls an LLM or NLP model | `src/distress_radar/extraction/` | `dagster_defs/` |
| Computes a feature from canonical data | `src/distress_radar/features/` (ADR 0012) | `transform/` |
| Trains, calibrates, or registers a model | `src/distress_radar/models/` | `dagster_defs/` |
| Serves an HTTP endpoint | `src/distress_radar/api/` | `app/` |
| Declares a Dagster `@asset`, `@asset_check`, schedule, or sensor | `dagster_defs/` | `src/` |
| Is a SQL transformation on already-canonical data | `transform/` | `src/distress_radar/parsing/` |
| Is a data-quality assertion on a SQLMesh model | `transform/audits/` (non-blocking; ADR 0010) | `dagster_defs/checks/` |
| Tests a SQLMesh model's logic on fixtures | `transform/tests/` (YAML) | `tests/` |
| Runs or inspects the SQLMesh project from Python | `src/distress_radar/transform_project.py` | `dagster_defs/` |
| Is a mapping table, threshold, or taxonomy that changes by legislation, not by engineering | `config/` | hardcoded in `src/` |
| Is a Streamlit page | `app/` | `site/` |
| Is a public static chart/table definition | `site/` | `app/` |
| Is exploratory and not part of the production graph | `notebooks/` | `src/` |
| Is a hand-labelled evaluation example | `evals/` | `tests/fixtures/` |
| Is a golden document used to test parsing logic | `tests/fixtures/` | `evals/` |
| Records why a tool or pattern was chosen | `docs/adr/` | code comments |
| Is a numbered, stage-by-stage build plan | `docs/plans/` | `docs/specs/`, conversation-only |
| Is a versioned LLM prompt | `prompts/` | inline in `src/distress_radar/extraction/` |

### `AGENTS.md` and `CLAUDE.md`

`CLAUDE.md` at the repo root is the single agent entry point: invariants, locked stack, directory map, domain vocabulary. `AGENTS.md` exists only as a one-line pointer to it, so tools that look for that filename still resolve. Never duplicate content between them — if both describe the same rule and they drift, agents get contradictory instructions.

### The core boundary

`src/` holds framework-agnostic logic — importable and testable without Dagster, SQLMesh, Streamlit, or Evidence running. `dagster_defs/` holds only orchestration wiring: it imports functions from `src/` and wraps them as assets, checks, schedules, and sensors. If a function only makes sense when Dagster is running, it belongs in `dagster_defs/`, not `src/`. If it can be called from a plain Python script or a test with no orchestrator present, it belongs in `src/`.

`config/` holds data, not code. The test for whether something belongs in `config/` rather than `src/`: does it change because a law or regulation changed, or because engineering logic changed? Statutory thresholds, KSH ratios, XML structure mappings, and the PKD crosswalk all change on legislative or Ministry timelines — they are YAML, reviewable in a diff, never Python constants.

---

## 4. `src/` layout requirement

`src/distress_radar/` uses the **src layout**, not the flat layout. The package lives under `src/`, not at the repo root next to `pyproject.toml`.

This is a functional requirement, not a style preference: it prevents the package from being importable via the working-directory path trick that Python applies by default. Without `src/`, running `pytest` from the repo root can silently succeed by importing the raw source tree even if the package was never actually installed — hiding real packaging bugs (a file missing from the manifest, a broken entry point, a bad dependency declaration). With `src/`, the package is only importable after `uv pip install -e .`, so tests and agent-run scripts are forced through the same install path a real deployment uses.

`pyproject.toml` must declare:

```toml
[tool.uv]
package = true

[tool.hatch.build.targets.wheel]
packages = ["src/distress_radar"]
```

Import as `from distress_radar.acquisition import regon_client`, never via relative path manipulation or `sys.path` edits.

---

## 5. Naming conventions

- **Modules:** `snake_case.py`, named after what they do, not the tool they use — `document_retrieval.py`, not `httpx_client.py`.
- **Stage prefixes in comments, not filenames:** reference `# A3` or `# implements stage C2` inside docstrings/comments so the mapping to `AGENT_SPEC.md` is traceable, but don't put stage codes in filenames themselves.
- **Config files:** match the thing they configure — `size_thresholds.yaml`, not `config1.yaml`.
- **XML structure mapping files:** `<form>-<namespace-year>[-w<wariant>]-v<schema-version>[-tys].yaml`, e.g. `full-2018-v1-2.yaml`, `full-2018-v1-2-tys.yaml`, `full-2025-w2-v1-0.yaml`. The filename must be independently sufficient to identify which Ministry structure it maps, so it carries the schema version (`wersjaSchemy`) as well as the namespace year: one namespace can hold several schema versions (plan 0004, ADR 0005). `-w<n>` marks a CRWDE wariant, `-tys` the thousands-of-złoty twin.
- **ADRs:** `docs/adr/NNNN-short-title.md`, sequential, never renumbered or deleted after merge — superseded ADRs are marked superseded in their own text, not removed.
- **Build plans:** `docs/plans/NNNN-short-title.md`, sequential, one file per requested stage plan, never overwritten — mirrors the ADR numbering convention.
- **Eval sets:** `evals/text_signals/<signal_type>.jsonl`, matching the `signal_type` enum in `AGENT_SPEC.md` §5 exactly — `going_concern_uncertainty.jsonl`, not `going_concern.jsonl`. Each holds one label per page; the pages' masked text is in `pages.jsonl` beside them, once (plan 0013 step E).
- **Prompts:** `prompts/extraction/<signal_type>_v<n>.md`, using the same `signal_type` enum so prompt and eval set pair unambiguously.
- **Tests:** mirror the `src/` path — `tests/parsing/test_mapping_engine.py` tests `src/distress_radar/parsing/mapping_engine.py`.

---

## 6. Rules for adding new files

1. **Check §3 first.** If the file's purpose maps cleanly to an existing row, place it there without asking.
2. **New stage submodules** (e.g. a new PDF extraction tier) go inside the existing stage folder, not in a new top-level directory.
3. **New top-level directories require an ADR.** Write `docs/adr/NNNN-add-<name>-directory.md` explaining what it holds and why none of the existing directories fit, before creating it.
4. **Never create a second location for the same kind of thing.** If a mapping table already lives in `config/mappings/`, a new one of the same kind goes there too — do not start a parallel `mappings/` folder inside `src/`.
5. **Notebooks never get imported.** If exploratory code in `notebooks/` proves useful, promote it by rewriting it as a proper module in `src/`, not by importing the notebook.
6. **Generated artifacts are never committed** except: golden fixtures (`tests/fixtures/`), golden eval sets (`evals/`), and rendered ADRs/specs/plans (`docs/`). Model weights, MLflow run data, Parquet outputs, and rendered site builds are gitignored.
