# Mortgage Lending Analysis in Massachusetts

**How does the probability of mortgage denial vary by applicant race and sex after accounting for income, loan size, and neighborhood characteristics?**

I analyzed **44,021 Massachusetts mortgage applications** in Stata using data reported under the [Home Mortgage Disclosure Act (HMDA)](https://ffiec.cfpb.gov/). I compared a linear probability model with a probit model and presented the analysis in a 20-minute research presentation.

## Defining a denial

The outcome measures the lender’s decision. An applicant who receives approval can still decide against taking the loan, so I grouped those applications with originated loans.

| HMDA action code | Outcome | Value of `deny` |
| --- | --- | ---: |
| 1 | Loan originated | 0 |
| 2 | Application approved but applicant declined the offer | 0 |
| 3 | Application denied | 1 |

The comparison excludes other outcomes, including withdrawals and incomplete applications. After removing records with missing values, the sample contained 44,021 applications.

## Variables

| Group | Measures |
| --- | --- |
| Applicant | Sex and a race indicator comparing Black and White applicants |
| Loan and income | Loan amount, applicant income, and the ratio of loan amount to income |
| Neighborhood | Population, minority share of the population, and median income |

The loan-to-income ratio puts the requested amount in context. For example, a $240,000 loan amounts to four times an annual income of $60,000 and twice an annual income of $120,000. This measure does not capture monthly payments on other debts.

## Comparing the models

The **linear probability model** expresses differences in denial probability directly. Multiplying an indicator’s coefficient by 100 gives the estimated percentage-point difference between groups, holding the other variables constant.

The **probit model** keeps predicted probabilities between zero and one. To compare it with the linear model, calculate the change in predicted probability for each application as the group indicator switches from zero to one, then average those changes across the sample.

## Interpreting disparities

An observed denial-rate gap describes how outcomes differ across groups. An adjusted gap asks how much of that difference remains when comparing applications with similar measured characteristics. Unobserved factors such as credit history could still affect the estimates, so an adjusted gap alone cannot establish discrimination.

---

**Laith Al-Zriqat** · Business Analytics and Economics · Cleveland State University
