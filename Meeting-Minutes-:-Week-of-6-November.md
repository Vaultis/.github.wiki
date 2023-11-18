# Meeting Minutes: Weekly Update Meeting

Date: November 10th, 2023 <br>
Time: 12:30PM <br>
Location: MS Teams <br>

## Attendees:
- Loic Kandikandi
- Nicolas Thivierge

## Agenda

### 1. Review of Previous Sprint Goals:

- Getting started (coding-wise)
  - Create pie chart component for salary breakdown (Done ✅)
  - Create input form for expenses and mortgage info (In Progress 🟡)

### 2. Current Sprint Progress:
**Nicolas**

- Input form is in progressing; should have something presentable in the next couple of days.
- Taking longer to get used to tech stack.

**Loic**

- Created pie chart component to be used for breaking down salary expenses.
- Added storybook to project to document custom component
- Looking into affordability algorithm next. Will conduct research on interest rates, maintenance costs.

<img width="1440" alt="Screenshot 2023-11-10 at 10 20 56 AM" src="https://github.com/Vaultis/.github/assets/55165891/a5b62ad2-b72c-4a42-9922-2719056d3a22">


### 3. Upcoming Sprint Goals
- Primary: Implement affordability algorithm
- Secondary: Create mortgage payment visualization.

### 4. Affordability Brainstorm

**Data**
- House Price
- Interest Rate
- Down payment
- Start Date
- Yearly Property Tax
- Mortgage length
- Monthly Salary
- Monthly Expenses

**Results**
- End Date = Start Date + Mortgage Length - 1 month
- [Monthly payment (with interest)](https://www.investopedia.com/terms/f/fixed-rate_mortgage.asp#:~:text=A%20fixed%2Drate%20mortgage%20is,to%20prefer%20fixed%2Drate%20mortgages.) $M = \frac{P \cdot i \cdot (1 + i)^n}{(1 + i)^n - 1} + \frac{T}{n}
$ where:
  - _P_ = Principal loan amount (the amount that you borrow)
  - _i_ = Monthly interest rate
  - _n_ = Number of months required to repay the loan
  - _T_ = Total property taxes
- monthly interest $I = \frac{P \cdot i}{12}$

**Assumptions**
- Maintenance cost = 1% of purchase price
- Interest rate = 5% of purchase price

### 5. Issues and Concerns
None.