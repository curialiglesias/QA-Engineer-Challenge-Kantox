# QA Engineer Challenge - Test Cases

## Test Plan Overview

**Project Name:** Cashier System  
**Version:** 1.0  
**Author:** Curial Iglesias  
**Date:** 24/04/2025  
**Scope:**
The purpose of this document is to define the manual test cases created to validate the correct functionality of the Cashier System application.

**Assumptions:**

- The list of products is preloaded from a YAML file located in priv/assets/products.yml
- The list of discount rules is preloaded from a YAML file located in priv/assets/rules.yml
- The YAML files are only read when the application is started.
- It is not possible to apply more than one type of discount to the same product simultaneously.
- When discounts are applied, only the final price is reduced; no additional products are automatically added to the cart. (e.g. if you have 2 items in your cart and a "Buy 1 Get 1 Free" discount is applied, you pay for only 1 item. However, if you have only 1 item, an extra item is not automatically added to your cart).

**Notes:**

- All test cases listed in this document should be considered in a "Pending Execution" state, as this document focuses on test design, not execution tracking.

---

## Test Cases - Index

- [TC001 - Purchase of 1 Green Tea (no discount)](#test-case-tc001---purchase-of-1-green-tea-no-discount)
- [TC002 - Purchase of 1 Strawberries (no discount)](#test-case-tc002---purchase-of-1-strawberries-no-discount)
- [TC003 - Purchase of 1 Coffee (no discount)](#test-case-tc003---purchase-of-1-coffee-no-discount)
- [TC004 - Purchase of various Green Tea (no discount)](#test-case-tc004---purchase-of-various-green-tea-no-discount)
- [TC005 - Purchase of multiple products (no discount)](#test-case-tc005---purchase-of-multiple-products-no-discount)
- [TC006 - Prevent adding invalid product quantities](#test-case-tc006---prevent-adding-invalid-product-quantities)
- [TC007 - Remove products from the cart](#test-case-tc007---remove-products-from-the-cart)
- [TC008 - Purchase of Green Tea (FreeRule Discount)](#test-case-tc008---purchase-of-green-tea-freerule-discount)
- [TC009 - Purchase of various Green Tea (FreeRule Discount)](#test-case-tc009---purchase-of-various-green-tea-freerule-discount)
- [TC010 - Purchase of multiple products (FreeRule Discount)](#test-case-tc010---purchase-of-multiple-products-freerule-discount)
- [TC011 - Purchase of Strawberries (ReducedPriceRule Discount)](#test-case-tc011---purchase-of-strawberries-reducedpricerule-discount)
- [TC012 - Purchase of various Strawberries (ReducedPriceRule Discount)](#test-case-tc012---purchase-of-various-strawberries-reducedpricerule-discount)
- [TC013 - Purchase of multiple products (ReducedPriceRule Discount)](#test-case-tc013---purchase-of-multiple-products-reducedpricerule-discount)
- [TC014 - Purchase of Coffee (FractionPriceRule Discount)](#test-case-tc014---purchase-of-coffee-fractionpricerule-discount)
- [TC015 - Purchase of various Coffee (FractionPriceRule Discount)](#test-case-tc015---purchase-of-various-coffee-fractionpricerule-discount)
- [TC016 - Purchase of multiple products (FractionPriceRule Discount)](#test-case-tc016---purchase-of-multiple-products-fractionpricerule-discount)
- [TC017 - Purchase at Discount Threshold](#test-case-tc017---purchase-at-discount-threshold)
- [TC018 - Remove product causing discount invalidation](#test-case-tc018---remove-product-causing-discount-invalidation)
- [TC019 - Failure to Load Products YAML File](#test-case-tc019---failure-to-load-products-yaml-file)
- [TC020 - Failure to Load Discount Rules YAML File](#test-case-tc020---failure-to-load-discount-rules-yaml-file)

---

## Test Cases - Detailed

### Test Case: TC001 - Purchase of 1 Green Tea (no discount)

**ID:**
TC001

**Title:**
Purchase of 1 Green Tea (no discount)

**Summary:**  
Verify that when adding one Green Tea to the cart, the total price is correct without applying any discount.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.

**Test Steps:**

| Step | Description                          |            Data            | Expected Result                                               |
| :--: | :----------------------------------- | :------------------------: | :------------------------------------------------------------ |
|  1   | Access the cashier system.           |             —              | The system loads successfully.                                |
|  2   | Add 1 unit of Green Tea to the cart. | Product: GR1 - Quantity: 1 | The product is shown in the cart.                             |
|  3   | Check the total price.               |             —              | The total price displayed is £3.11, and no discount is shown. |

---

### Test Case: TC002 - Purchase of 1 Strawberries (no discount)

**ID:**
TC002

**Title:**
Purchase of 1 Strawberries (no discount)

**Summary:**  
Verify that when adding one Strawberries to the cart, the total price is correct without applying any discount.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.

**Test Steps:**

| Step | Description                             |            Data            | Expected Result                                               |
| :--: | :-------------------------------------- | :------------------------: | :------------------------------------------------------------ |
|  1   | Access the cashier system.              |             —              | The system loads successfully.                                |
|  2   | Add 1 unit of Strawberries to the cart. | Product: SR1 - Quantity: 1 | The product is shown in the cart.                             |
|  3   | Check the total price.                  |             —              | The total price displayed is £5.00, and no discount is shown. |

---

### Test Case: TC003 - Purchase of 1 Coffee (no discount)

**ID:**
TC003

**Title:**
Purchase of 1 Coffee (no discount)

**Summary:**  
Verify that when adding one Coffee to the cart, the total price is correct without applying any discount.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.

**Test Steps:**

| Step | Description                       |            Data            | Expected Result                                                |
| :--: | :-------------------------------- | :------------------------: | :------------------------------------------------------------- |
|  1   | Access the cashier system.        |             —              | The system loads successfully.                                 |
|  2   | Add 1 unit of Coffee to the cart. | Product: CF1 - Quantity: 1 | The product is shown in the cart.                              |
|  3   | Check the total price.            |             —              | The total price displayed is £11.23, and no discount is shown. |

---

### Test Case: TC004 - Purchase of various Green Tea (no discount)

**ID:**
TC004

**Title:**
Purchase of various Green Tea (no discount)

**Summary:**  
Verify that when adding multiple units of Green Tea to the cart, the total price is calculated correctly without any discount applied.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.

**Test Steps:**

| Step | Description                           |            Data            | Expected Result                                                            |
| :--: | :------------------------------------ | :------------------------: | :------------------------------------------------------------------------- |
|  1   | Access the cashier system.            |             —              | The system loads successfully.                                             |
|  2   | Add 3 units of Green Tea to the cart. | Product: GR1 - Quantity: 3 | The product is shown in the cart with 3 units.                             |
|  3   | Check the total price.                |             —              | The total price displayed is £9.33 (£3.11 \* 3), and no discount is shown. |

---

### Test Case: TC005 - Purchase of multiple products (no discount)

**ID:**
TC005

**Title:**
Purchase of multiple products (no discount)

**Summary:**  
Verify that when adding multiple different products to the cart, the total price is calculated correctly without any discount applied.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.

**Test Steps:**

| Step | Description                             |            Data            | Expected Result                                                                         |
| :--: | :-------------------------------------- | :------------------------: | :-------------------------------------------------------------------------------------- |
|  1   | Access the cashier system.              |             —              | The system loads successfully.                                                          |
|  2   | Add 1 unit of Green Tea to the cart.    | Product: GR1 - Quantity: 1 | The product is shown in the cart.                                                       |
|  3   | Add 1 unit of Strawberries to the cart. | Product: SR1 - Quantity: 1 | The product is shown in the cart.                                                       |
|  4   | Add 1 unit of Coffee to the cart.       | Product: CF1 - Quantity: 1 | The product is shown in the cart.                                                       |
|  5   | Check the total price.                  |             —              | The total price displayed is £19.31 (£3.11 + £5.00 + £11.23), and no discount is shown. |

---

### Test Case: TC006 - Prevent adding invalid product quantities

**ID:**
TC006

**Title:**
Prevent adding invalid product quantities

**Summary:**  
Verify that the cashier system does not allow adding invalid quantities (non-integer numbers, zero, negative numbers, or non-numeric values) when attempting to add products to the cart.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.

**Test Steps:**

| Step | Description                                                        |              Data              | Expected Result                                                                                                |
| :--: | :----------------------------------------------------------------- | :----------------------------: | :------------------------------------------------------------------------------------------------------------- |
|  1   | Access the cashier system.                                         |               —                | The system loads successfully.                                                                                 |
|  2   | Attempt to add 0.5 units of Green Tea to the cart.                 |  Product: GR1 - Quantity: 0.5  | The system rejects the input and shows an error message: "Invalid input. Quantity must be a whole number.".    |
|  3   | Attempt to add -1 units of Strawberries to the cart.               |  Product: SR1 - Quantity: -1   | The system rejects the input and shows an error message: "Invalid input. Quantity cannot be negative.".        |
|  4   | Attempt to add a non-numeric value ("abc") as quantity for Coffee. | Product: CF1 - Quantity: "abc" | The system rejects the input and shows an error message: "Invalid input. Quantity must be a number.".          |
|  5   | Attempt to add 0 units of Green Tea to the cart.                   |   Product: GR1 - Quantity: 0   | The system rejects the input and shows an error message: "Invalid input. Quantity must be greater than zero.". |

---

### Test Case: TC007 - Remove products from the cart (no discount)

**ID:**
TC007

**Title:**
Remove products from the cart

**Summary:**  
Verify that when a product is removed from the cart, the total price is updated correctly based on the remaining products.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.

**Test Steps:**

| Step | Description                               |            Data            | Expected Result                                                         |
| :--: | :---------------------------------------- | :------------------------: | :---------------------------------------------------------------------- |
|  1   | Access the cashier system.                |             —              | The system loads successfully.                                          |
|  2   | Add 2 units of Green Tea to the cart.     | Product: GR1 - Quantity: 2 | The cart shows 2 units of Green Tea with a total of £6.22 (£3.11 \* 2). |
|  3   | Remove 1 unit of Green Tea from the cart. | Product: GR1 - Quantity: 1 | The cart shows 1 unit of Green Tea with a total of £3.11.               |
|  4   | Remove 1 unit of Green Tea from the cart. | Product: GR1 - Quantity: 1 | The cart is empty with a total price of £0.00.                          |

---

### Test Case: TC008 - Purchase of Green Tea (FreeRule Discount)

**ID:**
TC008

**Title:**
Purchase of Green Tea (FreeRule Discount)

**Summary:**  
Verify that when adding 2 units of Green Tea to the cart, the system correctly applies the FreeRule discount ("Buy 1, get 1 free"), resulting in paying for only 1 items while receiving 2.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The FreeRule "Buy 1, get 1 free" must be configured for Green Tea (GR1).

**Test Steps:**

| Step | Description                           |            Data            | Expected Result                                                                                                   |
| :--: | :------------------------------------ | :------------------------: | :---------------------------------------------------------------------------------------------------------------- |
|  1   | Access the cashier system.            |             —              | The system loads successfully.                                                                                    |
|  2   | Add 2 units of Green Tea to the cart. | Product: GR1 - Quantity: 2 | The cart shows 2 units of Green Tea.                                                                              |
|  3   | Check the total price.                |             —              | The total price displayed is £6.22 (£3.11 \* 2), and no discount is shown.                                        |
|  4   | Apply the FreeRule discount.          |             —              | The total price displayed is now £3.11, and the FreeRule discount for the "Buy 1 Green Tea, get 1 free" is shown. |

---

### Test Case: TC009 - Purchase of various Green Tea (FreeRule Discount)

**ID:**
TC009

**Title:**
Purchase of various Green Tea (FreeRule Discount)

**Summary:**  
Verify that when adding 6 units of Green Tea to the cart, the system correctly applies three instances of the FreeRule discount ("Buy 1, get 1 free"), resulting in paying for only 3 items while receiving 6.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The FreeRule "Buy 1, get 1 free" must be configured for Green Tea (GR1)

**Test Steps:**

| Step | Description                           | Data                       | Expected Result                                                                                                                       |
| ---- | ------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Access the cashier system.            | —                          | System loads successfully.                                                                                                            |
| 2    | Add 6 units of Green Tea to the cart. | Product: GR1 - Quantity: 6 | The cart shows 6 units of Green Tea.                                                                                                  |
| 3    | Check the total price.                | —                          | The total price displayed is £18.66 (£3.11 \* 6), and no discount is shown.                                                           |
| 4    | Apply the FreeRule discount.          | —                          | The total price displayed is now £9.33, and the FreeRule discount for the "Buy 1 Green Tea, get 1 free" is shown and applied 3 times. |

---

### Test Case: TC010 - Purchase of multiple products (FreeRule Discount)

**ID:**  
TC010

**Title:**  
Purchase of multiple products (FreeRule Discount)

**Summary:**  
Verify that when adding multiple different products to the cart, the system correctly applies the FreeRule discount to eligible products and ensures the correct total price is displayed.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The FreeRule "Buy 1, get 1 free" must be configured for Green Tea (GR1) and Strawberries (SR1).
- The FreeRule "Buy 2, get 1 free" must be configured for Coffee (CF1).

**Test Steps:**

| Step | Description                                   | Data                       | Expected Result                                                                                                              |
| ---- | --------------------------------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 1    | Access the cashier system.                    | —                          | System loads successfully.                                                                                                   |
| 2    | Add 4 units of Green Tea to the cart.         | Product: GR1 - Quantity: 4 | The cart shows 4 units of Green Tea.                                                                                         |
| 3    | Add 3 units of Strawberries to the cart.      | Product: SR1 - Quantity: 3 | The cart shows 3 units of Strawberries.                                                                                      |
| 4    | Add 6 units of Coffee to the cart.            | Product: CF1 - Quantity: 6 | The cart shows 6 units of Coffee.                                                                                            |
| 5    | Check the total price.                        | —                          | The total price displayed is £94.82 (£3.11 \* 4 + £5.00 \* 3 + £11.23 \* 6), and no discount is shown.                       |
| 6    | Apply the FreeRule discount for Green Tea.    | —                          | The system applies the FreeRule discount (Buy 1, get 1 free) twice to Green Tea, reducing the price for 4 units to £6.22.    |
| 7    | Apply the FreeRule discount for Strawberries. | —                          | The system applies the FreeRule discount (Buy 1, get 1 free) once to Strawberries, reducing the price for 3 units to £10.00. |
| 8    | Apply the FreeRule discount for Coffee.       | —                          | The system applies the FreeRule discount (Buy 2, get 1 free) twice to Coffee, reducing the price for 6 units to £44.92.      |
| 9    | Check the total price.                        | —                          | The total price displayed is £61.14 (£6.22 + £10.00 + £44.92), and the FreeRule Discount for each product is shown.          |

---

### Test Case: TC011 - Purchase of Strawberries (ReducedPriceRule Discount)

**ID:**
TC011

**Title:**
Purchase of Strawberries (ReducedPriceRule Discount)

**Summary:**  
Verify that when adding 5 units of Strawberries to the cart, the system correctly applies the ReducedPriceRule discount ("Buy > 4 products, pay £3.00 per product").

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The ReducedPriceRule "Buy > 4 products, pay £3.00 per product" must be configured for Strawberries (SR1)

**Test Steps:**

| Step | Description                              |            Data            | Expected Result                                                                                                                                         |
| :--: | :--------------------------------------- | :------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
|  1   | Access the cashier system.               |             —              | The system loads successfully.                                                                                                                          |
|  2   | Add 5 units of Strawberries to the cart. | Product: SR1 - Quantity: 5 | The cart shows 5 units of Strawberries.                                                                                                                 |
|  3   | Check the total price.                   |             —              | The total price displayed is £25.00 (£5.00 \* 5), and no discount is shown.                                                                             |
|  4   | Apply the ReducedPriceRule discount.     |             —              | The total price displayed is now £15.00 (£3.00 \* 5), and the ReducedPriceRule discount for the "Buy > 4 Strawberries, pay £3.00 per product" is shown. |

---

### Test Case: TC012 - Purchase of various Strawberries (ReducedPriceRule Discount)

**ID:**
TC012

**Title:**
Purchase of various Strawberries (ReducedPriceRule Discount)

**Summary:**  
Verify that when adding 20 units of Strawberries to the cart, the system correctly applies the ReducedPriceRule discount ("Buy > 4 products, pay £3.00 per product").

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The ReducedPriceRule "Buy > 4 products, pay £3.00 per product" must be configured for Strawberries (SR1)

**Test Steps:**

| Step | Description                               |            Data             | Expected Result                                                                                                                                         |
| :--: | :---------------------------------------- | :-------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
|  1   | Access the cashier system.                |              —              | The system loads successfully.                                                                                                                          |
|  2   | Add 20 units of Strawberries to the cart. | Product: SR1 - Quantity: 20 | The cart shows 20 units of Strawberries.                                                                                                                |
|  3   | Check the total price.                    |              —              | The total price displayed is £100.00 (£5.00 \* 20), and no discount is shown.                                                                           |
|  4   | Apply the ReducedPriceRule discount.      |              —              | The total price displayed is now £60.00 (£3.00 \* 5), and the ReducedPriceRule discount for the "Buy > 4 Strawberries, pay £3.00 per product" is shown. |

---

### Test Case: TC013 - Purchase of multiple products (ReducedPriceRule Discount)

**ID:**
TC013

**Title:**
Purchase of multiple products (ReducedPriceRule Discount)

**Summary:**  
Verify that when adding multiple different products to the cart, the system correctly applies the ReducedPriceRule Discount to eligible products and ensures the correct total price is displayed.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The ReducedPriceRule "Buy > 3 products, pay £2.00 per product" must be configured for Green Tea (GR1)
- The ReducedPriceRule "Buy > 4 products, pay £3.00 per product" must be configured for Strawberries (SR1)
- The ReducedPriceRule "Buy > 5 products, pay £8.00 per product" must be configured for Coffee (CF1)

**Test Steps:**

| Step | Description                                           | Data                       | Expected Result                                                                                                                                       |
| ---- | ----------------------------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Access the cashier system.                            | —                          | System loads successfully.                                                                                                                            |
| 2    | Add 4 units of Green Tea to the cart.                 | Product: GR1 - Quantity: 4 | The cart shows 4 units of Green Tea.                                                                                                                  |
| 3    | Add 6 units of Strawberries to the cart.              | Product: SR1 - Quantity: 6 | The cart shows 6 units of Strawberries.                                                                                                               |
| 4    | Add 7 units of Coffee to the cart.                    | Product: CF1 - Quantity: 7 | The cart shows 7 units of Coffee.                                                                                                                     |
| 5    | Check the total price.                                | —                          | The total price displayed is £121.05 (£3.11 \* 4 + £5.00 \* 6 + £11.23 \* 7), and no discount is shown.                                               |
| 6    | Apply the ReducedPriceRule Discount for Green Tea.    | —                          | The system applies the ReducedPriceRule Discount (Buy > 3 products, pay £2.00 per product) to Green Tea, reducing the price for 4 units to £8.00.     |
| 7    | Apply the ReducedPriceRule Discount for Strawberries. | —                          | The system applies the ReducedPriceRule Discount (Buy > 4 products, pay £3.00 per product) to Strawberries, reducing the price for 6 units to £18.00. |
| 8    | Apply the ReducedPriceRule Discount for Coffee.       | —                          | The system applies the ReducedPriceRule Discount (Buy > 5 products, pay £8.00 per product) to Coffee, reducing the price for 7 units to £56.00.       |
| 9    | Check the total price.                                | —                          | The total price displayed is £82.00 (£8.00 + £18.00 + £56.00), and the ReducedPriceRule discount is shown for each product.                           |

---

### Test Case: TC014 - Purchase of Coffee (FractionPriceRule Discount)

**ID:**
TC014

**Title:**
Purchase of Coffee (FractionPriceRule Discount)

**Summary:**  
Verify that when adding 5 units of Coffee to the cart, the system correctly applies the FractionPriceRule discount ("Buy > 4 products, pay 80% of original price").

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The FractionPriceRule "Buy > 4 products, pay 80% of original price" must be configured for Coffee (CF1).

**Test Steps:**

| Step | Description                           |            Data            | Expected Result                                                                                                                                          |
| :--: | :------------------------------------ | :------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  1   | Access the cashier system.            |             —              | The system loads successfully.                                                                                                                           |
|  2   | Add 5 units of Coffee to the cart.    | Product: CF1 - Quantity: 5 | The cart shows 5 units of Coffee.                                                                                                                        |
|  3   | Check the total price.                |             —              | The total price displayed is £56.15 (£11.23 \* 5), and no discount is shown.                                                                             |
|  4   | Apply the FractionPriceRule discount. |             —              | The total price displayed is now £44.92 (56.15 \* 80%), and the FractionPriceRule discount for the "Buy > 4 Coffee, pay 80% of original price" is shown. |

---

### Test Case: TC015 - Purchase of various Coffee (FractionPriceRule Discount)

**ID:**
TC015

**Title:**
Purchase of various Coffee (FractionPriceRule Discount)

**Summary:**  
Verify that when adding 20 units of Coffee to the cart, the system correctly applies the FractionPriceRule discount ("Buy > 4 products, pay 80% of original price").

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The FractionPriceRule "Buy > 4 products, pay 80% of original price" must be configured for Coffee (SR1)

**Test Steps:**

| Step | Description                           |            Data             | Expected Result                                                                                                                                            |
| :--: | :------------------------------------ | :-------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  1   | Access the cashier system.            |              —              | The system loads successfully.                                                                                                                             |
|  2   | Add 20 units of Coffee to the cart.   | Product: CF1 - Quantity: 20 | The cart shows 20 units of Coffee.                                                                                                                         |
|  3   | Check the total price.                |              —              | The total price displayed is £224.60 (£11.23 \* 20), and no discount is shown.                                                                             |
|  4   | Apply the FractionPriceRule discount. |              —              | The total price displayed is now £179.68 (224.60 \* 80%), and the FractionPriceRule discount for the "Buy > 4 Coffee, pay 80% of original price" is shown. |

---

### Test Case: TC016 - Purchase of multiple products (FractionPriceRule Discount)

**ID:**
TC016

**Title:**
Purchase of multiple products (FractionPriceRule Discount)

**Summary:**  
Verify that when adding multiple different products to the cart, the system correctly applies the FractionPriceRule Discount to eligible products and ensures the correct total price is displayed.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The FractionPriceRule "Buy > 10 products, pay 50% of original price" must be configured for Green Tea (GR1)
- The FractionPriceRule "Buy > 6 products, pay 60% of original price" must be configured for Strawberries (SR1)
- The FractionPriceRule "Buy > 4 products, pay 80% of original price" must be configured for Coffee (CF1)

**Test Steps:**

| Step | Description                                            | Data                        | Expected Result                                                                                                                                            |
| ---- | ------------------------------------------------------ | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Access the cashier system.                             | —                           | System loads successfully.                                                                                                                                 |
| 2    | Add 15 units of Green Tea to the cart.                 | Product: GR1 - Quantity: 15 | The cart shows 15 units of Green Tea.                                                                                                                      |
| 3    | Add 8 units of Strawberries to the cart.               | Product: SR1 - Quantity: 8  | The cart shows 8 units of Strawberries.                                                                                                                    |
| 4    | Add 6 units of Coffee to the cart.                     | Product: CF1 - Quantity: 6  | The cart shows 6 units of Coffee.                                                                                                                          |
| 5    | Check the total price.                                 | —                           | The total price displayed is £154.03 (£3.11 \* 15 + £5.00 \* 8 + £11.23 \* 6), and no discount is shown.                                                   |
| 6    | Apply the FractionPriceRule Discount for Green Tea.    | —                           | The system applies the FractionPriceRule Discount (Buy > 10 products, pay 50% of original price) to Green Tea, reducing the price for 15 units to £23.33.  |
| 7    | Apply the FractionPriceRule Discount for Strawberries. | —                           | The system applies the FractionPriceRule Discount (Buy > 6 products, pay 60% of original price) to Strawberries, reducing the price for 8 units to £24.00. |
| 8    | Apply the FractionPriceRule Discount for Coffee.       | —                           | The system applies the FractionPriceRule Discount (Buy > 4 products, pay 80% of original price) to Coffee, reducing the price for 6 units to £53.90.       |
| 9    | Check the total price.                                 | —                           | The total price displayed is £101,23 (£23.33 + £24.00 + £53.90), and the FractionPriceRule discount is shown for each product.                             |

---

### Test Case: TC017 - Purchase at Discount Threshold

**ID:**
TC017

**Title:**
Purchase at Discount Threshold

**Summary:**  
Verify that when adding a quantity of products just at or below the threshold required for a discount, the system does not apply any discount, and the full original price is charged.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The FreeRule "Buy 1, get 1 free" must be configured for Green Tea (GR1).
- The ReducedPriceRule "Buy > 4 products, pay £3.00 per product" must be configured for Strawberries (SR1).
- The FractionPriceRule "Buy > 4 products, pay 80% of original price" must be configured for Coffee (CF1).

**Test Steps:**

| Step | Description                                           | Data                       | Expected Result                                                                                 |
| :--: | ----------------------------------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------- |
|  1   | Access the cashier system.                            | —                          | System loads successfully.                                                                      |
|  2   | Add 1 unit of Green Tea to the cart.                  | Product: GR1 - Quantity: 1 | The cart shows 1 unit of Green Tea.                                                             |
|  3   | Add 4 units of Strawberries to the cart.              | Product: SR1 - Quantity: 4 | The cart shows 4 units of Strawberries.                                                         |
|  4   | Add 4 units of Coffee to the cart.                    | Product: CF1 - Quantity: 4 | The cart shows 4 units of Coffee.                                                               |
|  5   | Check the total price.                                | —                          | The total price displayed is £68.03 (£3.11 + £5.00 × 4 + £11.23 × 4), and no discount is shown. |
|  6   | Verify that no FreeRule discount is applied.          | —                          | No FreeRule discount ("Buy 1, get 1 free") is applied for 1 Green Tea.                          |
|  7   | Verify that no ReducedPriceRule discount is applied.  | —                          | No ReducedPriceRule discount ("Buy > 4 Strawberries") is applied for 4 Strawberries.            |
|  8   | Verify that no FractionPriceRule discount is applied. | —                          | No FractionPriceRule discount ("Buy > 4 Coffee") is applied for 4 Coffee.                       |

---

### Test Case: TC018 - Remove product causing discount invalidation

**ID:**
TC018

**Title:**
Remove product causing discount invalidation

**Summary:**  
Verify that if a product quantity drops below the discount threshold after removing a unit from the cart, the discount is removed and the price reverts to the standard.

**Preconditions:**

- The cashier system must be running.
- The product catalog must be properly loaded.
- The discount rules must be properly loaded.
- The ReducedPriceRule "Buy > 4 products, pay £3.00 per product" must be configured for Strawberries (SR1).

**Test Steps:**

| Step | Description                                  | Data                       | Expected Result                                                                                                                                         |
| :--: | -------------------------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
|  1   | Access the cashier system.                   | —                          | System loads successfully.                                                                                                                              |
|  2   | Add 5 units of Strawberries to the cart.     | Product: SR1 - Quantity: 5 | The cart shows 5 units of Strawberries.                                                                                                                 |
|  3   | Check the total price.                       | —                          | The total price displayed is £25.00 (£5.00 \* 5), and no discount is shown.                                                                             |
|  4   | Apply the ReducedPriceRule discount.         | —                          | The total price displayed is now £15.00 (£3.00 \* 5), and the ReducedPriceRule discount for the "Buy > 4 Strawberries, pay £3.00 per product" is shown. |
|  4   | Remove 1 unit of Strawberries from the cart. | Product: SR1 - Quantity: 4 | Quantity of Strawberries in cart becomes 4 units.                                                                                                       |
|  5   | Check if the discount is recalculated.       | —                          | Discount is removed. Strawberries revert to their standard price (£5.00 each).                                                                          |
|  6   | Check the total price.                       | —                          | The total price displayed is £20.00 (£5.00 \* 4), and no discount is shown.                                                                             |

---

### Test Case: TC019 - Failure to Load Products YAML File

**ID:**
TC019

**Title:**
Failure to Load Products YAML File

**Summary:**  
Verify that if the priv/assets/products.yml file cannot be loaded, the system handles the error gracefully without crashing, and provides appropriate feedback.

**Preconditions:**

- The cashier system must be running.
- The priv/assets/products.yml file is missing, corrupted, or has restricted access.
- The discount rules must be properly loaded.

**Test Steps:**

| Step | Description                                                                                        | Data | Expected Result                                                                            |
| :--: | -------------------------------------------------------------------------------------------------- | ---- | ------------------------------------------------------------------------------------------ |
|  1   | Prepare the environment by deleting, corrupting, or restricting access to priv/assets/products.yml | —    | The file is not accessible by the application.                                             |
|  2   | Start the cashier system.                                                                          | —    | The system attempts to load the products and encounters an error.                          |
|  3   | Try adding a product to the cart.                                                                  | —    | The system shows an error message: Unable to load product catalog. Please contact support. |

---

### Test Case: TC020 - Failure to Load Discount Rules YAML File

**ID:**
TC020

**Title:**
Failure to Load Discount Rules YAML File

**Summary:**  
Verify that if the priv/assets/rules.yml file cannot be loaded, the system handles the error gracefully without crashing, and provides appropriate feedback.

**Preconditions:**

- The cashier system must be running.
- The priv/assets/rules.yml file is missing, corrupted, or has restricted access.

**Test Steps:**

| Step | Description                                                                                     | Data | Expected Result                                                                           |
| :--: | :---------------------------------------------------------------------------------------------- | ---- | :---------------------------------------------------------------------------------------- |
|  1   | Prepare the environment by deleting, corrupting, or restricting access to priv/assets/rules.yml | —    | The file is not accessible by the application.                                            |
|  2   | Start the cashier system.                                                                       | —    | The system attempts to load the discount rules and encounters an error.                   |
|  3   | Add a product that would normally trigger a discount (e.g. 2× Green Tea).                       | —    | The system shows an error message: Unable to load discount rules. Please contact support. |

---
