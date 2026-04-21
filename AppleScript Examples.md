# AppleScript Support

Accounts and Balances for macOS includes a full AppleScript scripting interface. You can automate the app from Script Editor, the command line via `osascript`, or any tool that speaks Apple events.

The scripting dictionary is defined in `Accounts/Scripting/Accounts.sdef`.

There's even an Open Source [Accounts and Balances MCP server](https://github.com/rajkowski/accounts-and-balances-mcp-server#accounts-and-balances-mcp-server) you can use with a desktop chat client like Claude Desktop or LLM Studio.

---

## Permissions

AppleScript access is controlled in Settings → General → Automation:

- **Enable AppleScript**: Allows scripts to read app data.
- **Allow modifying and saving data**: Allows scripts to create, update, and delete data.

Behavior by setting:

- If **Enable AppleScript** is off, script requests return no data.
- If **Enable AppleScript** is on and **Allow modifying and saving data** is off, scripts run in read-only mode.
- If both are on, read and write operations are allowed.

---

## Object Hierarchy

```text
application
 └─ folder (one or more)
     ├─ account (one or more)
     │   ├─ entity (payees / bill sources)
     │   │   └─ occurrence (scheduled events)
     │   ├─ occurrence (all transaction events for the account)
     │   └─ snapshot (historical balance records)
     └─ entity (folder-level payees)
```

The `application` object also exposes flat lists of every `account` and `entity`
across all folders, which is convenient for quick lookups.

---

## Classes and Properties

### folder

| Property | Type | Access | Description |
|---|---|---|---|
| `name` | text | r/w | Display name |
| `id` | text | r | Unique identifier (UUID) |
| `account count` | integer | r | Number of accounts in the folder |

Elements: `account`, `entity`

### account

| Property | Type | Access | Description |
|---|---|---|---|
| `name` | text | r/w | Display name |
| `id` | text | r | Unique identifier (UUID) |
| `balance` | real | r/w | Current display balance. For liabilities, AppleScript reads and writes the amount owed as a positive number. |
| `is asset` | boolean | r/w | `true` = asset, `false` = liability |
| `interest rate` | real | r/w | Annual interest rate |
| `tolerance` | real | r/w | Minimum balance threshold for alerts |
| `notes` | text | r/w | Optional notes |
| `icon` | text | r/w | SF Symbol name used as the icon |

Elements: `entity`, `occurrence`, `snapshot`

### entity

| Property | Type | Access | Description |
|---|---|---|---|
| `name` | text | r/w | Payee / entity name |
| `id` | text | r | Unique identifier (UUID) |
| `notes` | text | r/w | Optional notes |

Elements: `occurrence`

### occurrence

| Property | Type | Access | Description |
|---|---|---|---|
| `name` | text | r | Name of the owning entity (payee) |
| `id` | text | r | Unique identifier (UUID) |
| `account` | account | r/w | Account this occurrence belongs to |
| `amount` | real | r/w | Transaction amount |
| `transaction type` | text | r/w | `"receive"`, `"pay"`, or `"transfer"` |
| `frequency` | text | r/w | `"once"`, `"daily"`, `"weekly"`, `"monthly"`, or `"yearly"` |
| `interval` | integer | r/w | Recurrence interval multiplier (for example, `2` with `"weekly"` means every 2 weeks) |
| `starts on` | date | r/w | Start date (or occurrence date for one-time events) |
| `due on` | date | r/w | Due date, if any |
| `ends on` | date | r/w | Date after which a recurring event stops |
| `memo` | text | r/w | Optional memo |
| `related account` | account | r/w | Related account used for transfer transactions |

### snapshot

| Property | Type | Access | Description |
|---|---|---|---|
| `id` | text | r | Unique identifier (UUID) |
| `balance` | real | r/w | Recorded display balance. For liability accounts, AppleScript reads and writes the amount owed as a positive number. |
| `adjustment` | real | r/w | Balance adjustment |
| `interest rate` | real | r/w | Interest rate at time of snapshot |
| `date` | date | r/w | Snapshot date |
| `memo` | text | r/w | Optional memo |

