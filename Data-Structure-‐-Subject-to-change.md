# Data Structure - Work In Progress & Subject to change

Find below the data structure that is proposed for this application. As the application is developed requirements may change and we will need to update the below.

## User Table

```json
{
        "user_id": "int [required - primary key]",
        "username": "string [required]",
        "email": "string [required]",
        "password (hashed with Argon 2)": "string [required]",
        "first_name": "string [optional]",
        "last_name": "string [optional]",
        "currency": "string [required]"
}
```

## Budget Period Table

```json
{
        "period_id": "int [required - primary key]",
        "starting_balance": "float [required]",
        "start_date": "string [required + UTC FORMATTED]",
        "end_date": "string [required + UTC FORMATTED]",
        "user": "int [required - foreign key]",
        "created_at": "string [required + UTC FORMATTED]",
        "updated_at": "string [required + UTC FORMATTED]"
}
```

## Incomes Table

```json
{
        "income_id": "int [required - primary key]",
        "period_id": "int [required - foreign key]",
        "income_description": "string [required]",
        "income_date": "string [required + UTC FORMATTED]",
        "income_expected": "float [required]",
        "income_amount": "float [required]",
        "user": "int [required - foreign key]",
        "created_at": "string [required + UTC FORMATTED]",
        "updated_at": "string [required + UTC FORMATTED]"
}
```

## Savings Accounts Table

```json
{
        "account_id": "int [required - primary key]",
        "account_description": "string [required]",
        "account_starting_total": "float [required]",
        "account_interest": "float [required]",
        "user": "int [required - foreign key]",
        "created_at": "string [required + UTC FORMATTED]",
        "updated_at": "string [required + UTC FORMATTED]"
}
```

## Savings Table

```json
{
        "savings_id": "int [required - primary key]",
        "account_id": "int [required - foreign key]",
        "period_id": "int [required - foreign key]",
        "savings_description": "string [required]",
        "savings_date": "string [required + UTC FORMATTED]",
        "savings_expected": "float [required]",
        "savings_amount": "float [required]",
        "user": "int [required - foreign key]",
        "created_at": "string [required + UTC FORMATTED]",
        "updated_at": "string [required + UTC FORMATTED]"
}
```

## Debt Table

```json
{
        "debt_id": "int [required - primary key]",
        "debt_description": "string [required]",
        "total_accumulated_debt": "float [required]",
        "debt_interest_rate": "float [required]",
        "user": "int [required - foreign key]",
        "created_at": "string [required + UTC FORMATTED]",
        "updated_at": "string [required + UTC FORMATTED]"
}
```

## Debt Repayment Table

```json
{
        "debt_repayment_id": "int [required - primary key]",
        "debt_id":"int [required - foreign key]",
        "period_id": "int [required - foreign key]",
        "debt_repayment_description": "string [required]",
        "debt_repayment_date": "string [required + UTC FORMATTED]",
        "debt_repayment_due_date": "string [required + UTC FORMATTED]",
        "debt_repayment_budget": "float [required]",
        "debt_repayment_amount": "float [required]",
        "user": "int [required - foreign key]",
        "created_at": "string [required + UTC FORMATTED]",
        "updated_at": "string [required + UTC FORMATTED]"
}
```

## Bills Table
```json
{
        "bill_id": "int [required - primary key]",
        "period_id": "int [required - foreign key]",
        "bill_description": "string [required]",
        "bill_date": "string [required + UTC FORMATTED]",
        "bill_expected": "float [required]",
        "bill_amount": "float [required]",
        "user": "int [required - foreign key]",
        "created_at": "string [required + UTC FORMATTED]",
        "updated_at": "string [required + UTC FORMATTED]"
 }
```

## Category Table

```json
{
        "category_id": "int [required - primary key]",
        "category_description": "string [required]"
}
```
## Expenses Table

```json
{
        "expense_id": "int [required - primary key]",
        "period_id": "int [required - foreign key]",
        "category": "int [required - foreign key]",
        "expense_description": "string [required]",
        "expense_date": "string [required + UTC FORMATTED]",
        "expense_expected": "float [required]",
        "expense_amount": "float [required]",
        "user": "int [required - foreign key]",
        "created_at": "string [required + UTC FORMATTED]",
        "updated_at": "string [required + UTC FORMATTED]"
}
```
