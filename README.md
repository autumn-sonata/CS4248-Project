# CS4248-Project: Fake News Classification

Classifies news articles as **satire, hoax, propaganda or trusted** and compares a Logistic Regression baseline with CNN, BiLSTM (GloVe) and DistilBERT models. Also tests how well the models generalise to outside datasets, with NER masking and synonym augmentation. NUS CS4248 (Natural Language Processing) group project.

**Stack:** Python · TensorFlow / Keras · scikit-learn · spaCy · Hugging Face DistilBERT

## Results

4-way macro F1-score (%) on the Labeled Unreliable News (LUN) dataset, from the [project report](CS4248_Project_Final_Report_Group_2.pdf):

| Model | LUN-dev | LUN-test |
| --- | --- | --- |
| Logistic Regression | 95.93 | 71.58 |
| CNN | 96.63 | 54.29 |
| **BiLSTM (GloVe)** | 95.11 | **73.76** |
| DistilBERT | 99.45 | 54.10 |

BiLSTM scored highest on the held-out LUN-test set, above the best published baseline the report compares against (GCN + attention, 67.08).

### Getting started
1) Make sure a fresh Python 3.11.8 environment is installed
2) Run `./setup.sh` to install relevant dependencies and files
3) Refer to https://drive.google.com/drive/folders/1Y-hLK0YnagOmJQ3hj8rJi9ggq1w4MyaX?usp=share_link for access to the models, or train the model with the available datasets in the google drive

### Datasets used
1) raw_data_LUN: Labeled Unreliable News Dataset: https://github.com/BUPT-GAMMA/CompareNet_FakeNewsDetection/releases/tag/dataset
2) Test dataset: 
   1) https://huggingface.co/datasets/andyP/fake_news_en_opensources
   2) https://github.com/leereak/propaganda-detection
   3) https://huggingface.co/datasets/liar

### Model training
1) Logistic Regression in `LR-full-feature-set`
2) DistilBERT in `DistilBERT-pretrain`
3) CNN in `CNN`
4) BiLSTM in `BiLSTM`

### References
- Spacy stopwords collection: https://github.com/explosion/spaCy/blob/master/spacy/lang/en/stop_words.py

### To modify requirements.txt
- `pip freeze -l > requirements.txt`