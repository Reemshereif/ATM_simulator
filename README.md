# ATM Simulator (Python 3)

A single-file console ATM simulator written in Python 3 without external libraries or custom functions (`def`). It supports PIN authentication, account balance checks, deposits, withdrawals with banknote denomination breakdown, PIN updates, transaction history, filtering, and session summaries.

## Features

- **PIN Authentication:** 4-digit ASCII-digit validation (leading zeroes allowed) with up to 3 attempts.
- **Main Menu (1–8):**
  1. Check balance
  2. Deposit cash (`1`–`10,000` EGP with `Y/y/N/n` confirmation)
  3. Withdraw cash (multiples of `50` EGP, `2,000` EGP session allowance, banknote breakdown using `200`, `100`, and `50` EGP, and `Y/y/N/n` confirmation)
  4. Change PIN (current PIN check, 4-digit numeric check, matching confirmation, and rejection of reusing the current PIN)
  5. Transaction history (nested list records: `[type, amount, balance_after]`)
  6. Filter transactions (deposits or withdrawals with original indices, count, and total)
  7. Session summary (opening balance, counts, totals, remaining allowance, and largest deposit/withdrawal)
  8. Exit (displays session summary before terminating)
- **Data Integrity:** Rejected and cancelled operations do not alter the balance, transaction history, totals, or remaining withdrawal allowance.

## Project Structure

- `atm_simulator.py` — Main single-file Python implementation.
- `README.md` — Project overview, constraints, and usage instructions.
- `TEST_REPORT.md` — Manual test scenarios, actual outputs, and pass/fail results.

## How to Run

Make sure Python 3 is installed, then run from the repository root:

```bash
python atm_simulator.py
