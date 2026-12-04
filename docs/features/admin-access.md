# Admin access and password recovery

## What this feature does

Only a signed-in Supabase user whose **user ID** is registered as a platform administrator can enter the console. A valid email/password by itself is not enough. The login screen also lets an administrator request a recovery email and reset their password with either the email link or a recovery code.

## Where the code lives

- Route selection and protected console: [src/App.jsx](../../src/App.jsx)
- Sign-in and request-recovery UI: [src/pages/Login.jsx](../../src/pages/Login.jsx)
- Recovery link/code verification and password update: [src/pages/ResetPassword.jsx](../../src/pages/ResetPassword.jsx)
- Auth checks and Supabase Auth calls: [src/lib/supabaseClient.js](../../src/lib/supabaseClient.js)
- Password rules: [src/lib/passwordPolicy.js](../../src/lib/passwordPolicy.js)
- Shared password input: [src/components/PasswordField.jsx](../../src/components/PasswordField.jsx)

## Libraries

- **React** hooks manage the form, loading, and error states.
- **React Router** handles navigation and redirects.
- **Supabase Auth** checks credentials, sessions, recovery tokens, and password updates.

## Business flow

1. The login form sends the trimmed email and password to Supabase.
2. After Supabase authenticates the user, the app checks `platform_admins` using the authenticated user's ID (first via the `is_platform_admin` RPC, then a table lookup for older database setups).
3. If the check fails, the app immediately signs that user out and displays an access-denied message.
4. Protected routes re-check the current session and administrator status. Signed-out or unauthorized users are sent to `/login`.
5. Password recovery requests send a Supabase email link to `/reset-password`. On that route, the app recognizes recovery links/codes, verifies the recovery session, applies password rules, updates the password, and checks that the updated account is still a platform administrator.
6. Only the email address—not the password—is saved when “Remember my email” is selected.

## Code excerpt

The administrator check is tied to the authenticated user ID. Non-admin accounts do not keep an authenticated session:

```js
const userId = data?.user?.id;
const isSuperAdmin = await verifyPlatformAdmin(userId);

if (!isSuperAdmin) {
  await supabase.auth.signOut();
  return {
    data: null,
    error: new Error('Access denied: Your account is not registered as a platform administrator.'),
  };
}
```

Find the complete flow in [`signInSuperAdmin`](../../src/lib/supabaseClient.js) and the route gate in [src/App.jsx](../../src/App.jsx).

## Password policy

New/reset passwords must be at least 12 characters, within the 72-byte bcrypt limit, not a single repeated character, and not one of the common/predictable passwords rejected by `passwordPolicyError`. This policy applies to resets, not sign-in, so existing accounts can still log in.

## Configuration

The Supabase client reads `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. Without both, the client is unavailable and authentication cannot complete. Recovery email redirects to the current app origin at `/reset-password`.
