# Test Plan and Strategy

## 1. Epic
**API Rest for personal financial control.**  
This API is useful to manage user income and expenses, and it is possible to filter transactions by period, categorize transactions, and check balance.  

---

## 2. Requirements
The table below lists the requirements for the MVP, including ID, description, effort in hours, and standard deviation. Effort includes test automation. The complete three-point estimation table is presented in section 6.

| ID   | Description                                                                                     | Effort (hrs) | Std. Dev. |
|------|-------------------------------------------------------------------------------------------------|--------------|------------|
| R01  | Transaction value must be more than zero                                                        | 4.3          | 1          |
| R02  | Transaction type can only be income or expenses                                                 | 4.3          | 1          |
| R03  | Balance is calculated by: sum(income) – sum(expenses)                                          | 2.2          | 0.5        |
| R04  | Transaction categories are predefined: Food, Transportation, Housing, Education, Pet, Health, Personal, Leisure, Financial Services | 4            | 0.7        |
| R05  | All user attributes are obligatory                                                              | 3.8          | 0.5        |
| R06  | All transaction attributes are obligatory, except for description, which is optional          | 3.8          | 0.5        |

---

## 3. Test Condition and Layers
All test conditions should be automated.

| ID   | Condition                            | Expected Result                      | Requirement Traceability |
|------|--------------------------------------|--------------------------------------|-------------------------|
| C01  | Perform transaction with value equal to zero    | Transaction not allowed             | R01                     |
| C02  | Perform transaction with negative value       | Transaction not allowed             | R01                     |
| C03  | Perform transaction with null value           | Transaction not allowed             | R01                     |
| C04  | Perform transaction with positive value       | Transaction allowed                 | R01                     |
| C05  | Transaction type is ‘income’                  | Transaction allowed                 | R02                     |
| C06  | Transaction type is ‘expenses’                | Transaction allowed                 | R02                     |
| C07  | Transaction type is empty                     | Transaction not allowed             | R02                     |
| C08  | Transaction type is ‘loan’                    | Transaction not allowed             | R02                     |
| C09  | Check balance                                 | sum(income) – sum(expenses)        | R03                     |
| C10  | Register 1 transaction per category          | 9 transactions, one transaction per category is performed and succeeded | R04 |
| C11  | Register user without e-mail                  | Registration denied                 | R05                     |
| C12  | Register user with all attributes             | Registration allowed                | R05                     |
| C13  | Perform transaction without category          | Transaction not allowed             | R06                     |
| C14  | Perform transaction without description       | Transaction allowed                 | R06                     |

---

## 4. Session Based Test Management

| ID   | Type | Charter | Duration |
|------|------|---------|----------|
| CH01 | SBTM | Explore user functionalities with VADER heuristics to discover if software is performing core functionalities as expected and following requirements accordingly. | 45 minutes |
| CH02 | SBTM | Explore transaction functionalities with VADER heuristics to discover if software is performing core functionalities as expected and following requirements accordingly. | 45 minutes |

---

## 5. Non-Functional Testing

| ID    | Type        | Test                                   | Expected Result                  |
|-------|------------|----------------------------------------|---------------------------------|
| NF01  | Performance | Search all users with 250 VUS for 30 secs | 95% of response is up to 2 secs |
| NF02  | Performance | Transaction with 100 VUS for 20 secs     | 95% of response is up to 2 secs |
| NF03  | Performance | Check Balance with 200 VUS and ramp up of 20 secs | 95% of response is up to 2 secs |

---

## 6. Test Estimation
Three-point estimation:

| Requirement | Optimist | Realistic | Pessimist | Effort (hrs) | Std. dev |
|-------------|----------|-----------|-----------|--------------|----------|
| R01         | 2        | 4         | 8         | 4.333        | 1        |
| R02         | 2        | 4         | 8         | 4.333        | 1        |
| R03         | 1        | 2         | 4         | 2.167        | 0.5      |
| R04         | 2        | 4         | 6         | 4            | 0.667    |
| R05         | 2        | 4         | 5         | 3.833        | 0.5      |
| R06         | 2        | 4         | 5         | 3.833        | 0.5      |

---

## 7. Test Data Mapping

| Data                   | Type   | Responsible        | Status | Traceability                 |
|------------------------|--------|------------------|--------|------------------------------|
| 5 User Accounts        | Object | Leonardo Fidelis  | Done   | C01-C10, C13, C14, CH01, CH02 |
| 2 Income Transactions  | Object | Leonardo Fidelis  | Done   | C09                          |
| 2 Expenses Transactions| Object | Leonardo Fidelis  | Done   | C09                          |







