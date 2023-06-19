## User Registration and Authentication

1. **As a new user, I want to sign up for the service using my Google account so that I can quickly access the system without creating a new account.**

    Acceptance Criteria:
    - The sign-up page should provide an option to sign up with a Google account.
    - Clicking on the "Sign Up with Google" button should initiate the Google Sign-In process.
    - Upon successful authentication, the user should be redirected to the application's home page with an unverified user status.

2. **As a new user, I want to create an account by providing my email address and password so that I can have a personalized account within the service.**

    Acceptance Criteria:
    - The sign-up page should provide input fields for the user's email address and password.
    - Upon submitting the sign-up form, the application should validate the provided information (e.g., the password should have a minimum length of 8 characters, and the email should include a name, the @ symbol, and a domain name. Verify that the name part contains at least one character and doesn't start or end with a dot).
    - The email address register is not in the system.
    - If the information is valid, the application should create a new user account with the provided email address and password.
    - After successful account creation, the user should be redirected to the application's home page with an unverified user status.

3. **As a new user, I want to receive a verification email after signing up to confirm my email address and activate my account.**
    
    Acceptance Criteria:

    - After successful account creation, the application should send a verification email to the user's provided email address.
    - The email should contain a verification link or token.
    - Clicking on the verification link should redirect the user to a verification page.
    - The verification email should contain the following information:
        - Subject: Account Verification
        - Body:
            ```
            Hello,

            Thank you for signing up for our service! To activate your account, please click on the following link:

            [Activation Link]

            If you did not create an account, please ignore this email.

            Best regards,

            Doc Extractor
            ```

4. **As a user, I want to be able to click on the verification link in the email to verify my account and gain access to the system.**

    Acceptance Criteria:
    - The verification link should be valid for a specific period, such as 24 hours.
    - After receiving the verification email, the user should be able to click on the provided verification link.
    - If the verification link is clicked within the valid period, the user's account should be successfully verified.
   - Upon successful verification, the user should gain access to the system and be able to home page.
   - If the verification link is clicked after the valid period, the user should be notified that the link has expired and instructed to request a new verification link.

5. **As a user, I want to be able to reset my password in case I forget it, so that I can regain access to my account.**

6. **As a user, I want my password to be securely stored and transmitted, ensuring the confidentiality and integrity of my information.**

7. **As a user, I want to be able to update my profile information, such as my name, profile picture, and contact details, to keep my account information up to date.**

8. **As a user, I want to have control over my account settings, such as privacy preferences and notification settings, to customize my experience with the service.**

9. **As a user, I want the option to deactivate or delete my account if I no longer wish to use the service.**

10. **As a user, I want to have a seamless and secure experience throughout the authentication process, ensuring the protection of my personal information.**

These user stories capture the main functionalities and actions that users would expect when interacting with the user registration and authentication features of the system. They provide a user-centered perspective and can serve as a starting point for further refinement and development of the system.