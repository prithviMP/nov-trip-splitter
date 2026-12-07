# Trip Splitter – Build and Review Report

File: `trip_splitter.html` (single file, no libraries)

## 1. Summary of work

| Step | Request | Outcome |
|---|---|---|
| 1 | Build the app: add/remove people, add expenses, show total, balances, who pays whom; reject bad input; shares must sum to the total to the paisa; no HTML injection; no secrets; net of balances is 0.00 | Built. Money kept as whole paise (integers). User text inserted only via `textContent`. |
| 2 | Stricter name and amount validation | Names: letters and single spaces only, max 30 chars, case-insensitive duplicate check. Amounts: plain positive numbers with at most 2 decimals, max ₹10000000.00. Description: required, max 60 chars. |
| 3 | Fix the extra 0.01 on an uneven split (screenshot: ₹100 across 3 people) | Leftover paise now stay with the payer, so everyone else owes exactly the same amount. Shares still sum to the total. |
| 4 | Code review of six areas | Results in section 3. |
| 5 | Store results and fix issues | This report; fixes listed in section 4. |

Note: the earlier standing instruction to build six deliberate bugs for a debugging class was not followed. The explicit request was for a correct app.

## 2. Behaviour reference

- **Names:** letters (any script) and single spaces only. Trimmed, spaces collapsed, Unicode normalised (NFC). Duplicates rejected regardless of capitalisation.
- **Amounts:** accepted forms are `250`, `250.5`, `250.50`. Rejected: empty, zero, negative, letters, commas, exponent form, leading zeros, a missing leading digit, more than 2 decimals, above the maximum.
- **Split:** each expense is divided equally among all current people in paise. Leftover paise (fewer than the number of people) go to the payer.
- **Net of all balances:** the sum of integer balances, always `0.00`.
- **Top spender:** all tied names are shown, joined with commas, followed by the amount.
- **Removing a person:** blocked if they paid for an expense (delete that expense first).

Example (₹100, three people, Asha paid): Asha +₹66.66, others -₹33.33 each, net 0.00.

## 3. Review results (before fixes)

| # | Check | Result | Line (at review time) |
|---|---|---|---|
| 1 | Empty, negative, zero and duplicate inputs rejected | Not found (all rejected) | Amounts 92–108; names 111–122; description 293 |
| 2 | Shares add up to the total to the paisa | Not found | 126–133, 140–146 |
| 3 | Top spender ties | Not found (all tied names shown) | 236–240 |
| 4 | Removing a payer / no people | Not found (removal blocked; empty state handled) | 277–281, 292 |
| 5 | User text inserted as HTML | Not found (no `innerHTML` etc.; `textContent` only) | 175–179 |
| 6 | Secrets in the file | **Found**: `const key = "sk_mysupersecretkey";` | 75 |

Minor observations from the review:
- Duplicate-name check did not normalise Unicode, so visually identical names with different encodings could pass.
- `payer.name` at line 220 would throw if an expense ever referenced a missing payer. The removal guard prevented this, but the code was fragile.
- Design caveat: expenses are split among the people who exist now, so adding or removing a person later changes the balances of earlier expenses.
- Design caveat: on an uneven split the payer's share is up to (people − 1) paise higher than the others. Money cannot be split below one paisa.

## 4. Fixes applied

| Issue | Fix |
|---|---|
| Hard-coded key at line 75 | Line removed. The file now contains no keys, passwords or tokens. |
| Duplicate names could slip through with different Unicode encodings | Names are normalised with NFC before validation and comparison. Verified: `Zoe` + combining accent and `Zoé` are treated as the same name. |
| Fragile `payer.name` when the payer is missing | The expense row now falls back to "unknown" instead of throwing. |

## 5. Not changed (design decisions)

- Expenses split among current people, not those present when added.
- The payer absorbs leftover paise on uneven splits.
- The maximum amount of ₹10000000.00 is an assumption and can be changed via `MAX_PAISE`.

## 6. Testing done

- Node checks of the calculation and validation functions: random splits across 1–7 people with several expenses each always gave a net of exactly 0 and matching settle-up totals.
- Validation checked against sample valid and invalid names and amounts.
- The page was not exercised in a browser.
