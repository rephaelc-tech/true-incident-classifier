# SignalDesk - ML triage of real vs. false support tickets

A machine learning model that separates real application incidents from false ones (questions caused by users not knowing how the application works), so that a support team can handle real incidents first.

The notebook is available in two versions with the same analysis: [English](true_incident_classifier_en.ipynb) and [French](true_incident_classifier_fr.ipynb).

## Business problem

A support team for a Salesforce clienteling application used in luxury retail stores receives about 1,000 tickets per month. About 70% of them are not real bugs.

The two possible errors do not have the same cost:

- **Missed real incident:** the most serious error. Store staff stay blocked in front of a client.
- **False alarm:** cheaper, but too many of them overload the team.

This is why the project focuses on **recall on real incidents**, not on accuracy alone.

## Data

- 10,000 support tickets, January to October 2026, 22 columns
- **The dataset is synthetic.** It contains no real company, client or user data.
- About 4% of the labels are wrong on purpose, to imitate manual classification
- Full description in [`data_dictionary.md`](data_dictionary.md)

## Approach

1. **Exploration:** error messages, declared impact, system error logs and question marks in the text are strong signals
2. **Time-based split:** January to August for training and testing, September and October kept apart to measure drift
3. **Preparation:** median imputation and scaling, one-hot encoding, TF-IDF on the ticket text
4. **Model choice:** logistic regression did better than random forest in cross-validation (AUC 0.906 vs 0.889)
5. **Decision threshold:** lowered from 0.50 to 0.30, chosen by cross-validation on the training set

## Results on the test set

| Metric | Threshold 0.50 | Threshold 0.30 |
|---|---|---|
| Accuracy | 88.6% | 87.6% |
| Recall on real incidents | 69.7% | **82.5%** |

Lowering the threshold costs one point of accuracy and cuts missed real incidents by 42%.

## Detecting and fixing data drift

In September, version 5.0 of the application introduces a new module, `remote_selling`, that the model has never seen.

| Group | Accuracy | Recall |
|---|---|---|
| Test set (January to August) | 87.6% | 82.5% |
| September and October | 83.2% | 73.1% |
| `remote_selling` only | 74.8% | **51.6%** |
| Other modules | 85.2% | 81.1% |

The overall accuracy hides the problem: the new module is 19% of the tickets but about half of the missed real incidents.

The model was then retrained with the September tickets and compared with the old one on October:

| Model | Recall, all modules | Recall, `remote_selling` | Precision, all modules |
|---|---|---|---|
| Original | 74.5% | 54.8% | 79.3% |
| Retrained | **85.4%** | **92.2%** | 75.5% |

## Recommendations

- Track recall per module, not only overall accuracy
- Monitor the share of tickets that analysts reclassify by hand
- Retrain the model after each major release

## Limitations

- Results come from synthetic data and need to be confirmed on real tickets
- The `remote_selling` result for October is based on 224 tickets only

## Run the notebook

```bash
pip install pandas scikit-learn matplotlib jupyter
jupyter notebook true_incident_classifier_en.ipynb
```

For the French version, open `true_incident_classifier_fr.ipynb` instead.

## Files

| File | Content |
|---|---|
| [`true_incident_classifier_en.ipynb`](true_incident_classifier_en.ipynb) | Full analysis, in English |
| [`true_incident_classifier_fr.ipynb`](true_incident_classifier_fr.ipynb) | Full analysis, in French |
| `salesforce_support_tickets.csv` | Synthetic dataset |
| `data_dictionary.md` | Description of the columns |

## Author

Réphaël Chichportich
