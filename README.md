<a className="gh-badge" href="https://datahub.io/core/clinical-trials-us"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Two sample records from ClinicalTrials.gov, the US registry of clinical studies in people, one with posted results and one without. The registry itself holds more than 600,000 studies, and the page explains how to get them all.

US law has required most drug and device trials to be registered at [ClinicalTrials.gov](https://clinicaltrials.gov/) since 2007, under the [FDA Amendments Act](https://clinicaltrials.gov/policy/fdaaa-801-final-rule).

## Data

* `data/NCT00000102.xml`: a study without results
* `data/NCT01101477.xml`: a study with results

Both are in the XML format the site used until 2024.

## Get the full registry

ClinicalTrials.gov now offers its records as JSON through a [free API](https://clinicaltrials.gov/data-api/api), with no key needed. For example, [this address](https://clinicaltrials.gov/api/v2/studies/NCT01101477) returns the second sample record. In December 2026 it held about 617,000 studies, of which about 82,000 had posted results. In February 2013 it held 140,000, and 8,000 had results.

`extract.js` is an unfinished script for the old XML format and does not read the JSON.
