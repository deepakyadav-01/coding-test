# Expense Split Calculator – Debugging Challenge

## Overview

This project is a frontend debugging and logic challenge focused on numerical accuracy, validation, and state management.

Candidates receive an Expense Split Calculator that is intentionally buggy and logically incorrect in multiple places.

This test evaluates:
- Number handling in JavaScript
- Input validation
- Array operations
- Defensive programming
- Edge-case handling

---

## Time Limit

35–40 minutes

---

## Application Description

The application helps users split shared expenses among multiple people.

### Expense Fields
Each expense contains:
- Payer name
- Total amount
- List of participants

---

## Expected Functionality

Users should be able to:
- Add expenses
- Split the expense equally among members
- View per-person cost
- Track total expenses accurately

---

## Business Rules (Must Be Enforced)

1. Amount must be a valid positive number ✅
2. Members list must not be empty ✅
3. Per-person cost must be calculated correctly ✅
4. Division by zero must be prevented ✅
5. String values must be converted to numbers ✅
6. Total expense must not accumulate incorrectly ✅
7. Inputs must be validated before adding ✅
8. Members list must be trimmed and normalized ✅
9. UI must remain stable after multiple entries ✅
10. Invalid expenses must not be added ✅

---

## Candidate Instructions

Candidates are expected to:
1. Identify calculation bugs
2. Fix logic errors
3. Prevent invalid inputs
4. Ensure numerical correctness
5. Handle edge cases safely
6. Maintain readable and clean code

---

## Restrictions

- No external libraries
- No frameworks
- No backend
- HTML, CSS, JavaScript only

---

## Bonus (Optional)

- Round values to two decimals
- Show balances per member
- Highlight invalid inputs
- Allow expense deletion
- Persist data using LocalStorage