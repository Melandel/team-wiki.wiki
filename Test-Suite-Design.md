## Checklist
* There exists one or many **main rule(s)**
  * Given **any** test, these main rules are checked
* There exists one or many **context-agnostic rule(s)**
  * Given any context-agnostic rule, there exists a test in which the rule is checked
* There may be one or many **context-specific rule(s)** to test
  * Given any context that triggers specific rules, there exists a test dataset
  * Given any context-specific rule, there exists a test in which the dataset is used and the context-specific rule is checked
* Given any input field, there exists a test in which the input field is used
* Given any special field value, there exists a test in which the value is used

## Suggested Approach
1. Identify the main rule(s)
1. Identify the context-agnostic rule(s)
1. Identify the context-specific rule(s)
1. Create:
   * a few tests using as many input fields as possible
   * a test for each remaining context-specific rules, trying to respect a functionally coherent repartition of the input fields
   * the main rule(s) are asserted in every test

## Example 1: OrangeBank Lot 1 - Rule IndebtednessRatio

```
To Do
Add income and cashflow rules in the rule set : DEFAULT


DECLARATIVE:
CreditApplicationJourneyTypeCode": "DECLARATIVE"
Borrowers/MainBorrower/Income and/or Borrowers/CoBorrower/Income
Borrowers/MainBorrower/Expenses and/or Borrowers/CoBorrower/Expenses


Income             = MainBorrowerIncome + CoBorrowerIncome 

MainBorrowerIncome = MainBorrower.NetMonthlyIncome + MainBorrower.RealEstateIncome + MainBorrower.OtherNetMonthlyIncome
CoBorrowerIncome   =   CoBorrower.NetMonthlyIncome +   CoBorrower.RealEstateIncome +   CoBorrower.OtherNetMonthlyIncome

The logic below applies to RuleCashflow and RuleIndebtednessRatio:
*IF MainBorrower.EmploymentType = JOBLESS or STUDENT then MainBorrowerIncome = 0.0
*IF CoBorrower.EmploymentType = JOBLESS or STUDENT then CoBorrowerIncome = 0.0

*IF MainBorrower.IndependentSeniority < 2y then MainBorrowerIncome = 0.0
*IF CoBorrower.IndependentSeniority < 2y then CoBorrowerIncome = 0.0


Expenses =
(MainBorrower.MonthlyRentAmount + MainBorrower.MonthlyMortgageAmount + MainBorrower.TotalRemainingCreditAmount)
+ (CoBorrower.MonthlyRentAmount +   CoBorrower.MonthlyMortgageAmount +   CoBorrower.TotalRemainingCreditAmount)
+ YC.MonthlyInstallmentAmount

IndebtednessRatio = Expenses / Income

RuleIndebtednessRatio
  Reject when IndebtednessRatio > 80%
```

<details>
  <summary>Main rule(s)</summary>
  
* Reject exclusively when IndebtednessRatio > 80%
  
</details>

<details>
  <summary>Context-agnostic rule(s)</summary>
  
* MainBorrower.NetMonthlyIncome has an impact in the calculus
* MainBorrower.RealEstateIncome has an impact in the calculus
* MainBorrower.OtherNetMonthlyIncome has an impact in the calculus
* Offer's MonthlyInstallmentAmount has an impact in the calculus
  
</details>

<details>
  <summary>Context-specific rule(s)</summary>

* CoBorrower.NetMonthlyIncome has an impact in the calculus when there is a coborrower
* CoBorrower.RealEstateIncome has an impact in the calculus when there is a coborrower
* CoBorrower.OtherNetMonthlyIncome has an impact in the calculus when there is a coborrower
&nbsp;
* MainBorrower's income is 0 when JOBLESS
* MainBorrower's income is 0 when STUDENT
* MainBorrower's income is 0 when Independent seniority < 2y
&nbsp;
* CoBorrower's income is 0 when JOBLESS
* CoBorrower's income is 0 when STUDENT
* CoBorrower's income is 0 when Independent seniority < 2y
  
</details>

<details>
  <summary>Test plan</summary>

Borrower + CoBorrower (happy path test covering all fields in general context)
* Reject when IndebtednessRatio == 80% (all fields used)
* Do Reject when IndebtednessRatio == 79% (all fields used)

