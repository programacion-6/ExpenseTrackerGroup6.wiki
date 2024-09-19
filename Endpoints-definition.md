
# Expense and income Management
## Expense
1. POST `/api/expense`
- Creates a new expense entry.
- JSON request body
     ```json
     {
       "amount": 100.0,
       "description": "string",
       "category": "string",
       "date": "yyyy-mm-dd"
     }
     ```

2. GET `/api/expense`
- Retrieves all user's expenses with filtering based on: date, category.
- This is a query with the following parameters: `?startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&category=string`

3. GET `/api/expense/{id}`
- Retrieves a specific expense entry based on its ID

4. PUT `/api/expense/{id}`
- Updates a specific expense by its ID
- JSON request body
     ```json
     {
       "amount": 100.0,
       "description": "string",
       "category": "string",
       "date": "yyyy-mm-dd"
     }
     ```

5. DELETE `/api/expense/{id}`
- Deletes an specific expense by its ID

## Income
1. POST `/api/income`
- Creates a new income entry.
- JSON request body
     ```json
     {
       "amount": 100.0,
       "source": "string",
       "date": "yyyy-mm-dd"
     }
     ```

2. GET `/api/income`
- Retrieves all user's income with filtering based on: date, category.
- This is a query with the following parameters: `?startDate=yyyy-mm-dd&endDate=yyyy-mm-dd&category=string`

3. GET `/api/income/{id}`
- Retrieves a specific income entry based on its ID

4. PUT `/api/income/{id}`
- Updates a specific income by its ID
- JSON request body
     ```json
     {
       "amount": 100.0,
       "source": "string",
       "date": "yyyy-mm-dd"
     }
     ```

5. DELETE `/api/expenses/{id}`
- Deletes an specific expense by its ID

## Budget

1. POST `/api/budget`
- Sets a monthly budget
- JSON request body
     ```json
     {
       "budgetAmount": 100.0,
       "date": "yyyy-mm-dd"
     }
     ```

2. GET `/api/budget`
- Retrieve current month budget amount.

3. GET `/api/summary/monthly`
- Get a monthly summary of income and expenses.

4. GET `/api/goals`
- Retrieve savings goals and track progress.

5. POST `/api/goals`
- Create a savings goal.
- JSON request body
     ```json
     {
       "goalAmount": 5000.0,
       "deadline": "yyyy-mm-dd"
     }

## User

1. POST `/api/auth/register`
- Registers a new user
- JSON request body
     ```json
     {
       "name": "string",
       "email": "string",
       "password": "string"
     }
     ```
2. POST `/api/auth/login`
- Authenticates a user and returns a JWT token.
- JSON request body
     ```json
     {
       "email": "string",
       "password": "string"
     }
     ```

3. POST `/api/auth/password-reset`
- Sends an email to reset the user's password.
- JSON request body
     ```json
     {
       "email": "string"
     }
     ```

4. PUT `/api/auth/profile`
- Updates user profile details.
- JSON request body
     ```json
     {
       "name": "string",
       "email": "string",
       "password": "string"
     }
     ```
