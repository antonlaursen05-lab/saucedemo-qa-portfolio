# 01: Text typed in Last Name overwrites First Name, so checkout can't be completed (problem_user)

**Environment:** Microsoft Edge, Windows laptop, saucedemo.com, user `problem_user`

**Severity:** Critical | **Priority:** High

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `problem_user` and password `secret_sauce`.
3. Click Login.
4. Add a product to the cart.
5. Open the cart.
6. Click Checkout.
7. Type a first name in First Name.
8. Type `test` in Last Name.
9. Type `8000` in the postal code field.
10. Click Continue.

## Expected result

Each field keeps the text typed in it, and the next page opens, where the customer can check and confirm the order.

## Actual result

The text typed in Last Name appears in First Name instead and overwrites the first name. First Name ends up as `t`, and Last Name stays empty. Clicking Continue shows "Error: Last Name is required", and the customer can't continue.

## Severity and priority

- **Severity: Critical.** The last name is required but can't be filled in, so `problem_user` can't check out.
- **Priority: High.** It should be fixed as soon as possible, because it stops orders.

## Evidence

Before clicking Continue:

![First Name contains only the letter t, and Last Name is empty](../screenshots/01-first-name-overwritten.png)

After clicking Continue:

![The form shows the error "Last Name is required"](../screenshots/01-last-name-required-error.png)
