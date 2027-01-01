# Manual testing portfolio: saucedemo.com

A test plan and 10 bug reports from my manual testing of [saucedemo.com](https://www.saucedemo.com), a practice web shop made for testers. Some of its test users, such as `problem_user` and `error_user`, have bugs on purpose. I used `standard_user` for comparison.

**Start here:** [Test plan](test-plan.md)

## Bug reports

| # | Bug | User | Severity | Priority |
|---|---|---|---|---|
| 01 | [Last Name overwrites First Name, so checkout can't be completed](bug-reports/01-last-name-field.md) | `problem_user` | Critical | High |
| 02 | [All checkout fields are marked red when only Last Name is missing](bug-reports/02-red-marks.md) | `standard_user` | Low | Low |
| 03 | [3 of 6 products can't be added to the cart from the product list](bug-reports/03-add-to-cart.md) | `problem_user` | High | Urgent |
| 04 | [Sorting does nothing](bug-reports/04-sorting.md) | `problem_user` | Medium | Medium |
| 05 | [Remove button on the product list does nothing](bug-reports/05-remove-from-product-list.md) | `problem_user` | Medium | High |
| 06 | [All 6 product names open the wrong page](bug-reports/06-wrong-product-pages.md) | `problem_user` | High | Urgent |
| 07 | [All 6 products show the same dog picture](bug-reports/07-same-dog-picture.md) | `problem_user` | Medium | High |
| 08 | ["Item not found" page adds an invisible item to the cart](bug-reports/08-invisible-cart-item.md) | `problem_user` | Critical | High |
| 09 | [Checkout accepts postal codes that can't exist](bug-reports/09-postal-codes.md) | `standard_user` | High | High |
| 10 | [Finish button does nothing, so orders can't be completed](bug-reports/10-finish-button.md) | `error_user` | Critical | Urgent |

## How I rate bugs

- **Severity:** what breaks, and what the customer can't do.
- **Priority:** how soon it should be fixed, based on how many customers it affects, sales and trust.
