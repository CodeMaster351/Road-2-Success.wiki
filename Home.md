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
