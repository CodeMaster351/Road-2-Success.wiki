## Test Log

| # | Test Description | Test Type | Input / Action | Expected Outcome | Actual Outcome | Result | Notes / Fix Applied |
|---|-----------------|-----------|----------------|------------------|----------------|--------|--------------------|
| T01 | Register with valid details | Normal / Valid | First: John, Last: Doe, Email: john@test.com, Password: Pass1234 | Account created. Success message shown. User stored in DB. | Account created message displayed. Record visible in DB. | PASS | |
| T09 | Login with unregistered email | Erroneous | Email: nobody@test.com, Password: anything | Error: Incorrect email or password | Error message shown as expected. | PASS | Generic message avoids exposing valid emails |
| T14 | Add item to basket | Normal | Click Add to basket on a product | Session cart updated. Basket counter appears in navbar. | Item added to session cart. Counter displays (1 items). | PASS | |
| T18 | View checkout with empty cart | Absent / Boundary | Navigate to checkout.php with no items in cart | Your basket is empty message shown | Message displayed. No table rendered. | PASS | |
| T26 | Customer with no orders | Absent | Log in as new user with no orders | Message: You have not placed any orders yet. Browse products | Message displayed with link to products.php. | PASS | |
| T31 | Admin sees stock management table | Normal | Load admin dashboard | Table lists all products with stock levels and colour badges | Table rendered. Green, amber, red badges correct. | PASS | |
| T35 | SQL injection on login | Security | Email: ' OR '1'='1 | Should not log in. Prepared statement blocks attack. | Login failed. Prepared statement prevented injection. | PASS | Prepared statements in login.php |


Black Box test
| Test ID | Feature      | Input                    | Expected Output         | Result |
| ------- | ------------ | ------------------------ | ----------------------- | ------ |
| T01     | Registration | Valid user details       | Account created         | PASS   |
| T02     | Registration | Duplicate email          | Error message           | PASS   |
| T07     | Login        | Correct credentials      | Redirect to dashboard   | PASS   |
| T08     | Login        | Wrong password           | Error shown             | PASS   |
| T12     | Products     | Load page with stock     | Products displayed      | PASS   |
| T13     | Products     | Stock = 0                | Out of stock shown      | PASS   |
| T17     | Checkout     | Items in cart            | Order table displayed   | PASS   |
| T18     | Checkout     | Empty cart               | Basket is empty message | PASS   |
| T20     | Checkout     | Delivery without address | Error message           | PASS   |
| T25     | Dashboard    | Logged-in user           | Order history shown     | PASS   |
| T30     | Admin        | Admin login              | Stats displayed         | PASS   |

White box test
| Test ID | Area      | Code Logic Tested                 | Expected Behaviour         | Result |
| ------- | --------- | --------------------------------- | -------------------------- | ------ |
| WB01    | Login     | header() redirect after PHP logic | No output before redirect  | PASS   |
| WB02    | Login     | Prepared statements               | Prevent SQL injection      | PASS   |
| WB03    | Register  | Prepared statements               | No malicious SQL execution | PASS   |
| WB04    | Products  | stock <= 0 condition              | Hide button, show label    | PASS   |
| WB05    | Checkout  | Session cart loop                 | Dynamic totals calculated  | PASS   |
| WB06    | Dashboard | session_start() present           | Session persists           | PASS   |
| WB07    | Checkout  | JS toggle for delivery            | Address box show/hide      | PASS   |
| WB08    | Output    | htmlspecialchars()                | Prevent XSS execution      | PASS   |
| WB09    | Admin     | Correct DB column (stock)         | Accurate stats shown       | PASS   |
