# Password Reset Poisoning

## Key Concept

An attacker manipulates a vulnerable website into generating a password reset link pointing to a domain they control. When the victim clicks the link, their password reset token is sent to the attacker's server.

## How Password Reset Works
1. User submits a password reset request using their username or email.
    
2. Website generates a unique, temporary, high-entropy reset token.
    
3. Website sends an email containing a reset link with the token as a URL parameter.
    
4. User opens the link, and the website validates the token.
    
5. User sets a new password, and the token is destroyed.

## Attack Flow
1. Attacker submits a password reset request for the victim.
    
2. Intercepts the request and modifies the `Host` header to an attacker-controlled domain (e.g., `evil-user.net`).
    
3. Website generates a reset email containing the attacker's domain and the victim's valid reset token.
    
4. Victim clicks the link, sending the token to the attacker's server.
    
5. Attacker uses the stolen token on the legitimate website to reset the victim's password and access their account.

## What to Test
- Check whether the reset link is dynamically generated using the `Host` header.
    
- Modify the `Host` header to an attacker-controlled domain.
    
- Check whether the generated reset link contains the attacker's domain.
    
- Check whether the victim's reset token can be captured through the attacker-controlled domain.

## Additional Note

Even if the reset link cannot be controlled, the `Host` header may sometimes be used to inject HTML into sensitive emails.
- Email clients typically don't execute JavaScript.
    
- Other HTML injection techniques, such as dangling markup attacks, may still work.

## Key Takeaway
**Password Reset Poisoning = Host Header Manipulation + Reset Token Theft + Account Takeover.**

