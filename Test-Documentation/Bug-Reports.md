# Bug Reports – SauceDemo

## BUG_CART_001 – Simulated practice defect

> **Status of this report:** Simulated practice scenario only. This was not an actual defect observed during the recorded test execution.

| Field | Details |
|---|---|
| Bug ID | BUG_CART_001 |
| Title | Remove button fails to remove a product from the shopping cart |
| Module | Cart |
| Environment | SauceDemo; specific browser and OS versions were not recorded |
| Preconditions | User is logged in and at least one product has been added to the cart |
| Severity | High (provisional, for the simulated scenario) |
| Priority | High (provisional, for the simulated scenario) |
| Status | New – simulated only |

### Steps to reproduce (simulated)
1. Open SauceDemo.
2. Log in.
3. Add a product to the cart.
4. Open the cart.
5. Click **Remove** beside the product.

### Expected result
The selected product should be removed from the shopping cart.

### Simulated actual result
In the simulated scenario, the selected product remains in the cart after clicking Remove.

### Actual execution clarification
During the recorded manual test execution, `TC_CART_003` passed: the selected product was successfully removed from the cart. Therefore, this report is retained only as a Jira workflow and defect-documentation practice exercise. It must not be represented as a real defect found in testing.
