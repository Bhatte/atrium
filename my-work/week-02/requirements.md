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

Four sentences, in your own words. Each one should say what is not allowed and to
whom.

1.
2.
3.
4.

**Which of these did you write yourself, and which started as a draft from your
assistant?** Say plainly. Both are fine.

## 4. One I rejected or rewrote

- The original sentence:
- My version:
- Which test it failed, and why: (specific / somebody could check it / about this application)

## 5. How somebody would check one of these

Pick one requirement. Write the steps for a person who has never seen Atrium and
cannot ask you anything.

- The requirement:
- Sign in as:
- Steps:
- What result would mean the requirement is met:
- What result would mean it is not met:

---

## Optional, if you had time

Your four requirements in order, most important first, with one sentence each on
why it is in that position.
