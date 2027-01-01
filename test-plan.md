# Test plan: saucedemo.com

**Goal:** Check that a customer can find a product, buy it and complete the order.

## What I test, most important first

1. **Add to cart** from the product list and the product page
2. **Checkout form:** first name, last name and postal code
3. **Finish button:** the order is completed and confirmed
4. **Product pages:** each product opens its own page
5. **Remove from cart** on the product list, product page and cart page

## What I don't test in this round

Sorting. It's useful, but customers can buy without it.

## Users and devices

- **Users:** `standard_user` for comparison, `problem_user` and `error_user`
- **Devices:** Windows laptop with Edge and Chrome. A phone with Safari or Chrome if there's time.

## How I test

A short smoke test first, including login, then exploratory testing of the 5 areas.

## I'm done when

All 5 areas are tested and every bug found is reported.

After the developers' fixes, I retest them, run the smoke test again and do regression testing if needed.
