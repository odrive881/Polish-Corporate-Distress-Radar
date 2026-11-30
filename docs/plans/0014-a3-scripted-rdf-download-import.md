# 0014 — A3: importing the scripted RDF downloads

**Stage:** A3 (AGENT_SPEC §6A), B (raw persistence); PROJECT_OVERVIEW stage 3.
- **Invariants:** 1 (point in time: the listed "Data dodania" is `known_from`), 2 (raw immutability, with its
  one exception: redaction before hashing), 3 (lineage), 4 (no silent loss), 5 (idempotence), 6 (legal entities
  only).
- **ADRs:** 0013 (accepted 2026-10-06: the route), 0007 (its limits), 0009 and its addenda (redaction, file
  names as tokens).
- **Output:** `filing_index` rows and stored documents for any entity the owner's Power Automate Desktop (PAD)
  script has downloaded, through the same parsing stages as today.

**Order:** after ADR 0013's decision. It does not wait for plan 0013 (Phase 7). A1 is the owner's
Rejestr.io list (ADR 0014, accepted 2026-10-06), loaded in step 0.

## Status: active (2026-10-18): owner decisions 1–6 accepted as recommended; steps 0 and B–D built, step F's docs written; list v1 imported three times (2026-10-09, 2026-10-13 and 2026-10-16, Progress) and everything downstream rebuilt, up to `backtest_v8`; list v2's distress group imported and parsed once (2026-10-17), its legal sources and labels rebuilt by the night of 2026-10-19 (plan 0018) and label v3 (plan 0022), and the models retrained on them (`backtest_v9`); list v2's random group superseded by list v3's (plan 0019); what list v2 can bring to the champion rule's event floor in § "Events" (2026-10-18), and how the rule reads it decided the same day (option (a): unweighted, a promotion provisional); deferred by the owner (2026-10-20): the script writing every tab of an expanded row and re-searching list v1's unsearched companies; the second import's two importer questions decided (owner, 2026-10-23: items 3 and 4 below); list v3's random group imported and parsed (2026-10-28, Progress), its legal sources fetched and labels rebuilt (label v4, plan 0024, 2026-11-03), features rebuilt on `feature_set_v6` (2026-11-03); list v3's distress group's first delivery imported and parsed, features rebuilt on `feature_set_v8` (2026-11-09, Progress); the `text` job run once over everything imported, and features rebuilt on it (2026-11-09, Progress); list v3 group A's auditor reports imported, read and in the features (2026-11-13, Progress); the 87 companies the script listed found with 0 rows re-searched, imported and parsed, features rebuilt (2026-11-17, Progress); their notes read by the `text` job and features rebuilt on them (2026-11-30, Progress); open: group A's 10 not searched, step A's field-by-field comparison and step E on the seed

### Where this stands (2026-11-17, the 87 re-searched and imported): pick up here

- **Last delivery imported:** `E:\missing_docs_download_run3` (2026-11-17, run `2d19d819`): the script's
  re-search of the 87 companies the 2026-11-09 delivery listed as found with 0 rows (51 bankrupt, 36 in
  liquidation), searched 2026-11-16 and 11-17. All 87 found, all listing rows: the zero-row fault did not recur.
  Its numbers are in § "Progress". Group A's 10 not yet searched are still not searched.
- **Still incomplete after it:** 21 of the 87 have their latest search incomplete: 9 with a correction pair
  listing only its second tab (ZIP held back, item 1), and 12 whose searches kept stopping (the folder's
  `queue.txt`): 24 rows without a file, and 4 (0000099462, 0000117646, 0000351877, 0000564298) listing fewer
  rows than the page showed. One row refused: 0000725296's 2025 closing statement, period end, preparation and
  submission all 2025-11-07 (the importer requires submission strictly after period end; its 8 earlier
  filings are stored).
- **In the stores (2026-11-30):** 1,497 entities in `entity_master`, 1,063 in `filing_index`, 1,060 with
  canonical facts (1,443,830 rows). Label set `d4e5f58c…` (`outcome_labels_v4`, frozen 2026-11-10), still
  without the 4 drawn companies. `text_signals` from run `473f8f72` (`extractor_v7`, 2026-11-30), every stored
  statement's notes read. `feature_store` on `feature_set_v8` (run `cebdbb29`; 164,263 rows, 1,497 entities;
  `leakage` passed).
- **The event floor (readiness notebook, 2026-11-17):** 569 drawn companies included (504 on 2026-11-09); at
  12 months 106 events in the main run and 83 in `no_regime`, at 24 months 93 and 65: every run reaches the
  champion rule's 50. The groups' included shares now differ by 5.4% (45% on 2026-11-10).
- **Scoring is paused by design (since 2026-11-02):** the served models were trained on a `feature_set_v6` build
  whose hash no longer matches the store, so scheduled `scoring` refuses. It resumes with the models
  `backtest_v10` trains (plan 0019 step G).
- **Next, in order:** the nightly (or the legal steps by hand) freezes a label set holding the 4 drawn companies not
  yet in it; the script's search of group A's 10, 0000286847's statements, the 12 stopped companies and the
  drawn companies still held back with only one tab listed (item 1 below); the owner's `weights.nonresponse`
  decision; then `backtest_v10`'s pins (plan 0019).

### Where it stood after list v1 and list v2's distress group (2026-10-16, with the distress group added 2026-10-17 and its events 2026-10-18)

