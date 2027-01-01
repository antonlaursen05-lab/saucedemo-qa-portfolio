# 05: Remove button on the product list does nothing for Backpack, Bike Light and Onesie (problem_user)

**Environment:** Microsoft Edge, Windows laptop, saucedemo.com, user `problem_user`

**Severity:** Medium | **Priority:** High

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `problem_user` and password `secret_sauce`.
3. Click Login.
4. On the product list, click Add to cart on the Backpack, Bike Light and Onesie. Each button changes to Remove.
5. Click Remove on each of the three products.

## Expected result

Each product is removed from the cart, the cart number goes down by 1 per product, and the button changes back to Add to cart.

## Actual result

Nothing happens for any of the three, even after repeated clicks. The cart number doesn't change, and the buttons still say Remove.

**Workaround:** Open the cart and click Remove there. The products are removed, and the buttons on the product list change back to Add to cart.

## Severity and priority

- **Severity: Medium.** Customers can't remove products from the product list, but they can from the cart page.
- **Priority: High.** Customers who change their mind may not find the workaround, and could leave without buying.

## Evidence

After clicking Remove on all three products, the buttons still say Remove and the cart number is still 3:

![Product list with three Remove buttons and 3 in the cart](../screenshots/05-remove-does-nothing.png)
