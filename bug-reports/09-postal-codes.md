# 09: Checkout accepts postal codes that can't exist, such as "s" and "sauce" (standard_user)

**Environment:** Microsoft Edge (InPrivate window), Windows laptop, saucedemo.com, user `standard_user`

**Severity:** High | **Priority:** High

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `standard_user` and password `secret_sauce`.
3. Click Login.
4. Click Add to cart on the Backpack.
5. Open the cart.
6. Click Checkout.
7. Enter first name `test`, last name `test` and postal code `s`.
8. Click Continue.

## Expected result

The customer stays on the form and sees an error asking for a valid postal code.

*Assumption: there is no written requirement for this field.*

## Actual result

The form accepts the postal code and the checkout continues. The same happens with `sauce` and `800bigben`, and orders with those two could be completed. Only an empty field is stopped, with the error "Postal code is required".

## Severity and priority

- **Severity: High.** The shop can accept an order without a usable postal code, so it may not be able to deliver it.
- **Priority: High.** Most customers type a real code, but a typo is easy to make and nothing catches it. Lost orders can lead to bad reviews and lost customers.

## Evidence

The form with the postal code `s`:

![Checkout form with the postal code s](../screenshots/09-postal-code-s.png)

After clicking Continue, the checkout overview opens without an error:

![Checkout overview page](../screenshots/09-checkout-continues.png)