---

## Examples

### List all folders

```applescript
tell application "Accounts and Balances"
    set folderNames to name of every folder
    return folderNames
end tell
```

### List account balances as a tab-delimited string

```applescript
tell application "Accounts and Balances"
    set output to "Account" & tab & "Balance" & tab & "Asset" & linefeed
    repeat with acct in every account
        set rawBalance to balance of acct
        set formattedBalance to do shell script "/usr/bin/printf '%.2f' " & quoted form of (rawBalance as text)
        set isAssetStr to "Yes"
        if (is asset of acct) is false then set isAssetStr to "No"
        set output to output & (name of acct) & tab & formattedBalance & tab & isAssetStr & linefeed
    end repeat
    return output
end tell
```

### List all accounts with their balances

```applescript
tell application "Accounts and Balances"
  set output to ""
  repeat with acct in every account
    set rawBalance to balance of acct
    set formattedBalance to do shell script "/usr/bin/printf '%.2f' " & quoted form of (rawBalance as text)
    set output to output & (name of acct) & ": " & formattedBalance & linefeed
  end repeat
  return output
end tell
```

### Get the balance of a specific account by name

```applescript
tell application "Accounts and Balances"
  set acct to first account whose name is "Checking"
  set rawBalance to balance of acct
  set formattedBalance to do shell script "/usr/bin/printf '%.2f' " & quoted form of (rawBalance as text)
  return formattedBalance
end tell
```

### List accounts inside a specific folder

```applescript
tell application "Accounts and Balances"
    set f to first folder whose name is "Test Folder"
    set acctNames to name of every account of f
    return acctNames
end tell
```

### Find all accounts that are liabilities

```applescript
tell application "Accounts and Balances"
    set liabilityAccounts to {}
    set liabilities to every account whose is asset is false
    repeat with acct in liabilities
        log (name of acct) & ": " & (balance of acct)
        set end of liabilityAccounts to (name of acct) & ": " & (balance of acct)
    end repeat
    return liabilityAccounts
end tell
```

### Find accounts whose balance exceeds their tolerance

```applescript
tell application "Accounts and Balances"
    set lowAccounts to {}
    repeat with acct in every account
        if (is asset of acct) then
            if (balance of acct) < (tolerance of acct) then
                set end of lowAccounts to name of acct
            end if
        else
            if (balance of acct) > (tolerance of acct) then
                set end of lowAccounts to name of acct
            end if
        end if
    end repeat
    return lowAccounts
end tell
```

### List snapshots for an account

```applescript
use framework "Foundation"
use scripting additions

tell application "Accounts and Balances"
    set output to ""
    set acct to first account whose name is "Checking"
    repeat with s in every snapshot of acct
        set theFormatter to current application's NSDateFormatter's new()
        (theFormatter's setDateFormat:"yyyy-MM-dd")
        set rawBalance to balance of s
        set formattedBalance to do shell script "/usr/bin/printf '%.2f' " & quoted form of (rawBalance as text)
        set output to output & (theFormatter's stringFromDate:(date of s)) & ": " & formattedBalance & linefeed
    end repeat
    return output
end tell
```

### List all entities

```applescript
tell application "Accounts and Balances"
    set entityNames to name of every entity
    return entityNames
end tell
```

### List an entity's transactions

```applescript
use framework "Foundation"
use scripting additions

tell application "Accounts and Balances"
    set payee to first entity whose name is "Duke Energy"
    set theFormatter to current application's NSDateFormatter's new()
    (theFormatter's setDateFormat:"yyyy-MM-dd")

    set output to ""
    repeat with t in every occurrence of payee
        set txnDate to theFormatter's stringFromDate:(starts on of t)
        set txnType to transaction type of t as text
        set txnFrequency to frequency of t as text
        set isRecurring to (txnFrequency is not "once")

        set endsText to ""
        if isRecurring then
            set txnEndsOn to ends on of t
            if txnEndsOn is not missing value then
                set endsText to "  ends=" & (theFormatter's stringFromDate:txnEndsOn)
            end if
        end if

        set output to output & txnDate & "  " & txnType & "  " & (amount of t) & "  recurring=" & isRecurring & endsText & linefeed
    end repeat

    return output
end tell
```

