# 03: 3 of 6 products can't be added to the cart from the product list (problem_user)

**Environment:** Microsoft Edge, Windows laptop, saucedemo.com, user `problem_user`

**Severity:** High | **Priority:** Urgent

## Steps to reproduce

1. Go to saucedemo.com.
2. Enter username `problem_user` and password `secret_sauce`.
3. Click Login.
4. On the product list, click Add to cart on each of the 6 products.

## Expected result

All 6 products are added to the cart, and each button changes from Add to cart to Remove.

## Actual result

Only 3 of the 6 products are added. For the other 3, nothing changes, even after repeated clicks.

| Product | `problem_user` | `standard_user` |
|---|---|---|
| Sauce Labs Backpack | Added | Added |
| Sauce Labs Bike Light | Added | Added |
| Sauce Labs Onesie | Added | Added |
| Sauce Labs Bolt T-Shirt | **Not added** | Added |
| Sauce Labs Fleece Jacket | **Not added** | Added |
| Test.allTheThings() T-Shirt (Red) | **Not added** | Added |

The product pages were also tested as `problem_user`. Product names open the wrong pages for this user (see [report 06](06-wrong-product-pages.md)), so each page was opened by clicking another product:

| Product page | Opened by clicking | Add to cart there |
|---|---|---|
| Bolt T-Shirt | Bike Light | Works |
| Test.allTheThings() T-Shirt (Red) | Onesie | Works |
| Fleece Jacket | Backpack | **Does nothing** |

**Workaround:** The two T-shirts can be added from their own pages, but customers have to click the wrong product to get there. No way to buy the Fleece Jacket was found.

## Severity and priority

- **Severity: High.** Customers can't add the affected products to the cart from the product list. The workaround for the two T-shirts is hard to find, and the Fleece Jacket has none.
- **Priority: Urgent.** It affects many customers and leads to missed sales.

## Evidence

`problem_user`, 3 products added:

![Product list for problem_user with 3 items in the cart](../screenshots/03-problem-user-3-of-6-added.png)

`standard_user`, all 6 products added (every button says Remove):

![Product list for standard_user where all 6 buttons say Remove](../screenshots/03-standard-user-6-of-6-added.png)
