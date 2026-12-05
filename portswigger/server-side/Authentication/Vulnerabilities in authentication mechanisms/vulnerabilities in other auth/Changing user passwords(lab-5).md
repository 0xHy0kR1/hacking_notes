# Changing User Passwords

## Key Concept
Password change functionality can be vulnerable to the same techniques used against normal login pages because both rely on validating usernames and current passwords.

## Potential Vulnerabilities
- **Unauthenticated access:** Password change functionality may be accessible without logging in as the victim.
    
- **Hidden field manipulation:** If the username is stored in a hidden request parameter, an attacker may modify it to target another user.
    
- **Username enumeration:** Differences in responses may reveal valid usernames.
    
- **Password brute-forcing:** Weak validation may allow attackers to brute-force current passwords.

## Testing Checklist
- Check whether password change works without authentication.
    
- Inspect requests for hidden username parameters.
    
- Modify the username to target another account.
    
- Test for username enumeration.
    
- Check for insufficient brute-force protection.

## Key Takeaway
Never trust hidden username fields or assume password change functionality is protected by authentication.

# Steps to solve lab - 
## Title - Password brute-force via password change
### Description - 
This lab's password change functionality makes it vulnerable to brute-force attacks. To solve the lab, use the list of candidate passwords to brute-force Carlos's account and access his "My account" page.
- Your credentials: `wiener:peter`
- Victim's username: `carlos`

1. With Burp running, log in and experiment with the password change functionality. Observe that the username is submitted as hidden input in the request.
	![[Password-brute-force-via-password-change-1.png]]

	![[Password-brute-force-via password-change-2.png]]

2. Notice the behavior when entering an incorrect current password. If both new password entries match, the account gets locked. However, if the two new password entries do not match, the website displays `Current password is incorrect`. When a valid current password is entered but the two new password entries do not match, the website displays `New passwords do not match`. We can use this difference in error messages to enumerate correct passwords.
### **Error Messages & Their Meaning**

| S.No. | Condition                                          | Website response                   |
| :---: | -------------------------------------------------- | ---------------------------------- |
|   1   | Wrong current password + matching new passwords    | Redirected back to the login page. |
|   2   | Wrong current password + different new passwords   | `Current password is incorrect`    |
|   3   | Correct current password + different new passwords | `New passwords do not match`       |

**Key takeaway:** The difference between these error messages can be used to identify the correct current password.

**Second Scenario** - 
![[Password-brute-force-via password-change-3.png]]

**Third Scenario** - 
![[Password-reset-poisoning-via-middleware-10.png]]

3. Enter your correct current password and two new passwords that do not match. Send this `POST /my-account/change-password` request to Burp Intruder.
![[Password-brute-force-via password-change-4.png]]

4. In Burp Intruder, change the `username` parameter to `carlos` and add a payload position to the `current-password` parameter. Make sure that the new password parameters are set to two different values. For example:
```js
username=carlos&current-password=§incorrect-password§&new-password-1=123&new-password-2=abc
```

5. In the **Payloads** side panel, enter the list of passwords as the payload set.
![[Password-brute-force-via password-change-5.png]]

6. Click **Settings** to open the **Settings** side panel, then add a grep match rule to flag responses containing `New passwords do not match`. Start the attack.
![[Password-brute-force-via password-change-6.png]]

7. When the attack finished, notice that one response was found that contains the `New passwords do not match` message. Make a note of this password.
![[Password-brute-force-via password-change-7.png]]
password --> 1111

8. In the browser, log out of your own account and lock back in with the username `carlos` and the password that you just identified.
9. Click **My account** to solve the lab.