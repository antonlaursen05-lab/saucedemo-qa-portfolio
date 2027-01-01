# 10: Finish button does nothing at checkout, so orders can't be completed (error_user)

**Environment:** Microsoft Edge, Windows laptop, saucedemo.com, user `error_user`

**Severity:** Critical | **Priority:** Urgent

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `error_user` and password `secret_sauce`.
3. Click Login.
4. Click Add to cart on the Onesie.
5. Open the cart.
6. Click Checkout.
7. Enter a first name and the postal code `8000`. The last name field can't be filled in.
8. Click Continue.
9. Click Finish.

## Expected result

The order is completed and a confirmation page opens, as it does for `standard_user`.

## Actual result

Nothing happens, even after several clicks and a page refresh. No confirmation page opens and the cart isn't emptied.

**Note:** The last name was empty in every attempt, because the field can't be filled in for this user. A connection between the two problems can't be ruled out.

## Severity and priority

- **Severity: Critical.** Customers can't complete an order, and no workaround was found.
- **Priority: Urgent.** It affects every `error_user` customer who tries to buy, and the shop loses those sales.

## Evidence

After clicking Finish, the customer is still on the overview page and the cart still shows 1:

![Checkout overview page with the Finish button](../screenshots/10-finish-does-nothing.png)
