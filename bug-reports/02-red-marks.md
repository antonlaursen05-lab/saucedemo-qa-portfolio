# 02: All checkout fields are marked red when only Last Name is missing (standard_user)

**Environment:** Microsoft Edge, Windows laptop, saucedemo.com, user `standard_user`

**Severity:** Low | **Priority:** Low

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `standard_user` and password `secret_sauce`.
3. Click Login.
4. Add a product to the cart.
5. Open the cart.
6. Click Checkout.
7. Type `test` in First Name, leave Last Name empty and type `8000` in the postal code field.
8. Click Continue.

## Expected result

Only Last Name is marked red, and an error message explains the problem, such as "Error: Last Name is required".

## Actual result

All three fields are marked red. The error message says "Error: Last Name is required".

## Severity and priority

- **Severity: Low.** The red marks are misleading, but the error message still tells the customer what is wrong.
- **Priority: Low.** The customer can read what to fix, so it isn't urgent.

## Evidence

First Name and the postal code are filled in, but they are marked red too:

![All three fields are marked red, and the error says "Last Name is required"](../screenshots/02-all-fields-marked-red.png)