Borrower + CoBorrower-with-zero-income-participation
* Reject when IndebtednessRatio == 80% (coborrower is STUDENT)
* Reject when IndebtednessRatio == 80% (coborrower is JOBLESS)
* Reject when IndebtednessRatio == 80% (coborrower with Independent seniority < 2y)
* Do not reject when IndebtednessRatio == 79% (coborrower is STUDENT)
* Do not reject when IndebtednessRatio == 79% (coborrower is JOBLESS)
* Do not reject when IndebtednessRatio == 79% (coborrower with Independent seniority < 2y)

Borrower-with-zero-income-participation + CoBorrower
* Reject when IndebtednessRatio == 80% (borrower is STUDENT)
* Reject when IndebtednessRatio == 80% (borrower is JOBLESS)
* Reject when IndebtednessRatio == 80% (borrower with Independent seniority < 2y)
* Do not reject when IndebtednessRatio == 79% (borrower is STUDENT)
* Do not reject when IndebtednessRatio == 79% (borrower is JOBLESS)
* Do not reject when IndebtednessRatio == 79% (borrower with Independent seniority < 2y)
</details>

## Example 2: OrangeBank Lot 1 - Rule Cashflow

```
Same Income and Expenses as IndebtednessRatio

Cashflow = Income - Expenses

Cashflow
  Reject when Cashflow < 560 + 80 * number of people in charge of borrower (coborrower + number of children)
```

<details>
  <summary>Main rule(s)</summary>
  
* Reject exclusively when Cashflow < 560 + 80 * number of people in charge of borrower (coborrower + number of children)
  
</details>

<details>
  <summary>Context-agnostic rule(s)</summary>
  
* MainBorrower.NetMonthlyIncome has an impact in the calculus
* MainBorrower.RealEstateIncome has an impact in the calculus
* MainBorrower.OtherNetMonthlyIncome has an impact in the calculus
* Offer's MonthlyInstallmentAmount has an impact in the calculus
  
</details>

<details>
  <summary>Context-specific rule(s)</summary>

* CoBorrower.NetMonthlyIncome has an impact in the calculus when there is a coborrower
* CoBorrower.RealEstateIncome has an impact in the calculus when there is a coborrower
* CoBorrower.OtherNetMonthlyIncome has an impact in the calculus when there is a coborrower
&nbsp;
* MainBorrower's income is 0 when JOBLESS
* MainBorrower's income is 0 when STUDENT
* MainBorrower's income is 0 when Independent seniority < 2y
&nbsp;
* CoBorrower's income is 0 when JOBLESS
* CoBorrower's income is 0 when STUDENT
* CoBorrower's income is 0 when Independent seniority < 2y
&nbsp;
* Threshold is increased by 80 when COBORROWER
* Threshold is increased by 80 per CHILD
  
</details>

<details>
  <summary>Test plan</summary>

Borrower + CoBorrower + 2 Children (happy path test covering all fields in general context)
* Reject when Cashflow == 800 (all fields used)
* Do not reject when Cashflow == 810 (all fields used)

Borrower + CoBorrower-with-zero-income-participation + no-Child
* Reject when Cashflow == 570 (no coborrower)
* Reject when Cashflow == 650 (coborrower is STUDENT)
* Reject when Cashflow == 650 (coborrower is JOBLESS)
* Reject when Cashflow == 650 (coborrower with Independent seniority < 2y)
* Do not reject when Cashflow == 560 (no coborrower)
* Do not reject when Cashflow == 640 (coborrower is STUDENT)
* Do not reject when Cashflow == 640 (coborrower is JOBLESS)
* Do not reject when Cashflow == 640 (coborrower with Independent seniority < 2y)

Borrower-with-zero-income-participation + CoBorrower + no-Child
* Reject when Cashflow == 650 (borrower is STUDENT)
* Reject when Cashflow == 650 (borrower is JOBLESS)
* Reject when Cashflow == 650 (borrower with Independent seniority < 2y)
* Do not reject when Cashflow == 640 (borrower is STUDENT)
* Do not reject when Cashflow == 640 (borrower is JOBLESS)
* Do not reject when Cashflow == 640 (borrower with Independent seniority < 2y)
</details>