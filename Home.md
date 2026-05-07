GREENFIELD LOCAL HUB  
Task 3B — Evaluation of Feedback  
T Level Digital Production, Design and Development


1. Assets & Content

1.1 Assets & Content Used

The Greenfield Local Hub prototype was built entirely using original code and open technologies. The following table summarises all assets and content used in the project, their source, and the justification for their use.

| Asset / Content | Source | Justification | Legal / Ethical Status |
|---|---|---|---|
| PHP codebase (all pages) | Written entirely by the developer | Original code avoids any copyright issues and ensures full understanding of the implementation | No legal issues. All code is original work. |
| MySQL database (glh) | Created by the developer using phpMyAdmin | Custom schema designed to meet the specific needs of a local produce e-commerce platform | No third-party data. Stores user data — GDPR considerations apply. |
| CSS styling (style.css) | Written entirely by the developer | Custom stylesheet ensures the visual design matches the Greenfield brand identity without relying on external frameworks | No licensing issues. Original work. |
| Google Arial font (web-safe) | System font — no import required | Arial is universally available across browsers and operating systems, ensuring consistent rendering without an external font dependency | No licensing required. System font. |
| Green colour palette (#2E7D32) | Developer design decision | Green is the established colour of nature, freshness and local produce — directly appropriate for the Greenfield brand | Original design decision. No third-party assets used. |
| Product data (names, prices, stock) | Sample data entered by the developer | Placeholder data (Apples, Honey, Eggs, Sourdough) was created to simulate a realistic product catalogue for testing purposes | Fictional sample data. No real business information used. |

1.2 Assets & Content Not Used — Rejection Considerations

Several assets were considered but deliberately avoided:

| Rejected Asset | Why Considered | Why Rejected |
|---|---|---|
| Bootstrap CSS framework | Would have sped up responsive layout development | Adds an external dependency; the custom CSS was sufficient and demonstrates understanding of CSS fundamentals |
| Stock product images (e.g. Unsplash) | Would make the products page visually richer | Licensing requirements vary; adding images from external sources introduces copyright risk unless properly verified as royalty-free. Avoided for the prototype stage. |
| JavaScript frameworks (e.g. jQuery) | Could have simplified DOM manipulation | The only JavaScript used (delivery address toggle) is a single line — a full library import would have been excessive and added unnecessary load |

1.3 Validity and Reliability of Information Sources

Because all code and content was created by the developer rather than sourced from third parties, there are no external information sources whose accuracy needs to be verified in the same way as, for example, a weather API or a third-party dataset.

However, the following sources were used for learning and reference during development, and their reliability has been considered:

| Reference Source | Used For | Reliability Assessment |
|---|---|---|
| PHP.net official documentation | Prepared statements, password_hash(), session functions | Highly reliable — the official PHP documentation is maintained by the PHP core team and is the authoritative source for all PHP functions |
| MySQL official documentation | Database schema design, SQL query syntax | Highly reliable — official documentation from Oracle/MySQL. Used to verify correct data types and foreign key syntax. |
| OWASP (Open Web Application Security Project) | SQL injection prevention, XSS mitigation, session security | Highly reliable — OWASP is the globally recognised authority on web application security. All security practices in the project (prepared statements, htmlspecialchars, session_start) align with OWASP Top 10 guidelines |

1.4 Legal Considerations

The following legal frameworks are relevant to the Greenfield Local Hub prototype:

UK GDPR and Data Protection Act 2018

The prototype collects personal data including first name, last name, email address, hashed passwords, and delivery addresses. Under UK GDPR, this data must be collected lawfully, stored securely, and only retained for as long as necessary. In the current prototype:

| GDPR Consideration | Current Status | Required Action |
|---|---|---|
| Passwords are hashed (not stored in plain text) | MET — password_hash(PASSWORD_DEFAULT) used | No action required |
| Personal data stored in MySQL database | Present — first_name, last_name, email, address stored | A privacy policy page and data retention statement should be added before live deployment |
| No privacy policy currently shown to users | NOT MET — footer links to privacy policy but page does not exist | Create a basic privacy policy page explaining what data is collected and why |
| No consent mechanism on registration form | NOT MET — users are not informed how their data will be used | Add a consent checkbox to register.php before live deployment |

Copyright, Designs and Patents Act 1988

Since all code was written by the developer and no third-party images, fonts requiring licensing, or frameworks were used, there are no copyright infringement risks. The custom CSS, PHP logic, and HTML structure are all original works.

Equality Act 2010 — Accessibility

The Equality Act 2010 encourages organisations to make digital services accessible to users with disabilities. Currently, the Greenfield Local Hub prototype does not fully meet WCAG (Web Content Accessibility Guidelines) 2.1 standards:

No alt text attributes have been added to images. There are no ARIA labels on navigation or form elements. The colour contrast between blue boxes (#2D5FFF) and white text should be verified against WCAG AA standards (minimum 4.5:1 ratio). Keyboard navigation has not been tested. These are not legal violations for a prototype, but would need to be addressed before commercial deployment to avoid potential discrimination claims under the Equality Act.

1.5 Ethical Considerations

Beyond legal compliance, several ethical considerations apply to the Greenfield Local Hub:

User Data and Privacy

The prototype stores personal information (names, email addresses, delivery addresses) in a MySQL database. Ethically, users should be informed about this before registering. A clear, plain-English privacy notice should be visible at the point of data collection. In the current prototype, the footer includes a placeholder link to a privacy policy page, but that page does not exist. This is an ethical gap that would need to be resolved before the site were made live.

Honest and Transparent Product Information

The products page displays product names and prices pulled from the database. In a real deployment, it would be ethically important to ensure that product descriptions are accurate, that prices are clearly displayed including any delivery costs, and that the origin of 'locally sourced' products is genuinely verifiable. The current prototype uses placeholder sample data, which is appropriate for a prototype but would need real, verified content before going live.

Inclusivity and Fair Access

The feedback gathered in Task 3A consistently identified accessibility as an area for improvement. Multiple non-technical and technical respondents specifically requested 'accessibility features.' Ethically, a website selling food products should be accessible to users with visual impairments, motor difficulties, or cognitive differences. The absence of screen reader support, alt text, and keyboard navigation means the current prototype does not meet an inclusive design standard, which could exclude a portion of the potential user base.


2. Evaluation of Project Outcomes

2.1 Key Performance Indicators (KPIs)

The following KPIs were identified at the start of the project to measure whether the Greenfield Local Hub prototype met its objectives. Each is evaluated below using evidence gathered from the Task 3A feedback.

| KPI | Definition | Target |
|---|---|---|
| Usability | The website is intuitive and easy to use for a general user with no technical background | Average rating ≥ 8/10 from non-technical users |
| Functionality | All core user journeys (browse, add to basket, checkout, login, dashboard) work without errors | 100% of key features functional |
| Security | The application protects user data and prevents common attacks | Prepared statements, hashed passwords, session management all implemented |
| Design & Visual Appeal | The design is professional, appropriate for a local produce website, and consistent across pages | 100% of non-technical users find the design welcoming |
| Accessibility | The site is usable by users with a range of abilities | Key WCAG 2.1 guidelines met: alt text, contrast, keyboard navigation |

2.2 KPI Evaluation

KPI 1: Usability

MET — Usability KPI — MET

The Usability KPI has been fully met. Across the six non-technical respondents, average ratings were consistently high across all core user journeys: finding products averaged 9.17/10, adding to basket averaged 9.50/10, and the checkout process averaged 8.67/10. The overall website rating averaged 9.50/10, the highest score across any question in either questionnaire.

This is supported directly by feedback from non-technical users:

“everything was easy to access and find”  
— Non-technical respondent (Task 3A, Q11)

“Its very clean and presentable. Extremely welcoming and authentic”  
— Non-technical respondent (Task 3A, Q11)

“its easy to navigate”  
— Non-technical respondent (Task 3A, Q11)

The fact that 100% of non-technical users could find their order history in the dashboard without difficulty (Q9) demonstrates that even more complex features are presented in a way that is accessible to general users. The simplicity of the four-field registration form and the clearly labelled navigation bar also contributed to this result.

One area within usability that remains slightly below optimal is the login/logout experience, which averaged 8.83/10. One respondent rated it 6/10, which may reflect difficulty locating the logout option — a finding that aligns with the technical feedback noting a missing logout link on the homepage. This has been identified as a high-priority fix in Section 3.

KPI 2: Functionality

PARTIALLY MET — Functionality KPI — PARTIALLY MET

The Functionality KPI has been partially met. The majority of core features work correctly — all seven technical reviewers confirmed that PHP form validations work effectively (Q1, 100%), the navigation bar is consistent (Q5, 100%), and error messages are clear (Q8, 100%). Five of the seven technical reviewers reported that features worked as intended with no unexpected errors.

However, three specific functional issues were identified by technical reviewers in Q2:

“Issues with dashboard connection”  
— Afonso Da Silva (Task 3A, Q2)

“yes, i got logged in without logging in”  
— Technical reviewer (Task 3A, Q2)

“the sign up form accepts invalid data like j0hn”  
— Technical reviewer (Task 3A, Q2)

The dashboard connection issue (later noted as 'FIX THE DASHBOARD CONNECTION pls' in Q13) relates to the session not being set correctly before the redirect. This was caused by the header.php include outputting HTML before the PHP login redirect could fire — a critical bug that prevents users from accessing the dashboard after logging in. This has since been identified and the fix documented in the iterative development log.

The session bypass issue — being logged in without logging in — suggests that in one test instance the session variable persisted across a browser refresh without being properly cleared. This indicates that logout.php or session handling requires additional hardening.

The sign-up form accepting 'j0hn' as a valid first name is a validation gap: the current form uses HTML5 required attributes but does not apply a regex pattern to name fields to exclude numbers and special characters. This is a medium-priority fix.

KPI 3: Security

PARTIALLY MET — Security KPI — PARTIALLY MET

The Security KPI has been partially met. The core security measures are in place and were positively received by technical reviewers. Passwords are hashed using password_hash(PASSWORD_DEFAULT) and verified using password_verify(). All database queries that handle user input use prepared statements with bind_param() to prevent SQL injection. Output is escaped using htmlspecialchars() to prevent XSS attacks. These practices align with OWASP Top 10 guidelines.

The average security rating from technical reviewers was 7.43/10, with most respondents scoring 8/10. One reviewer gave a score of 4/10, citing the dashboard connection issue which, while primarily a functionality bug, had a security implication in that it prevented proper session enforcement:

“Overall, how would you rate the security of the program? — Score: 4”  
— Afonso Da Silva (Task 3A, Q7)

Two areas where the Security KPI has not been fully met are:  
(1) the absence of login enforcement on the checkout page, meaning unregistered users can place orders without an account — flagged by a technical reviewer in Q4 ('maybe make sure only registered users allowed to place an order'); and  
(2) the sign-up form accepting non-alphabetic name inputs, which could allow injection of unexpected characters into the database if prepared statements were ever removed.

Additionally, from a GDPR perspective, the site lacks a privacy policy page and a consent mechanism on the registration form. While these do not represent a technical security vulnerability, they are a legal and ethical security gap that would prevent the site from complying with UK GDPR if deployed.

KPI 4: Design & Visual Appeal

MET — Design & Visual Appeal KPI — MET

The Design & Visual Appeal KPI has been fully met. All six non-technical respondents confirmed that the colour scheme felt welcoming and appropriate for a local produce website (Q1, 100%). This is the clearest result across the entire feedback dataset — not a single respondent expressed any dissatisfaction with the visual design.

The green and blue colour palette, combined with a clean, grid-based layout, was consistently described in positive terms:

“i liked the colour scheme and the layout of the website”  
— Non-technical respondent (Task 3A, Q11)

“1. the colour scheme 2. i think the website is comfortable and nice to use 3. looks professional”  
— Technical reviewer (Task 3A, Q11)

Technical reviewers also commented positively on the code structure: 'Things are structured very nicely and clearly' and 'the simplicity of it and navigating it.' The consistent use of a shared header.php and footer.php, a centralised style.css, and a uniform .box class across all pages contributed to the visual consistency.

The main design improvement requested was the addition of product images, noted by multiple non-technical respondents. Currently the products page displays text-only cards. Adding images would significantly enhance the visual experience and is identified as a medium-priority future development.

KPI 5: Accessibility

NOT MET — Accessibility KPI — NOT MET

The Accessibility KPI has not been met. This was the most consistently raised area for improvement across both questionnaires. Across the 13 respondents, accessibility was mentioned as the primary improvement by multiple users:

“Accessibility features”  
— Non-technical respondent (Task 3A, Q12)

“better validation and more accessibility features”  
— Technical reviewer (Task 3A, Q12)

“add accessibility”  
— Technical reviewer (Task 3A, Q13)

Currently, the prototype has no alt text on images, no ARIA labels on navigation or form elements, no skip navigation links, and has not been tested with a screen reader. The colour contrast of the blue box backgrounds (#2D5FFF) against white text should also be formally checked against the WCAG 2.1 AA standard (minimum 4.5:1 contrast ratio).

It is important to note that this does not reflect a failure of the overall website — the core functionality and usability scores are high. However, accessibility is a standalone requirement, and its absence means the prototype as it stands is not inclusive for users with visual impairments, screen reader users, or keyboard-only users. This is the highest-priority area for the next development iteration.


3. Evaluation of Functional & Non-Functional Requirements

3.1 Functional Requirements

| Functional Requirement | Evaluation | Status |
|---|---|---|
| Users can register for an account | Registration works correctly. 9.17/10 average ease rating from non-technical users. Duplicate email check implemented via prepared statement query. | MET |
| Users can log in and out securely | Login works with session variables set correctly after fix. Logout destroys session. One reviewer noted session persisted unexpectedly in one instance. | PARTIAL |
| Products are displayed from the database | Products page reads live from MySQL database. Out-of-stock products correctly show 'Out of stock' badge. Rated 9.17/10 ease of finding products. | MET |
| Users can add items to a basket | Session-based cart works correctly. Quantity increments on repeat additions. Basket counter displays on products page. Highest-rated feature: 9.50/10. | MET |
| Users can choose collection or delivery at checkout | 83% of users found this 'very easy'. Address field correctly toggles on delivery selection. Orders saved to DB with fulfilment type and address. | MET |
| Admin can manage stock levels | Admin dashboard shows stock management table with editable quantities and colour-coded badges (green/amber/red). Positively reviewed: 'the producer dashboard' was the most-liked feature for one reviewer. | MET |
| Users can view their order history | 100% of non-technical users found order history 'very easily' in the dashboard (Q9). Orders stored in orders and order_items tables with correct user linkage. | MET |
| Users can manage their account details | Account settings form on dashboard allows update of name, email, and password. Password is re-hashed on update. Session name variable updated on save. | MET |
| Only registered users can place orders | NOT MET. Checkout page currently has no session check. Technical reviewer flagged: 'maybe make sure only registered users allowed to place an order'. This is a medium-priority fix. | NOT MET |

3.2 Non-Functional Requirements

| Non-Functional Requirement | Evaluation | Status |
|---|---|---|
| Security — SQL injection prevention | Prepared statements used throughout. 100% technical reviewer confirmation of effective validation. Security avg 7.43/10. | MET |
| Code readability and structure | 100% of technical reviewers rated structure 'clear'. Naming conventions rated 'good', 'simple and nice', 'clear from a developer standpoint'. Code comments rated only 5.57/10 — the weakest area. | PARTIAL |
| Consistent visual design across pages | 100% non-technical approval of colour scheme. Shared header.php, footer.php, style.css ensures consistency. No design inconsistencies reported. | MET |
| Accessibility (WCAG 2.1) | NOT MET. No alt text, no ARIA labels, no keyboard navigation testing. Raised as top improvement by 5 respondents across both questionnaires. | NOT MET |
| GDPR compliance | Passwords hashed. However, no privacy policy page, no consent mechanism on registration. Partially compliant for a prototype; not ready for live deployment. | PARTIAL |


4. Evaluation of User Suitability

This section evaluates how well the Greenfield Local Hub prototype meets the needs of its two primary user groups: general customers purchasing local produce, and admin/producer users managing the platform.

| User Group & Criteria | Analysis |
|---|---|
| General Customer — Browse & Purchase | The site performs strongly for general customers. All 6 non-technical respondents confirmed they would use the website to buy local produce if it were available, and all gave overall ratings of 9 or 10 out of 10. The browsing experience (9.17/10), basket (9.50/10), and checkout (8.67/10) all exceed the 8/10 target. The collection/delivery choice was intuitive for 100% of users. “yes because the prices are good, there is a wide variety of products and its easy to navigate” This confirms the prototype successfully meets the needs of its primary customer audience. |
| General Customer — Account Management | Registration (9.17/10), login/logout (8.83/10), and order history access (100% 'very easily') all perform well. The account settings page allows customers to update their name, email, and password, which was not a feature of the original prototype and was added in response to the brief requirements. One gap: orders can currently be placed without an account, meaning the order history feature is only useful to logged-in users. Requiring login before checkout would close this gap and make the order history more meaningful. |
| Admin / Producer — Stock Management | The admin dashboard provides stock management with visual indicators (green/amber/red badges for stock levels), live counts of items in stock, out-of-stock items, weekly sales, and orders to deliver. One technical reviewer specifically highlighted 'the producer dashboard' as their favourite feature. The role-based access control (role column in users table) correctly separates the admin view from the customer view, ensuring that stock management tools are only visible to authorised users. |
| Admin / Producer — Order Oversight | Admins can view all orders from all customers, including fulfilment type (collection or delivery) and the delivery address. This meets the business need of a producer needing to know what to prepare and deliver. However, there is currently no ability to update order status beyond 'pending', which would be a useful future development. |
| All Users — Accessibility | The site currently does not meet the needs of users who rely on assistive technology. The absence of alt text, ARIA labels, and keyboard navigation means that visually impaired users or motor-impaired users who cannot use a mouse would struggle to use the prototype. This is the most significant user suitability gap identified. This was independently identified by respondents from both user groups, confirming it is a cross-cutting issue rather than an edge case. |


5. Future Developments

Based on the feedback gathered in Task 3A and the evaluation conducted in this document, the following future developments are recommended, categorised by whether they address functional improvements or UI/UX improvements.

5.1 Functional Developments

| Pri. | Development | Justification from Feedback | Implementation |
|---|---|---|---|
| 1 | Add inline code comments throughout all PHP files | Technical Q10 averaged only 5.57/10 — the lowest-rated area. Direct feedback: “The code could have comments to make it more clear” (Q13). | Add // comments above each DB query, session check, and form processing block in all PHP files |
| 2 | Add regex validation on name fields in register.php | Technical Q2: “the sign up form accepts invalid data like j0hn”. Names should contain only letters, spaces, and hyphens. | Add pattern="[A-Za-z \-]{2,50}" to first and last name inputs in register.php |
| 3 | Require login to place an order | Technical Q4: “maybe make sure only registered users allowed to place an order”. Also improves order history usefulness. | Add session check at top of checkout.php; redirect to login.php if $_SESSION['user_id'] is not set |
| 4 | Add product images to products page | Non-technical Q12: “more pictures”, “pictures for the products”. Technical Q4: “add pictures to the product”. Raised by multiple respondents in both audiences. | Add image VARCHAR column to products table; upload images to /uploads/products/; display in product cards |
| 5 | Add order status update for admins | All orders are currently fixed at 'pending' status. An admin should be able to mark orders as 'dispatched' or 'collected' to complete the order lifecycle. | Add a status dropdown to the admin orders table; handle POST to UPDATE orders SET status=? WHERE id=? |
| 6 | Make the Greenfield logo a clickable home link | Technical Q6: “maybe have the greenfield logo itself lead to the homepage when clicked”. This is a standard web convention. | Wrap <h2>Greenfield</h2> in header.php with <a href="index.php"> tag |
| 7 | Add visible success confirmation after registration | Technical Q6: “the website should confirm to the user when the user successfully creates an account”. | Ensure register.php displays a styled success message and link to login on successful registration |

5.2 UI/UX and Accessibility Improvements

| Pri. | Improvement | Justification from Feedback | Implementation |
|---|---|---|---|
| 1 | Add alt text to all images | Raised by 5 respondents across both audiences. Required for WCAG 2.1 compliance and Equality Act 2010. Screen readers cannot interpret images without alt text. | Add descriptive alt attributes to all <img> tags across all PHP pages |
| 1 | Add ARIA labels to navigation and forms | Same accessibility feedback source. ARIA labels allow screen readers to announce the purpose of nav menus, buttons, and input fields. | Add aria-label attributes to <nav>, <form> elements and key <button> tags |
| 2 | Verify colour contrast ratios | The blue box colour (#2D5FFF) against white text should be tested against WCAG AA (4.5:1). If it fails, the shade should be darkened. | Use WebAIM Contrast Checker; adjust hex values in style.css if required |
| 3 | Add more product detail information | Non-technical Q13: “possibly more information about the products”. Users want to know product origin, weight, and description before purchasing. | Add description VARCHAR to products table; display on product card or as expandable detail view |
| 4 | Add a GDPR-compliant privacy policy page | Footer currently links to a non-existent privacy policy. Required under UK GDPR before any live deployment. Site collects personal data including names, emails, and delivery addresses. | Create privacy.php explaining what data is collected, why, how long it is kept, and how users can request deletion |


Conclusion

The Greenfield Local Hub prototype has successfully met the majority of its functional requirements and has been received extremely positively by both user groups. The average overall rating from non-technical users of 9.50/10 and the 100% positive response to the design and visual appeal confirm that the core product is well-built and fit for purpose as a prototype.

The evaluation has identified two main areas that prevent the prototype from being considered fully complete: accessibility, which was the most consistently raised improvement across both feedback audiences, and code commenting, which was the lowest-rated technical quality. Both are addressed in the future developments plan above.

The iterative development process — fixing the login redirect bug, resolving the hardcoded checkout prices, and implementing the session cart — demonstrates how testing and feedback were used to continuously improve the prototype throughout the project. With the future developments implemented, particularly accessibility features and the checkout login requirement, the Greenfield Local Hub would be a robust and deployable e-commerce solution for local produce.