- If the URL in the reset email is generated dynamically, this may also be vulnerable to password reset poisoning.
- In this case, an attacker can potentially steal another user's token and use it to change their password.

# Steps to solve lab
## Title - Password reset poisoning via middleware
### Deascription - 
This lab is vulnerable to password reset poisoning. The user `carlos` will carelessly click on any links in emails that he receives. To solve the lab, log in to Carlos's account. You can log in to your own account using the following credentials: `wiener:peter`. Any emails sent to this account can be read via the email client on the exploit server.

1. With Burp running, investigate the password reset functionality. Observe that a link containing a unique reset token is sent via email.
![[Password-reset-poisoning-via-middleware-1.png]]

![[Password-reset-poisoning-via-middleware-3.png]]

2. Send the `POST /forgot-password` request to Burp Repeater. Notice that the `X-Forwarded-Host` header is supported and you can use it to point the dynamically generated reset link to an arbitrary domain.
![[Password-reset-poisoning-via-middleware-2.png]]

![[Password-reset-poisoning-via-middleware-4.png]]


3. Go to the exploit server and make a note of your exploit server URL.
4. Go back to the request in Burp Repeater and add the `X-Forwarded-Host` header with your exploit server URL:
    
```js
X-Forwarded-Host: YOUR-EXPLOIT-SERVER-ID.exploit-server.net
```

![[Password-reset-poisoning-via-middleware-5.png]]

5. Change the `username` parameter to `carlos` and send the request.
6. Go to the exploit server and open the access log. You should see a `GET /forgot-password` request, which contains the victim's token as a query parameter. Make a note of this token.
![[Password-reset-poisoning-via-middleware-6.png]]

![[Password-reset-poisoning-via-middleware-7.png]]

7. Go back to your email client and copy the valid password reset link (not the one that points to the exploit server). Paste this into the browser and change the value of the `temp-forgot-password-token` parameter to the value that you stole from the victim.
![[Password-reset-poisoning-via-middleware-8.png]]

![[Password-reset-poisoning-via-middleware-9.png]]

8. Load this URL and set a new password for Carlos's account.
9. Log in to Carlos's account using the new password to solve the lab.
username - carlos
password - toor

