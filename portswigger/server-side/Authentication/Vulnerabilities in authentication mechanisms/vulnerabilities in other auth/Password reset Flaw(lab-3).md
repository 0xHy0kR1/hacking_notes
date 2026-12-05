---
tags:
  - web-security
  - authentication
  - password-reset
source: PortSwigger Web Security Academy
---

# Resetting user passwords
- Users forget passwords, so a reset feature is needed
- Normal password auth is impossible here, so the site must verify identity another way
- Reset functionality is **inherently dangerous** and must be implemented securely
- Implementations vary in how vulnerable they are

## Sending passwords by email
- A site should **never** be able to send the current password (it should be hashed anyway)
- Some sites generate a **new password** and email it
- Persistent passwords over insecure channels = bad idea
- Safe only if:
  - The password expires very quickly, **or**
  - The user changes it again immediately
- Otherwise vulnerable to **MITM attacks**
- Email is not secure:
  - Inboxes are persistent and not built for confidential data
  - Inboxes sync across devices over insecure channels 

## Resetting passwords using a URL
- More robust: email a **unique URL** to a reset page

### Weak implementation: guessable parameter

```
http://vulnerable-website.com/reset-password?user=victim-user
```

- Attacker changes `user` to any known username
- Lands on the reset page for an arbitrary user and may set a new password

### Better implementation: high-entropy token

```
http://vulnerable-website.com/reset-password?token=a0ba0d1cb3b63d13822572fcff1a241895d893f659164d4cc550b421ebdd48a8
```

- The URL should give **no hint** about which user it resets
- On visit, the backend checks that the token exists and which user it belongs to
- The token should **expire quickly** and be **destroyed after use**

### Vulnerability: token not re-validated on submit
- Some sites validate the token only when the form is **loaded**, not when it is **submitted**
- Attack:
  1. Visit the reset form from your **own** account
  2. **Delete the token** from the request
  3. Submit it to reset an **arbitrary user's** password

## Quick checklist (PNPT)
- [ ] Is the `user`/`username` parameter in the reset URL changeable?
- [ ] Is the token predictable or low-entropy?
- [ ] Is the token validated again on form submit?
- [ ] Does the token expire, and is it single-use?
- [ ] Is a plaintext password sent by email?

# Steps to solve lab
## Title - Password reset broken logic
### DESCRIPTION - 
This lab's password reset functionality is vulnerable. To solve the lab, reset Carlos's password then log in and access his "My account" page.

- Your credentials: `wiener:peter`
- Victim's username: `carlos`

1. With Burp running, click the **Forgot your password?** link and enter your own username.
![[brute-forcing-a-stay-logged-in-offline-8.png]]

![[Password-reset-broken-logic-1.png]]

2. Click the **Email client** button to view the password reset email that was sent. Click the link in the email and reset your password to whatever you want.
![[Password-reset-broken-logic-2.png]]

3. In Burp, go to **Proxy > HTTP history** and study the requests and responses for the password reset functionality. Observe that the reset token is provided as a URL query parameter in the reset email. Notice that when you submit your new password, the `POST /forgot-password?temp-forgot-password-token` request contains the username as hidden input. Send this request to Burp Repeater.
![[Password-reset-broken-logic-3.png]]

4. In Burp Repeater, observe that the password reset functionality still works even if you delete the value of the `temp-forgot-password-token` parameter in both the URL and request body. This confirms that the token is not being checked when you submit the new password.
![[Password-reset-broken-logic-4.png]]

5. In the browser, request a new password reset and change your password again. Send the `POST /forgot-password?temp-forgot-password-token` request to Burp Repeater again.

6. In Burp Repeater, delete the value of the `temp-forgot-password-token` parameter in both the URL and request body. Change the `username` parameter to `carlos`. Set the new password to whatever you want and send the request.
![[Password-reset-broken-logic-5.png]]

![[Password-reset-broken-logic-6.png]]

7. In the browser, log in to Carlos's account using the new password you just set. Click **My account** to solve the lab.
