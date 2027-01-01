# 07: All 6 products on the product list show the same dog picture (problem_user)

**Environment:** Microsoft Edge, Windows laptop, saucedemo.com, user `problem_user`

**Severity:** Medium | **Priority:** High

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `problem_user` and password `secret_sauce`.
3. Click Login.
4. Look at the pictures on the product list.

## Expected result

Each product has its own picture that matches its name and description, as it does for `standard_user`.

## Actual result

All 6 products show the same picture of a dog with a tennis ball. The 5 product pages that open (Backpack, Bolt T-Shirt, Fleece Jacket, Onesie, Red T-Shirt) show pictures that match the product.

## Severity and priority

- **Severity: Medium.** Customers can't see what the products look like on the list, but names and prices are still there, and they can still buy.
- **Priority: High.** Every customer sees it right after login, and it makes the shop look fake.

## Evidence

`problem_user`:

![Product list where every product has the same dog picture](../screenshots/07-same-dog-picture.png)

`standard_user`, for comparison:

![Product list where every product has its own picture](../screenshots/03-standard-user-6-of-6-added.png)
