# Web-Data-Integration
This web data integration project is carried out in three steps. These are Schema mapping, Identity resolution and Entity matching. Each of these steps is attributed a single folder and can work as a standalone application, which might need the output of the previous step as input. In the following a short explanation of how each folder works will be given.

## Schema mapping
Requirements: Python 3.12.3 suffices, installment of all imports used in the notebook.

This folder includes a jupiter notebook that contains the code for downsampling and schemamapping. The final datasets with a integrated schema can be found in the folder Datasets_integrated_schema and are named according to their source (open_alex, dblp or crossref). 

### Initial Datasets
Because of size constraints the initial datasets could not be included in the git repository. 
But they can be accessed and downloaded by the user of the notebook themselfs. Than you should put them in the same folder as the notebook and rename them according to the names specified in the notebooks loading dataset section.

The datasets open_alex and crossref can be accessed through their respective API's. For comparision purposis that call should only retrive CS papers from 2018 to 2020. Additionally the call from open_alexshould further only retrieve papers with > 10 citations. We choose those constraints for storage and compute time purposes. (Otherwise the dataset would be ~100gb).
While for the DBLP dataset the download of a file dump suffices.

### Notebook
This notebook is made up of two parts. 
First the downsampling part, which loads the datasets, finds all entries that are present in all 3 dataset and downsamples them to create the final datasets which includes corner cases and normal matchings.
Second the Schemamapping part, which maps these downsampled datasets to the same schema and writes them to the folder Datasets_integrated_schema

## Identity Resolution
Requirements: Python 3.12.3 suffices, installment of all imports used in the notebook (scikit-learn, xgboost, numpy, pandas, etc.).

This folder includes the complete pipeline for deduplicating and matching records between the DBLP dataset and the two target datasets (Crossref and OpenAlex). The pipeline is designed to be modular, covering blocking, feature engineering, and supervised classification.

### Pipeline Overview
The process is divided into several key stages:

1.  **Blocking:** To handle computational constraints, we employ a token-based blocking strategy on normalized author names ($N=2$). This reduces the comparison space by only considering candidates that share at least two author name tokens.
2.  **Hard Example Mining:** To prevent the model from learning trivial features, we implemented a **disagreement-based mining strategy**. We trained a lightweight Logistic Regression model to identify "corner cases"—pairs with high textual similarity that were rejected by a global greedy assignment. These were verified and added to the training set to force the final models to learn finer decision boundaries.
3.  **Feature Engineering:** We generated a robust feature set comparing Title, Authors, and Date. Using Random Forest analysis, we selected the top 7 discriminative features (including *Title Prefix*, *Jaro-Winkler*, and *MRA Phonetic*) for our tree-based models to ensure efficiency and performance.

Our final model (XGBoost) achieved F1-scores **$>0.98$** on the test splits, demonstrating high precision even on difficult corner cases.

### Data Fusion
Requirements: Python 3.12.11 suffices, installment of all imports used in the notebook (mainly PyDI).

A gold standard for the fusion is created by researching the attribute values for a sample of 24 randomly selected papers. The process of randomly selecting papers is documented in helper.ipynb. Here, we take the first 20 entries of DBLP-Crossref and DBLP-OpenAlex correspondences. We then take 20 unique entries (based on DOI) based on the union of both of the samples. After that we randomly manually added 4 more entries to gain a gold standard size of 24. 
Information was gathered by searching the DOI in google and extracting information present on the publishers page or in the paper's PDF. We avoided information given by DBLP, OpenAlex or Crossref if they were stated on the sites.
Publisher is removed in the fusion process as it is only contained in one data soruce, thus making fusion impossible.
A baseline is built for each attribute. We iteratively enhance leanerns for each attribute. Multiple setups for each attribute are tried and documented under observations.