### Create a folder

```applescript
tell application "Accounts and Balances"
    make new folder with properties {name:"Test Folder"}
end tell
```

### Create an account (asset)

```applescript
tell application "Accounts and Balances"
    set f to first folder whose name is "Test Folder"
    make new account at f with properties {name:"Test Asset", icon:"wallet.pass.fill", balance:2000.00, is asset:true}
end tell
```

### Create an entity

```applescript
tell application "Accounts and Balances"
    set acct to first account whose name is "Test Asset"
    make new entity at acct with properties {name:"Test Company"}
end tell
```

### Create an account (liability)

```applescript
tell application "Accounts and Balances"
    set f to first folder whose name is "Test Folder"
    make new account at f with properties {name:"Test Liability", icon:"wallet.pass.fill", balance:2000.00, is asset:false}
end tell
```

For liability accounts, pass the amount owed as a positive number. AppleScript will read that same positive value back for both the account balance and any snapshots created from it.

### Create a one-time transaction with a memo

```applescript
tell application "Accounts and Balances"
    set payee to first entity whose name is "Test Company"
    set acct to first account whose name is "Test Liability"
    make new occurrence at payee with properties {account:acct, amount:50.0, transaction type:"pay", frequency:"once", starts on:(date "April 10, 2026"), memo:"Down payment"}
end tell
```

When creating an occurrence from an `entity`, set the `account` property if the payee should post to a specific account. If omitted, the app falls back to the entity's current account.

### Create a transaction occurrence

```applescript
tell application "Accounts and Balances"
    set payee to first entity whose name is "Test Company"
    set acct to first account whose name is "Test Liability"
    make new occurrence at payee with properties {account:acct, amount:75.0, transaction type:"pay", frequency:"monthly", interval:1, starts on:(current date)}
end tell
```

### Update the account balance (automatically creates a snapshot with today's date)

```applescript
tell application "Accounts and Balances"
    set acct to first account whose name is "Test Asset"
    set balance of acct to 2500.00
end tell
```

When you set the balance via AppleScript:

- A new snapshot is automatically created with today's date
- The snapshot balance is the new value
- The account's `asOfDate` is updated to today
- Liability balances should be passed as the positive amount due; the app stores them internally using its normal negative-value convention

```applescript
tell application "Accounts and Balances"
    set acct to first account whose name is "Test Liability"
    set balance of acct to 1500.00
end tell
```

### Create a snapshot with a specific date (yyyy-mm-dd)

```applescript
tell application "Accounts and Balances"
    set acct to first account whose name is "Test Asset"
    make new snapshot at acct with properties {balance:1500.00, date:(date "May 20, 2025"), memo:"Historical snapshot"}
end tell
```

### Run from the command line with osascript

```bash
# Print the balance of an account

osascript -e 'tell application "Accounts and Balances" to return balance of first account whose name is "Test Asset"'

osascript -e 'tell application "Accounts and Balances" to return balance of first account whose name is "Test Liability"'

# List all folder names
osascript -e 'tell application "Accounts and Balances" to return name of every folder'
```

---

## Notes

- Accounts must be running for scripts to work. Launch it first or add a `launch` command at the top of your script.
- AppleScript support is macOS only; it is not available on iPhone or iPad.
- Write operations (create, update, delete) require **Allow modifying and saving data** to be enabled in Settings.
- When write access is enabled, changes made via AppleScript are saved immediately and synced to iCloud via CloudKit if sync is enabled.
- Amounts use `real` (floating-point) values. For precise financial comparisons, consider rounding in your script.
