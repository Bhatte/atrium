# Week 2 security requirements

Your name:Salman	
Date:28 Nov 2026

Fill this in as you work, rather than at the end. Where you are unsure, write
that you are unsure and say why. A sentence you can support is worth more than a
confident one you cannot.

---

## 1. What this application is

Atrium is a small internal staff portal where signed-in employees can look up
colleagues, read shared documents such as the expense claim form and supplier
register, and update their own profile details. It stores two kinds of data:
staff accounts (name, username, email, department, role, a short bio and a
hashed password) and shared documents, each owned by a member of staff. There
are two account types: ordinary members such as Alice and Bob, and
administrators such as Morgan, who also see a page listing every staff account.
Anyone who is not signed in only sees the login page.

## 2. What is worth protecting

Four assets. For each one, say what it is and what it would cost if it were seen,
changed or unavailable. Write the cost so that somebody outside the team could
understand it.

| Asset | What it costs if this goes wrong |
|---|---|
| Staff sign-in accounts (users table, /login) | If someone else can sign in as Bob Keane, everything they do in Atrium looks like Bob did it: reading Finance documents, changing his profile. Nobody can tell afterwards that it wasn't him. |
| Staff contact details on profiles (/profile, shown in the Directory) | If Bob's email is changed to an outside address, colleagues who look him up will send purchase orders and expense queries to a stranger, and Finance won't know those messages never reached him. |
| Administrator access and the staff account list (/admin/users, role column) | If an ordinary member can see every username and role, they know exactly which account has admin access and is worth going after. If a member can make themselves an admin, they control every staff account. |
| Supplier register (/resources/2) | A former employee whose account was never removed could still read every approved supplier, contract end date and named contact, and pass it to a competing supplier before a renewal. |

## 3. The requirements

1. Atrium's session cookie must be marked HttpOnly and SameSite, and the session secret must not be written into the source code (it is currently in src/config/session.js), so that nobody can sign in as a colleague without that colleague's password.
2. A signed-in member may change only their own email, department and bio. Saving the form on /profile must never change another colleague's record, whatever values the form sends.
3. Only colleagues with the admin role may see the staff account list, whether through the Administration page (/admin/users) or the data address behind it (/api/admin/users). A member who asks for either must be refused and shown no account details.
4. When a colleague's account is removed from the users table, their existing session must stop working: their next request to any page must send them to /login.

**Which of these did you write yourself, and which started as a draft from your assistant?
** All four started as drafts from Claude, based on the assets I chose. I reworded them, and I rejected the first draft of number 1 and replaced it (see section 4).



## 4. One I rejected or rewrote

- The original sentence: Staff accounts must be properly protected so that nobody can act as another colleague.
- My version: Atrium's session cookie must be marked HttpOnly and SameSite, and the session secret must not be written into the source code (src/config/session.js), so that nobody can sign in as a colleague without that colleague's password.
- Which test it failed, and why: It failed "specific" because "properly protected" doesn't say what is or isn't allowed. It also failed "somebody could check it", because there's no page, file or setting a reviewer could look at to decide whether it is met.

## 5. How somebody would check one of these

- The requirement: Only colleagues with the admin role may see the staff account list, through /admin/users or /api/admin/users.
- Sign in as: alice.nolan, password SpringRiver44 (a member, not an admin), at http://localhost:9090
- Steps:
  1. After signing in, confirm the top menu does not show "Administration".
  2. Type http://localhost:9090/admin/users into the address bar and press Enter. Write down what the page shows.
  3. Type http://localhost:9090/api/admin/users into the address bar and press Enter. Write down what the page shows.
  4. Sign out, sign in as morgan.doyle (QuietHarbour08), and repeat steps 2 and 3 to see what an admin gets, for comparison.
- What result would mean the requirement is met: As Alice, both addresses refuse the request (for example "Administrators only.") and show no usernames or roles. As Morgan, both show the account list.
- What result would mean it is not met: As Alice, either address shows any username, role or account ID.

## Optional, if you had time

Your four requirements in order, most important first, with one sentence each on
why it is in that position.
