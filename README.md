# customer-message-router
## Problem
This project automatically sorts customer messages received by a bank into 77 categories, so each one reaches the right department. A misrouted message means slow replies and unhappy customers, and for urgent issues like a stolen card, real financial risk.

## Data
Banking77 dataset: ~10,000 training messages and ~3,000 test messages across 77 categories.

## Approach
1. Converted text into numbers using TF-IDF.
2. Trained 3 models: Naive Bayes, SVM and Logistic Regression.
3. Compared them fairly with 5-fold cross-validation on the training data.
4. Used the test set only once, as a final check on unseen data.

## Results
| Model | 5-fold CV accuracy |
|---|---|
| Naive Bayes | 80.3% |
| **SVM** | **88.3%** (highest and most consistent) |
| Logistic Regression | 85.7% |

- Dumb baseline (random guess among 77): **1.3%**
- **SVM on the unseen test set: 89.5%**, close to CV, so the result is reliable

 ## What I found
- Weakest categories: fiat_currency_support (70%) and virtual_card_not_working (70%).
- Most confused pairs:
  - virtual_card_not_working → get_disposable_virtual_card (5 times)
  - balance_not_updated_after_bank_transfer ↔ pending_transfer (4 times each way)
- Why: these categories overlap in meaning. "I sent money but it's not showing" fits both transfer categories, so even a human would struggle. The errors come from unclear category boundaries, not random model failure.

## LLM comparison
Tested Gemini (zero-shot, no training examples) against SVM on the same 100 test messages.
- SVM: 89% | Gemini: 80%
- Why SVM won: it learned this bank's specific labelling conventions from 10,000 examples. Gemini only saw the category names.
- Many of Gemini's errors were reasonable. Some were arguably more correct than the official label (e.g. "Where are cards delivered to?" is labelled order_physical_card, but Gemini said card_delivery_estimate). This shows label noise in the dataset.


## Business recommendation
Use a hybrid (cascade) system, backed by a confidence test:

I measured SVM's confidence as the gap between its top two category scores.
| Group | Messages | Accuracy |
|---|---|---|
| Least confident 15% | 462 | 51.3% |
| Remaining 85% | 2,618 | 96.3% |

The least confident 15% of messages contain about 70% of all errors.
Sending only those to a human (or an LLM for a second opinion) raises
overall accuracy from 89.5% to about 97%.

Risky categories (e.g. a stolen card) should always go to a human.

## Next steps
- Few-shot prompting: give Gemini a few labelled examples per category so it learns this bank's conventions.
- Merge or redefine overlapping categories (e.g. the transfer and identity groups) to reduce label confusion.
