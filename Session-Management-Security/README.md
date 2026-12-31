# Web Session Management Security Assessment

**Category:** Web Application Security  
**Focus:** Authentication and Session Management  
**Assessment Type:** Session and Cookie Security Analysis  
**Tools Used:** Cookie Editor, Web Browsers

---

## 1. Overview

This project explores web session management and the security mechanisms used by web applications to maintain authenticated user sessions.

The assessment focuses on understanding session identifiers, cookie-based authentication, session fixation, session hijacking and session invalidation.

Practical checks were performed to examine session behaviour across separate browser sessions, particularly during logout and subsequent authentication activities.

## 2. Target Information

| Attribute | Details |
|---|---|
| Target Application | Withheld |
| Application URL | Not disclosed |
| Testing Environment | Web Browser |
| Tools | Cookie Editor |
| Assessment Focus | Session Management |

Target-identifying information has intentionally been withheld to respect privacy and avoid unnecessary disclosure.

No authentication credentials, actual session identifiers or sensitive cookie values are included in this documentation.

## 3. Technical Background

### 3.1 HTTP Sessions

HTTP is a stateless protocol, meaning individual requests are independent by default.

Web applications use sessions to maintain user state across multiple requests, such as keeping a user authenticated after login.

### 3.2 Session Identifier

A session identifier is a unique value associated with a user's session.

It allows the application to recognise subsequent requests as belonging to an existing session.

If an unauthorised person obtains a valid session identifier, they may be able to access the associated authenticated session.

### 3.3 Cookies

Cookies are small pieces of data stored by the browser and sent to the relevant web server with subsequent requests.

Applications commonly use cookies to store session identifiers.

Important cookie security attributes include:

- **Secure:** Restricts cookie transmission to secure HTTPS connections.
- **HttpOnly:** Prevents JavaScript from accessing the cookie.
- **SameSite:** Controls when cookies are sent with cross-site requests.
- **Expiry:** Determines how long a cookie remains available to the browser.

## 4. Common Session-Management Risks

### 4.1 Session Fixation

Session fixation is a vulnerability in which an application fails to issue a new session identifier after authentication.

An attacker who already knows or controls a session identifier may attempt to exploit this behaviour.

**Recommended Mitigations:**
- Regenerate session identifiers after successful authentication.
- Invalidate previous session identifiers.
- Regenerate identifiers after privilege changes.

### 4.2 Session Hijacking

Session hijacking occurs when an unauthorised party obtains and uses a valid authenticated session identifier.

This can allow access to an existing authenticated session without knowing the user's password.

**Recommended Mitigations:**
- Enforce HTTPS.
- Protect session cookies using appropriate security attributes.
- Implement session expiration.
- Invalidate sessions server-side during logout.
- Use secure session lifecycle management.

### 4.3 Difference Between Session Fixation and Session Hijacking

| Session Fixation | Session Hijacking |
|---|---|
| Involves exploiting a session identifier known before authentication. | Involves obtaining and using an existing valid session identifier. |
| Focuses on failure to regenerate the session identifier. | Focuses on unauthorised use of an authenticated session. |
| Prevention includes session ID regeneration after login. | Prevention includes cookie protection and session invalidation. |

## 5. Tools Used

**Cookie Editor**

Used to inspect and manage browser cookies during the documented testing activities.

**Web Browsers**

Used to create separate browser sessions, observe cookie behaviour and examine session-related changes.

## 6. Security Testing Methodology

Three checks were performed to understand session lifecycle behaviour.

### Test 1: Logout Session Invalidation Across Browsers

**Objective:** Examine whether an existing session remains valid after logout from another browser session.

**Methodology:**
1. Log in to the application using the first browser.
2. Identify the relevant session cookie using Cookie Editor.
3. Use a controlled second browser session to examine the session behaviour.
4. Log out from the first browser.
5. Refresh the second browser session and observe whether the application still recognises the session.

**Expected Security Behaviour:**

The application should invalidate the relevant authenticated session according to its logout and session-management policy.

### Test 2: Session Cookie Reuse After Logout

**Objective:** Understand whether a previously recorded session cookie remains valid after logout.

**Methodology:**
1. Log in using a controlled account.
2. Identify the relevant session cookie.
3. Preserve the cookie information privately for the test.
4. Log out from the application.
5. Examine whether the previously recorded session remains accepted in the controlled test environment.

**Expected Security Behaviour:**

A session that has been invalidated server-side should no longer provide authenticated access after logout.

### Test 3: Session Identifier Uniqueness

**Objective:** Examine whether separate login sessions receive distinct session identifiers.

**Methodology:**
1. Log in to the application using the first browser session.
2. Record the session identifier privately.
3. Establish a separate login session.
4. Compare the session identifiers generated during the two logins.

**Expected Security Behaviour:**

Independent authenticated sessions should receive distinct session identifiers. These identifiers should also be sufficiently random and unpredictable.

## 7. Assessment Observations and Results

The three checks were performed to examine session invalidation, cookie reuse and session identifier uniqueness.

**Overall Result:** No confirmed session-management vulnerabilities were identified during the checks performed.

| Test | Assessment Area | Outcome |
|---|---|---|
| Test 1 | Logout Session Invalidation | No issue observed during the test |
| Test 2 | Cookie Reuse After Logout | No issue observed during the test |
| Test 3 | Session Identifier Uniqueness | No issue observed during the test |

These results are limited to the specific checks performed and do not establish that the application is free from all session-management vulnerabilities.

## 8. Secure Session Management Practices

The following practices help improve session security:

- Generate unpredictable session identifiers.
- Regenerate session identifiers after authentication.
- Invalidate previous session identifiers.
- Configure Secure, HttpOnly and SameSite cookie attributes appropriately.
- Enforce HTTPS.
- Implement suitable session expiration policies.
- Perform server-side session invalidation during logout.

## 9. Scope and Limitations

This assessment focused on three session-management validation areas:

- Logout session invalidation.
- Session cookie reuse after logout.
- Session identifier uniqueness across independent logins.

The assessment provided practical exposure to browser-based cookie inspection and session lifecycle testing.

Session fixation and session hijacking were studied as security concepts. The three validation checks should not be interpreted as comprehensive tests for either vulnerability.

Comparing session identifiers can establish whether they differ, but does not independently establish their randomness or unpredictability.

No claim is made that the application is completely secure.

## 10. Responsible Testing Statement

Testing was limited to controlled account activity and the stated assessment scope.

Target-identifying information and sensitive authentication data have intentionally been excluded from this public documentation.

No actual session identifiers, credentials or authentication cookie values are disclosed.

Active testing activities should only be performed within an authorized testing scope.

## 11. Key Learnings

Through this assessment, I developed a better understanding of:

- How HTTP sessions maintain authenticated user state.
- How session identifiers are used in cookie-based authentication.
- The security differences between session fixation and session hijacking.
- How logout and session invalidation affect authenticated sessions.
- How cookie attributes contribute to session security.
- The importance of documenting test observations without making unsupported vulnerability claims.

## 12. References

1. [OWASP – Session Fixation](https://owasp.org/www-community/attacks/Session_fixation)
2. [OWASP – Session Management Cheat Sheet](https://owasp.org/www-project-cheat-sheets/cheatsheets/Session_Management_Cheat_Sheet.html)
3. [OWASP – Session Hijacking](https://owasp.org/www-community/attacks/Session_hijacking_attack)
4. [MDN – HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

---

**Project:** Web Application Security  
**Topic:** Session Management Security
