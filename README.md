# Fable

**Monthly finances, effortlessly managed.**

Fable is a fast, private, 100% offline personal finance desktop app for Windows. Built around UK paydays, Monzo-style Pots & Salary Sorting, fixed bills, everyday spending, savings & retirement pots, debt repayment timetables, and UK income tax calculations — with all of your data encrypted securely on your own PC.

---

## Download & Install (Windows)

1. Go to the **[Latest Release](../../releases/latest)** page and download the Windows installer (`Fable_x.x.x_x64-setup.exe`).
2. **Windows SmartScreen note:** Because Fable is independently published without a paid commercial certificate, Windows may show an *"Unknown publisher"* warning the first time you run the installer:
   - Right-click the downloaded `.exe` → **Properties** → tick **Unblock** → **OK** *(or click **More info → Run anyway**)*.
3. Follow the installer, create your 6-digit PIN profile, and save your one-time **Recovery Key** somewhere safe in case you ever forget your PIN or move to a new PC.
4. **Updating from an older version:** Run the new installer and leave **"Delete application data" unticked** so all of your existing records carry straight over.

---

## Key Features

### 1. Payday-Driven Pay Periods
- Automatically calculates monthly pay periods around your **payday** and **UK bank holiday region** (*England & Wales*, *Scotland*, or *Northern Ireland*), moving paydays back to the previous working day when they fall on a weekend or bank holiday.
- Includes a **one-off early payday** option (e.g. early December Christmas payday) and a rolling 12-month upcoming payday schedule in **Account settings → Payday**.
- Close a period and roll over to the next with one click (**Start next period**), automatically carrying forward recurring fixed bills and monthly pot top-ups while locking past periods (with an optional **Edit closed period** mode for corrections).

### 2. Income Tracking
- Record salary, bonuses, overtime, freelance income, interest, and custom categories.
- Filter by category, reorder rows (`↑` `↓`), and edit amounts directly in place.

### 3. Fixed Bills & Monzo-Style Pots (`Expenses` Tab)
Switch seamlessly between **Fixed bills** and **Pots**:
- **Fixed Bills:**
  - Separate **Personal** and **Joint** views, grouped by customisable categories with live subtotals.
  - Link any fixed bill to a **Bills Pot** (e.g. *Monthly Expenses*) so you keep the full itemised breakdown while auto-calculating your payday transfer.
  - Supports fixed monthly bills, flexible/TBC bills (bookable directly onto the calendar), and one-off expenses.
- **Pots (Salary Sorter & Sinking Funds):**
  - **Auto-totalled Bills Pots:** automatically sums every fixed bill linked to that pot so you know the exact payday transfer — with **zero double-counting** against your leftover balance.
  - **Direct-Funded Pots:** fund with a usual monthly top-up (adjustable per period), optional starting balance, and optional target goal with a progress bar.
  - Unspent pot balances automatically roll over into the next period's **Opening** balance.
  - **Active pots** filter tucks away idle `£0.00` pots without deleting history, and **`+ Spend`** logs a transaction straight from any direct pot.

### 4. Everyday Spending (`Transactions` Tab)
- Log everyday spending outside your fixed bills with Date, Category, Merchant, Note, Logo, and Amount.
- Choose **`Paid from`**:
  - **`Main account`** — deducts directly from your **Left to spend** total.
  - **Any Direct Pot** — deducts from that pot's balance instead, preventing double-counting.
- Filter by category, payment source, or live search.

### 5. Live `Left to spend` / `Overspent` Bar
- Always visible at the bottom of every tab:
  > **Income − Expenses − Pots (direct) − Debt (main) − Savings − Main spend = Left to spend**
- Includes a live allocation progress bar and switches clearly between **`Left to spend`**, **`Left to spend ✓`** (balanced), and **`Overspent`**.

