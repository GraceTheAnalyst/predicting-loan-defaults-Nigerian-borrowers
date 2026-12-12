# Predicting Loan Defaults for Nigerian Borrowers

## Table of contents

 - [The question](Thequestion)
 - [Data](Date)
 - [What I Did](WhatIDid)
 - [Results](Results)
 - [What I learned](WhatIlearned)
 - [Limitations](Limitations)
 - [Files](Files)
 - [Tools](Tools)
 - [Author](Author)


I built a model that predicts which loans are likely to default using a borrower's loan terms, repayment history and personal details.

## The question
Before a loan is paid back, can we tell which borrowers are more likely to default?

## Data
Six files from a Nigerian loan default challenge: current loans (train and test), past loans (train and test) and borrower details (train and test).
- 4,368 training loans, 22% of which defaulted
- 1,450 test loans, with unknown outcome

## What I did
1. Checked the data and the share of Good and Bad loans
2. Added interest paid, interest rate and whether the borrower was referred
3. Summarized each borrower's past repayment: number of past loans, average and worst lateness, share paid late
4. Added age, bank, account type, employment and education
5. Held back 20% of the loans as an unseen exam
6. Trained a simple model (logistic regression) as a baseline
7. Trained a random forest to see if it did better
8. Tested both on the held-back loans
9. Predicted the 1,450 test loans

## Results 
#(on the 874 held-back loans)
| Model | AUC |
|---|---|
| Logistic regression | 0.73 |
| Random forest | 0.74 |

AUC measures how often the model scores a defaulting loan as riskier than a repaid one. 0.5 is a coin flip.

At a 0.5 cut-off, the random forest caught about 55% of the loans that really defaulted. About 42% of the loans it flagged as risky really were.

## What I learned
- Past repayment history added the most.
- Accuracy alone would mislead here. A model that called every loan Good would be right 78% of the time and catch no defaulters.
- The scores are best used to rank loans by risk, not as exact chances of default.

## Limitations
- All loans come from one month, and there is no income data.
- The model misses nearly half of real defaulters at this cut-off. A lender could trade that off against turning away good borrowers.

## Files
- [loan_default_model.ipynb](loan_default_model.ipynb): the full notebook, with notes at each step
- [my_predictions.csv](my_predictions.csv): risk score and Good/Bad flag for the 1,450 test loans

## Tools
Python (pandas, scikit-learn), Jupyter

## Author

Yetunde Grace Ajayi
[LinkedIn](https://linkedin.com/in/yetundegraceajayi) | [GitHub](https://github.com/GraceTheAnalyst)
