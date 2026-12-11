# EMI Wizard
A loan EMI calculator that goes beyond the number. Most calculators tell you your monthly payment and stop there. This one shows the full picture, every rupee of interest, month by month, so you understand what borrowing actually costs.

<br>

<a href="https://viditsinghal2406-dotcom.github.io/emi-wizard">
  <img src="screenshot.png" alt="EMI Wizard Preview" width="600"/>
</a>

<br>

**[Live](https://viditsinghal2406-dotcom.github.io/emi-wizard)**

---

## Features

- Monthly EMI using the standard reducing-balance formula
- Full amortization schedule, month by month
- Total interest paid and cost factor
- Principal vs interest breakdown bar
- Compare multiple loan options side by side, lowest total interest highlighted
- Supports 0% (no-cost EMI) loans
- Export full schedule to CSV

---

## Usage

**Web:** Open the live link above, no setup needed.

**CLI:**
```bash
python emi.py
python emi.py --principal 1000000 --rate 9.0 --tenure 240
python emi.py --principal 500000 --rate 8.5 --tenure 60 --all --export
python emi.py --compare
```

---

## Arguments

| Argument | Description |
|---|---|
| `--principal` | Loan amount in rupees (must be above 0) |
| `--rate` | Annual interest rate, 0 to 100. `0` works for no-cost EMI loans |
| `--tenure` | Loan tenure in months (at least 1) |
| `--export` | Export schedule to CSV |
| `--all` | Show every month in the schedule |
| `--compare` | Compare multiple loan scenarios |

`--principal`, `--rate` and `--tenure` must be given together. Give none of them to use interactive mode.

---

## How It Works

**EMI Formula, Reducing Balance:**
```
EMI = P x r x (1 + r)^n / ((1 + r)^n - 1)

P = Principal
r = Monthly rate (annual rate / 12 / 100)
n = Tenure in months
```

Each month, interest is calculated on the remaining balance, not the original principal. As you repay, less goes to interest and more to principal. The schedule makes this shift visible.

---

## No Dependencies

Pure Python standard library, no pip installs needed.

---

*Built by Vidit Singhal*
