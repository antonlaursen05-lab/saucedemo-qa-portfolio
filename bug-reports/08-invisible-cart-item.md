# 08: "Item not found" page adds an invisible item to the cart that can't be removed (problem_user)

**Environment:** Microsoft Edge (InPrivate window), Windows laptop, saucedemo.com, user `problem_user`

**Severity:** Critical | **Priority:** High

## Steps to reproduce

1. Open a new InPrivate window and go to saucedemo.com.
2. Enter username `problem_user` and password `secret_sauce`.
3. Click Login. The cart is empty.
4. Click the product name Fleece Jacket. An "item not found" page opens, with the price `$√-1`.
5. Click Add to cart.
6. Click Remove on the same page.
7. Open the cart.

## Expected result

A product that isn't found can't be added to the cart. Every item in the cart is visible and can be removed.

## Actual result

Add to cart changes to Remove, and the cart number changes to 1. Clicking Remove does nothing, even after repeated clicks. The cart page shows no item, but the number stays at 1.

The number also follows the customer to another user: after logging out and logging in as `standard_user` in the same window, the cart still shows 1.

**The invisible item also breaks checkout.** This was tested as `standard_user`, after the switch from `problem_user`:

1. Follow steps 1 to 5 above, then log out.
2. Log in as `standard_user` in the same window.
3. Add the Backpack to the cart and go to checkout.
4. Fill in the form with the postal code `8000` and click Continue.

The next page is completely blank, so the order can't be completed. With only the Backpack in the cart, the checkout overview opens normally.

## Severity and priority

- **Severity: Critical.** The customer has an item in the cart that they can't see or remove, and it leads to a blank page at checkout, so the order can't be completed. No workaround was found.
- **Priority: High.** Customers may be afraid of paying for something unknown and leave without buying.

## Evidence

The "item not found" page after clicking Add to cart:

![Item not found page with a Remove button and 1 in the cart](../screenshots/08-item-not-found.png)

The cart page shows no item, but the cart number is 1:

![Empty cart page with 1 on the cart icon](../screenshots/08-empty-cart-shows-1.png)

After logging in as `standard_user` in the same window, the cart number is still 1:

![Product list for standard_user with 1 on the cart icon](../screenshots/08-still-1-as-standard-user.png)

The blank page after clicking Continue at checkout, with the invisible item and the Backpack in the cart:

![Blank page at checkout step two](../screenshots/08-blank-checkout-page.png)
