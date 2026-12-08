# MOOC Cybersecurity project software - 5 flaws and their fixes

This Django-app is based on part2-13.sessionhijack -task, as it provides a good basis for the software. This is a simple "banking"-app where one can log in to their account and transfer money to other, within their account's amount of course. The fixes for these flaws are commented out inside the code. By making these commented changes to the files, the flaws are fixed.

### Initial adjustments:
1. Install new (enough) Python and Django (make sure they work together)
2. Unzip the file and copy the path of manage.py
3. Run the following lines:

```Powershell
python manage.py makemigrations
python manage.py migrate
python manage.py seed_demo
python manage.py runserver
```
`seed_demo` **resets** initial data and clears the log.

4. Open `http://127.0.0.1:8000/login/`.


### Accounts

| User | Password | Amount |
| --- | --- | ---: |
| bob | squarepants | 100 € |
| alice | redqueen | 250 € |
| patrick | asteroid | 42 € |
| admin | admin | No account |

Only admin has access to event history from `/audit/`.

The folder `Screenshots` contains relevant screenshots. Explanations for all photos are given in this readme.

## Overview on the five Flaws from OWASP 2021.

| OWASP 2021 | Where flaws? | What happens? |
| --- | --- | --- |
| **A01 Broken Access Control** | `server/pages/views.py`: `balanceView` and `transferView` | Bob can see Alice's amount by changing the `user`-parameter. The Transfer `from_user` comes from the client without checking the permission. |
| **A02 Cryptographic Failures** | `server/pages/models.py`: `Account.card_pin` | Card PIN is stored in the database as such. One can find it from the SQLite-database. |
| **A03 Injection** | `server/pages/views.py`: `searchView` | `username` can be used to get data with SQL-Injection. |
| **A07 Identification and Authentication Failures** | `server/config/simplesession.py`: `server/config/settings.py` | Session ID is accessible and easily iterated (`session-0`, `session-1`, etc.). |
| **A09 Security Logging and Monitoring Failures** | `server/pages/views.py` and `/login/` | Event history is not working, no `AuditEvent`-logs. Admin's `/audit/` remains empty. |

### Examples for demonstrating vulnerabilities

- A01: Log in as Bob and open `/balance/?user=alice`.
- A01: In browser's developer tools, change the hidden `from_user` field in Bob's transfer form to `alice`.
- A02: Run `python manage.py shell`, then execute
`from server.pages.models import Account` and
`print(list(Account.objects.values_list('user__username', 'card_pin')))`.
- A03: Enter `' OR 1=1 --` into the customer search field.
- A07: Modify `sessionid` cookie using browser's developer tools -> application.
- A09: Perform a transfer and an unsuccessful login attempt, then access `/audit/` as an administrator.

## Flaw A01 - Broken Access Control

Sources of flaw:

Index.html:
https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/pages/templates/pages/index.html#L33-L39

and views.py:
balanceView:
https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/pages/views.py#L34-L46

transferView:
https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/pages/views.py#L64-L91

Users can see other users’ bank balance by changing the user-parameter in url directly. The access control is not done on server-side. These flaws are found in index.html and views.py. 

In `index.html`, the server should determine the sender by using request.user, not the client side. Hence, the fix is to remove `from_user` -input from line 39 (in index.html). Now one cannot change the `from_user`-value via browser's developer tools. Following fixes with `transferView` is related to this. 

In `views.py`, both `balanceView`- and `transferView`-functions need fixes. First `balanceview`: By changing the line 36 with commented line 39, the user cannot see others’ balances anymore with url-hacking ( = .../balance/?=user=otheruser). By replacing line 42 with commented line 46 the user can only access their own account. Changes to `transferView`: The sender account is determined by client side at line 66. By replacing this with commented line 70 fixes the issue. In addition, line 87 has a flaw that doesn't ensure the account is user's own. By replacing it with commented line 91 fixes it by ensuring that only an authenticated user can access the view. After these fixes one cannot access other's balance via url or developer tools.

Relevant screenshots: "A01 Logged in as Bob" shows the initial state when Bob has signed in to his account. When logged in, Bob can type ".../balance/?user=alice" into url and get the view that is seen with screenshot "A01 Access to Alice's balance via Bob's account". After doing the fixes, the hacking doesn't work anymore, as seen on from the screenshot "A1 Trying to view Alice's balance after fixes".

## Flaw A02 - Cryptographic Failures

Sources:

seed_demo.py:
https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/pages/management/commands/seed_demo.py#L35-L44
(as well as uncomment the line 9!)

models.py:
https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/pages/models.py#L9-L16

