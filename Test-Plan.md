# Test Plan 

## [Storegrab]

## Last Updated: [05/20/2024]

-----

### Introduction

This test plan outlines the strategy for testing an e-commerce app developed with React Native, serving both Android and iOS platforms. With a focus on vendor, user, and product management functionalities, our testing ensures reliability and user-friendliness, omitting third-party integrations. By meticulously planning tests, we aim to ensure the app's functionality, performance, and usability across diverse scenarios, delivering a robust user experience.

**Purpose of the Document:** 

This document serves as a comprehensive guide for the testing team to validate the core functionalities and features of the E-commerce App, guaranteeing its reliability, security, and user-friendliness. 

**Summary of Goals:**

**The primary goals of this test plan include:**

- Verification of authentication mechanisms for user registration and login processes, including testing API endpoints for secure user authentication.
- Validation of password recovery functionality to ensure seamless user access, including thorough testing of relevant API endpoints.
- Testing product listing functionality to ensure accurate display and categorization, with a focus on validating API endpoints for fetching and displaying product information.
- Evaluation of vendor management features, including product upload and inventory management, with comprehensive testing of corresponding API endpoints.

**Constraints:**

Restricted resources could influence the depth and breadth of testing, leading to a concentration on prioritizing essential features for comprehensive scrutiny.

### References

