
# SauceDemo Project Screenshots

This section showcases screenshots from my **SauceDemo Manual Testing & Jira Project**. It highlights the application modules tested, test scenarios executed, and Jira activities performed during the project.

## 1. SauceDemo Application Testing

### 1.1 Login Module – Validation Testing

Tested the login functionality using invalid credentials and empty input fields to verify that the application displays appropriate validation messages.

![Login Validation](01-Login-Validation.png)

### 1.2 Products Module – Product Listing and Sorting

Verified that product listings, names, prices, descriptions, and images were displayed correctly. Also tested the available sorting options:

- Name: A to Z
- Name: Z to A
- Price: Low to High
- Price: High to Low

![Products Page](02-Products-Page.png)

### 1.3 Cart Module – Add to Cart and Cart Details

Verified that selected products could be added to the shopping cart and that the cart displayed the correct product information and quantity.

![Cart Functionality](03-Cart-Functionality.png)

### 1.4 Checkout Module – Form Validation

Tested checkout form validation by submitting the form with empty fields and verifying the required-field error messages for First Name, Last Name, and Postal Code.

![Checkout Validation](04-Checkout-Validation.png)

### 1.5 Checkout Module – Order Overview

Verified the checkout overview and validated the order price calculation, including item total, tax, and final amount.

**Verified Calculation:**
- Item Total: $29.99
- Tax: $2.40
- Total: $32.39

![Checkout Overview](05-Checkout-Overview.png)

### 1.6 Checkout Module – Order Confirmation

Completed the checkout process and verified that the application displayed the successful order confirmation message.

![Order Confirmation](06-Order-Confirmation.png)

---

## 2. Jira Project Management

### 2.1 Jira Dashboard

Created a dedicated **SauceDemo QA Dashboard** to monitor project activities and visualise work items based on status, priority, and work type using Jira dashboard widgets.

![Jira Dashboard](07-Jira-Dashboard.png)

### 2.2 Jira Work Items and Testing Activities

Used Jira to manage testing activities by creating and tracking tasks, subtasks, and bug reports. Also documented testing progress through issue descriptions, comments, and attachments.

![Jira Work Items](08-Jira-Work-Items.png)

### 2.3 JQL – Filter Results

Practised Jira Query Language (JQL) to search and filter work items based on different conditions. Created and saved filters for bug tracking, completed work, high-priority issues, recently created bugs, and unassigned work items.

![JQL Filters](09-JQL-Filter.png)
![JQL Filter Results](10-JQL-Filter-Results.png)
-
---

## 3. Project Notes

- A total of **23 manual test cases** were recorded across the Login, Products, Cart, and Checkout modules. All 23 recorded test cases passed.
- Test scenarios, test cases, execution results, and bug reports are documented in the Excel testing workbook available in the `Test-Cases` folder.
- Jira was used for issue tracking, test activity management, dashboard creation, and JQL practice.
- **Defect clarification:** `SAUCEQA-1` was created as a simulated defect for Jira workflow practice. It was not an actual defect found during testing. The Remove from Cart functionality passed during actual execution (`TC_CART_003`).

---

## 4. Screenshot Notes

- All screenshots are captured from the SauceDemo application and my Jira testing project.
- Screenshots should be clear and readable, with unrelated browser tabs or desktop content cropped where practical.
- No passwords, authentication details, or unnecessary personal information should be visible.
- Jira screenshots should be consistent with the project documentation in this repository.
- If the simulated defect `SAUCEQA-1` appears in a screenshot, the clarification explaining that it was created for practice should also be visible.

---

## 5. Folder Structure

```text
Screenshots/
├── README.md
├── 01-Login-Validation.png
├── 02-Products-Page.png
├── 03-Cart-Functionality.png
├── 04-Checkout-Validation.png
├── 05-Checkout-Overview.png
├── 06-Order-Confirmation.png
├── 07-Jira-Dashboard.png
├── 08-Jira-Work-Items.png
└── 09-JQL-Filter-Results.png
```

---

## 6. Tools Used

- Manual Testing
- SauceDemo
- Jira
- Jira Query Language (JQL)
- Microsoft Excel
- GitHub
