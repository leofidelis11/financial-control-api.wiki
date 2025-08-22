# Session Reports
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
1. [BG002](https://github.com/leofidelis11/financial-control-api/issues/7)  
2. [BG003](https://github.com/leofidelis11/financial-control-api/issues/8)  
3. [BG004](https://github.com/leofidelis11/financial-control-api/issues/9)  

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
1. [BG005](https://github.com/leofidelis11/financial-control-api/issues/10)  

### Questions
1. For all transaction endpoints, there is two attributes in response: datetime and createdAt. Datetime is set manually by user and createdAt is set automatically by the system. Shouldn’t it be only one attribute and set automatically?  
2. The endpoints GET/api/transactions/user/{userID}, GET/api/transactions/user/{userID}/filter and GET/api/transactions/categories are not explicit in requirements. Although the first two looks useful, should we focus our effort on it since it is not part of scope? If this functionality is going to be part of this delivery, there are some high priority bugs, specially in GET/api/transactions/categories, which the documentation is incomplete and is not working at all. In addition to this, filtering transaction by period isn’t working as well. I didn’t open a bug for that due to the question above (may not be part of scope).  

