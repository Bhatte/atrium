# Week 4 runtime evidence

Your name: Ahsan Shabbir
Date: 28 November 2026
Atrium address and port: http://localhost:9090
ZAP run: ZAP 2.17.0 was attempted in daemon mode on 127.0.0.1:8090, but the local daemon did not open a listening API port, so I could not obtain a ZAP spider or active-scan alert. I therefore used direct HTTP checks and retained ZAP as a failed/environment step rather than inventing a ZAP result.

Fill this in as you work. If a step failed, say what you tried. Do not paste
a full session cookie value.

## 1. Coverage before sign-in

- Account state: Signed out / no session cookie.
- Routes reached by the spider: ZAP did not complete a spider run. Direct pre-sign-in request evidence reached `/directory` and `/dashboard`, but neither route was authorized.
- My direct `GET /directory` request: status, redirect and final page: `302 Found` at `http://localhost:9090/directory`, redirecting to `http://localhost:9090/login`; the final page was the login page.
- What this run could not test: Authenticated route discovery and whether ZAP could follow the form login. It could not test active content beneath authorization.

## 2. Coverage after sign-in

- Seeded account used: `alice.nolan` (staff account, password not repeated here).
- Evidence that ZAP received the dashboard as this account: ZAP did not complete this proxy run, so there is no ZAP message history for this. Direct signed-in evidence was obtained with the same account.
- Evidence that ZAP received `/directory?q=Alice` as this account: Not available because ZAP did not open its listener.
- Routes reached as this user: Directly, `/dashboard` and `/directory?q=Alice` both returned HTTP 200. `/directory` without a query also required and allowed a signed-in session.
- Routes or states newly reached compared with section 1: `/dashboard` and `/directory` become reachable once the session exists. The login POST changed the state from redirecting to `/login` to HTTP 200 for `/dashboard` and `/directory?q=Alice`.
- Active scan target and how I kept login and logout out of it: No ZAP active scan ran. The intended target would be `http://localhost:9090/directory*`; login and logout POST routes would be kept out by scoping the active scan to the directory URL and excluding `/login` and `/logout`.

## 3. Scanner alert

- Alert name: Not obtained from ZAP. My manual finding is consistent with SQL injection on `/directory?q=...`, but it is not a ZAP-reported alert.
- Risk and confidence as ZAP reported them: Not available; no ZAP report was produced.
- Method and affected URL: Manual check used `GET /directory?q=...`; ZAP did not send or report a request.
- The input ZAP sent: None, because ZAP did not complete.
- Response status and relevant evidence: The manual payload returned HTTP 200 and changed the rendered result from 1 colleague to 3 colleagues.
- Where I saw the request and response: I observed it through `curl.exe` on localhost, including the HTTP status and rendered HTML. No ZAP History tab result exists.

## 4. Manual comparison

**Ordinary search**

- Account, method and full URL: `alice.nolan`, `GET`, `http://localhost:9090/directory?q=Alice`
- Status and any redirect: HTTP 200; no redirect.
- Relevant response text or visible result: `1 colleague shown across Atrium`; `Alice Nolan` was displayed. The summary said "Showing colleagues matching Alice".

**Alert request repeated by me**

- Account, method and full URL: `alice.nolan`, `GET`, `http://localhost:9090/directory?q=%27%20OR%201%3D1%20--%20`
- Status and any redirect: HTTP 200; no redirect.
- Relevant response text or visible result: `3 colleagues shown across Atrium`; Alice Nolan, Bob Keane and Morgan Doyle were all displayed. The page reflected the decoded payload in the result summary.
- Did the alert's observation repeat? If not, what happened? There was no ZAP alert to repeat. The manual observation did repeat consistently and showed that the ordinary search and tautology payload have materially different result sets.

## 5. Conclusion

**What this evidence proves.** For Alice's signed-in session at `/directory?q=...` on this reset build, the `q` parameter is inserted into a SQL `WHERE` expression and a boolean-tautology payload can change the response from a one-person result to all three seed users. It proves observable SQL behavior for this route and account; it does not by itself establish a ZAP finding.

**What this evidence does not prove.** It does not prove modification, deletion, administrator access, cross-account damage, data extraction beyond the directory response, or vulnerability in every route. Those impacts would need separate tests.

## 6. Short finding

On `/directory?q=...`, a signed-in request from `alice.nolan` with `GET` was observed to change from 1 result for `Alice` to 3 results for the payload `' OR 1=1 -- `, with HTTP 200 and no redirect. The result set indicates that the `q` value is affecting SQL query logic rather than only matching ordinary text. This could expose more directory records or enable further database interaction, but wider impact was not tested. A high-level repair is to use parameterized SQL with bound values and then add suitable input validation and output escaping.

---

## Optional, if you had time

Which signed-in page did you open that was absent from your spider's route list? `/dashboard` and `/directory` were reached directly; ZAP's spider did not complete, so there is no spider route list to compare.
What does that tell you about this scan's coverage? It shows the limitation of unauthenticated or incomplete spider coverage: authentication can reveal routes and states that the spider would miss. Direct browser or HTTP evidence is also needed to verify authenticated behavior.
