Welcome to the openneuro-annotations wiki!

# March 2026 processing

## Goal
Bulk-annotate (using a combo of heuristics and LLM-assisted annotation) all unannotated datasets needed to achieve ~50% coverage of OpenNeuro by number of subjects.

## Results
- Code for bulk annotation: https://github.com/neurobagel/annotate-openneuro
- 68/90 datasets of interest were successfully processed through all steps (JSONLDs added to node)
  - Variables annotated: participant ID, session ID, age, sex, assessment
  - Variables not annotated: diagnosis, derivative metadata
- N increase from 321 datasets, 18499 subjects to 389 datasets, 34674 subjects

## Processing notes

## Curating data for annotation
### On `participants.tsv` files in `annotate-openneuro/data/`:
- Some of them are empty files
- Some of them just include a git annex object path (aren't actually tables)
- Do not necessarily match what's in https://github.com/OpenNeuroDatasets (?)
  - e.g., see note below on `ds006169`

Logs:
```
WARNING: D:\neurobagel\annotate-openneuro\data\ds003012.tsv: Could not parse file due to error Error tokenizing data. C error: Expected 16 fields in line 14, saw 17
, skipping
WARNING: D:\neurobagel\annotate-openneuro\data\ds005467.tsv: Could not parse file due to error 'utf-8' codec can't decode byte 0xef in position 40: invalid continuation byte, skipping
INFO: participants.tsv files that could not be parsed: 2/1625: ds003012, ds005467
```

```
INFO: Datasets with participants.tsv containing >=1 data rows: 1256/1623
WARNING: ds006169.tsv: does not have a 'participant_id' column
WARNING: ds002717.tsv: does not have a 'participant_id' column
WARNING: ds005713.tsv: does not have a 'participant_id' column
WARNING: ds004393.tsv: does not have a 'participant_id' column
INFO: Datasets missing 'participant_id' column (4/1256): ds006169, ds002717, ds005713, ds004393
INFO: Datasets that could not be parsed (0/1256): 
INFO: Datasets needed to cover ~50% of participants: 117/1256
INFO: Num. annotated datasets in top 50%: 27/117
INFO: Num. datasets requiring annotation in top 50%: 90/117
INFO: Unannotated dataset in top 50% with most columns: ds004796, n_columns: 87
INFO: Unannotated dataset in top 50% with fewest columns: ds006148, n_columns: 2
```

### On potential future improvements for `get_openneuro_tabular_overview.py`:
- `ds006169` is a large dataset (around 257 subjects) and appears to have a well-formatted TSV in https://github.com/OpenNeuroDatasets/ds006169/blob/main/participants.tsv, but the fetched version is comma-separated and thus excluded
- Datasets not detected with `participant_id` column:
  - `ds006169` (n=257) - has `participant_id` column but is a CSV (see above note)
  - `ds002717` (n=59) - CSV, col is called `bids code` instead of `participant_id`
  - `ds005713` (n=51) - called `BIDS_ID` instead
  - `ds004393` (n=31) - called `participant_ID` instead
- Some of the 4 datasets missing `participant_id` is due to using a different ID column, e.g. `participant_ID` or `BIDS_ID`
  - **NOTE:** we could make the script more flexible in using the number of rows directly instead of relying on `participant_id` column unique value counts, but checking for `participant_id` is probably still a good thing to do because a) it indicates whether there will be a column in the pheno TSV that matches BIDS subject IDs (required for the CLI) and b) this is technically a [compulsory column](https://bids-specification.readthedocs.io/en/v1.4.0/03-modality-agnostic-files.html#participants-file) for BIDS (not sure if BIDS validation fails without it though)
- Cumulative sum should be recalculated for unannotated subset of datasets
- Sort order not stable across runs - can use `kind=stable`

### On fetching `participants.json` files (as of 2026/03/15)
- 1695 / 1858 dataset repos in OpenNeuroDatasets are not empty
  - Datasets missing `participants.json`: 792 / 1695
- We currently have `participants.json` for some datasets where we don't have the corresponding `participants.tsv` files, possibly because the two file types were fetched several weeks apart? These are:
```
ds001354
ds001868
ds001919
ds002351
ds002393
ds002862
ds002894
ds002912
ds002939
ds002941
ds003028
ds003419
ds003552
ds003565
ds003722
ds003821
ds005698
ds006576
ds006686
ds007100
ds007329
ds007353
ds007358
ds007369
ds007376
ds007387
ds007388
ds007391
ds007394
ds007454
ds007471
ds007486
```

## Annotating datasets
### Raw data quality issues or idiosyncracies

`ds006169` is a large dataset (around 257 subjects) and appears to have a well-formatted TSV in https://github.com/OpenNeuroDatasets/ds006169/blob/main/participants.tsv, but the fetched version is comma-separated and thus excluded

### 90 datasets currently covering top 50% of OpenNeuro

- some `Levels` in `participants.json` don't exactly match values found in the TSV, e.g. "one" instead of "1"
- some column values are described in column description rather than in `Levels`
- some age columns are a mix of ints and bounded, e.g. numbers up to 90 = 90+
  - ⚠️ Neurobagel currently doesn't support mixed formats
- some age columns have values that are categorical ranges, but in the format `"X to Y"` instead of `"X-Y"` -> not supported by our `nb:FromRange` conversion
- some datasets have both "sex" and "gender" columns
  - ⚠️ Neurobagel currently doesn't support this

Specific dataset issues:
- ds006923: `participants.json` has a top-level [`"Description"` key](https://github.com/neurobagel/annotate-openneuro/blob/main/data/ds006923.json#L2) that is not Neurobagel data dict schema valid
- ds005143: has age and sex columns swapped

### Other datasets
- ds002873 - invalid participants.json, is a list of dicts
- ds006159 - participants.json is a git annex object path
- ds007329 - participants.json is a git annex object path

## Commonly encountered variables that are not supported by Neurobagel data model
race, ethnicity, education, handedness, body mass index/BMI, weight, release, occupation, income, species, strain

## Common neuropsych assessments not covered by our SNOMED terms list
- stop-signal task
- balloon analogue risk taking task
- go/no-go task
- n-back
- Edinburgh handedness inventory
- ...

## Datasets lost during process

Annotated data dictionary generation: 89/90 🆗 (1 lost)
- ds006923 - raw participants.json not schema valid (see details above)

Pushing data dictionaries to OpenNeuroDatasets-JSONLD using the `tools` API: 88/89 🆗 (1 lost)
- ds005270 - see issue https://github.com/neurobagel/tools/issues/80

Running the CLI: 68/88 🆗 (20 lost)
- For details on common CLI failures, see https://github.com/neurobagel/planning/issues/371#issuecomment-4159926707

## Updates to OpenNeuro node
Initial numbers: `Summary stats: 321 datasets, 18499 subjects`
After update: `Summary stats: 389 datasets, 34674 subjects`