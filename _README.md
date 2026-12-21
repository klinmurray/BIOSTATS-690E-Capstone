# BIOSTATS-690E-Capstone


## Data source

Data and documentation files were downloaded on 09/09/2026
from https://causeweb.org/tshs/acupuncture/

The raw data file was downloaded as `acupuncture_data_reduced.RData` 
and is stored in the folder `data/raw`.

The 2 raw data documentation files were downloaded as 
`Acupuncture Data Dictionary_2.pdf` & `Acupuncture Dataset Introduction_2.pdf`
and are stored in the folder `data/original_documentation`.


## The `data` folder

The folder `data` contains 3 subfolders: `original_documentation`, `raw`, 
and `processed`. 

The subfolder `original_documentation` contains the documentation files 
that accompanied the original data download.

The subfolder `raw` contains the original data download, 
exactly as provided by the online source.

The subfolder `processed` contains data files that have been modified from the 
original in `raw`. These files are used in my analysis. Contents:
- `acupunc_full.RData`: the original raw data, but the variable `practice_id` 
  has been renamed `gp`, and the variables `id`, `sex`, `migraine`, 
  `acupuncturist`, `gp`, and `group` have been converted from numeric type into 
  factor type. Contains 14 variables and 401 observations. Created by 
  `scripts/01-data_management.qmd`.
- `acupunc.RData`: the same as `acupunc_full.RData` but filtered to include only
  subjects with migraine (as opposed to tension-type headache). Contains 
  14 variables and 377 observations. Created by 
  `scripts/01-data_management.qmd`.


## The `scripts` folder

This folder contains the following scripts, as well as their rendered 
html files and package citations.

- `01-data_management.qmd`: converts the original raw data into better formats 
  for analysis, creating the `data` files `processed/acupunc_full.RData` & 
  `processed/acupunc.RData`. These data files are then used in `02-EDA.qmd`.
- `02-EDA.qmd`: Exploratory data analysis on both the full data 
  (i.e. `processed/acupunc_full.RData`) 
  and migraine patients only (i.e. `processed/acupunc.RData`), 
  with more focus given to the latter.
- `03-power.qmd`: Power and sample size calculation. Includes: trying to 
  replicate Vickers' original sample size calculation; new ICC-based power 
  calculation; and draft of write-up for power and sample size calculation.
- `04-modeling.qmd`: Main project analysis. Includes a replication of Vickers' 
  original ANCOVA analysis, as well as novel mixed model analysis. 


## The `figures` folder

This folder contains figures that appear in the final manuscript.


## The `tables` folder

This folder RData files that are used to generate tables 
within the final manuscript.


## Other files

- `final_manuscript.qmd`: The final report for this project. Draws on the 
  `data`, `figures`, and `tables` folders, using ideas that appeared `scripts`.
- `final_manuscript.html`: The rendered version of `final_manuscript.qmd`
- `references.bib`: Bibliography for the final manuscript
- `presentation-slides.pdf`: Slide deck from the project presentation. 
  Made with Google Slides.
