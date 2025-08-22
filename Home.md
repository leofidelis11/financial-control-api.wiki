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







# # Session Reports
---

## Session Report – CH01
Start Date and Time | Tester's Name | Module  
--- | --- | ---  
19/aug/25 10:15 | Leonardo Fidelis | User  

### Test Charter
Explore user functionalities with VADER heuristics to discover if software is performing core functionalities as expected and following requirements accordingly.  

### Session Duration
45 minutes  

### Notes
- Started reading Swagger documentation and got question number 1  
- I created new user for start testing and rerun API and noticed user wasn’t registered anymore (BG002)  
- Explored POST method, checked documentation and found BG003  
- Explored PUT method and discover BG004  
- Explored GET methods and got question 3  
- Explored DELETE method and found no issues  
- Explored Check Balance feature and got question number 4  

### Defects
1. BG002  
2. BG003  
3. BG004  

### Questions
1. Noticed that 500 status code is not present in documentation. There is no endpoint that register this status. What happens if there is a server error?  
2. I noticed that there isn’t any authentication or authorization to use the API. User shouldn’t have to have token authentication to validate and improve security?  
3. UpdatedAt attribute should be displayed only after PUT method is used. For GET/api/users and GET/api/users/{id} endpoints, it should be displayed in Swagger documentation, but should it be displayed in POST/api/users? If so, a note shouldn’t be added to documentation?  
4. When performing an income transaction for testing check balance feature I realized the categories are for expenses, but there is no category for income (ex.: Salary). The requirement R05 shouldn’t be edited to: “Expense Transaction categories are predefined: Food, Transportation, Housing, Education, Pet, Health, Personal, Leisure and Financial Services”? Since this is MVP, an alternative is all income could be in “Financial Services” category and more detail info could be added in description.  

---

## Session Report – CH02
Start Date and Time | Tester's Name | Module  
--- | --- | ---  
19/aug/25 12:15 | Leonardo Fidelis | Transactions  

### Test Charter
Explore transaction functionalities with VADER heuristics to discover if software is performing core functionalities as expected and following requirements accordingly.  

### Session Duration
45 minutes  

### Notes
- Explored POST transactions and found BG005  
- After explore GET/api/transactions and GET/api/transactions/{id}, got question number 1  
- Explored PUT method and found no issues  
- After explore GET method for all transactions of a specific user and filter transactions got question number 2  

### Defects
1. BG005  

### Questions
1. For all transaction endpoints, there is two attributes in response: datetime and createdAt. Datetime is set manually by user and createdAt is set automatically by the system. Shouldn’t it be only one attribute and set automatically?  
2. The endpoints GET/api/transactions/user/{userID}, GET/api/transactions/user/{userID}/filter and GET/api/transactions/categories are not explicit in requirements. Although the first two looks useful, should we focus our effort on it since it is not part of scope? If this functionality is going to be part of this delivery, there are some high priority bugs, specially in GET/api/transactions/categories, which the documentation is incomplete and is not working at all. In addition to this, filtering transaction by period isn’t working as well. I didn’t open a bug for that due to the question above (may not be part of scope).  

