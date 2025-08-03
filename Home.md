# Accounts and Balances Documentation

<img src="https://github.com/rajkowski/accounts-and-balances/blob/main/docs/assets/accounts-and-balances-app-icon.png" alt="Accounts and Balances App Icon" width="100" height="100">

Accounts and Balances helps you with your day-to-day finances with:

1. **Financial Awareness**: It helps you understand where your money is going and how much you have available at any given time
2. **Budget Planning**: Records allow you to create realistic budgets and avoid overspending
3. **Goal Setting**: Monitoring balances supports saving for future goals, such as vacations, investments, or emergency funds

## Application Key Concepts

- **Folders** - Top-level categories of accounts
- **Accounts** - Financial accounts
- **Entities** - Those you pay or receive money from
- **Transactions** - The financial events including dates and amounts

## How Accounts Work

The App organizes finances by **Folders**, for example, you might have Personal and Business folders.

Within a folder, the next level of organization is **Accounts**. Accounts could represent Checking, Savings, Cash, Stocks, Retirement, or other financial relationships you may have.

Within accounts, here are the names of **Entities** which you pay or receive money from. Entities are generally organizations or individuals, however they can also be concepts like **Allowance** or **Pay Yourself Investing**.

For each entity, you setup **Transactions**. Transactions can be one-time exchanges of money, or recurring over days, weeks, months, or years.

### Example Transactions

| Folder  | Account  | Entity                | Transaction | Amount    | Frequency                     |
|---------|----------|-----------------------|:-----------:|----------:|-------------------------------|
| Personal| Checking | Auto Insurance Company| Pay         | $1875.22  | Every 6 months, on the 15th   |
| Personal| Checking | Gas Company           | Pay         | $41.75    | Every month, on the 20th      |
| Personal| Checking | Electric Company      | Pay         | $234.17   | Every month, on the 26th      |
| Personal| Checking | Paycheck              | Receive     | $1712.50  | Every 2 weeks, on Tuesday     |

## How Balances Work

Over time, balances tend to drift from their actual account balances. This can be due to interest received, changes in transaction amounts, or missed transactions. Regular reconciliation helps ensure your financial records remain reliable and up-to-date.

To keep your account balances accurate, you can:

- **Manual Reconciliation**: Periodically compare your app balances with your actual bank statements and adjust as needed
- **Scheduled Reviews**: Set reminders to review and reconcile accounts at regular intervals (weekly, monthly, etc.)
- **Transaction Matching**: Match recorded transactions with those on your statements to identify discrepancies
- **Correction Entries**: Add adjustment transactions to correct any differences found during reconciliation
- **Balance Adjustments**: Update the account balance and an automatic adjustment amount will be calculated
