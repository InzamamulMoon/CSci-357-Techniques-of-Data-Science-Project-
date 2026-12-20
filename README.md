# Catching Spam Texts: Word Counts vs. a Pretrained Language Model

**Team:** Inzamamul Moon

**Result:** On a test using 774 text messages, a classifier on top of a frozen DistilBERT model caught 88 of 96 spam messages, compared with 81 for the basline that utilizes a
 a word-count logistic regression, with each model giving one false alarm.

## Data
Kaggle: SMS Spam Collection Dataset (https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset).
1. Download `spam.csv` from the Kaggle page.
2. Set `DATA_PATH` at the top of the notebook to where the file is.

## Install
`pip install pandas numpy scikit-learn matplotlib torch transformers'
pip install pandas==2.3.3 numpy==2.1.3 scikit-learn==1.6.1 matplotlib==3.10.0 torch==2.11.0 transformers==5.20.2

## Run
Open csci-357-techniques-of-data-science-project.ipynb` and run all cells in order. The notebook covers data preparation, the baseline, the network, and all figures and tables.

## Time and hardware
Run on Kaggle notebook, CPU only. Computing the DistilBERT model took about 4 minutes. Training the classifier took around 2.4 seconds. And  the basline took about 0.12 seconds.
With a random seed fixed to 42, so repeated runs give the same results.

**Links:** [Video](https://drive.google.com/file/d/1Mz90IF9wk43eb3rixhmvY_AOX211EAqd/view?usp=sharing) | [Kaggle notebook] (https://www.kaggle.com/code/inzamamulmoon/csci-357-techniques-of-data-science-project)
