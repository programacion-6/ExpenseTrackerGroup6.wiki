# Ibn Endpoints definition

## Expense and income Management
### Expense
1. POST `/api/expense`
- Creates a new expense entry.
- JSON request body
   `{`
      `"amount": 100,`
      `"description": "string",`
      `"category": "string",`
      `"date": "yyyy-mm-dd"`
    `}`

2. GET `/api/expense`
- Retrieves all user's expenses with filtering based on: date, category.
- This is a query with the following parameters: `?startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&category=string`

3. GET `/api/expense/{id}`
- Retrieves a specific expense entry based on its ID

4. PUT `/api/expense/{id}`
- Updates a specific expense by its ID
- JSON request body
    `{`
      `"amount": 100,`
      `"description": "string",`
      `"category": "string",`
      `"date": "yyyy-mm-dd"`
    `}`

5. DELETE `/api/expense/{id}`
- Deletes an specific expense by its ID

### Income
1. POST `/api/income`
- Creates a new income entry.
- JSON request body
    `{`
      `"amount": 1000,`
      `"source": "string",`
      `"date": "yyyy-mm-dd"`
    `}`

2. GET `/api/income`
- Retrieves all user's income with filtering based on: date, category.
- This is a query with the following parameters: `?startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&category=string`

3. GET `/api/income/{id}`
- Retrieves a specific income entry based on its ID

4. PUT `/api/income/{id}`
- Updates a specific income by its ID
- JSON request body
    `{`
      `"amount": 1000,`
      `"source": "string",`
      `"date": "yyyy-mm-dd"`
    `}`

5. DELETE `/api/expenses/{id}`
- Deletes an specific expense by its ID

### Budget

1. POST `/api/buget`
- Sets a monthly budget
- JSON request body
    `{`
      `"budgetAmount": 1000,`
      `"month": "yyyy-mm"`
    `}`

2. GET `/api/buget`
- Retrieve current month budget amount.

