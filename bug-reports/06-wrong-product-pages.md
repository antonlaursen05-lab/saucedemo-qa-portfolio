# 06: All 6 product names on the product list open the wrong page (problem_user)

**Environment:** Microsoft Edge, Windows laptop, saucedemo.com, user `problem_user`

**Severity:** High | **Priority:** Urgent

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `problem_user` and password `secret_sauce`.
3. Click Login.
4. On the product list, click a product name and note which product opens.
5. Click Back to products, and repeat for all 6 products.

## Expected result

Each product name opens that product's own page.

## Actual result

None of the 6 product names opens the right page, even after repeated clicks.

| Clicked | Opened |
|---|---|
| Backpack | Fleece Jacket |
| Bolt T-Shirt | Onesie |
| Onesie | Test.allTheThings() T-Shirt (Red) |
| Bike Light | Bolt T-Shirt |
| Fleece Jacket | "Item not found" |
| Test.allTheThings() T-Shirt (Red) | Backpack |

## Severity and priority

- **Severity: High.** Customers can't open the page of the product they chose, so they can't see its details. They can also end up with the wrong product: clicking the Bolt T-Shirt opens the Onesie page, and Add to cart there puts the Onesie in the cart.
- **Priority: Urgent.** Many customers open the product page before they buy, so this can cost sales and trust.

## Evidence

The page that opened after clicking the Backpack:

![The Fleece Jacket page](../screenshots/06-backpack-opens-fleece-jacket.png)