* [Project description](https://github.com/varunrachakatla/GDP_Group-3/wiki/Project-Information)

* [Summary](https://github.com/varunrachakatla/GDP_Group-3/wiki/Project-Charter#brief-summary-of-the-problem)

* [Charter](https://github.com/varunrachakatla/GDP_Group-3/wiki/Project-Charter)

* [Functional Requirements Documentation](https://github.com/varunrachakatla/GDP_Group-3/wiki/Functional-Requirements-List)

### Features 

#### Tested


| Feature description | List of Functional Requirements | 
| ------------------- | ---------------------- |
| Authentication | 
| | The system **SHALL** authenticate user credentials. (FR 1) |
| | The system **SHALL** encrypt and securely store user passwords. (FR 2) |
| | The system **SHALL** log user access and authentication attempts for security auditing. (FR 5) |
| Account Management |
| | The system **SHALL** provide a user interface for account creation. (FR 3) |
| | The system **SHALL** facilitate users in resetting their passwords through a secure and robust procedure. (FR 4) |
| | The system **SHALL** display a profile UI screen allowing users to view and edit their personal information. (FR 23) |
| HomePage | 
| | The system **SHALL** provide butter smooth navigation flow. (FR 9) |
| | The system **SHALL** provide a search engine for the products which is robust and efficient. (FR 20) |
| | The system **SHALL** provide wide varieties of products. (FR 21) |
| | The system **SHALL** allow filtering of products based on the product categories, price, brand, etc. (FR 22) |
| Vendor Management | 
| | The system **SHALL** provide a list of local shop vendors. (FR 6) |
| | The system **SHALL** provide a user interface for specific and user-selected vendor products and their services. (FR 7) |
| | The system **SHALL** provide a filter feature on the list of vendors. (FR 10) |
| | The system **SHALL** work on subscription-based pricing for the vendors. (FR 11) |
| | The system **SHALL** include an Inventory Management System for the vendors. (FR 14) |
| | The system **SHALL** include an order fulfilment process. (FR 15) |
| | The system **SHALL** provide a shipping tracking UI, facilitating vendors in tracking the delivery status of the orders. (FR 26) |
| Admin Functionality |
| | The system **SHALL** provide a user interface for admin functionality. (FR 8) |
| Product Management |
| | The system **SHALL** provide a user interface for product description which is both minimalistic and descriptive. (FR 17) |
| | The system **SHALL** allow users to add required products to the cart. (FR 18) |
| | The system **SHALL** allow users to purchase products. (FR 19) |
| Order and Delivery Management |
| | The system **SHALL** have a delivery management system. (FR 13) |
| | The system **SHALL** provide an order tracking UI, enabling users to monitor the status of their orders in real time. (FR 24) |
| | The system **SHALL** implement a secure and user-friendly checkout process, ensuring smooth transaction completion. (FR 25) |
| | The system **SHALL** include a Map Routing Mechanism. (FR 12) |
| | The system **SHALL** provide a payment gateway for order placement and billing. (FR 16) |


#### Not to be tested
 
 
| Feature description | List of functional requirements | Rationale |
| ------------------- | ------------------------------- | --------- |
| Maps API | FR 12 | Testing for the Google Maps API isn't typically necessary due to its robustness and widespread usage, backed by rigorous internal testing by Google. |
| Stripe Payments API | FR 16 | Testing for the Stripe Payments API is typically not required because Stripe provides a robust suite of pre-configured testing tools and environments, such as their sandbox mode, which allows developers to simulate transactions without affecting live data
| Algolia Search API | FR 20 | Testing for the Algolia Search API may not be necessary because Algolia provides its own robust testing infrastructure, ensuring reliability and accuracy of search results. Additionally, given Algolia's extensive documentation and straightforward integration process, developers can confidently rely on the API without the need for extensive manual testing |

### Approach

#### Tools

Unit Testing (Jest)

Black box Testing(Generating Testcases)

#### Methods  

User Interface (UI) Testing

Integration Testing

User Acceptance Testing (UAT)

#### Completed (Completely tested and working)

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 8        | System provides user interface for admin functionality | Unit (Jest) | Uday | Pass |
| FR 11       | System works on subscription-based pricing for the vendors | Unit (Jest) | Srikanth | Pass |
| FR 12       | System includes Map Routing Mechanism | Unit (Jest) | Srikanth | Pass |
| FR 17       | System provides minimalistic and descriptive product description UI | Unit (Jest) | Nikith | Pass |
| FR 26       | System provides shipping tracking UI for vendors | Unit (Jest) | Varun Raj | Pass |
| FR 1        | System authenticates user credentials | Unit (Jest) | Varun Raj | Pass |

#### Completed (Has tests but needs more tests or fixes)

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 7        | System offers user interface for vendor products and services | Unit (Jest) | Uday | Pass |
| FR 6        | System provides list of local shop vendors | Unit (Jest) | Varun Raj | Pass |
| FR 13       | System has delivery management system | Unit (Jest) | Mahesh | Pass |
| FR 14       | System includes Inventory Management System for the vendors | Unit (Jest) | Sai Krishna | Pass |
| FR 15       | System includes order fulfilment process | Unit (Jest) | Mahesh | Pass |
| FR 10       | System provides a filter feature on the list of vendors |Unit (Jest) | Nikith | Pass |
| FR 21       | System provides wide variety of products | Unit (Jest) | Mahesh | Pass |
| FR 24       | System provides order tracking UI for real-time order status monitoring | Unit (Jest) | Uday | Pass |
| FR 3        | System provides user interface for account creation | Unit (Jest) | Varun Raj | Pass |

#### Completed (Untestable)

| Requirement | Test Case Description | Test Type | Person Responsible | 
| ----------- | --------------------- | --------- | ------------------ | 
| FR 19       | System allows users to purchase products | Unit (Jest) | Sai Krishna | 
| FR 4        | System facilitates password reset securely | Unit (Jest) | Varun Raj |
| FR 25       | System implements a secure and user-friendly checkout process | Unit (Jest) | Nikith |
| FR 2        | System securely stores user passwords | Unit (Jest) | Mahesh |
| FR 16       | System provides payment gateway for order placement and billing | Unit (Jest) | Varun Raj |
#### Completed (Untested)

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 22       | System allows filtering of products based on categories, price, brand, etc. | Unit (Jest) | Sai Krishna | Not Executed |
| FR 23       | System displays profile UI screen for personal information viewing and editing | Unit (Jest) | Mahesh | Not Executed |
| FR 18       | System allows users to add products to the cart | Unit (Jest) | Uday | Not Executed |
| FR 20       | System provides a robust and efficient product search engine | Unit (Jest) | Varun Raj | Not Executed |
| FR 9        | System provides smooth navigation flow | Unit (Jest) | Varun Raj | Not Executed |
| FR 5        | System logs user access and authentication attempts for security auditing | Unit (Jest) | Uday | Not Executed |


### Detailed Test Cases

#### Authentication (FR 1, FR 2, FR 5)

**FR 1: The system SHALL authenticate user credentials.**
- **General Working Cases:**
  - Valid credentials (username and password) allow user login.
  - System redirects to user dashboard after successful login.
- **Edge/Special Working Cases:**
  - Multiple logins in quick succession.
  - Login using different devices and browsers.
- **Error Cases:**
  - Invalid username or password displays error message.
  - Empty username or password fields display appropriate validation messages.

**FR 2: The system SHALL encrypt and securely store user passwords.**
- **General Working Cases:**
  - Passwords are hashed before storage.
  - Passwords are not stored in plain text.
- **Edge/Special Working Cases:**
  - Password hashing algorithm meets security standards (e.g., bcrypt).
- **Error Cases:**
  - Attempt to retrieve and display stored passwords should fail.
  
**FR 5: The system SHALL log user access and authentication attempts for security auditing.**
- **General Working Cases:**
  - Successful login attempts are logged with timestamp and user ID.
  - Failed login attempts are logged with timestamp and IP address.
- **Edge/Special Working Cases:**
  - Logs are maintained for a specified period.
- **Error Cases:**
  - Missing or incomplete log entries.
  - Logs are accessible only to authorized personnel.

#### Account Management (FR 3, FR 4, FR 23)

**FR 3: The system SHALL provide a user interface for account creation.**
- **General Working Cases:**
  - User can create an account with valid details (username, email, password).
  - Account creation confirmation message is displayed.
- **Edge/Special Working Cases:**
  - Account creation with optional profile information (address, phone number).
- **Error Cases:**
  - Duplicate username or email shows error message.
  - Weak password displays password strength feedback.
  
**FR 4: The system SHALL facilitate users in resetting their passwords through a secure and robust procedure.**
- **General Working Cases:**
  - User receives a password reset link via email.
  - User can reset password using the link within a specified timeframe.
- **Edge/Special Working Cases:**
  - Password reset link expires after a certain period.
- **Error Cases:**
  - Invalid or expired reset link displays an error message.
  - User cannot use old password as new password.

**FR 23: The system SHALL display a profile UI screen allowing users to view and edit their personal information.**
- **General Working Cases:**
  - User can view and update personal information (name, email, address).
  - Changes are saved and displayed correctly.
- **Edge/Special Working Cases:**
  - Updating profile picture functionality.
- **Error Cases:**
  - Invalid input (e.g., incorrect email format) shows validation messages.
  - Failed updates display error message.

#### HomePage (FR 9, FR 20, FR 21, FR 22)

**FR 9: The system SHALL provide butter smooth navigation flow.**
- **General Working Cases:**
  - Pages load within an acceptable timeframe.
  - No lag or delay during navigation.
- **Edge/Special Working Cases:**
  - Performance on various devices and browsers.
- **Error Cases:**
  - Broken links or dead-end pages.

**FR 20: The system SHALL provide a search engine for the products which is robust and efficient.**
- **General Working Cases:**
  - Search returns relevant products based on keywords.
  - Search results are displayed quickly.
- **Edge/Special Working Cases:**
  - Advanced search options (filters, sorting).
- **Error Cases:**
  - No results found message for invalid queries.
  - Slow search performance.

**FR 21: The system SHALL provide wide varieties of products.**
- **General Working Cases:**
  - Display a diverse range of products.
- **Edge/Special Working Cases:**
  - Categorization of products for easier browsing.
- **Error Cases:**
  - Missing product images or descriptions.

**FR 22: The system SHALL allow filtering of products based on the product categories, price, brand, etc.**
- **General Working Cases:**
  - Users can filter products by category, price, and brand.
- **Edge/Special Working Cases:**
  - Multiple filters applied simultaneously.
- **Error Cases:**
  - Filters not working or showing incorrect results.

#### Vendor Management (FR 6, FR 7, FR 10, FR 11, FR 14, FR 15, FR 26)

**FR 6: The system SHALL provide a list of local shop vendors.**
- **General Working Cases:**
  - Display a list of local vendors.
- **Edge/Special Working Cases:**
  - Vendors sorted by proximity or ratings.
- **Error Cases:**
  - Empty vendor list displays appropriate message.

**FR 7: The system SHALL provide a user interface for specific and user-selected vendor products and their services.**
- **General Working Cases:**
  - Display products and services offered by a selected vendor.
- **Edge/Special Working Cases:**
  - Display vendor-specific promotions or discounts.
- **Error Cases:**
  - Incorrect or missing product details.

**FR 10: The system SHALL provide a filter feature on the list of vendors.**
- **General Working Cases:**
  - Users can filter vendors by categories, ratings, location.
- **Edge/Special Working Cases:**
  - Multiple filters applied at once.
- **Error Cases:**
  - Filters not working or showing incorrect results.

**FR 11: The system SHALL work on subscription-based pricing for the vendors.**
- **General Working Cases:**
  - Display subscription plans for vendors.
- **Edge/Special Working Cases:**
  - Vendors can upgrade or downgrade subscription plans.
- **Error Cases:**
  - Incorrect pricing or subscription details.

**FR 14: The system SHALL include an Inventory Management System for the vendors.**
- **General Working Cases:**
  - Vendors can manage inventory levels.
- **Edge/Special Working Cases:**
  - Alerts for low stock levels.
- **Error Cases:**
  - Incorrect inventory updates.

**FR 15: The system SHALL include an order fulfilment process.**
- **General Working Cases:**
  - Orders move through stages (processing, shipped, delivered).
- **Edge/Special Working Cases:**
  - Bulk order processing.
- **Error Cases:**
  - Orders stuck in a particular stage.

**FR 26: The system SHALL provide a shipping tracking UI, facilitating vendors in tracking the delivery status of the orders.**
- **General Working Cases:**
  - Vendors can track shipping status of orders.
- **Edge/Special Working Cases:**
  - Real-time updates.
- **Error Cases:**
  - Incorrect tracking information.

#### Admin Functionality (FR 8)

**FR 8: The system SHALL provide a user interface for admin functionality.**
- **General Working Cases:**
  - Admin can manage users, vendors, and products.
- **Edge/Special Working Cases:**
  - Admin-specific reports and analytics.
- **Error Cases:**
  - Restricted access for non-admin users.

#### Product Management (FR 17, FR 18, FR 19)

**FR 17: The system SHALL provide a user interface for product description which is both minimalistic and descriptive.**
- **General Working Cases:**
  - Display product details, images, and descriptions.
- **Edge/Special Working Cases:**
  - Product reviews and ratings.
- **Error Cases:**
  - Missing or incorrect product information.

**FR 18: The system SHALL allow users to add required products to the cart.**
- **General Working Cases:**
  - Users can add products to the cart.
- **Edge/Special Working Cases:**
  - Adding multiple quantities of the same product.
- **Error Cases:**
  - Cart not updating correctly.

**FR 19: The system SHALL allow users to purchase products.**
- **General Working Cases:**
  - Users can complete the purchase process.
- **Edge/Special Working Cases:**
  - Applying discount codes or promotions.
- **Error Cases:**
  - Payment failures or errors.

#### Order and Delivery Management (FR 13, FR 24, FR 25, FR 12, FR 16)

**FR 13: The system SHALL have a delivery management system.**
- **General Working Cases:**
  - System manages delivery scheduling and tracking.
- **Edge/Special Working Cases:**
  - Handling multiple deliveries simultaneously.
- **Error Cases:**
  - Delivery details not updating correctly.

**FR 24: The system SHALL provide an order tracking UI, enabling users to monitor the status of their orders in

 real time.**
- **General Working Cases:**
  - Users can track order status.
- **Edge/Special Working Cases:**
  - Real-time updates.
- **Error Cases:**
  - Incorrect tracking information.

**FR 25: The system SHALL implement a secure and user-friendly checkout process, ensuring smooth transaction completion.**
- **General Working Cases:**
  - Users can complete the checkout process securely.
- **Edge/Special Working Cases:**
  - Applying discount codes or promotions.
- **Error Cases:**
  - Payment failures or errors.

**FR 12: The system SHALL include a Map Routing Mechanism.**
- **General Working Cases:**
  - Display route maps for deliveries.
- **Edge/Special Working Cases:**
  - Real-time route updates.
- **Error Cases:**
  - Incorrect routing information.

**FR 16: The system SHALL provide a payment gateway for order placement and billing.**
- **General Working Cases:**
  - Users can make payments through various methods.
- **Edge/Special Working Cases:**
  - Handling multiple payment gateways.
- **Error Cases:**
  - Payment gateway failures or errors.