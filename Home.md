# Greenfield Local Hub — Task 3B: Evaluating Feedback

**T Level Digital Production, Design and Development**

---

## Section 1: Assets and Content

### 1.1 Assets and Content Used

The Greenfield Local Hub prototype was built entirely from original work. Every line of PHP, every SQL query, and all CSS was written by me throughout the development process. No external frameworks such as Bootstrap were used, no stock images were imported, and no third-party JavaScript libraries were included beyond a single inline line of JavaScript used to toggle the delivery address field at checkout. This decision was made deliberately — using original code ensures there are no copyright or licensing issues, and it demonstrates a genuine understanding of the technologies involved rather than relying on pre-built components.

The font used throughout the site is Arial, which is a web-safe system font available on all browsers and operating systems without requiring an external import. This means there is no dependency on a third-party font service such as Google Fonts, which would have introduced a GDPR consideration around data being sent to Google's servers on page load. By using a system font, this risk is avoided entirely.

The colour palette — primarily green (#2E7D32) and blue (#2D5FFF) — was an original design decision. Green was chosen because it is strongly associated with nature, freshness, and locally sourced produce, making it directly appropriate for the Greenfield brand. The feedback gathered in Task 3A confirmed this was the right choice, with 100% of non-technical users finding the colour scheme welcoming and appropriate, and multiple respondents spontaneously praising it in their open-ended responses.

The product data stored in the database — Apples, Honey, Free Range Eggs, and Sourdough Loaf — is fictional sample data created solely for testing purposes. It does not represent a real business, and no real personal information was used in the development or testing of the prototype beyond the feedback respondents who chose to provide their names voluntarily.

---

### 1.2 Validity and Reliability of Sources

Because all content was created rather than sourced, the reliability question focuses on the technical references used during development. The PHP documentation at php.net was the primary reference for functions such as `password_hash()`, `password_verify()`, prepared statements, and session handling. This is the official documentation maintained by the PHP core development team and is considered the authoritative and most reliable source for PHP function behaviour.

For security practices, the OWASP (Open Web Application Security Project) Top 10 guidelines were used as a reference. OWASP is the globally recognised authority on web application security, and their guidance on SQL injection prevention, XSS mitigation, and session management directly informed the security decisions in the codebase. All three of these protections — prepared statements with `bind_param()`, `htmlspecialchars()` on all output, and `session_start()` in config.php — align with OWASP recommendations.

MySQL official documentation was referenced for database schema design, particularly for the use of FOREIGN KEY constraints between the orders, order_items, and users tables. This ensures referential integrity — for example, an order_item cannot exist without a valid order_id, and an order cannot exist without a valid user_id.

---

### 1.3 Legal Considerations

#### UK GDPR and the Data Protection Act 2018

The Greenfield Local Hub collects personal data including first names, last names, email addresses, hashed passwords, and delivery addresses. Under the UK General Data Protection Regulation (UK GDPR) and the Data Protection Act 2018, this data must be collected lawfully, stored securely, and only retained for as long as necessary. There are areas where the current prototype meets this requirement and areas where it does not.

On the positive side, passwords are never stored in plain text. The prototype uses `password_hash(PASSWORD_DEFAULT)` at the point of registration and `password_verify()` at login, which means that even if the database were compromised, user passwords could not be easily recovered. This is a fundamental GDPR data minimisation and security principle.

However, there are two significant GDPR gaps that would need to be resolved before the site could be deployed publicly. First, there is no privacy policy page. The footer currently includes a placeholder link to a privacy policy, but the page itself does not exist. A privacy policy is legally required under UK GDPR to inform users what data is collected, why it is collected, how long it is retained, and how users can request its deletion. Second, there is no consent mechanism on the registration form. Users are not informed at the point of sign-up that their personal data will be stored. Adding a checkbox with a link to the privacy policy would address both issues simultaneously.

#### Copyright, Designs and Patents Act 1988

Since all code, styling, and content was written or created by me and no third-party images, fonts requiring licensing, or JavaScript libraries were incorporated, there are no copyright infringement risks in the current prototype. The custom PHP files, CSS stylesheet, and HTML structure are all original works. If product images were to be added in a future development iteration — something requested by multiple feedback respondents — care would need to be taken to ensure those images were either taken by the developer, licensed under Creative Commons, or sourced from a royalty-free platform such as Unsplash with the correct attribution.

#### Equality Act 2010

The Equality Act 2010 encourages organisations to make reasonable adjustments to ensure digital services are accessible to users with disabilities. While this does not impose a strict legal obligation on all websites in the way that public sector bodies are obligated under the Public Sector Bodies Accessibility Regulations 2018, it is nonetheless best practice to follow the Web Content Accessibility Guidelines (WCAG) 2.1. Currently, the Greenfield Local Hub prototype does not meet these guidelines — there is no alt text on images, no ARIA labels on navigation or form elements, and keyboard navigation has not been tested. This was the most consistently raised issue across both feedback audiences and is discussed further in the KPI evaluation.

---

### 1.4 Ethical Considerations

Beyond the legal requirements, there are several ethical considerations that apply to the Greenfield Local Hub. The most significant of these is the handling of user data. The prototype stores personal information — names, email addresses, and delivery addresses — in a MySQL database. Ethically, users should be fully informed about this before they register. In the current prototype they are not, which means users may be sharing personal data without understanding how it will be used or stored. Resolving the GDPR gaps described above would also resolve this ethical issue.

A second ethical consideration is inclusivity and fair access. Feedback from both non-technical and technical respondents consistently identified the lack of accessibility features as a gap. Ethically, a website selling food products should be usable by people with visual impairments, motor difficulties, or cognitive differences. A visually impaired user relying on a screen reader would currently find the site very difficult to use due to the absence of alt text and ARIA labels. This is not just a technical failing — it means a section of potential users is effectively excluded from using the service.

Finally, because the site sells food products described as locally sourced, there is an ethical responsibility to ensure that those descriptions are accurate and honest. In the current prototype this is sample data and is therefore not misleading, but in a real deployment the platform would need to ensure that products genuinely originate from local producers as described, to avoid misleading consumers — which would also be relevant under the Consumer Protection from Unfair Trading Regulations 2008.

---

## Section 2: Evaluation of Project Outcomes

This section evaluates the Greenfield Local Hub prototype against the five Key Performance Indicators (KPIs) established at the start of the project. For each KPI, a judgement is made as to whether it has been met, partially met, or not met, supported by specific evidence drawn from the feedback gathered in Task 3A.

---

### 2.1 Usability

> **Status: ✅ MET**

The Usability KPI has been fully met. The evidence from the non-technical questionnaire is consistent and clear: finding products averaged 9.17 out of 10, adding items to the basket averaged 9.50 out of 10, and the overall website rating averaged 9.50 out of 10. These are all comfortably above the target of 8 out of 10, and the basket interaction score of 9.50 was the single highest-rated feature across either questionnaire.

The open-ended feedback from non-technical respondents reinforces these scores. When asked what they liked most about the website, users described it in terms that directly reflect usability success:

> *"everything was easy to access and find"*
> — Non-technical respondent, Q11

> *"Its very clean and presentable. Extremely welcoming and authentic"*
> — Non-technical respondent, Q11

> *"its easy to navigate"*
> — Non-technical respondent, Q11

Perhaps the most meaningful measure of usability success is that 100% of non-technical users were able to find their order history in the dashboard without difficulty (Q9, 100% 'very easily'). The order history is a relatively complex feature requiring the user to navigate to the dashboard after logging in — the fact that all six respondents found it immediately suggests the navigation structure is genuinely intuitive.

One area within usability that falls slightly below the rest is the login and logout experience, which averaged 8.83 out of 10. One respondent rated it 6 out of 10. This lower score most likely reflects difficulty finding the logout option, which aligns exactly with the technical feedback that noted "no logout on home page" (Technical Q2). This has been identified as a high-priority fix: a logout link needs to be visible in the navbar for all logged-in users on every page, which is achievable through a simple update to header.php.

---

### 2.2 Functionality

> **Status: ⚠️ PARTIALLY MET**

The Functionality KPI has been partially met. The majority of core features work correctly and were confirmed as functional by technical reviewers. All seven technical respondents agreed that PHP form validations work effectively (Q1, 100%), the navigation bar is consistent across all pages (Q5, 100%), and error and success messages are clear and helpful (Q8, 100%). Five of the seven technical reviewers reported no unexpected errors when using the site.

However, three specific functional issues were identified that prevent this KPI from being fully met. The first and most critical was a dashboard connection issue, reported by Afonso Da Silva:

> *"Issues with dashboard connection"*
> — Afonso Da Silva, Technical Q2

> *"FIX THE DASHBOARD CONNECTION pls"*
> — Afonso Da Silva, Technical Q13

This issue was caused by header.php being included at the top of login.php before the PHP login logic had run. Because header.php outputs HTML immediately, the browser receives content before the `header('Location: dashboard.php')` redirect can fire. This is a known PHP behaviour — once output has been sent to the browser, headers cannot be set. The fix was to move the `include 'header.php'` statement below the PHP login logic block, which resolved the redirect entirely. This has since been corrected in the updated login.php.

The second issue was reported by a separate technical reviewer:

> *"yes, i got logged in without logging in"*
> — Technical reviewer, Technical Q2

This suggests that in one test instance, a session variable persisted from a previous session and was not cleared when the user expected. This indicates that the logout process or session expiry needs to be hardened — for example, by using `session_unset()` followed by `session_destroy()` and clearing the session cookie explicitly on logout.

The third issue was the sign-up form accepting invalid name formats:

> *"the sign up form accepts invalid data like j0hn"*
> — Technical reviewer, Technical Q2

Currently, the first and last name fields in register.php only use the HTML5 `required` attribute, which checks that the field is not empty but does not validate the format. Adding a regex pattern attribute such as `pattern="[A-Za-z \-]{2,50}"` would restrict name fields to alphabetic characters, spaces, and hyphens, which is the expected format for a person's name.

---

### 2.3 Security

> **Status: ⚠️ PARTIALLY MET**

The Security KPI has been partially met. The core security measures are implemented and were recognised by technical reviewers. Passwords are hashed using `password_hash(PASSWORD_DEFAULT)` and never stored in plain text. All database queries that handle user input — in login.php, register.php, dashboard.php, and products.php — use prepared statements with `bind_param()` to prevent SQL injection attacks. All database output displayed to the user is wrapped in `htmlspecialchars()` to prevent cross-site scripting (XSS). These three practices directly align with the OWASP Top 10 most critical web security risks.

The average security rating from technical reviewers was 7.43 out of 10, with the majority scoring 8 out of 10. This is a reasonable score for a student prototype and reflects that the fundamental protections are in place. The lower scores were largely attributable to the dashboard session bug discussed in the functionality section, which has since been fixed.

However, there are two areas where security is not yet fully met. The first is that the checkout page has no session check, meaning an unregistered user can add items to the basket and place an order without having an account. One technical reviewer flagged this directly:

> *"maybe make sure only registered users allowed to place an order. add pictures to the product"*
> — Technical reviewer, Technical Q4

This is both a security and a business logic issue. Orders placed without an account cannot be tracked, and the order history feature in the dashboard becomes meaningless if orders can be placed anonymously. The fix is straightforward: adding a session check at the top of checkout.php that redirects to login.php if `$_SESSION['user_id']` is not set.

The second security gap is the absence of GDPR compliance mechanisms, as discussed in Section 1. While this is not a code-level security vulnerability, it is a legal security risk that would prevent the site from operating lawfully if deployed.

---

### 2.4 Design and Visual Appeal

> **Status: ✅ MET**

The Design and Visual Appeal KPI has been fully met and is in fact the strongest area of the entire project. Every single non-technical respondent — all six — confirmed that the colour scheme and design felt welcoming and appropriate for a local produce website. This is the only area across both questionnaires where 100% agreement was achieved without any caveats.

What makes this result particularly meaningful is that the feedback did not stop at agreeing — respondents went further in their open-ended answers to actively describe the design in positive terms:

> *"i liked the colour scheme and the layout of the website"*
> — Non-technical respondent, Q11

> *"1. the colour scheme 2. i think the website is comfortable and nice to use 3. looks professional"*
> — Technical reviewer, Q11

> *"Things are structured very nicely and clearly"*
> — Technical reviewer, Q11

Technical reviewers also praised the structural consistency of the code. The modular approach — using a shared header.php, footer.php, config.php, and a single style.css — means that the visual design is identical across all pages, which contributes to a professional and coherent user experience. No reviewer identified any design inconsistency or visual issue.

The one design improvement requested by multiple respondents was the addition of product images. Currently the products page shows text-only cards with a name, price, and Add to Basket button. Multiple non-technical users requested "more pictures" and "pictures for the products." This is a medium-priority future development that would meaningfully enhance the visual quality of the products page.

---

### 2.5 Accessibility

> **Status: ❌ NOT MET**

The Accessibility KPI has not been met. This is the clearest and most consistent finding across the entire feedback dataset. Accessibility was raised as the primary area for improvement by respondents in both questionnaires, independently and without prompting, which demonstrates that the absence of accessibility features is genuinely noticeable to users:

> *"Accessibility features"*
> — Non-technical respondent, Q12

> *"better validation and more accessibility features"*
> — Technical reviewer, Q12

> *"add accessibility"*
> — Technical reviewer, Q13

> *"accessibility"*
> — Technical reviewer, Q6 — technical improvements recommended

Currently, the prototype has no alt text attributes on any images, no ARIA labels on navigation elements or form fields, no skip navigation links, and no keyboard navigation testing has been conducted. The site has also not been tested using a screen reader such as NVDA or VoiceOver, which means it is unknown how the site would be interpreted by a visually impaired user.

The colour contrast of the blue box background (#2D5FFF) against white text also needs to be formally checked against the WCAG 2.1 AA standard, which requires a minimum contrast ratio of 4.5:1. If the ratio falls below this, the blue shade would need to be darkened in style.css.

It is important to be clear about what this finding means in context. The Accessibility KPI not being met does not reflect a failure of the overall website — the usability, design, and functionality scores are all strong. However, accessibility is a separate and important requirement. Without it, users who rely on screen readers, keyboard navigation, or high contrast settings are effectively excluded from the platform. This is the single highest-priority area for the next development iteration and would be a prerequisite before any public deployment.

---

## Section 3: Functional and Non-Functional Requirements

The following table summarises how the functional requirements of the Greenfield Local Hub have been met. This provides a concise reference point that links back to the more detailed KPI analysis above.

| Requirement | Evidence / Notes | Status |
|---|---|---|
| User registration | 9.17/10 average ease from non-technical users. Duplicate email check implemented. | ✅ MET |
| User login and logout | Login redirect fixed. Logout destroys session. One reviewer noted unexpected session persistence. | ⚠️ PARTIAL |
| Products displayed from database | 9.17/10 ease of finding products. Out-of-stock products correctly shown with 'Out of stock' label. | ✅ MET |
| Add to basket (session cart) | 9.50/10 — highest-rated feature. Quantity increments correctly on repeat additions. | ✅ MET |
| Collection or delivery at checkout | 83% 'very easy'. Address field toggles correctly. Fulfilment type and address saved to DB. | ✅ MET |
| Admin can manage stock levels | Stock management table with green/amber/red badges. Praised as 'the producer dashboard' by one reviewer. | ✅ MET |
| Customer can view order history | 100% of users found it 'very easily'. Orders linked correctly to user accounts in DB. | ✅ MET |
| User can manage their account | Name, email, password all updatable. Password re-hashed on update. Session name variable refreshed. | ✅ MET |
| Only registered users can place orders | No session check on checkout.php. Unregistered users can currently place orders. | ❌ NOT MET |
| Dashboard protected from non-logged-in users | Session check at top of dashboard.php redirects to login.php if user_id not set. | ✅ MET |

In terms of non-functional requirements, security is largely met at the code level through prepared statements, password hashing, and output escaping, though the checkout session check and GDPR mechanisms are outstanding. Code readability and structure was positively reviewed — 100% of technical respondents agreed the site structure was clear — however, code commenting was rated only 5.57 out of 10, making it the weakest non-functional area. Visual consistency was fully achieved through the shared include files and centralised stylesheet. Accessibility, as discussed, has not been met and is the highest-priority outstanding requirement.

---

## Section 4: Evaluation of User Suitability

The Greenfield Local Hub was designed to serve two distinct user groups: general customers who want to browse and purchase locally sourced produce, and admin or producer users who need to manage stock and oversee orders. The feedback gathered in Task 3A allows a clear evaluation of how well the prototype meets the needs of each group.

---

### 4.1 General Customers

For general customers, the prototype performs very strongly. All six non-technical respondents confirmed they would use the website to buy local produce if it were available in their area. The reasons they gave are telling — they were not just expressing polite satisfaction but articulating specific things the site does well:

> *"yes because the prices are good, there is a wide variety of products and its easy to navigate"*
> — Non-technical respondent, Q14

> *"Yes, the presentation looks authentic and organic"*
> — Non-technical respondent, Q14

The core customer journey — browsing products, adding to a basket, choosing collection or delivery, and placing an order — works smoothly and received high ratings at every stage. The fact that 83% of users found the collection or delivery choice 'very easy' is particularly significant, since this was a relatively new feature added specifically to meet the brief requirements. The JavaScript toggle that reveals the delivery address field when the user selects delivery was described by no user as confusing.

Account management also works well for customers. Registration averaged 9.17 out of 10, login and logout averaged 8.83 out of 10, and the ability to update account details through the dashboard account settings section was clearly implemented. The one lower score within this group — a 6 out of 10 for login and logout from one respondent — is attributable to the missing logout link on the homepage, which is a quick fix rather than a structural problem.

The main gap in the customer experience is the current absence of product images. This was the most commonly requested improvement among non-technical users, which makes sense — when shopping for food, seeing what a product looks like is an important part of the decision-making process. Adding product images would significantly improve the experience for this user group.

---

### 4.2 Admin and Producer Users

For admin and producer users, the dashboard provides a meaningful and functional set of tools. The stock management table — which shows each product with its current stock level colour-coded as green (healthy), amber (low), or red (out of stock) — was specifically highlighted by a technical reviewer as a favourite feature:

> *"the producer dashboard"*
> — Technical reviewer, Q11 — most liked feature

The four stat cards at the top of the admin dashboard showing items in stock, items out of stock, sales this week, and orders to deliver give an at-a-glance overview that directly serves the needs of someone managing a small local produce operation. The ability to update stock levels directly from the dashboard without needing to access the database directly is a genuinely useful producer-facing feature.

The all-orders view is also functional, showing each order with the customer name, total, fulfilment method, delivery address where applicable, and status. However, one limitation here is that order status cannot currently be updated through the interface — all orders remain at 'pending' indefinitely. In a real deployment, a producer would need to mark orders as dispatched or collected to close the order lifecycle. This is identified as a medium-priority future development.

Role-based access control works correctly. The role column in the users table distinguishes between 'admin' and 'customer' accounts, and the dashboard correctly displays only the relevant view for each role. This means a general customer logging in will see their own order history and account settings, not the stock management tools.

---

### 4.3 All Users — Accessibility Gap

One user suitability issue cuts across both groups: the absence of accessibility features means the site is not suitable for users who rely on assistive technology. This was raised independently by respondents from both the non-technical and technical audiences, which demonstrates it is a genuine and noticeable gap rather than a niche concern. A user with a visual impairment who relies on a screen reader would currently find the site largely unusable — form labels are not announced by screen readers without proper association, navigation items are not identified as such, and images have no text alternatives.

This does not diminish the achievements in usability and design for the majority of users, but it is an honest gap that needs to be addressed in the next development iteration to make the prototype genuinely suitable for all potential users.

---

## Section 5: Future Developments

The feedback gathered in Task 3A, combined with the evaluation conducted in this document, points clearly to a set of improvements for the next development iteration. These are discussed below in priority order, with each improvement grounded in specific feedback evidence.

---

### 5.1 Accessibility Features — Highest Priority

The single most important future development is the implementation of accessibility features. This was identified as the top improvement by five separate respondents across both questionnaires, making it the most strongly evidenced finding from the entire feedback process. The practical steps required are well defined: adding descriptive `alt` attributes to all image elements so screen readers can communicate what they show; adding `aria-label` attributes to the navigation bar, form elements, and key buttons; verifying that the colour contrast ratios in style.css meet the WCAG 2.1 AA standard of 4.5:1; and conducting basic keyboard navigation testing to ensure all interactive elements can be reached and activated without a mouse.

These changes would not require significant restructuring of the codebase — they are additions to the existing HTML rather than rewrites — but they would meaningfully expand the audience that can use the platform and would bring the prototype in line with the Equality Act 2010 guidance on inclusive design.

---

### 5.2 Code Comments — High Priority

The code commenting quality was the lowest-rated area in the technical questionnaire, averaging only 5.57 out of 10. Two reviewers rated it as low as 1 out of 10, and one directly requested the improvement:

> *"The code could have comments to make it more clear"*
> — Technical reviewer, Q13

This is significant because good commenting is a fundamental aspect of code maintainability. Without comments, another developer reading the code — or the original developer returning to it months later — would need to mentally trace through the logic to understand what each section does. Adding concise comments above each database query, session check, form processing block, and role-based logic section in all PHP files would resolve this gap and bring the code up to a professional standard.

---

### 5.3 Form Validation Improvements — High Priority

The sign-up form currently accepts name inputs that contain numbers and special characters, such as 'j0hn'. This was identified by a technical reviewer as a specific functional gap. Adding a regex pattern to the first name and last name input fields in register.php — restricting input to alphabetic characters, spaces, and hyphens — would close this gap. This is a small but meaningful change that improves data integrity across the entire application, since name data from the users table is displayed in the admin dashboard and order records.

---

### 5.4 Require Login to Place an Order — Medium Priority

Currently any user, whether logged in or not, can proceed through the checkout and place an order. A technical reviewer flagged this as an issue, noting that only registered users should be able to place orders. Beyond the security implication, this is a practical business logic problem: if an order is placed without a user account, it cannot appear in anyone's order history, cannot be linked to a delivery address on file, and cannot be managed through the dashboard. Adding a session check at the top of checkout.php — redirecting to login.php if the user is not logged in — would resolve this with a single block of code.

---

### 5.5 Product Images — Medium Priority

Multiple non-technical respondents requested product images, and one technical reviewer also raised it. Adding images to the products page would be the most visually impactful improvement available. The implementation would involve adding an image column to the products database table, uploading product images to a dedicated folder on the server, and displaying the image within each product card in products.php. Care would need to be taken to ensure images are either taken by the developer or sourced from a properly licensed image provider to avoid copyright issues — this directly links back to the legal considerations discussed in Section 1.

---

### 5.6 GDPR Compliance Mechanisms — Medium Priority

Before the site could be deployed publicly, two GDPR-related additions would be required. A privacy policy page needs to be created explaining what personal data is collected, for what purpose, how long it is retained, and how users can request its deletion. A consent checkbox also needs to be added to the registration form so users actively agree to data collection before their information is stored. These are not complex development tasks, but they are legally necessary and would also close the ethical gap of users unknowingly sharing personal data.

---

### 5.7 Further Improvements from Feedback

Several smaller improvements were identified in the feedback that, while lower in priority, would collectively improve the overall quality of the prototype. One technical reviewer suggested making the Greenfield logo clickable as a link back to the homepage — a standard web convention that users instinctively expect. Another reviewer noted that the website should provide a clear confirmation message when an account is successfully created, which is currently not consistently displayed. A third reviewer suggested that more product information should be available on the products page, such as a description of the product, its origin, or its weight — feedback that echoes what one non-technical user described as "possibly more information about the products." Each of these improvements is small in isolation but would contribute to a more polished and complete final product.

---

## Conclusion

Overall, the Greenfield Local Hub prototype has achieved its core objectives. The feedback from thirteen respondents across two distinct audiences tells a consistent story: the site is visually appealing, easy to use, and meets the needs of both customer and admin users effectively. The average overall rating of 9.50 out of 10 from non-technical users, and the universal agreement that the site structure is clear from technical reviewers, are strong indicators that the prototype is well-built and fit for purpose at this stage of development.

The evaluation has also been honest about what has not yet been achieved. The accessibility KPI was not met, and this was the most consistently raised issue across the entire feedback process. Code commenting was the weakest technical area. A small number of functional issues — the session bypass, the name validation gap, and the missing checkout login enforcement — prevent the Functionality KPI from being fully met. These are all identified, understood, and have clear resolution paths.

What the iterative development process demonstrated most clearly is that testing and feedback are not just formalities — they directly shaped the final state of the prototype. The login redirect bug that was blocking dashboard access was identified through testing, diagnosed, and fixed. The hardcoded checkout prices were replaced with a real session-based cart. The header and footer include structure was corrected across all pages. Each of these changes made the prototype meaningfully better, and the same approach applied to the remaining gaps — particularly accessibility and code commenting — would bring the project to a distinction-level standard.
