# 04: Sorting by Name (Z to A), Price (low to high) and Price (high to low) does nothing (problem_user)

**Environment:** Microsoft Edge, Windows laptop, saucedemo.com, user `problem_user`

**Severity:** Medium | **Priority:** Medium

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `problem_user` and password `secret_sauce`.
3. Click Login. The product list opens, sorted by Name (A to Z).
4. Open the sorting menu at the top right and choose Name (Z to A).
5. Open the menu again and choose Price (low to high).
6. Open the menu again and choose Price (high to low).

## Expected result

- **Name (Z to A):** the list is in reverse alphabetical order.
- **Price (low to high):** the cheapest product is first, the most expensive last.
- **Price (high to low):** the most expensive product is first, the cheapest last.

## Actual result

The product order doesn't change for any of the three options, even after repeated attempts. The sorting menu still shows Name (A to Z).

With `standard_user`, all four sorting options work.

## Severity and priority

- **Severity: Medium.** Customers can't sort the products, but they can still use the rest of the site and buy.
- **Priority: Medium.** Many customers may notice it and be annoyed, but it doesn't stop sales.

## Evidence

After choosing Name (Z to A), the menu still shows Name (A to Z) and the Backpack is still first:

![Product list still sorted A to Z](../screenshots/04-sorting-still-a-to-z.png)
