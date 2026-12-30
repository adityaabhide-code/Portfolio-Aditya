# Reset Your Account Password

Follow these steps if you forgot your password or your current password has expired.

## Steps
1. Go to the sign-in page and select **Forgot Password**.
2. Enter your work email address and select **Send Reset Link**.
3. Open the reset email and select **Reset Password**.
4. Enter a new password, confirm it, and select **Save**.
## Process Flow

```mermaid
flowchart TD
    A[User selects Forgot Password] --> B[Enters registered email]
    B --> C{Account exists?}
    C -->|Yes| D[System sends reset link]
    C -->|No| E[Display generic message]
    D --> F[User sets new password]
    F --> G[Sign in with new password]
```
