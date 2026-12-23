# Credit card fraud detection

Out of 284,807 card payments, only 492 are fraud. A model that calls everything normal would be 99.8% accurate and useless. This project looks for one that catches the fraud without raising too many false alarms.

## How it works

```mermaid
flowchart LR
  Data["284,807 payments"] --> Split["Split 70 / 30"]
  Split -- training part --> Smote["Balance the classes<br/>SMOTE"]
  Smote --> Models["Train four models<br/>5-fold grid search"]
  Split -- test part, untouched --> Test["Test on 85,443 payments<br/>148 are fraud"]
  Models --> Test
  Test --> Pick["Compare fraud found<br/>and false alarms"]
```

The balancing step only touches the training data, so the test set keeps the real mix of normal and fraud payments.

## Results on the test set

| Model | Fraud found | Warnings that were right | F1 |
| --- | --- | --- | --- |
| **Random forest** | 86% | **90%** | **0.88** |
| Nearest neighbours | 86% | 50% | 0.63 |
| Logistic regression | **91%** | 15% | 0.26 |
| Linear model (SGD) | **91%** | 14% | 0.25 |

The two linear models find slightly more fraud, but about 6 in 7 of their warnings are wrong. The random forest is the one you could use.

## Run it

Download `creditcard.csv` from [Kaggle](https://www.kaggle.com/mlg-ulb/creditcardfraud), put it next to the notebook, then:

```bash
pip install pandas numpy scikit-learn imbalanced-learn mlxtend seaborn matplotlib jupyter
jupyter notebook Model_Final.ipynb
```

The notebook was written with a 2020-era scikit-learn. Newer versions rename the SGD option `log` to `log_loss`, and seaborn renames `size` to `height`.
