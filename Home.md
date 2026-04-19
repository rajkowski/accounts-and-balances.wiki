# Accounts and Balances Documentation

<p align="center">
    <img src="https://github.com/rajkowski/accounts-and-balances/blob/main/docs/assets/accounts-and-balances-devices.png" alt="Accounts and Balances Screens">
</p>

Accounts and Balances helps with your day-to-day finances:

1. **Financial Awareness**: Accounts and Balances helps you understand where your money is going and how much you have available at any given time
2. **Budget Planning**: The records kept allow you to create realistic budgets and avoid overspending
3. **Goal Setting**: Monitoring balances supports saving for future goals, such as vacations, investments, or emergency funds

## Release Notes and Feature History

- [Baseline Features and Release Notes](Changelog)
- [Accounts and Balances MCP Server for LLM Clients](https://github.com/rajkowski/accounts-and-balances-mcp-server#accounts-and-balances-mcp-server)

## Application Key Concepts

Accounts and Balances organizes your information into these data types:

- **Folders** - Top-level categories to add your accounts to
- **Accounts** - The financial accounts where you have money or crypto currency, and also your cash on hand
- **Entities** - Within your accounts, those you pay or receive money from
- **Transactions** - The financial events including dates and amounts
- **Snapshots** - The balance history of your accounts
- **Insights** - Monthly metrics and trend summaries that help you understand spending and income patterns
- **Widgets** - Home Screen and desktop accessories for upcoming transactions and near-term account outlooks
- **Notifications** - On-device alerts for balance thresholds and reminders

## How Accounts Work

### Folders

The App organizes finances by **Folders**, for example, you might have Banking, Brokerage, Retirement, and Crypto folders. Add a folder for Credit Cards to track balances separately. Add folders for Home, Auto, and Health... For Home and Auto you can track the value of assets themselves and any loans. For Health you can add Health Savings Accounts (HSAs) or other health-related financial accounts.

Your folders might be organized similar to the following:

| Folder     | Description |
|:-----------|:------------|
| Banking   | A folder for organizing checking, savings, and cash |
| Brokerage  | A folder for managing investment accounts such as stocks, bonds, and mutual funds |
| Retirement | A folder for tracking retirement accounts such as IRAs, 401(k)s, pensions, and other long-term savings plans |
| Crypto       | For organizing digital assets like cryptocurrencies and tokens |
| Credit Cards | For optionally tracking credit card accounts, balances, and payments, especially reoccurring expenses |
| Health      | For tracking Health Savings Accounts (HSAs), Flexible Spending Accounts (FSAs), and other health-related financial accounts |
| Home       | For tracking assets and liabilities related to your residence, such as mortgage, property value, and home improvement expenses |
| Auto        | For tracking vehicle-related assets and liabilities, such as car value, auto loans, maintenance, and insurance expenses |

### Accounts

Within a folder, the next level of organization is **Accounts**. Accounts could represent Checking, Savings, Cash, Stocks, Retirement, or other financial relationships you may have.

Accounts can also be categorized by **type**:

- **Assets** - Accounts that represent value you own (cash, checking, savings, investments)
- **Liabilities** - Accounts that represent balances you owe (credit cards, loans, mortgages), shown with **Balance Due** context

You can assign icons to accounts for faster visual recognition in lists and navigation.

The name of banking accounts could be generic like Checking or Savings, or specific like the name of the banking institution:

| Banking Account | Description |
|:----------------|:------------|
| Checking        | A transactional account for everyday spending, bill payments, and direct deposits |
| Savings         | A deposit account for storing money securely, earning interest, and building an emergency fund or saving for future goals |
| Cash            | Physical currency on hand, used for everyday purchases, small transactions, or situations where electronic payment is not accepted |

The name of brokerage accounts could be generic like Stocks or Mutual Funds, or specific like the name of the investment institution:

| Brokerage Account     | Description |
|:----------------------|:------------|
| Stocks                | An investment account for buying, holding, and selling shares of publicly traded companies |
| Mutual Funds          | An account for investing in professionally managed portfolios of stocks, bonds, or other assets |
| Government Securities | An account for investing in debt instruments issued by governments, such as Treasury bonds, bills, or notes |

The name of retirement accounts could be generic like 401k or IRA, or specific like the name of the investment institution:

| Retirement Account    | Description |
|:-----------|:------------|
| 401k  | A retirement savings account sponsored by an employer, allowing you to contribute pre-tax income and invest for long-term growth, often with employer matching and tax advantages |
| IRA    | A tax-advantaged investment account designed to help you save for retirement |

### Entities

Within accounts, here are the names of **Entities** which you pay or receive money from. Entities are generally organizations or individuals, however they can also be concepts like **Allowance** or **Pay Yourself Investing**.

For each entity, you setup **Transactions** or **Schedules**. Transactions can be one-time exchanges of money, or recurring schedules over days, weeks, months, or years.

When entering transactions, amount entry on iPhone uses a number keyboard for faster input. In entity lists, upcoming items show the next due date so future cash flow is easier to review.

Using a familiar interface, the app organizes the data entered into a list, similar to this table:

| Folder  | Account  | Entity                | Transaction | Amount    | Frequency                     |
|---------|----------|-----------------------|:-----------:|----------:|-------------------------------|
| Banking| Checking | Auto Insurance Company| Pay         | $1875.22  | Every 6 months, on the 15th   |
| Banking| Checking | Gas Company           | Pay         | $41.75    | Every month, on the 20th      |
| Banking| Checking | Electric Company      | Pay         | $234.17   | Every month, on the 26th      |
| Banking| Checking | Paycheck              | Receive     | $1712.50  | Every 2 weeks, on Tuesday     |

## How Balances Work

### Balance Charts and Trends

The app includes multiple chart views to help you understand both short-term changes and long-term direction:

- **Trend Charts** compare recent amounts with the same period in the prior year
- **Range Pickers** let you view account and snapshot charts across multiple date windows, including all-time views
- **Timeline Weekly Highlighting** keeps chart context aligned as you scroll through the timeline calendar
- **Snapshot Detail** is denser at shorter date ranges so near-term balance movement is easier to inspect

Over time, balances tend to drift from their actual account balances. This can be due to interest received, changes in transaction amounts, or missed transactions. Regular reconciliation helps ensure your financial records remain reliable and up-to-date.

To keep your account balances accurate, you can perform the following actions:

- **Manual Reconciliation**: Periodically compare your app balances with your actual bank statements and adjust as needed
- **Scheduled Reviews**: Set reminders to review and reconcile accounts at regular intervals (weekly, monthly, etc.)
- **Transaction Matching**: Match recorded transactions with those on your statements to identify discrepancies
- **Correction Entries**: Update existing transactions or add adjustment transactions to correct any differences found during reconciliation
- **Balance Adjustments**: Update the account balance and an automatic adjustment amount will be calculated

Even if the balance is correct, you should still update the account balances and create balance snapshots as a record of when you confirmed the balance.

### Notifications and Widgets

For day-to-day monitoring, use notifications and widgets together:

- Widgets can show due-today and due-tomorrow transactions, a 7-day threshold outlook, and upcoming transaction lists
- Notifications can alert you when an account crosses a threshold or when balance reminders are due

<p align="center">
    <img src="https://github.com/rajkowski/accounts-and-balances/blob/main/docs/assets/accounts-and-balances-widgets.png" alt="Accounts and Balances Widgets" style="max-width:500px;max-height:423px;width:auto;height:auto">
</p>