**The process, each time the owner hands over a new delivery** (README § "Manual RDF capture", "Scripted
downloads", has the commands): put `outages.csv` in the folder first, import with `rdf_script_import` pointed at
the folder, parse, fetch the legal sources, rebuild labels, features and DQ, then, if the backtest is to be
re-run, record a new `backtest_v<n>` before running it. Record each round's counts in § "Progress".

**Where the data is (after the 2026-10-16 round):**

- **Last delivery imported:** the owner's folder `E:\financial_statements 16.10.2026` (the whole listing so
  far, not only the new downloads), read in place (`/mnt/e/...` from WSL, the asset's `inbox` config); nothing
  from it is copied into the repository. Its `documents.csv` (2,499 rows, 533 entities), `entities.csv`
  (1,107 searches) and, from the next import on, `outages.csv` (both known spans, written 2026-10-16) are
  stored raw. The script was still on list v1 (2 of its entities are also on list v2).
- **Imported so far:** 402 entities had canonical facts after this round (17 seed, the rest list v1), 503 since
  list v2's distress group (2026-10-17, item 5); the import skips entities with fewer than three filed years
  (134 in the last round) until a later listing has three.
- **Legal sources:** `krs_extracts` and `msig_notices` fetched for all 609 entities then in `entity_master` on
  2026-10-16 (40 min and 1 h 21 min; each run fetches every entity). Not yet for the distress group's 197 new
  entities: the first nightly run (2026-10-18) met a maintenance page on both sources and recorded nothing
  (plan 0018, § "First night"). Everything below is still on the 609.
- **Labels:** `outcome_labels_v2`, label set `fd867aa80a4d…` (111,088 rows), frozen 2026-10-16.
- **Features:** `feature_set_v6`, rebuilt 2026-10-16; `leakage` passed.
- **Backtest:** `backtest_v8` (`config/models/backtest_v8.yaml`, commit `070861d`): v7 with only the label set
  and the population pinned anew. Population 370 entities (seed 17, list v1 353), 20 ever in distress, 22
  events per horizon. The champion rule promotes nothing (at most 10 paired events; it needs 50), so
  `logistic_regression` stays the served incumbent (no version holds `champion`). The default `BACKTEST_VERSION` was `backtest_v8` from plan 0018 decision 9
  (2026-10-17; `backtest_v9` since 2026-10-19, plan 0022); v8 was first run with the variable set. Report: `WAREHOUSE_DIR/reports/backtest/backtest_v8.md`.
- **Scoring:** re-run on `backtest_v8`'s population and served version 5 (plan 0016, § "Progress"): 242
  scored and 113 with inputs incomplete per horizon.
- **Not re-run:** text signals (no new auditor reports came in this round).

**Open, the owner's (in order of what they unblock):**

1. **The script writes only an expanded row's first tab.** 34 ZIPs of correction groups are held, and 31
   entities are left out of the backtest for it (`statements_held_back`). *2026-11-06:* still so; list v3's group A added 18 held
   ZIPs, and 26 of list v3's drawn companies are out of `backtest_v10`'s population for it.
2. **72 list v1 companies have no search** (`rdf_not_searched`; 179 before the 2026-10-16 round), most
   searched only during an outage (2026-10-08, or 2026-10-13 evening). Re-searching them adds list v1's
   missing events; the distress group's 88 (item 5) are likely to add more (§ "Events" below).
3. ~~**A correction listed as a row of its own**~~ decided (owner, 2026-10-23): read as a correction. A row
   of one tab flagged a correction now corrects the one indexed original of its entity, type and period
   submitted no later (`script_import._filed_original`); with none or several it is still refused. The 4 rows
   (0000734057's two 2024 corrections, 0000975124's 2024, 0000710747's 2018) were taken in by re-importing the
   2026-10-16 folder the same day: 4 rows indexed, each pointing to its original, and 4 ZIPs stored; nothing
   else added. The run failed only on the 5 refusals it had before (4 empty rows, 1 search with no time), and
   `redaction_migration` finds 0 objects with personal data. 0000500757 was skipped as left out (9 listed
   documents). Parsing them waits for list v3's rebuild.
4. ~~**Personal data in a statement's notes**~~ decided (owner, 2026-10-23): the entity (0000500757) is left
   out. It is listed in `config/segments/left_out_entities_v1.yaml`: `rdf_script_import` imports none of its
   listed documents and reports it (`left_out`) instead of refusing its 6 ZIPs and failing, and the modelling
   population excludes it as `left_out` rather than `statements_held_back`. Its 2018–2020 statements, which
   passed the scan, stay stored (ADR 0009, free-text note).
5. **List v2** (ADR 0014 addendum): its two files are received (2026-10-13). The distress group's first delivery
   is imported and parsed (2026-10-17, Progress): 199 of its 200 companies resolved into `entity_master` (806
   entities in all), 503 entities with canonical facts. 88 of them were searched only inside the 2026-10-16
   outage and wait for the script's second search; the random group (600) has not been run yet. Of everything
   open, the 88's second search is the one most likely to add events (§ "Events" below). *2026-11-06:* the
   random group is superseded by list v3's (plan 0019 decision 1). List v3's distress group, the next delivery
   (§ "Where this stands"), overlaps list v2's in 86 companies, so those of the 88 drawn into it are searched
   with it; whether to search the others is the owner's.
6. **The nightly registry check is on (plan 0018, from 2026-10-18).** `registry_check_nightly` fetches the KRS
   extracts and MSiG notices of every `entity_master` entity, the distress group included, and freezes a new label
   set each night, so the legal sources no longer wait for the 88 companies' second search; their RDF side still
   does. The first night (2026-10-18) failed on the ministry's maintenance page and recorded nothing; the first
   night that gets through is the first count of the distress group's events. Re-run
   `notebooks/exploration/pdf_tier_triggers.py` after it to settle plan 0006's trigger 2, and
   `notebooks/exploration/distress_events_outlook.py` for the events (§ "Events").
7. ~~**How the champion rule reads list v2**~~ decided (owner, 2026-10-18): option (a), the rule runs unweighted on
   the lists and its verdict is the lists' (§ "Events" below).

### Events: what list v2 can bring to the champion rule (2026-10-18)

Events, not entities, are what the project lacks, and list v2 is where most of them will come from.

**What the floor counts.** The champion rule (plan 0015 step F, `models/champion.py`) needs at least 50 *distinct
events* in the paired rows: the test rows both the incumbent and the challenger scored, in the folds where both
trained on 3 or more events. The floor must hold at both horizons and in both the `main` and `no_regime` runs. It
counts events, not distressed companies: a company's event counts only if it falls inside a test year's window
(test years 2020–2025, so events from 2020 to the data cutoff), with a filed statement before it, and the
company is in the population. `backtest_v8`: 10 events (12 months, `main`), 7 (`no_regime`), 9 and 7 at 24
months. All 22 of its events per horizon come from the seed (11) and list v1 (11), from 20 entities ever in
distress; `main`'s test years hold 3, 3, 3, 3, 5 and 7 (2020 to 2025, 12 months).

**What list v2 holds** (Rejestr.io's status flags at the draw, not the pipeline's labels):

- **Distress group (B):** 200 companies, 130 `w upadlosci` and 70 `w likwidacji` (ADR 0014, § "Lists received").
- **Random group (A):** 600 companies, 106 of them flagged `in_distress` by Rejestr.io. Not downloaded yet.

That is about 300 companies flagged in distress, against the 20 ever in distress in `backtest_v8`'s population.
A fraction of them reaching the population would clear the floor.

**What B looks like so far** (measured 2026-10-18 from `filing_index`): 103 of the 200 have filings indexed and
101 have canonical facts. Their last filed fiscal year: 2025 for 70, 2026 for 1, 2024 for 22, 2023 for 6, 2022
for 2 and 2020 for 2. Most kept filing until recently, so their events are likely recent (2024 to 2026). That is
where the folds are thinnest and where the `no_regime` run (which leaves out 2020–21) needs them. Their event
dates are not known yet: only the KRS extract and MSiG give them, and B's legal sources have not been fetched
(item 6). Only 2 of B's companies, both seed entities, have a legal fetch.

**Why not all of them will count** (ADR 0014 addendum, "Things to expect"): fewer than three filed years (6 of B
so far), not on RDF (3), a last statement long before the event, an event before 2020 (no test year), an entity
already in a proceeding at every month-end it could be scored (excluded, not labelled), a Rejestr.io flag with no
event the pipeline can date, and the registry's entry lag near the cutoff. And an entity whose RDF search is not
complete is outside the population (`acquisition_complete`, plan 0015 decision 10), so B's 88 unsearched
companies count for nothing until the script searches them again.

**What has to happen, in order:**

1. A nightly registry check that gets through (item 6). It gives the first count of B's events, by class and
   year, and the agreement between Rejestr.io's flag and the pipeline's labels, which ADR 0014's addendum asks
   to be reported. `notebooks/exploration/distress_events_outlook.py` (2026-10-18) reports both, and estimates
   the champion rule's count per horizon, run and test year, with the backtest's own folds over the latest
   label set and the population applied anew; on 2026-10-18's stores it gives `backtest_v8`'s 10, 7, 9 and 7
   exactly. It also gives each distressed entity's reason for not counting.
2. The script's second search of B's 88 companies (item 5), then a delivery import.
3. `backtest_v9`, written and committed before it runs (a new label set and population change the pins; README,
   step 7 of "A new delivery"). Its report's folds table shows per year whether the floor can be reached.
4. The random group, B first and then A (the addendum's download order). A also brings the events a random draw
   holds, which only it can report a rate for.

**The decision this raised (decided 2026-10-18: option (a), below).** Once B is in, the comparison may reach the
floor and become evaluable for the first time. But B was chosen *because* its companies are in distress, and
the rule compares *unweighted* Brier scores. AUC is little affected by sampling on the outcome; Brier scores and
calibration are, since they are measured at an event rate far above the segment's. ADR 0014's addendum says
calibration and headline results over A and B are weighted, and weights need the frame, which is not recorded
(§ "Lists received"). The model functions already take a weight (plan 0015 decision 9).

- **(a) Run the rule unweighted on the lists, and state its verdict as the lists'.** A promotion is then
  provisional, and re-checked weighted once the frame is recorded. *Recommended:* the served model is already
  calibrated on purposive lists and says so, and this is the only way the rule is tested on real numbers soon.
- **(b) Hold promotion until the weights exist.** The rule stays not evaluable however many events come in, for
  as long as the frame is unrecorded.
- **(c) Train on B, and evaluate the rule without it** (seed, list v1 and A only). Keeps B's selection out of the
  verdict, but the floor then waits on A's events.

**Decided (owner, 2026-10-18): (a).** From `backtest_v9`, the champion rule runs as built, unweighted, on the whole
population, the distress group included. What follows from it:

- `backtest_v9`'s config says, in its comment, that its population includes an outcome-selected group and that
  the rule's verdict is the lists', unweighted.
- A promotion on it is **provisional**: the `champion` alias is set as the registry does on any promoting
  verdict (plan 0015 step G), and README, this plan and plan 0016 call the served model a provisional champion
  and name the backtest it came from. No public page or report presents its Brier score or calibration as
  the segment's (ADR 0014 addendum, "Use").
- Once the weights can be computed (the numbers needed, and what would break them: ADR 0014, § "What the
  weights need"; the draw, the weights and "provisional" in code: plan 0019), the rule is re-run weighted as a
  new backtest version. If the weighted verdict differs, the weighted one stands. *2026-10-21:* list v2 was
  never weighted; list v3's draw is (plan 0019 step G), and its weighted run is `backtest_v10`, recorded with
  its two pins unset until list v3's downloads are in.
- The rule, its floor and its margin stay as plan 0015 decision 7 set them. Plan 0019 steps E–F added only its
  weighted form and the provisional or final basis.

**Lessons from the 2026-10-13 and 2026-10-16 rounds:**

- **Without `outages.csv` an outage's not-found searches are recorded** as "not on RDF". The 2026-10-13 folder
  had none; 396 such searches were recorded and then deleted by hand (Progress). The 2026-10-16 folder had
  none either, so the same 396 came back with 102 from a second outage the owner had not noticed (2026-10-13,
  19:20 to 23:29): an unbroken run of not-found searches with found ones on both sides is an outage to
  confirm with the owner, even when the owner reports none. Check for the file, or write
  the known spans into it, before importing. Since 2026-10-17 the importer holds a run of
  `SUSPECTED_OUTAGE_RUN` (10) or more not-found searches no span covers and lists it under
  `suspected_outages`, not recorded until its span is added; measured over both deliveries, outages ran
  103 to 405 searches and real not-found searches one or two in a row. The distress list's first folder
  (2026-10-17) has one: 125 searches, 2026-10-16 03:55 to 08:46 Warsaw time, and no `outages.csv`.
- **The import fails at the end by design** when any row, search or ZIP is refused. Everything else is imported
  first, but the failure skips the asset's `personal_data` check, so run the store-wide scan by hand:
  `uv run python -m distress_radar.acquisition.redaction_migration` (report only; it must say 0).
- **A CLI run's metadata is not kept** (no `DAGSTER_HOME`): read the counts from Postgres (`filing_index`,
  `rdf_listed_entities`, `parsed_documents`, `quarantine_events` by `ingestion_run_id`) or from the run's log.
- **A new label set or population is a new backtest version.** The population's hash is checked against the
  config, so compute it first (`models.population.read_population` over the label set's entities), write
  `backtest_v<n>.yaml` from the last one with the two pins changed, commit, then run (the job refuses an
  unclean tree).

As of 2026-10-07:

- **The script is already running** on the owner's laptop, on the ADR 0014 list (about 600 companies), since about
  2026-10-03, with no CAPTCHA so far. The owner solves one by hand if it comes (ADR 0013, rule 2 as amended).
  Its output predates decision 2's contract, so step A starts from what it actually writes.
- **Since 2026-10-07:** the owner has the specifications of `documents.csv` and `entities.csv` to update the
  script with (§ "Progress"); list v2, which the script runs on next, is to be drawn by ADR 0014's sampling rule
  (addendum of 2026-10-07, proposed).

**Open for the owner, in order:**

1. ~~A sample of the script's output~~ received 2026-10-07 (§ "Progress", below). ~~Whether each entity was
   finished (`entities.csv`)~~: the owner adds it to the script (2026-10-07). The listing's missing columns
   (decision 2) are listed per field in § "Progress" for the owner to add. (The challenge log is dropped: ADR
   0013 rule 7, withdrawn 2026-10-07.)
2. ~~The pace the running script keeps~~ (owner, 2026-10-07): the owner's to set, below ADR 0013's ceiling, and
   it changes with the situation: a randomised delay, roughly 45 seconds to 2 minutes a download at present.
   Nothing in the importer depends on it.
3. **The exact list the script runs on** (it differs slightly from the file of ADR 0014), and the Rejestr.io
   filter settings used to build it. Step 0 loads that list, not the earlier file. *2026-10-07:* list v2 is to
   be drawn by ADR 0014's sampling rule (addendum of 2026-10-07, proposed): the frame's counts and its exported
   KRS numbers, from Rejestr.io before the trial ends, then the group sizes and the seed; step 0 then also loads
   each company's group and probability of being drawn.
4. ~~Rejestr.io's terms of use~~ confirmed by the owner (2026-10-07): a commercial aggregator of public data,
   used by hand through its search, as it is meant to be used, on a 14-day trial during which the owner builds
   the full list. Only KRS numbers still enter the pipeline (ADR 0014's design, not a condition of the terms).
5. **(Reminder for the owner, deferred 2026-10-07.) On RDF:** whether each correction's tab in an expanded row has its own "Pobierz dokumenty" (step A,
   decision 3).
6. **List v1's downloads in the old format.** The script has run on the 611 companies since about 2026-10-03,
   writing `filing_dates.csv` (`doc_name;krs;filing_date;period;document_id`), the format `report_import.py`
   already reads, without the type, correction flag or status. Either they are imported as they are (corrections
   inferred from the `_2` suffixes and shared ids, the missing fields completed later from details or a re-run),
   or those companies are downloaded again once the script writes `documents.csv`. Either way list v1 stays
   outside any weighted result (ADR 0014 addendum).
7. **(2026-10-12) Legal records over list v1 that no rule maps** (`quarantine_events`, stage C4, 88 rows, all
   from 2026-10-09): the notice kinds and the taxonomy were written against the seed's 49 notices, and list
   v1 brings forms they have not met. Quarantined, never guessed, as designed; mapping them is a new version
   of `msig_notice_kinds.yaml` or `procedure_taxonomy.yaml`, and so label version 3. *2026-10-19: grown to 342
   with list v2's distress group; the restructuring forms (chapter IX, `postepowanieUkladowe`, the openings
   without a kind, and the composition at 0000205656) are mapped in plan 0022, label version 3; chapter IV,
   the suspensions and the rest stay quarantined (plan 0022, § "Left quarantined").* By what they could do to
   a label:
   - **Probably a wrong label:** 0000370981, a simplified restructuring announced 2021-12-07, after the
     mapping's end date (2021-11-30); MSiG is its only source, and the company is labelled `alive` across it.
     *Resolved 2026-11-03 (plan 0024, label version 4): a 31-day publication grace maps it, and it is labelled
     `restructuring`.*
     0001011389, a KRS dissolution section (`rozwiazanieUniewaznienie`) not mapped, labelled `alive` through
     2024-09. Neither is in `backtest_v5`'s population, so no result so far is affected.
   - **The class already right, a detail lost:** 0000205656 (a composition proceeding, `postepowanieUkladowe`,
     and 9 chapter IX notices; labelled restructuring); 0000270998 and 0000793180 (a bankruptcy petition
     dismissed, `oddalenieWnioskuOUpadlosc`; both labelled bankruptcy); 0000214769 (a 2000 merger notice).
   - **Most likely no event:** 22 notices of chapter IV (19 entities) carrying "wpis do rejestru" with
     liquidation terms, most likely MSiG's publication of KRS entries; the KRS extracts, which record a
     liquidation in dział 6, hold none for them. And 36 KRS suspensions of business (`zawieszenieWznowienie`),
     which the taxonomy does not treat as distress. *Corrected 2026-11-02 (plan 0024): chapter IV is not a
     republication but the registry court's initiation of a dissolution without liquidation (ustawa o KRS,
     art. 25a), a `silent_exit` from label version 4; 0000370981's restructuring is accepted there too.*

**What can be built meanwhile (2026-10-07), in this order** (1–3 done 2026-10-08, § "Progress"):

1. **Step A's two seed checks, from the stores alone:** decision 3's pairing rule (a correction group's members
   paired with their tabs by the statement's header dates against "Data sporządzenia dokumentu") on the seed's 8
   groups, and decision 5's type-code rule (name and period) on the 538 rows. Only the field-by-field comparison
   with a new listing waits on the script.
2. **Step B:** `filing_index.rdf_document_id` with decision 1's backfill, `listing_sha256`, and
   `rdf_listed_entities`.
3. **Steps C and D:** `script_import.py` and the `rdf_script_import` asset, built to the `documents.csv` and
   `entities.csv` specifications given to the owner (§ "Progress"), tested on synthetic listings and ZIPs; item 1's
   result decides the pairing, and the unpaired path stands otherwise. A difference in the script's real output
   is adjusted when step A sees it.

Once the owner accepts ADR 0014's sampling addendum:

4. **Weighted models:** sample weights in training (`models/classical.py`, today unweighted) and in the
   evaluation (Brier score, reliability, base rates), with group A alone reported beside them.
   *Built in part (2026-10-13), ahead of the addendum:* `fit_rank_logistic` and the Brier score, log loss, AUC,
   base rate and reliability table take an optional per-row weight (an integer weight is exactly a repeated
   row; no weight changes nothing), as LightGBM's and the survival models' fits already did. The regression's
   rank transform stays unweighted. Still waiting on the addendum: where the weights come from, a weighted
   top-decile precision, passing weights through the folds, cells and entity bootstrap, and group A's column.
   *2026-10-13:* list v2 arrived without a frame (ADR 0014, § "Lists received, 2026-10-13"), so there
   are no weights to pass yet. Carrying them through the folds, cells and bootstrap needs no input, but it is
   left until the frame is recorded (plan 0016, § "Buildable now").
5. **Step 0's draw:** the seeded permutation of a frame file, groups A and B, each company's probability of
   being drawn, loaded into `universe_candidates`; tested on a synthetic frame, the export's format read from
   Rejestr.io's.

Waiting on the owner: plan 0013's new prefilter version (its item 3), item 6 above, then step A's comparison,
step E, the composition census and the draw.

**After the import, each back to the owner with its counts** (§ "Deferrals this plan reopens"): KRZ, the PDF
statement tier, and the share of scans; and, from ADR 0014, the list's composition and a written rule to make
the next list representative.

### Progress

- **The 87 found-with-0-rows companies, re-searched (2026-11-17).** The owner's folder
  `E:\missing_docs_download_run3` (searches 2026-11-16 11:59 to 11-17 14:25, with the re-search list
  `research_zero_rows_2026-11-09.txt`, identical to `.cache/rdf_queue/`'s), reviewed read-only before the
  import: exactly the 87 searched (130 searches), every search found, none with 0 rows, no run of not-found
  searches, so no `outages.csv` needed. 658 listed tabs, all annual statements (2018 to 2026), no blank dates or
  duplicates, 1 deleted; 633 ZIPs named, all present and intact, none encrypted (586 XML, 40 XAdES, 17 PDF, 1
  `.sig`). 72 more ZIPs in the folders are retries the listing does not name, and the `_partial_` folders are
  the 12 stopped companies' earlier attempts; neither is read.
  - **Import (run `2d19d819`):** 657 `filing_index` rows for the 87 (1,063 entities overall), 623 documents
    stored: the 633 less 9 held with 1 of 2 tabs listed and 1 refused. It failed, as such a refusal does by
    design, on documents.csv line 485: 0000725296's 2025 closing statement, submitted on its period end
    (2025-11-07), outside the importer's `(period_end, captured]`. Also reported: 24 rows with no file and 4
    entities with an incomplete listing (§ "Where this stands"). The `personal_data` check, skipped by the
    failure, run by hand (`redaction_migration`, report only): 0 objects.
  - **Parsing (run `ecc498f9`):** of the run's new files, 588 valid (all 87 companies), 13 quarantined, 22
    `needs_pdf_tier` (10 companies); every check on `financial_statements_canonical` and `restatement_events`
    passed. Canonical facts for 1,060 entities (973 before). The legal sources were not re-fetched: the 87
    were already in `entity_master` and the label set.
  - **Features (run `01a075c7`, `feature_set_v8`):** 164,263 rows, 1,497 entities; `leakage` and
    `feature_coverage` passed; `legal_events_quarantine` warns, as since plan 0024. DQ marts rebuilt, all checks
    passed.
  - **`text` (run `77cb05a9`): failed before sending a request**, the Batches API refusing with "Your credit
    balance is too low". Nothing written; to run again once credit is added, then `features`.
  - **`text` again, once credit was added (2026-11-30).** Run `070d4ea5` sent 1,617 requests (8,927 replayed;
    6,318 statements, 11,281 signal rows; 2 answers discarded, `G2:evidence_not_on_page`), then failed the
    blocking `evidence_masked` check: 11 evidence rows over 5 spans in going-concern passages of the 87, which the
    masker read as person names. Reviewed in context by the owner the same day: company names and legal forms,
    cleared in `masking_exceptions_v2` (`9022268`). Run `473f8f72` passed it with 0 requests sent, all 10,544
    replayed, and the same 11,281 rows.
  - **Features again (run `cebdbb29`, `feature_set_v8`):** 164,263 rows, 1,497 entities, 64 features; `leakage`,
    `feature_coverage` and every statement check passed; `legal_events_quarantine` warns, as since plan 0024.
    Labels and population are unchanged, so the readiness counts above stand.
  - **Readiness:** included per group A 422 of 593 (423 on 2026-11-09), B in liquidation 49 of 70 (18), B
    bankrupt 98 of 130 (63); 569 included, the groups' shares differ by 5.4%. Events at 12 months 106 main, 83
    `no_regime`; at 24 months 93 and 65. Still not ready: 4 drawn companies not in the latest label set.
- **List v3 group A's auditor reports (2026-11-13).** The owner's folder `E:\auditor_reports_600_list`: the
  script's auditor-report (type 19) run over group A, 492 of 600 searched (2026-11-10 to 11-11), 28 companies
  with 93 rows. Imported after the store's redaction v5 migration (ADR 0009 fourth addendum, run
  `redaction-789324e3`), which this delivery's review had prompted.
  - **Importer fix (`2825621`):** the first import held back 13 companies as having "fewer than 3 filed years":
    a reports-only listing lists only audited years, and the gate counted the listing alone, though all 13 have 3
    to 9 statement years in `filing_index`. The gate now counts the stored periods (not deleted) with the listed
    ones.
  - **Stored:** 82 rows indexed, 75 report files of 26 companies, all dated. Not stored, as expected:
    0000775448's 2025 file (a PESEL in its signature certificate; refused, fail closed), 0000866004 (no
    statements, so still under 3 years), 0000584205's 2023 ZIP (1 of 2 tabs listed), 5 searches incomplete
    (0000551339 ×2, 0000140000, 0000144286, 0000718507), and two rows RDF lists as prepared after submission
    (0000718507 2020, 0000286847 2019; not used, which fails the run by design). 7 searched companies are not in
    `entity_master`; six list no reports, but **0000286847 lists 8 reports and has no statements stored**: its
    statements are to be searched again.
  - **`text` (run `be682d5a`):** 131 requests sent (`going_concern_uncertainty` 80, `emphasis_of_matter` 39,
    `post_balance_sheet_event` 6, `litigation` 4, `continued_existence_vote` 2); the 905 migrated files'
    notes were replayed (office attachments are counted, not opened, so their page text did not change). 101
    auditor reports read (48 before), 33 companies; present: `opinion_type` 81, `emphasis_of_matter` 5,
    `litigation` 3. Notes unchanged at 5,617 statements.
  - **Features (run `e4571c66`):** `feature_set_v8`, 164,263 rows, 1,497 entities (unchanged: no new company);
    `leakage` and `feature_coverage` passed; `legal_events_quarantine` warns, as since plan 0024.

- **The `text` job over list v3 (2026-11-09).** Run once, as the owner chose on 2026-10-21, after list v3's random
  group and the distress group's first delivery were in; `extractor_v7` (`prefilter_v4`, `claude-opus-5-5`).
  - **Runs:** `943df07d` and `b892abd6` stopped on the provider's 401 (`invalid x-api-key`) before any response was
    stored. `e42b2fa2` sent 5,569 requests (3,225 replayed from the store), then failed the blocking
    `evidence_masked` check: 11 rows over 5 evidence texts, a company's legal form, company names and a list label
    read as names on the short span. The owner cleared them in `masking_exceptions_v1` (commit `10ef8c7`; the masker
    is unchanged, so nothing re-keyed), and `be562e44` passed it with 0 requests sent, all 8,794 replayed.
  - **What it read:** 5,665 statements (5,617 notes, 48 auditor reports; 3 reports skipped as `report_undated`);
    pages 23,063 with text, 976 sparse, 3,932 `needs_ocr`. 9,300 signal rows; present: `going_concern_uncertainty`
    1,055, `loss_coverage_resolution` 732, `post_balance_sheet_event` 183, `litigation` 64, `opinion_type` 44,
    `continued_existence_vote` 32, `emphasis_of_matter` 3, `key_customer_loss` 2. 8 discarded, quarantined as
    `G2:evidence_not_on_page`.
  - **Features (run `3077f07e`, by the sensor chain):** `feature_store` on `feature_set_v8`, 164,263 rows, 1,497
    entities, 64 features; `leakage` and `feature_coverage` passed. Rebuilt again overnight after the nightly's
    labels (run `54fbaa35`, 2026-11-10), same counts. Scheduled `scoring` refused both times, as by design until
    `backtest_v10`'s models serve.

- **List v3's distress group, first delivery (2026-11-09).** The owner's folder `E:\missing_docs_download`
  (searches 2026-11-06 to 11-08, with `backtest_v10_krs_list.csv`, the 162 drawn companies still missing),
  reviewed read-only before the import: 152 searched (171 searches), 143 found, 9 never found (8 in
  liquidation, 1 of group A); 324 listed tabs, all annual statements, 320 ZIPs, all present and intact, no blank
  rows or bad dates; no `outages.csv` (none needed: no run of not-found searches). `is_ifrs` is `Tak` on 67 rows,
  read from the structure as before.
  - **Found with 0 rows (87):** the script's own fault, as in § "Where this stands"; to re-search.
  - **Import (run `77da5ac3`):** 195 `filing_index` rows for 35 entities (976 entities overall), the 171 searches
    stored. It failed, as expected, on 1 refusal: 0000249502's 2021 ZIP holds an encrypted PDF the redaction cannot
    read, so it is not stored. Also reported: 15 ZIPs held with 1 of 2 tabs listed (item 1), 4 rows with no file,
    and 5 entities with fewer than 3 filed years not imported.
  - **Parsing and features (run `d137cc6f`, the `features` job with `FEATURE_SET_VERSION=feature_set_v8`):** of the
    run's new files, 182 valid, 6 quarantined, 3 `needs_pdf_tier`; every check on `financial_statements_canonical`
    passed, `leakage` passed. The legal sources were not re-fetched: the batch's companies were already in
    `entity_master` and the label set.
  - **Readiness:** included per group A 423 of 593, B in liquidation 18 of 70 (2 before), B bankrupt 63 of 130 (48
    before); 59 events at 12 and 24 months in the main run, 42 in `no_regime`.
- **List v3's random group (2026-10-28).** The owner's folder `E:\financial_statements_new` (logs to
  2026-10-26), reviewed read-only before the import: group A only (its draw file in the folder, hash matching),
  600 companies searched, 519 found, 2,805 ZIPs, all intact. The 81 never found were each searched 4 to 11 times
  over 2 to 5 days, mostly between found searches, so they look like non-filers (52 still registered, 67
  registered from 2015 on), not outages.
  - **Outages:** three spans written to the folder's `outages.csv` and confirmed by the owner before the import:
    about 2026-10-22 16:41 to 22:05, 22:06 to 10-23 12:08, and 10-24 00:41 to 10-26 10:05. Nine retry runs of the
    81 were held as suspected outages by the importer; they are genuine not-founds, so no span was added.
  - **Import (run `5d93893d`):** 2,612 rows for 440 entities (448 of the batch in `filing_index`, 2,650 rows with a
    document). It failed, as expected, on 9 refusals: 1 blank row (0000920126's 2023 ZIP), 0000653923's three rows
    with a 2027 period end, two corrections listed as rows of their own with no indexed original (0000449063,
    0000718507; item 3's rule refuses them), and 3 ZIPs of 0000924557 refused by the post-redaction scan for a
    PESEL in their notes. The owner left that entity out as with 0000500757 (item 4): `left_out_entities_v2`
    (commit `bb12c1a`). `redaction_migration` found 0 objects with personal data. 18 ZIPs held with only tab 1
    or 2 listed (item 1). `is_ifrs` is `Tak` on 556 rows of UoR forms, which cannot be true; the importer reads
    the structure, not the flag.
  - **Parsing (run `98dc5b48`):** of the batch's files, 2,575 valid, 71 quarantined, 40 `needs_pdf_tier`, 1
    `not_yet_mapped`; 445 of its entities have canonical facts (940 overall). `cashflow_ties` failed once on a
    spurious missing `sign_check_v<n>.yaml` (a drvfs read error under parallel load) and passed re-run alone; 13
    files fail it, none graded `pass`. Parallel steps under load are why every job now runs one step at a time
    (`dagster_defs/definitions.py`, 2026-11-06).
  - **Downstream:** the legal sources fetched for all 1,497 entities, the label set `6a3b10c44fa0…` (v3, 280,472
    rows) frozen on 2026-10-29, then plan 0024's `a10a093b…` (v4, 279,868 rows, 2026-11-03); `features` rebuilt on
    2026-11-01 and again on 2026-11-03 (`feature_set_v6`, 164,263 rows). Runs cut off by a power cut (2026-10-28)
    and by WSL running out of memory (2026-10-29) were cancelled and re-run; the outputs above come from the
    re-runs. Readiness after it (plan 0019 step G): 423 of group A's 593 in `backtest_v10`'s population.

- **List v2's distress group, first import (2026-10-17).** The owner's folder `E:\financial_statements_distress
  - 17.10`: `documents.csv` (696 rows, 109 entities) and `entities.csv` (263 searches, all 200 companies of
  `Merged distress sample (65-35 split).csv`, hash as recorded in ADR 0014). The list was loaded as
  `rejestr_io_v2_distress` and A2 run over it: 199 resolved, 1 quarantined `pkd_section_mismatch`.
  - **Outage:** 125 not-found searches in a row, 2026-10-16 03:55 to 08:46, bounded by found ones, confirmed
    by the owner and written to the folder's `outages.csv` (03:50 to 08:48) before the import; 88 companies
    were searched only inside it (50 `w likwidacji`, 38 `w upadlosci`), all in the script's `queue.txt` for a
    second search. Outside it, 3 companies are not on RDF.
  - **Import:** 673 rows indexed for 101 entities, 661 with their document stored; 137 searches recorded.
    6 entities with fewer than three filed years not imported; 10 ZIPs held (1 of 2 tabs listed).
    Refused: 4 empty rows and 1 search with no time (as in list v1's deliveries), and 0000249502's 2021 ZIP,
    whose notes attach an encrypted PDF that cannot be redacted. The `personal_data` scan finds nothing.
  - **Redaction version 4 (commit `3380df3`):** three statements (0000572005 2021, 0000794805 and 0000927322
    2023) are co-signed XAdES files whose `ds:Object` holds the base64 statement with no `Encoding`; version 3
    dropped them as detached signatures and stored one empty ZIP for all three, which parsing refused as one
    file under three entities. After the fix their rows were detached from the empty object (deleted, its
    version-3 `raw_redactions` rows kept) and imported again from the folder. No other delivery has the shape.
  - **Parsing:** of the new rows' files, 628 valid, 17 quarantined (`period_mismatch`, `required_item_missing`,
    `xsd_invalid`, as before), 15 `needs_pdf_tier`; all 101 entities have valid statements, so canonical facts
    cover 503 entities. The four identity checks passed.
  - **Not yet run:** the legal sources, labels, features and a backtest wait for the script's second search of
    the 88 companies, so that they run once.
- **List v1's third import (2026-10-16).** The script's listing as of 2026-10-16, still on list v1:
  `documents.csv` (2,499 rows, 533 entities) and `entities.csv` (1,107 searches), imported from the owner's
  folder `E:\financial_statements 16.10.2026` with the importer unchanged.
  - **Import:** 385 rows indexed for 75 new entities, 380 with their document stored; 117 searches recorded.
    (The folder had no `outages.csv`, so the import first recorded 615: 498 not-found searches, all inside
    two outages, 396 in 2026-10-08's and 102 in a second, 2026-10-13 19:20 to 23:29 Warsaw time, bounded by
    found searches. 274 of the 396 entities searched have filings. Deleted by hand the same day with the
    owner's approval, and both spans written to the folder's `outages.csv`.) 134 entities with fewer than
    three filed years not imported; 15 not in `entity_master`. Still held: 34 ZIPs whose rows list 1 of 2 or
    3 tabs.
  - **Refused, with the asset failing after the rest:** 4 rows the script left empty (no KRS, ids or status;
    two name a ZIP, 0000792981's 2025 `_2` and 0001039735's 2024, which stay unimported until a row lists
    them) and 1 search with no time; the 4 rows of a correction listed as its own row (0000734057,
    0000975124, 0000710747, as before); 6 ZIPs of 0000500757, PESEL numbers in the notes (as before). The
    store-wide `personal_data` scan finds nothing.
  - **Parsing:** of the new rows' files, 364 valid, 15 quarantined, 2 `needs_pdf_tier`; all 75 new entities
    have valid statements, so canonical facts cover 402 entities. The `cashflow_ties` check's step ran out of
    memory (the four identity checks each load the canonical table, in parallel, beside the legal fetch);
    re-run by hand on its own it passes (11 failing files, none graded `pass`).
  - **Rebuilt after it (2026-10-16):** `krs_extracts` and `msig_notices` over all 609 entities, `legal_events`
    (no new quarantined record), the label models (label set `fd867aa8…`, `outcome_labels_v2`, 111,088 rows),
    the `features` job (`leakage` passed) and the `dq` models (all audits passed). Then `backtest_v8` (v7 on
    that label set and the 370-entity population, recorded before the run): 20 entities ever in distress, 22
    distinct events per horizon (v6/v7: 300, 18, 20); left out: 72 `rdf_not_searched`, 2
    `rdf_search_incomplete`, 133 `no_statement_imported`, 31 `statements_held_back`. The champion rule
    promotes nothing (at most 10 paired events, it needs 50). Scoring re-run the same day (plan 0016).

- **List v1's second import (2026-10-13).** The script's listing as of 2026-10-13, still on list v1:
  `documents.csv` (2,057 rows, 425 entities) and `entities.csv` (885 searches), imported from the owner's
  folder with the importer unchanged.
  - **Import:** 685 rows indexed for 121 entities (120 new), 672 with their document stored; 207 searches
    recorded. (The folder had no `outages.csv`, so the import first recorded 603, 396 of them not-found
    searches inside the 2026-10-08 outage; those were deleted by hand the same day, with the owner's
    approval, as the first import had left them out. Keep `outages.csv` in every inbox.) 102 entities with fewer than three filed years not imported; 9 not in `entity_master` (all
    quarantined `pkd_section_mismatch` in step 0). Still held: 33 ZIPs whose rows list 1 of 2 or 3 tabs (the
    script still writes only an expanded row's first tab), so the 27 groups of the first import stay held.
  - **Refused, with the asset failing after the rest:** 3 rows the script left empty (no KRS, ids or status)
    and 1 search with no time; 4 rows flagged as corrections whose own tab is the row's (3 entities' 2018 and
    2024 periods, listed as rows of their own rather than as tabs of the original). The importer's rule that an
    expanded row's own tab is the original does not hold for them: open, to decide whether a correction listed
    as its own row is read as one.
  - **6 ZIPs of one entity refused by the post-redaction scan:** its statements' notes name its shareholders
    with their PESEL numbers in free text, which no redaction version removes. Not stored; open, for ADR 0009.
    The store-wide scan finds nothing.
  - **Parsing** (`financial_statements_canonical`, `restatement_events`): of the new rows' files, 601 valid,
    62 quarantined, 8 `needs_pdf_tier`, 1 `not_yet_mapped`; 118 of the 121 entities have valid statements.
  - **Rebuilt after it (2026-10-13):** `krs_extracts` and `msig_notices` over all 609 entities, `legal_events`
    (2 records `legal_event_type_unmapped`), the label models (label set `821d4ab3…`, `outcome_labels_v2`,
    111,088 rows, outcome classes unchanged from the 2026-10-09 set), the `features` job (`leakage` passed)
    and the `dq` models (all audits passed). Canonical facts now cover 320 entities. Then `backtest_v6` (v5 on
    that label set and the 300-entity population, recorded before the run): 18 entities ever in distress,
    20 distinct events per horizon (v5: 186, 16, 18); the champion rule promotes nothing (at most 8 paired
    events, it needs 50). Scoring not re-run.

- **Step 0 and list v1's first import (2026-10-09).** The owner's first listing in decision 2's format:
  `documents.csv` (1,242 rows, 231 entities) and `entities.csv` (671 searches), 535 of list v1's 609 companies
  searched. Owner's notes: entities with fewer than three filed years are left aside; a run of not-found searches
  (2026-10-08, 13:57 to 23:52, 405 searches) was the connection dropping, not RDF; early searches marked
  incomplete whenever more files came than the page listed.
  - **Built from it** (`make check` and `make test-integration` green): `load_krs_list` (step 0, KRS column
    only) and `universe_candidates`' `krs_list` config; in the importer, a missing correction flag read from
    the ids (older filings show none), a found search with no count kept as incomplete, `outages.csv` (the
    span above, written to the inbox), completeness judged by the rows listed against the page's count, the
    segment's `min_history_years`, and a group's ZIP held back while the listing lacks some of its tabs.
  - **Step 0:** list v1 loaded as `rejestr_io_v1`, 609 KRS numbers (ADR 0014 records its SHA-256). A2: 592
    resolved, 16 quarantined `pkd_section_mismatch` (7 of them with downloads), 1 `ambiguous_match`.
  - **Import:** 190 entities, 1,150 rows indexed, 1,118 with their document stored; 34 entities with fewer
    than three filed years not imported; 405 outage searches not recorded; 258 searches recorded, 254
    complete. Not stored: 27 groups whose correction tabs the listing lacks (their ZIPs held), 4 ZIPs the
    redactor left personal data in (a qualified certificate's PESEL, a certificate, a trusted-profile
    attachment inside `DaneZalacznika`), refused by the post-redaction scan, and 1 deleted row. The store-wide
    `personal_data` scan finds nothing. One entity (0000681661) has listed documents but only an outage
    search.
  - **The 4 refused ZIPs, stored the same day** under redaction version 3 (ADR 0009): two CMS `.sig`
    files, one quoted-printable ePUAP attachment, one with stray control characters. The stricter marker
    check found one more object from the import (an attachment name in unparseable XML), migrated
    (`redaction_migration --apply`). Now 1,122 of the 1,150 rows have their document; the `personal_data`
    check passes.
  - **Open from it:** the script to write every tab of an expanded row (then the 27 groups import); the 305 companies searched only during the outage and the 74
    not yet searched; the composition census (ADR 0014) over the 592.
  - **Census done (2026-10-09)** after `krs_extracts`, `msig_notices`, `legal_events` and parsing ran over
    the list: results in ADR 0014 § Consequences. 20 of the 592 have a distress event; none is deregistered.
- **Step F, docs (2026-10-08).** README § "Manual RDF capture" gains "Scripted downloads" (the inbox, both
  listings' columns and formats, the import and its refusal counts). The data inventory updates §2's status, adds
  `RDF_SCRIPT_INBOX` to §7's RDF row, and states in §2.4 what is no longer indexed (types 3, 4 and 20 beyond the
  seed, decision 4). DIRECTORY_STRUCTURE names the inbox on `script_import.py`'s line. ADR 0013's rule 1
  records that the pace is the owner's, below the ceiling (decision 6), rule 5 points to decision 2's contract,
  and § Consequences records the importer as built. AGENT_SPEC §6A gets a table of A3's four fetch tiers. Once
  step E has run, its results are added to the inventory's status.
- **Step A's seed checks (2026-10-08, `notebooks/exploration/script_import_seed_checks.py`), counts only.**
  - **Decision 5, type codes:** of the 538 rows, the rule gives each its own code wherever it can place one: 134
    by the detail's type name (131 of code 18, 3 of code 1) and 396 by their code's configured name (codes 1, 3,
    4, 5, 19, 20), which tests only the period bounds. The 8 rows of code 2 have no name in config, as expected
    (plan 0013, item 2). None differs. Only codes 18 and 1 have detail names to test the names themselves; the
    other names are checked when the script's first listing is compared (step A's remaining part).
  - **Decision 3, pairing:** all 8 correction groups pair exactly as the HAR import did, so
    `PAIR_BY_PREPARED_DATE` is on. A group the rule cannot pair is still stored unpaired.
- **Built, 2026-10-08: steps B, C and D.** `make check` and `make test-integration` (60 tests, 6 of them the
  importer's) green. Fixing the integration tests showed that the HAR tests' fixture details all carried one
  `idDokumentu`; each invented document now has its own, and a detail completes only a scripted row
  (`id-…`), never another RDF-keyed one.
  - **B:** `filing_index.rdf_document_id` (unique per KRS where set) and `listing_sha256`; `rdf_type_code` may be
    null (decision 5); `rdf_listed_entities`. A row from the listing counts as detailed (`needs_detail`). The
    backfill (`script_import.backfill_document_ids`) reads `idDokumentu` from each stored detail, then the ids in
    the stored `filing_dates.csv` for the auditor-report rows it dated, and runs at the start of every import.
  - **C:** `acquisition/script_import.py`, fetch tier `pad_script`, to the specifications of § "Progress" below
    (16 columns, `Tak` / `Nie`, "NIEUSUNIĘTY" as the page writes it). Both listings are stored raw before they are
    read. A row is refused, with its line, when a value cannot be read or its dates are out of order; readings of
    one id that disagree are refused together, a correction whose original tab is missing too. Rows match by
    id, then by the single candidate, else become `id-<idDokumentu>`. Refusals are counted in the asset's
    metadata, as `har_import.py` and `report_import.py` report theirs; none is written to `quarantine_events`,
    whose A-stage entries the `quarantine` model keeps for good.
  - **Decision 1's HAR side:** a detail carrying an `idDokumentu` a scripted row holds completes that row and
    removes the list row the capture added (`record_a3_detail` returns the map); for an entity with scripted
    rows, `har_import.py` adds only the listed documents the capture expanded and reports the rest.
  - **Decision 3:** `pair_by_prepared_date`, on since the seed check; a group it cannot pair is stored as
    `unmatched-<n>`. When it pairs a group, each row's `file_name` is set to its member's token, which parsing
    matches on.
  - **Decision 5:** `rdf_document_types.yaml` version 4: `period_end_before` / `period_end_from` per code;
    `RdfDocumentTypes.code_for(name, period_end)`.
  - **Tokens:** `id-<digits>` is a file-name token beside the base64 form (`redaction._TOKEN_NAME`), so a
    scripted row's stored members pass the `personal_data` check.
  - **D:** `RDF_SCRIPT_INBOX` (default `.cache/rdf_script_inbox`); the `rdf_script_import` asset after
    `rdf_manual_import`, with the blocking `personal_data` check; parsing depends on it. `report_import.py` notes
    that the new importer supersedes it for new captures.
  - **Leakage:** a third synthetic entity, keyed `id-…`, with no file name and dated by a listing, a correction
    included (`test_a_statement_dated_by_the_listing_is_known_from_its_listed_date`).
  - **Not handled, for step A to see:** the sample's `.xml` and `.xades` of one period in one ZIP. If the `.xades`
    is an enveloping signature, both are statements and the pair stays unpaired for a single row (two content
    members, no names). The listing's `language` is read but not stored (it stays in the raw listing).

- **The script's output, as it writes it (sample, 2026-10-07).** One entity's folder (`0000563676`) and the
  listing so far (`filing_dates.csv`, 76 entities of ADR 0014's list v1, the 611 companies the script is still running on), both
  in `.cache/rdf_script_inbox/` (ignored; root copies are caught by `.gitignore` too).
  - **Layout:** `<krs>/<krs>_<period_end>[_<n>].<ext>`, extracted, plus `<krs>/_originals/<krs>_<period_end>.zip`
    as delivered. In the sample each ZIP holds one member, byte-equal in size to its extracted copy; members keep
    the filer's file name, which the importer turns into a token (ADR 0009 second addendum).
  - **Listing:** `;`-separated, UTF-8 with a BOM, columns `doc_name`, `krs`, `filing_date` ("Data dodania"),
    `period` (period end), `document_id`, one row per extracted file; files from one ZIP share a `document_id`.
    Against decision 2 it lacks `row_document_id`, `type_name`, `period_start`, `prepared_date`, `is_ifrs`,
    `is_correction`, `status`, `deleted_on` and `captured_at`, and there is no `entities.csv`.
  - **Counts:** 485 files, 464 documents, 458 entity-periods. 431 files `.xml`, 44 `.xades`, 10 `.pdf`; by period,
    410 have an XML, 42 exist only as `.xades`, 6 only as PDF (one 2018 filing of 5 PDFs, and one entity's
    2019–2023). Periods per entity: 1 (2), 2 (8), 3 (3), 4–7 (27), 8–9 (36), so 10 entities fall short of v1's
    three filed years.
  - **For the importer:** extensions vary in case and form (`.XML`, `.XAdES`, `.xml (1).xades`, `.xhtml.xades`); a
    period can appear as both `.xml` and `.xades` under one `document_id`; short periods (a changed fiscal year)
    count as periods of their own.
  - **What each row should carry, for the owner to add to the script (2026-10-07).** One row per tab of an
    expanded row (the document and each correction), of every in-scope row, downloaded or not:

    | Column | Page field | Today | Why |
    |---|---|---|---|
    | `krs` | KRS | `krs` | the entity |
    | `document_id` | "Identyfikator dokumentu" of the tab | `document_id`, per file, not per tab | the key (decision 1) |
    | `row_document_id` | the id of the row that was expanded | missing | ties a correction to its original |
    | `type_name` | the row's type ("Roczne sprawozdanie finansowe", "Sprawozdanie z badania", …) | missing | statement or auditor report; the type code (decision 5) |
    | `period_start` | "Okres sprawozdawczy", from | missing | short and changed fiscal years |
    | `period_end` | "Okres sprawozdawczy", to | `period` | the fiscal year |
    | `prepared_date` | "Data sporządzenia dokumentu" | missing | pairing a correction group's members (decision 3) |
    | `is_ifrs` | MSR | missing | IFRS statements are out of the mapped structures |
    | `is_correction` | "Dokument jest korektą" | missing | original or correction; today only guessable from `_2` |
    | `submission_date` | "Data dodania", of the tab | `filing_date`, per file | `known_from` (invariant 1) |
    | `status` | status | missing | a deleted or withdrawn document is not a filing |
    | `deleted_on` | "Data usunięcia dokumentu przez sąd" | missing | when it stopped being one |
    | `file` | the ZIP saved for the row | `doc_name`, the extracted file | links the row to its bytes; empty when not downloaded |
    | `captured_at` | the time the script read the tab | missing | the listing's own date: a later deletion or correction is seen against it |
    | `tab` | "Szczegóły dokumentu *n* / *m*": *n* and *m* | missing | every tab of a row read (*m* tabs, one row each) |
    | `language` | "Język dokumentu" | missing | text signals read Polish only |

    Two layout changes: name each ZIP after its row's `document_id` (`<krs>/<row_document_id>.zip`), since
    period names collide (two originals for one period, a changed fiscal year); and keep the extracted files or
    not, as convenient, since the importer reads the ZIPs. Not collected: "Identyfikator zgłoszenia", "Nazwa
    dokumentu" (the filer's free text), "Wydział sądu", "Sygnatura sprawy", anything from "Pokaż zgłoszenie" or
    "Pokaż treść dokumentu" (both list signatories by name). `entities.csv` as in decision 2: `krs`, `searched_at`, `found`, `list_rows`,
    `complete`.
  - **Flags as the page writes them (2026-10-07).** `is_ifrs`, `is_correction`, `found` and `complete` hold
    `Tak` / `Nie`, as RDF shows them, not yes/no; the importer maps them. The owner has both specifications, as
    prompts for the script: `documents.csv` one row per tab, appended, never rewritten; `entities.csv` one row
    per search, appended, `complete` = `Nie` on any early stop or doubt, and a number RDF does not find written
    `found` = `Nie`, `complete` = `Tak`.
  - **Owner decision (2026-10-07): keep both the `.xades` files and the ZIPs.** A `.xades` here is an enveloping
    signature with the statement inside `ds:Object` (on 42 periods the only copy), which `redaction.py` unwraps
    before hashing; the ZIPs stay the raw input of decision 2. Neither is deleted or committed.

## Why

ADR 0013 chose a PAD script as the route to RDF at scale. The pipeline cannot take its output yet:

- `har_import.py` needs a HAR, which PAD does not record.
- `report_import.py` (the `manual_files` tier) takes only auditor reports, and only onto `filing_index` rows
  that a HAR capture already created. For an entity the script reaches first, there is no row to match.

So every entity beyond the seed needs an importer that builds `filing_index` from what the script hands over.

## What the script can see (from the captured DOM, `tests/fixtures/rdf/dom_expanded_row.html`)

- **The collapsed list row:** the type's name (not its code), the document's name, and the reporting period.
- **The expanded row**, one tab per document (the document and each of its corrections): type name,
  "Identyfikator dokumentu" (the detail's numeric `idDokumentu`), "Identyfikator zgłoszenia", "Data sporządzenia
  dokumentu", MSR yes/no, "Dokument jest korektą", the period, the KRS number, "Data dodania", the status and
  "Data usunięcia dokumentu przez sąd".
- **Not visible anywhere on the page:** RDF's API id (`identyfikator`, e.g. `kQL-7bDLHvl-dIGIeLuLlQ==`), which
  is `filing_index.document_ref` for every row today; the type code (`rodzaj`); and the file name (`nazwaPliku`),
  which is what parsing uses to pair the members of a ZIP with their rows.

## On the seed (census, 2026-10-06, from `filing_index`)

- 17 entities, 538 rows. Type 18: 131 rows, all expanded and downloaded, 8 of them corrections. Type 19: 52
  rows, 51 stored by `report_import.py`, **none expanded**, so none has a detail.
- 8 downloads are shared by two rows (a statement and its correction, in one ZIP). The other 169 cover one row
  each.
- One (KRS, period) has two original statements, so a key on (KRS, period, type) is not unique for statements.
- Type codes that share a name (1 and 18 "Roczne sprawozdanie finansowe", 5 and 20 "Sprawozdanie z
  działalności") split by **period**: codes 1, 2 and 5 only on periods ending in 2017, codes 18, 19 and 20 from
  periods ending 2018-09-30. They do not split by filing date: three type-1 rows were filed in 2020.
- 8 rows are deleted (`deleted_on` or status).
- Corrections were filed 83 to 509 days after their originals.

## The constraints that decide the design

1. **The key.** The script sees `idDokumentu`; `filing_index` keys on `identyfikator`. No public page
   links the two except the detail JSON, which a HAR holds and the script does not.
2. **Pairing ZIP members.** A correction group downloads as one ZIP with one member per document. Today the
   members are paired by `nazwaPliku`, which the script cannot see. A single-member ZIP pairs with its single
   row whatever its name (`parsing/containers.py`, `match_members`).
3. **Absence must mean something.** A document missing from the listing may mean "not filed" or "the script
   stopped first". Filing-behaviour features read the absence of a filing as a signal, so the importer must
   know when an entity's listing is complete (invariant 4).
4. **Pace.** ADR 0013 sets at most 3 documents a minute. On the seed, the two categories average about 11
   documents per entity. An entity also costs a search, list pages and one expansion per row. Paced per
   download, that is about 4 minutes per entity, about 8 days of continuous running for 3,000 entities. Paced
   per action, like the Playwright tier's `RDF_REQUESTS_PER_MINUTE`, it is about 8 minutes per entity, about
   17 days. These are estimates from seed averages, not measurements.

## Owner decisions (accepted by the owner, 2026-10-06, as recommended)

1. **The document key.** Recommended:
   - add `filing_index.rdf_document_id` (the numeric `idDokumentu`), unique per KRS;
   - backfill it on the seed from the stored detail JSON (131 type-18 rows) and from the owner's
     `filing_dates.csv`, already stored raw (type 19);
   - a script row matches an existing row by `rdf_document_id`. Failing that, it matches by (KRS, type, period,
     original or correction), only when that names exactly one row with no `rdf_document_id`, as
     `report_import.py` matches today. Otherwise it becomes a new row keyed `id-<idDokumentu>` (it cannot
     collide with RDF's base64 ids);
   - `har_import.py` learns the same lookup, so a HAR captured later completes the script's row rather than
     adding a second one.

   Rejected: re-keying every row on the numeric id. It would rewrite `document_ref` in every derived dataset,
   the file tokens and the quarantine keys, for no gain over a column.
2. **The listing the script writes** (the contract; the owner adapts the script, or shares its current output
   so the importer can follow it). Recommended:
   - `documents.csv`, `;`-separated UTF-8, one row per tab of an expanded row. Columns: `krs`, `document_id`,
     `row_document_id` (the id on the list row that was expanded; equal to `document_id` except for a
     correction), `type_name`, `period_start`, `period_end`, `prepared_date`, `is_ifrs`, `is_correction`,
     `submission_date` ("Data dodania", never "Data sporządzenia dokumentu"), `status`, `deleted_on`, `file`
     (the ZIP's path, empty when not downloaded) and `captured_at`;
   - `entities.csv`, one row per KRS number searched: `krs`, `searched_at`, `found`, `list_rows` (all types, as
     the list counts them) and `complete` (every in-scope row expanded and downloaded); flags as `Tak` / `Nie`
     (amended 2026-10-07, § "Progress");
   - ~~`challenges.csv`, the log of ADR 0013 rule 7~~ (added 2026-10-06; dropped 2026-10-07 by the owner, with
     rule 7: the import carries no challenge counts);
   - one ZIP per expanded row, exactly as "Pobierz dokumenty" delivered it, at `<krs>/<row_document_id>.zip`;
   - "Identyfikator zgłoszenia" is not collected (nothing needs it), and neither is anything from "Pokaż
     zgłoszenie".
3. **Correction groups (constraint 2).** Recommended:
   - step A checks the seed's 8 groups, asking two things: whether each tab has its own download, and whether
     a member can be paired with its tab by the statement's own content (its header dates against the tab's
     "Data sporządzenia dokumentu") without any name;
   - a rule that pairs all 8 exactly as the HAR import did becomes the pairing for script groups;
   - otherwise a group's members stay unpaired (`member_not_in_filing_index`, as now), its rows are indexed and
     dated, and a HAR capture completes it. On the seed that is 8 of 131 statements.
4. **Scope of the listing.** Recommended: only the categories downloaded (types 18 and 19), with `list_rows` per
   entity as the only trace of the rest. Nothing downstream reads types 3, 4 or 20 (the feature families read
   statements and auditor reports). Indexing every row would need an expansion per row for its id, which
   multiplies the pace cost. The data inventory says what is no longer indexed.
5. **Type codes from names.** Recommended:
   - `rdf_document_types.yaml` (a new version) gains, per code, the name as the page shows it and the
     periods it applies to: codes 1, 2 and 5 for periods ending before 2018-01-01, codes 18, 19 and 20 from
     then on;
   - the rule is tested against all 538 seed rows, whose codes came from RDF's own list;
   - a name or period the rule cannot place is indexed with no code and reported, never guessed.
6. **The pace (constraint 4).** Recommended: per action, at most one RDF action (search, list page, expansion,
   download) every 20 seconds. It is how ADR 0007's tier counted, and it is the reading of "3 a minute" least
   likely to be the reason the WAF reacts. Per download is twice as fast. ADR 0013's wording, "3 documents a
   minute", allows it. The choice goes into ADR 0013 either way. *In practice (owner, 2026-10-07): the owner
   sets the pace, slower than this and varying, within ADR 0013's ceiling.*

Settled since, outside this plan: a CAPTCHA is solved by the owner by hand (ADR 0013, rule 2, amended
2026-10-06), and A1 is the Rejestr.io list (ADR 0014).

## Deferrals this plan reopens (found in the doc sweep, 2026-10-06)

Three things were deferred "until the universe grows beyond the seed", and this plan is where it grows. Each
is measured once the list is imported, and goes back to the owner with its counts; none is built here.

- **KRZ** (plan 0009, ADR 0011: deferred until the universe grows beyond the seed). Without it, insolvency
  events after 2021 reach the labels only through the KRS registry, with lag of up to 21 months, so the `alive`
  labels of the newer years are the least reliable. Measure: entities of the list with a post-2021 proceeding in
  the KRS extract, and the lag between decision and entry.
- **The PDF statement tier** (plan 0006, trigger 2): PDF-only years not recoverable from a later filing, and
  whether they concentrate in distressed entities. Measure: `needs_pdf_tier` in `parsed_documents`, joined to
  a later filing of the same entity, split by label.
- **Scans** (plan 0013, risks): on the seed, 459 notes pages and 4 auditor reports have no text layer, nearly
  all from entities with no event. Measure the share on the list, by label, before any text feature is read
  as evidence; OCR stays its own decision.

## Out of scope

- Any list of KRS numbers not supplied by the owner (AGENT_SPEC §6A: no enumeration), and redrawing the
  list to be representative (ADR 0014, the owner's next step).
- The PAD script itself: it is the owner's, and runs on Windows outside the repository. This plan defines
  its output and imports it.
- Types 3, 4 and 20 (decision 4); pre-2018 statements (still out of v1 scope, `rdf_document_types.yaml`).
- KRZ, OCR, the PDF statement tier (plan 0006 stays deferred).

## Steps

### 0. The list (A1, ADR 0014) and A2 over it
- A loader for the owner's list (the version the script runs on, read from outside the repository) into
  `universe_candidates`, KRS numbers only, `discovery_source` naming the list and its SHA-256, beside the
  seed's YAML loader (`acquisition/universe_discovery.py`). Malformed or duplicate numbers are quarantined
  (A1), as the seed's are.
- A2 (GUS BIR1) over it, so every entity the importer meets is in `entity_master`, with the segment checks A2
  already applies (legal form, PKD). Entities A2 rejects are reported in the composition census.
- **The composition census** (ADR 0014, § Consequences), from A2 and, once run over the list, the KRS
  extracts (A4): PKD section F or not, legal form, size, region, registration date, and the pipeline's own
  distress labels. Recorded in the progress section by counts.

### A. Census and the owner's check (no code, except reads of the stores)
- **The owner:** run the script on two seed entities, one of them with a correction group (an entity from
  `filing_index` with `correction_of` set), into a fresh inbox, writing the listing of decision 2.
  - Note whether a correction's tab has its own "Pobierz dokumenty".
  - The ZIPs stay local and are never committed.
- **Then, by counts only:**
  - compare the listing field by field with the same rows' stored details;
  - test the pairing rule of decision 3 on the 8 seed groups;
  - test the type-name rule of decision 5 on the 538 rows.

  Recorded in the progress section.

### B. Manifest (`acquisition/manifest.py`)
- `filing_index.rdf_document_id` (unique per KRS where set), with the backfill of decision 1.
- `filing_index.listing_sha256`: the stored listing a row's detail fields came from. A row whose detail came
  from a HAR keeps `detail_sha256`; a row from the listing has `listing_sha256` and counts as detailed.
  `FilingDocumentState.needs_detail` and its readers learn this.
- A table `rdf_listed_entities` (`krs`, `searched_at`, `found`, `list_rows`, `complete`, `listing_sha256`,
  `ingestion_run_id`), so completeness is a stored fact, not a guess. Migration tests as for earlier columns.

### C. The importer (`acquisition/script_import.py`, fetch tier `pad_script`)
- Store both listings raw before reading them (invariant 2), then:
  - parse them, refusing the whole file on a bad header;
  - check every row: dates in order (period end < submission ≤ `captured_at`), `row_document_id` naming a row
    of the same KRS, and no two rows disagreeing on one id;
  - create or complete `filing_index` rows (decision 1) with the listed date as `known_from` and
    `listing_sha256` as its source. A detail captured later in a HAR replaces the date and clears the source,
    as for the auditor reports.
- Per ZIP:
  - check its members against its group (decision 3);
  - redact (ADR 0009: signatures, PDF metadata, members renamed to their row's token);
  - refuse the ZIP if `personal_data_markers` finds anything after redaction;
  - store it and record the download on every row it covers.
- **Refusals are reported, never dropped** (invariant 4):
  - entities not in `entity_master` (A2 runs first, `not_in_entity_master`);
  - unknown type names;
  - unmatched rows;
  - ZIPs with no row, rows with no ZIP;
  - entities whose listing is incomplete.
- Re-importing the same inbox adds nothing (invariant 5). A later listing that shows a deletion or a new
  correction updates the row as `har_import.py` does.

### D. Wiring
- Settings: `RDF_SCRIPT_INBOX` (default `.cache/rdf_script_inbox`, gitignored), in `.env.example`.
- A Dagster asset `rdf_script_import` beside `rdf_manual_import`, with the blocking `personal_data` check after
  it (plan 0011). Run metadata gives the refusal counts.
- `report_import.py` stays for the seed's existing list. A note says the script's importer supersedes it for
  new captures.

### E. The seed as the acceptance test
The owner runs the script on all 17 seed entities (about 180 documents: a few hours, depending on the pace),
and the importer loads them into an empty database. Every column of the statements' and reports' rows in
`filing_index` must equal today's HAR-built rows, after the key and lineage columns are removed:
- the period, status and deletion;
- the submission date;
- the correction link;
- the stored bytes' hash after redaction.

The canonical financial facts rebuilt from them must also be identical. Every difference is explained in the
progress section before this plan closes.

### F. Docs
- README: § "Manual RDF capture" gains "Scripted downloads", covering the listing contract, the inbox and the
  import.
- The data inventory: §2's status, the credentials table, and the types no longer indexed.
- DIRECTORY_STRUCTURE: the new module and inbox.
- ADR 0013: the pace is the owner's, within its ceiling (decision 6).
- AGENT_SPEC §6A: the A3 tiers.

## Tests (`tests/acquisition/`, no network; synthetic listings and ZIPs, no real names)

- Listing parsing:
  - a bad header or a missing column refuses the file;
  - "Data sporządzenia" in the date column is caught by the date-order check where it can be.
- Keys:
  - a row matches by `rdf_document_id`, then by the single-candidate rule, else becomes `id-<n>`;
  - a later HAR completes it and adds no second row.
- Completeness: an incomplete entity's missing documents are reported, and its `rdf_listed_entities` row says
  so.
- Redaction:
  - a ZIP carrying a signature and PDF metadata is stored redacted, with `received_sha256` naming the original;
  - a member name that is not a token fails the `personal_data` check.
- Corrections: the pairing rule of decision 3, or the unpaired path, on a synthetic group.
- Type codes: the name-and-period rule on every combination in config; an unknown name is indexed with no
  code.
- Idempotence: importing twice gives the same rows and objects.
- Point in time: the leakage test runs unchanged, and one synthetic entity whose `known_from` comes from a
  listing is added to its warehouse.

## Definition of done

- [x] Owner decisions 1–6 made (2026-10-06, as recommended).
- [x] Step 0: the list loaded, A2 run over it, its composition census recorded (2026-10-09; list v1).
- [ ] Step A's census in the progress section; the decisions revisited with it.
- [ ] `rdf_script_import` built, with the manifest changes, the `personal_data` check passing after it.
- [ ] The seed reproduced through the script (step E), every difference explained.
- [ ] `make check` and `make test-integration` green; docs from step F updated. *(Green and written,
  2026-10-08; to be swept again after step E.)*

## Risks

- **The page changes.** A PAD script reads the page's layout; a redesign breaks it silently or, worse, shifts a
  column. The importer's checks (date order, ids per KRS, type names from config) catch a shifted field; the
  seed comparison of step E is the regression test to rerun after any script change.
- **The WAF.** ADR 0013's rule stands: a challenge stops the run, and more challenges are a reason to revisit
  the route, not to tune the script. With no challenge log (rule 7 withdrawn, 2026-10-07), nothing in the
  import shows that rate; only the owner does.
- **A listed date typed or read wrong** becomes a wrong `known_from`, and so a leak or a lost signal. The
  listing is stored raw, every date points back to it, and the date-order check bounds it; step E measures the
  agreement with the details on the seed.
- **Personal data in the inbox.** The ZIPs as downloaded carry signatures and filers' file names. The inbox is
  gitignored and the pre-commit hook refuses them; they are deleted once imported (ADR 0009).
