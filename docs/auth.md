# Authentication

## Login 
- Use Supabase Auth with email and password.
- Sign in using 'supabase.auth.signInWithPassword()'.
- Sign out using 'supabase.auth.signOut()'.

## Account Creation

- Disable public sign-up in Supabase.
- Administrators invite users through the Supabase Dashboard.
- Invited users set their passwords through the invitation flow.
- Restrict CMS access to an email allowlist.

## Token Handling 

- Obtain the access token from the Supabase session.
- Include the current access token in every protected API request:
  
  'Authorization: Bearer <access_token>'

- Redirect users to the login page if the session expires and cannot be refreshed.
 
## Backend Verification

Implement reusable authentication middleware in Express.

1. Extract the token from the Authorization header.
2. Verify the token using 'supabase.auth.getUser(token)'.
3. Check the verified user's email against the email allowlist.
4. Continue to the requested endpoint if both checks pass.

Apply the middleware to all protected CMS endpoints.

## Error Handling

- '401 Unauthorized': Missing, invalid, or expired token.
- '403 Forbidden': Authenticated user is not on the email allowlist.

## Security

- Keep the email allowlist on the backend.
- Store sensitive credentials in server-side environment variables.
- Never expose the Supabase service role key to the frontend.
- Prevent unauthorized database writes while preserving public read access for the main website.
