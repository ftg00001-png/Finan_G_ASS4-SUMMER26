# Assignment 4 Write-up

## V1 SQL Injection

### problem?

The login and search pages used user input to build SQL queries. An attacker could change the SQL query and log in without a password or view information from the database.

### How I fixed it

I replaced the SQL queries with parameterized queries using `?` placeholders. This makes the database treat user input as data instead of SQL commands.


## V2 Stored XSS

### problem?

The application showed user comments without making them safe first. This allowed an attacker to add JavaScript code that ran when other users opened the page. The script could send the user's session cookie to the attacker, which could let the attacker log in as that user.

### How I fixed it

I used the `esc()` function to escape user comments before showing them on the page. I also added a Content Security Policy (CSP) header and made the session cookie `HttpOnly`.

## V3 CSRF

### problem?

The transfer page trusted only the user's session cookie. Another website could send a transfer request without the user's permission.

### How I fixed it

I created a CSRF token for each session, added the token to the transfer form, and checked it before allowing a transfer. I also changed the session cookie to use `SameSite='strict'` to help stop cross-site requests.
