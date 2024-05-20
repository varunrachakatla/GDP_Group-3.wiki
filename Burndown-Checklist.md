# Burndown Checklist

## Completed (Completely tested and working) 

1. The system SHALL provide a user interface for admin functionality. [Account](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/Account/AccountContainer.tsx)
1. the system SHALL work on subscription-based pricing for the vendors.[Subscription.spec.tsx](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Components/__tests__/Subscription.spec.tsx)
1. The system SHALL include Map Routing Mechanism [map](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Services/Location/__tests__/LocationService.spec.tsx)
1. The system SHALL provide a user interface for product description which is both minimalistic and descriptive.[PRodcard](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Components/__tests__/Prodcard.spec.tsx)
1. The system SHALL provide a shipping tracking UI, facilitating vendors in tracking the delivery status of the orders.[tracking](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Components/__tests__/OrderScreen.spec.tsx)
1. The system SHALL authenticate user credentials.[auth](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/LoginContainer/__tests__/LoginContainer.spec.tsx)


## Completed (Has tests but needs more tests or fixes) 

1. The system SHALL provide a user interface for specific and user-selected vendor products and their services[vendors](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/Vendors/__tests__/VendorContainer.spec.tsx)
1. The system SHALL provide a list of local shop vendors.[vendors](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/Vendors/__tests__/VendorContainer.spec.tsx)
1. The system SHALL have delivery Management System.[Orders](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/Order/__tests__/OrderContainer.spec.tsx)
1. The system SHALL include an Inventory Management System for the vendors.[Orders](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/Order/__tests__/OrderContainer.spec.tsx)
1. The system SHALL include order fulfilment process.[Orders](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/Order/__tests__/OrderContainer.spec.tsx)
1. The system SHALL provide a filter feature on the list of vendors.[vendors](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/Vendors/__tests__/VendorContainer.spec.tsx)
1. The system SHALL provide wide varieties of products[products](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/WelcomeContainer/__tests__/HomeContainer.spec.tsx)
1. The system SHALL offer an order tracking UI, enabling users to monitor the status of their orders in real time.[Orders](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/Order/__tests__/OrderContainer.spec.tsx)
1. The system SHALL provide a user interface for account creation.[Register Container](https://github.com/varunrachakatla/GDP_Group-3/blob/develop/Storegrab/src/Containers/RegisterContainer/__tests__/RegisterContainer.spec.tsx)

## Completed (Untestable)

1. The system SHALL allow users to purchase products.
1. The system SHALL facilitate users in resetting their passwords through a secure and robust procedure.
1. The system SHALL implement a secure and user-friendly checkout process, ensuring smooth transaction completion.
1. The system SHALL encrypt and securely store user passwords.
1. The system SHALL provide a payment gateway for order placement and billing

## Completed (Untested)

1. The system SHALL allow filtering of products based on the product categories, price, brand, etc.
1. The system SHALL display a profile UI screen allowing users to view and edit their personal information.
1. The system SHALL allow users to add required products to the cart.
1. The system SHALL provide a search engine for the products which is robust and efficient.
1. The system SHALL provide butter smooth navigation flow.
1. The system SHALL log user access and authentication attempts for security auditing.
## Uncompleted 

1. The system branding SHOULD be less compared to vendor branding.
1. The system SHOULD provide a specific vendor branding.
1. The system SHOULD implement multi-factor authentication for enhanced security.
1. The system SHOULD provide real-time feedback on the strength of user-created passwords.
1. User account options, including notification choices, SHOULD be customizable via the system.
1. The system SHOULD enable users to link their accounts with external authentication providers (e.g., Google, Facebook).
1. The system SHOULD send email notifications for critical account activities (e.g., password changes, account deactivation).
1. The system SHOULD offer a comprehensive admin dashboard for effective monitoring and management.
1. The system SHOULD incorporate a robust vendor management system to streamline vendor interactions and transactions.
1. The system SHOULD deploy an efficient order management system to ensure accurate and timely order processing.
1. The system MAY implement a biometric authentication feature for supported devices.
1. The system MAY provide users with the option to choose between light and dark themes in the user interface.
1. The system MAY offer a "Remember Me" functionality for convenient user login on trusted devices.
1. The system MAY allow users to export their account data in a downloadable format.
1. The system MAY integrate with third-party identity verification services for enhanced user verification.
1. The system MAY include saved vendor preferences.
1. The system MAY take the user's address and contact number for order fulfillment.
1. The system MAY incorporate automated recommendation algorithms based on user preferences and purchase history.
1. The system MAY include a live chat or messaging feature for customer support.
1. The system MAY utilize affiliate tracking and management tools for partners.
1. The system SHALL NOT include any ads.
1. Sensitive data, including credit card numbers, SHALL NOT be stored by the system in plain text.
1. Without express user authorization, the system SHALL NOT share user data with third parties.
1. The system SHALL NOT allow more than three consecutive failed login attempts within a five-minute window.