Screenshot `A02 PIN accessed via powershell` demonstrates the initial flaw before fixes are applied.

The application stores users' four-digit card PINs directly in the database without cryptographic protection. Anyone with access to the database can read these PINs. In `models.py`, the card_pin field has a maximum length of four characters and is used to store the original PIN. In `seed_demo.py`, the PIN is inserted directly into the database using defaults={'balance': balance, 'card_pin': pin}.

In `models.py`, replacing the existing card_pin field at line 11 with the commented version at line 16 that supports longer password hashes. In `seed_demo.py`, import Django's make_password function (line 9) and replace the vulnerable database insertion (line 40) with the commented version (line 44) using make_password(pin). This ensures that PINs are hashed before storage rather than saved as plaintext. The database schema must then be migrated, and the existing plaintext PINs must be replaced.

After these fixes, one cannot acquire PINs via powershell, as seen from the screenshot "A02 Shell-view after fixes".

## Flaw A03 Injection

Source:

https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/pages/views.py#L125-L141

The customer search function uses raw SQL and inserts the user's input directly into the query string. The vulnerable code is between lines 129 and 133. Because the input is not parameterized, a user can manipulate the SQL query by entering SQL syntax into the search field. By entering "' OR 1=1 --", one can modify the query's condition and return other usernames instead of only the requested account.

The fix is to replace these lines with commented lines from 138 to 141. The username is now passed to the database as a parameter rather than being directly concatenated into the SQL statement. This prevents the input from being interpreted as executable SQL code.

The initial vulnerability can be seen at the screenshot "A03 SQL Injection" and the result after fixes at "A03 View after fix". 

## Flaw A07 Identification and Authentication Failures

Sources:

[server/config/simplesession.py](https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/config/simplesession.py#L4-L19)

[server/config/settings.py](https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/config/settings.py#L55-L59)

The application uses a custom session engine that generates predictable session identifiers such as session-0, session-1, and session-2. This is an authentication vulnerability because an attacker can easily guess another user's session ID and impersonate that user without knowing their password. This generator is the page `simplesession.py`.

The vulnerability can be demonstrated by logging in to Bob's account with Edge and into Alice's account with Chrome. The Screenshot `A07 Predictable sessionid` shows the situation where both accounts are logged into, with developer view (F12 showing the 'application'-site). As these sessions are currently running, one can for example double click Bob's side of developer view, and change the sessionid from value 'session-0' to 'session-1'. Now, typing 'http://127.0.0.1:8000/balance/' as url, Bob can see Alice's balance. 

The fix is to replace the vulnerable SESSION_ENGINE setting in `server/config/settings.py` line 57 with the commented, secure version at line 59. This line 59 is Django's standard session engine that generates unpredictable session id's instead of 0,1,2,.. that the previous generator did. This makes guessing another user's session ID practically impossible.

To make sure the old session id's do not stay after making the fixes, run following line at shell:

`python manage.py shell -c "from django.contrib.sessions.models import Session; Session.objects.all().delete()"`

The fixed/cryptographed sessionIDs can be seen from the screenshot "A07 SessionIDs after fix".

## Flaw A09  Security Logging and Monitoring Failures

Sources:

[server/pages/views.py: login endpoint Line 16](https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/pages/views.py#L13-L24)

[server/pages/views.py: transferView Line 109] (https://github.com/NikoRon/project/blob/16920ffd660ebee7fbf3f2bb3c3aa3157d86b3f5/server/pages/views.py#L103-L109)

The app doesn't record money transfers or failed login attempts in the audit log. Although an AuditEvent model and an administrator-only event history page are implemented, these security-relevant events are not saved to the database (This is a security monitoring vulnerability because administrators cannot reliably review suspicious financial activity or investigate repeated unsuccessful authentication attempts using the application's audit history). This initial state after events can be seen from screenshot `A09 Event logger not logging`.

To demonstrate the issue, log in as Bob and transfer 10 EUR to Alice. Log out and attempt to log in using an incorrect password. Then log in as the administrator and open /audit/. The page displays "No events" because neither the successful transfer nor the failed login attempt was recorded.

To fix the flaw, In `server/pages/views.py`, a commented fix (line 109 onwards) uses AuditEvent.objects.create() to record successful transfers. The audit entry should be created inside the same database transaction as the balance changes. Another commented fix (line 16 onwards) connects to Django's user_login_failed signal to record unsuccessful authentication attempts. After enabling these fixes, the administrator's log-page works. The records identify the event type, username and timestamp, with additional transaction details. The event-view after fixes can be seen at screenshot "A09 Event History after fixes".