### 6. Bills Calendar & 3-Day Due Alerts
- Full interactive monthly calendar (scaling smoothly to fullscreen) highlighting **Paydays**, **UK Bank Holidays**, **scheduled bills**, and **calendar-synced debts** — automatically moving fixed bills off weekends and bank holidays to the next working day.
- Mark fixed bills as **Paid** on the calendar; calendar-synced debts automatically show **`✓ Payment logged`** once you record a repayment on the Debt tab and stop projecting once cleared.
- Dashboard banner alerts you to unpaid bills or debts due within the next **3 days**, with one-click **Mark paid** / **Log payment**.

### 7. Savings, Withdrawals, Breakdown Chart & Separate Retirement Pots
- Track monthly **Personal** and **Joint** savings contributions with Opening, Period Amount, Withdrawn, and Closing balances.
- **Withdraw from Savings:** deduct from any savings or held pot (with an optional toggle to transfer the funds back into the current period's income / **Left to spend**), complete with full withdrawal history and one-click undo.
- **Total savings to date → Breakdown:** theme-matched donut chart (by Category, Provider, Type, or Account), **Held / External** pots (with `↑` `↓` reordering), and full **Contributions & Withdrawals history**.
- **Separate Retirement View:** Pensions and SIPPs stay separated from accessible savings in their own top-bar **Retirement** pill and dedicated **Retirement** tab.

### 8. Debt Tracker & Repayment Timetables
- Track credit cards, loans, car finance, Buy Now Pay Later (with quick Pay-in-3/4/6/12 splits), DMPs, and personal/family balances with APR, monthly payment, and estimated payoff date.
- **Pot-Funded Debt Repayments:** link a debt to a direct pot so its monthly payment isn't double-counted in **Left to spend** and repayments automatically deduct from that pot.
- **Repayment Timetable:** full month-by-month amortisation schedule with a live **"What-if extra/mo"** overpayment simulator showing months and interest saved, plus complete payment history.

### 9. Built-In UK Brand Logo Library (137 Brands)
- Built-in offline gallery of **137 UK banks, cards, investment/pension providers, telecoms, utilities, insurers, subscriptions, and everyday brands** with automatic matching as you type, plus custom image upload.

### 10. UK 2026/27 Tax Calculator
- Accessible from the **Avatar menu → Tax calculator**.
- Models UK **2026/27** Income Tax (England/Wales/NI and Scotland), Class 1 National Insurance, Student Loans (Plans 1, 2, 4, 5 & Postgraduate), workplace pensions (Salary Sacrifice, Net Pay, Relief at Source), tax codes, Marriage Allowance, and personal allowance tapering — across annual, monthly, weekly, and daily take-home pay.

### 11. Themes, Dark Mode & Personalisation
- **3 Built-In Themes** (*Fable*, *Sage & Teal*, *Xero Blue*) with dedicated **Light, Dark, and System (Windows-synced)** color modes accessible from both the **Avatar menu** and **Account settings → Extras**.
- **Moveable & Fullscreen-Ready Windows:** drag any pop-out modal by its header (double-click to re-center); major pop-outs scale cleanly to fullscreen.
- **Customisable Option Lists:** add, remove, or reorder categories, providers, account types, debt types, and pot types anytime in **Account settings → Manage lists**.

---

## Privacy & Security

- **100% Offline:** Fable requires no account, no cloud sync, and no internet connection — nothing ever leaves your PC.
- **Encrypted Vault:** Your financial data is encrypted on your PC at all times using **AES-256-GCM** encryption and only unlocked in memory while you are signed in.
- **Security Controls (`Account settings → Security`):**
  - Unlock with your **6-digit PIN** (with optional Auto sign-in and one-click **Lock vault**).
  - One-time **Recovery Key** for forgotten PINs or moving your data to a new PC.
  - Optional **Auto-lock after inactivity** (`Off / 5 / 15 / 30 / 60 mins`).
  - One-click **Export & Restore encrypted backups** (`.fablevault` files, safe to save on a USB stick or cloud drive).
