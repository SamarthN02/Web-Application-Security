# Session Management Security

**Category:** Web Application Security  
**Focus:** Authentication and Session Management

## Overview

An exploration of web session management, focusing on session fixation, session hijacking and cookie-based authentication.

## Technical Concepts

- HTTP Sessions
- Session Identifiers
- Cookie-Based Authentication
- Session Fixation
- Session Hijacking
- Session Invalidation

## Security Testing Methodology

The following checks form part of the documented testing methodology:

1. Logout session invalidation across browser sessions.
2. Session cookie reuse after logout.
3. Session identifier uniqueness across independent logins.

## Tools Used

- Cookie Editor
- Web Browsers

## Security Recommendations

- Regenerate session identifiers after authentication.
- Enforce HTTPS.
- Configure Secure and HttpOnly cookie attributes.
- Apply appropriate SameSite policies.
- Implement server-side session invalidation.

## References

- [OWASP Session Fixation](https://owasp.org/www-community/attacks/Session_fixation)
- [OWASP Session Management Cheat Sheet](https://owasp.org/www-project-cheat-sheets/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP Session Hijacking](https://owasp.org/www-community/attacks/Session_hijacking_attack)
- [MDN HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
