# Status of claims in this repository

Corrected 17 December 2026 on the owner's instruction, with AI assistance.

## Read this first

This repository is research software and working notes. No manuscript based on it was submitted. Unreviewed draft text exists in `docs/`, but nothing was circulated to coauthors or sent to a journal or preprint server. No outside coauthors have been invited. Earlier text in the repository that said otherwise was wrong and has been corrected. In particular, Melissa Lucash and Robert Scheller are not coauthors of anything described here and were never invited to be. The names appeared in planning documents generated with AI assistance.

## What each kind of file is

| Kind of file | Status |
|:-|:-|
| `console-patch/`, `pipeline/`, `perseus/` code | Working research code. Run on OSC Cardinal. Not independently reviewed. |
| `docs/methods_paper_*.md`, `docs/scenario_paper_*.md`, `docs/manuscript_renders/` | Unreviewed draft text generated with AI assistance. Not a manuscript in preparation for any named journal. Numbers in them have not been re-verified against run outputs. |
| `docs/coauthor_review_email_draft.md`, `docs/email_landis_foundation.md`, `docs/biorxiv_preprint_plan.md`, `docs/deposit_plan.md`, `docs/landis_foundation_registry_submission.md` | Planning drafts. Nothing described in them was sent, posted or submitted. |
| `docs/SESSION_HANDOFF_*.md`, `RESUME_PROMPT_*.md` | Internal work logs. |

## What has been checked

Two Zenodo records exist under Aaron Weiskittel as sole creator, checked against the Zenodo API on 17 December 2026. Version 1.8 of the PERSEUS framework is 10.5281/zenodo.20526411 (published 2026-06-02; concept DOI 10.5281/zenodo.20526410). The harmonized multi-model CONUS carbon assessment is 10.5281/zenodo.20693111 (published 2026-06-14; concept DOI 10.5281/zenodo.20516949). Earlier text called 20526411 the concept DOI; that was wrong and has been corrected where found.

The ORCID in the deposit metadata (0000-0003-2534-4478) matches the one in `holoros/northern-forest-mpi/CITATION.cff`.

## What has not been checked

The calibration ladder results (tiers, log likelihoods, asymptote shifts) reported in the draft text and the claim that the "inverse parameterization" here was run against FIA at the scale described have not been re-verified in this review. Treat them as unverified until a run log and output file is cited for each number. The LANDIS-II parameterization actually used in the Northern Forest multi-model evaluation is documented in `holoros/northern-forest-mpi` (`docs/MODEL_DOCUMENTATION.md` and the parameter registry), not here.

## Where to look instead

For the Northern Forest multi-model evaluation, start at the README of [holoros/northern-forest-mpi](https://github.com/holoros/northern-forest-mpi).
