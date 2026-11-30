# Changelog

## pharmaversesdtm 1.6.0

### New Features

- Neurological disease specific SDTM datasets have been added:
  `rs_neuro` item-level Clinical Dementia Rating (CDR) box scores and
  `ft_neuro`: item-level Mini-Mental State Examination (MMSE) results.
  ([\#258](https://github.com/pharmaverse/pharmaversesdtm/issues/258))

- Oncology response data for PCWG4 criteria (`rs_onco_pcwg4`) was added.
  ([\#261](https://github.com/pharmaverse/pharmaversesdtm/issues/261))

### Various

Developer Notes

- Updated `oe_ophtha` to remove post dose records for OETESTCD “AREA”.
  ([\#255](https://github.com/pharmaverse/pharmaversesdtm/issues/255))

- Added clickable links to personal websites or GitHub profiles in the
  home page sidebar for every
  [pharmaversesdtm](https://pharmaverse.github.io/pharmaversesdtm/)
  author.
  ([\#252](https://github.com/pharmaverse/pharmaversesdtm/issues/252))

- Fixed an issue with newly added documentation tool tips not appearing
  as expected.
  ([\#251](https://github.com/pharmaverse/pharmaversesdtm/issues/251))

## pharmaversesdtm 1.5.0

CRAN release: 2026-07-01

### New Features

- Updated `oe_ophtha` to include new tests applicable for Geographic
  atrophy (GA) indication.
  ([\#247](https://github.com/pharmaverse/pharmaversesdtm/issues/247))

- Added `rs_onco_lymphoma` RS domain dataset for lymphoma studies using
  Lugano 2014 response criteria.
  ([\#235](https://github.com/pharmaverse/pharmaversesdtm/issues/235))

- Added pTau-181 to `lb_neuro`.
  ([\#244](https://github.com/pharmaverse/pharmaversesdtm/issues/244))

### Documentation

- Added the link for “Preview SDTM vignette” in `README.md`.
  ([\#242](https://github.com/pharmaverse/pharmaversesdtm/issues/242))

## pharmaversesdtm 1.4.1

CRAN release: 2026-03-30

### Documentation

- Included CSV versions of all SDTM data under `inst/extdata` for ease
  of use of non R programmers.
  ([\#221](https://github.com/pharmaverse/pharmaversesdtm/issues/221))

- Added Microbiology (`mb`), Susceptibility (`ms`) and Biospecimen
  Events (`be`) SDTM linked datasets.
  ([\#217](https://github.com/pharmaverse/pharmaversesdtm/issues/217))

- Added `ARMNRS` and `ACTARMUD` to `dm`, `dm_metabolic`, `dm_neuro`,
  `dm_peds`, `dm_vaccine`.
  ([\#214](https://github.com/pharmaverse/pharmaversesdtm/issues/214))

- Added a new vignette “Datasets Preview” to preview all datasets
  included in the package.
  ([\#146](https://github.com/pharmaverse/pharmaversesdtm/issues/146))

### Various

Developer Notes

- Removed the link for “Preview SDTM vignette” from `README.md` as it is
  causing issue for release.
  ([\#240](https://github.com/pharmaverse/pharmaversesdtm/issues/240))

- Updated the `pkgdown` website and its functionalities included a dark
  mode, and added a new PR workflow in `.github/common.yml` triggered by
  “\[create website\]” in PR titles.
  ([\#230](https://github.com/pharmaverse/pharmaversesdtm/issues/230))

- Added the `Downloads` Badge.
  ([\#229](https://github.com/pharmaverse/pharmaversesdtm/issues/229))

## pharmaversesdtm 1.4.0

CRAN release: 2026-01-10

### New Features

- Added `VISITDY` in `pc`.
  ([\#219](https://github.com/pharmaverse/pharmaversesdtm/issues/219))

- Updated QSTESTCD in `qs_ophtha` to be consistent with CDISC
  terminology. Also reduced the number of records for ease of use.
  ([\#172](https://github.com/pharmaverse/pharmaversesdtm/issues/172))

- Added BRTHDTC in `dm` and `dm_metabolic`.
  ([\#195](https://github.com/pharmaverse/pharmaversesdtm/issues/195))

- Following Neurological Disease Specific SDTM datasets have been added.
  ([\#198](https://github.com/pharmaverse/pharmaversesdtm/issues/198),
  [\#202](https://github.com/pharmaverse/pharmaversesdtm/issues/202),
  [\#203](https://github.com/pharmaverse/pharmaversesdtm/issues/203))

  - `dm_neuro`
  - `nv_neuro`
  - `suppnv_neuro`
  - `ag_neuro`
  - `lb_neuro`

- Updated `rs_onco_pcwg3` to correct the misclassification of `PDu` and
  to remove the `TMRESP` records.
  ([\#193](https://github.com/pharmaverse/pharmaversesdtm/issues/193))

- Added `lb_onco_pcwg3` dataset which contains PSA measurements for PCWG
  criteria.
  ([\#197](https://github.com/pharmaverse/pharmaversesdtm/issues/197))

- Added the Lumipulse G pTau217, β-Amyloid 1-42 Plasma and their Ratio
  in `lb_neuro`.
  ([\#211](https://github.com/pharmaverse/pharmaversesdtm/issues/211))

### Documentation

- The reference page has been updated to categorize datasets by
  therapeutic areas.
  ([\#204](https://github.com/pharmaverse/pharmaversesdtm/issues/204))

### Various

Developer Notes

- Updated [lintr](https://lintr.r-lib.org) configurations to use central
  configurations from
  [admiraldev](https://pharmaverse.github.io/admiraldev/).
  ([\#194](https://github.com/pharmaverse/pharmaversesdtm/issues/194))

- Generated different sites for the development and released versions of
  the package.
  ([\#207](https://github.com/pharmaverse/pharmaversesdtm/issues/207))

- Updated the pull request template to include the corrected package
  website name.
  ([\#223](https://github.com/pharmaverse/pharmaversesdtm/issues/223))

## pharmaversesdtm 1.3.1

CRAN release: 2025-08-21

### New Features

- Added Anti-Drug Antibody specific SDTM dataset `is_ada`.
  ([\#183](https://github.com/pharmaverse/pharmaversesdtm/issues/183))

### Documentation

- The package maintainer was updated from Edoardo Mancini to Lina Patil.
  ([\#186](https://github.com/pharmaverse/pharmaversesdtm/issues/186))

- `Cytel Inc.` was added to the `LICENSE.md`.
  ([\#185](https://github.com/pharmaverse/pharmaversesdtm/issues/185))

### Various

Developer Notes

- Added copyright holder logos
  ([\#184](https://github.com/pharmaverse/pharmaversesdtm/issues/184))

## pharmaversesdtm 1.3.0

CRAN release: 2025-07-04

### New Features

- Units for `eg` dataset were updated to be consistent with SDTM
  guidelines.
  ([\#129](https://github.com/pharmaverse/pharmaversesdtm/issues/129))

- Added following Metabolic specific SDTM datasets:
  ([\#136](https://github.com/pharmaverse/pharmaversesdtm/issues/136),
  [\#139](https://github.com/pharmaverse/pharmaversesdtm/issues/139))

  - `dm_metabolic`
  - `qs_metabolic`
  - `vs_metabolic`
  - `lb_metabolic`.

- Updated `oe_ophtha` to include both pre and post-dose IOP.
  ([\#134](https://github.com/pharmaverse/pharmaversesdtm/issues/134))

- Updated `ex_vaccine` dataset to remove the non-standard CDISC SDTM
  variables.
  ([\#170](https://github.com/pharmaverse/pharmaversesdtm/issues/170))

- Oncology response data for PCWG3 criteria (`rs_onco_pcwg3`) was added.
  ([\#143](https://github.com/pharmaverse/pharmaversesdtm/issues/143))

### Documentation

- Removed outdated references to [renv](https://rstudio.github.io/renv/)
  in the package README.
  ([\#113](https://github.com/pharmaverse/pharmaversesdtm/issues/113))

- Added test short names and test names (`xxTESTCD`/`xxTEST`)
  description in the “Details” section, when available.
  ([\#145](https://github.com/pharmaverse/pharmaversesdtm/issues/145))

Developer Notes

- Ungrouped `lb_metabolic` prior to export
  ([\#152](https://github.com/pharmaverse/pharmaversesdtm/issues/152))
- Added `metatools` as a dependency needed for development tasks
  ([\#153](https://github.com/pharmaverse/pharmaversesdtm/issues/153))
- Removed namespaces from function calls in `lb_metabolic.R`
- Removed unnecessary “Documentation Process” section from `README.md`
  ([\#156](https://github.com/pharmaverse/pharmaversesdtm/issues/156))
- Harmonized code to load the SDTMs using `pharmaversesdtm::xx`
  ([\#157](https://github.com/pharmaverse/pharmaversesdtm/issues/157))
- Harmonized code using `magrittr` pipe
  ([\#158](https://github.com/pharmaverse/pharmaversesdtm/issues/158))
- Added back pharmaversesdtm Hex and corresponding alternative text
  ([\#159](https://github.com/pharmaverse/pharmaversesdtm/issues/159))
- Ensured all datasets have populated variables labels
  ([\#162](https://github.com/pharmaverse/pharmaversesdtm/issues/162))
- Changed units of insulin and triglycerides in `lb_metabolic`
  ([\#167](https://github.com/pharmaverse/pharmaversesdtm/issues/167))
- Fixed typo in `tu_onco_recist` dataset
  ([\#171](https://github.com/pharmaverse/pharmaversesdtm/issues/171))
- Ensured R files generated by `create_sdtms_data.R` are compliant with
  [styler](https://github.com/r-lib/styler)
  ([\#179](https://github.com/pharmaverse/pharmaversesdtm/issues/179))

## pharmaversesdtm 1.2.0

CRAN release: 2025-01-23

### New Features

- Oncology response data for GCIG criteria (`rs_onco_ca125` and
  `supprs_onco_ca125`) was added.
  ([\#124](https://github.com/pharmaverse/pharmaversesdtm/issues/124))

- Added variable-by-variable breakdown of dataset within reference
  pages.
  ([\#111](https://github.com/pharmaverse/pharmaversesdtm/issues/111))

Developer Notes

- Internally re-worked the way reference pages are constructed to
  automate the process.
  ([\#111](https://github.com/pharmaverse/pharmaversesdtm/issues/111))

## pharmaversesdtm 1.1.0

CRAN release: 2024-10-25

### New Features

- Pediatrics data for anthropometric measures (`dm_peds` and `vs_peds`)
  was added.
  ([\#88](https://github.com/pharmaverse/pharmaversesdtm/issues/88))

- `CMENRTPT` variable was added to the `cm` dataset.
  ([\#120](https://github.com/pharmaverse/pharmaversesdtm/issues/120))

- `AELOC` variable was added to the `ae_ophtha` dataset.
  ([\#110](https://github.com/pharmaverse/pharmaversesdtm/issues/110))

Developer Notes

- Activated automatic version bumping CICD workflow.
  ([\#122](https://github.com/pharmaverse/pharmaversesdtm/issues/122))

## pharmaversesdtm 1.0.0

CRAN release: 2024-06-06

### New Features

- Add URINE records to `pc` and `pp`.
  ([\#90](https://github.com/pharmaverse/pharmaversesdtm/issues/90))

- Update `PPCAT` so that it corresponds to `PCTEST`.
  ([\#91](https://github.com/pharmaverse/pharmaversesdtm/issues/91))

- Oncology response data for IMWG criteria (`rs_onco_imwg` and
  `supprs_onco_imwg`) was added.
  ([\#86](https://github.com/pharmaverse/pharmaversesdtm/issues/86))

- Update `PPSTRESC` and `PPORRES` so they are character.
  ([\#102](https://github.com/pharmaverse/pharmaversesdtm/issues/102))

## pharmaversesdtm 0.2.0

CRAN release: 2023-12-01

### New Features

- Following Vaccine Specific SDTM datasets have been added.
  ([\#4](https://github.com/pharmaverse/pharmaversesdtm/issues/4))

  - `ce_vaccine`
  - `dm_vaccine`
  - `ex_vaccine`
  - `face_vaccine`
  - `is_vaccine`
  - `vs_vaccine`
  - `suppce_vaccine`
  - `suppdm_vaccine`
  - `suppex_vaccine`
  - `suppface_vaccine`

- Oncology response data for iRECIST criteria (`rs_onco_irecist`) was
  added.
  ([\#32](https://github.com/pharmaverse/pharmaversesdtm/issues/32))

- [`get_terms()`](https:/pharmaverse.github.io/pharmaversesdtm/263_release_1-6-0/reference/get_terms.md)
  now expects `TERMCHAR` instead of `TERMNAME` in alignment with
  [this](https://github.com/pharmaverse/admiral/issues/2186)
  [admiral](https://pharmaverse.github.io/admiral/) issue.
  ([\#76](https://github.com/pharmaverse/pharmaversesdtm/issues/76))

## pharmaversesdtm 0.1.1

CRAN release: 2023-09-05

### Documentation

- Fixed redirected links on website for CRAN release.

## pharmaversesdtm 0.1.0

### New Features

- Ophthalmology variants of `ex` and `qs` SDTM datasets added.
  ([\#15](https://github.com/pharmaverse/pharmaversesdtm/issues/15))
- Migrate data and function
  [`get_terms()`](https:/pharmaverse.github.io/pharmaversesdtm/263_release_1-6-0/reference/get_terms.md)
  from `admiral.test`.
  ([\#1](https://github.com/pharmaverse/pharmaversesdtm/issues/1),
  [\#49](https://github.com/pharmaverse/pharmaversesdtm/issues/49))
- Oncology datasets `tu_onco_recist`, `tr_onco_recist`, and
  `rs_onco_recist` using RECIST 1.1 response criteria. The datasets
  contain just a few patients. They are intended for vignettes and
  examples of ADaM datasets creation.
  ([\#33](https://github.com/pharmaverse/pharmaversesdtm/issues/33))
