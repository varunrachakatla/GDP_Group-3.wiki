# Functional Requirements for Storegrab

## General Requirements:

1. The system **SHALL** authenticate user credentials.
2. The system **SHALL** encrypt and securely store user passwords.
3. The system **SHALL** provide a user interface for account creation.
4. The system **SHALL** facilitate users in resetting their passwords through a secure and robust procedure.
5. The system **SHALL** log user access and authentication attempts for security auditing.
6. The system **SHALL** provide a list of local shop vendors.
7. The system **SHALL** provide a user interface for a specific and user selected vendor products and their services.
7. The system **SHALL** provide a user interface for admin functionality.
8. The system **SHALL** provide butter smooth navigation flow.
9. the system **SHALL** provide a filter feature on the list of vendors.
10. The system branding **SHOULD** be less compared to vendor branding.
11. The system **SHOULD** provide a specific vendor branding.
12. The system **SHOULD** implement multi-factor authentication for enhanced security.
13. The system **SHOULD** provide real-time feedback on the strength of user-created passwords.
14. User account options, including notification choices, **SHOULD** be customizable via the system.
15. The system **SHOULD** enable users to link their accounts with external authentication providers (e.g., Google, Facebook).
16. The system **SHOULD** send email notifications for critical account activities (e.g., password changes, account deactivation).

## Additional Features:

17. The system **MAY** implement a biometric authentication feature for supported devices.
18. The system **MAY** provide users with the option to choose between light and dark themes in the user interface.
19. The system **MAY** offer a "Remember Me" functionality for convenient user login on trusted devices.
20. The system **MAY** allow users to export their account data in a downloadable format.
21. The system **MAY** integrate with third-party identity verification services for enhanced user verification.
22. The system **MAY** include Inventory Management System for the vendors.
23. The system **May** include Map Routing Mechanism.
24. The system **May** include saved vendor preferences.
25. The system **May** have delivery Management System.

## Negative Requirements:

26. Sensitive data, including credit card numbers, **SHALL NOT** be stored by the system in plain text.
27. Without express user authorization, the system **SHALL NOT** share user data with third parties.
28. The system **SHALL NOT** allow more than three consecutive failed login attempts within a five-minute window.
