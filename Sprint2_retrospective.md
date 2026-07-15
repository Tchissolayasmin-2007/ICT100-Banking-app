# Sprint 2 Retrospective - Core Banking Logic

**Sprint Goal:** Successfully implement the core financial transactions and rules for both Savings and Credit accounts (User Stories 4 to 8).



## 1. What Worked Well?
* **Strict Type Logic:** Separating the validation checks inside `withdraw_money()` based on the value of the `account_type` string worked flawlessly. This made it easy to enforce different rules (no negative balance for Savings vs. overdraft rules for Credit).
* **State Preservation:** Relying on simple, cleanly updated global variables allowed the state to remain accurate and persist across multiple cycles of the main console loop.
* **Try/Except Blocks:** Incorporating localized `try/except ValueError` blocks within input-gathering stages kept the application stable when users typed words instead of numeric floats.

## 2. What Didn't Work (or Worked Poorly)?
* **Repetitive Boilerplate:** There was some duplicate code written for capturing and converting input floats across the creation, deposit, and withdrawal processes.
* **Single Account Limit Testing:** Initial testing was tricky because a tester had to exit and reboot the application entirely if they wanted to switch from testing a Savings account workflow to a Credit account workflow, due to the single active account rule.

## 3. What Could Be Improved?
* **Shared Float Validation Helper:** In future applications, creating a single utility helper function like `get_valid_float(prompt)` would reduce file lines and eliminate redundant try/except code blocks.
* **Account Clear/Reset Option:** Adding an administrative menu option (e.g., "Delete Current Account") would make manual and automated interface testing much faster.

## 4. Continuous Improvement Actions
* **Focus on Code Dryness (DRY):** For future projects, I will proactively design input validation helper modules rather than writing validation blocks inside every functional execution logic.
* **Advance Test Coverage:** I will compile complete input matrices with edge values (like typing exactly $-limit$, zero, or massive numbers) before writing execution checks to catch potential logical overflows.
