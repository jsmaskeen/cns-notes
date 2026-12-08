\clearpage
# CSRF (Cross-Site Request Forgery)

- Attacker tricks victim's browser into sending unintended authenticated requests.
- Browser automatically includes victim's cookies/session token.
- So attacker can trigger actions the victim is authorized to perform.

Example:

- `<img src="https://bank.com/transfer?amount=100&recipient=mallory" />`
- If transfer endpoint accepts GET and user is logged in, transfer may execute silently.
- Hence it is usually a bad practice, for GET requests to change the state on the server.
- CSRF can also happen through attacker-controlled HTML forms that submit POST requests to the target site.
- A form on the attacker's website will have a action pointing to the bank, and upon submitting that form, POST request will go from the victim's browser to the bank, along with the cookies!
- State-changing actions should not rely only on cookie-based authentication.

## Defense: CSRF token

- Server embeds a random CSRF token in each sensitive form/page, which is hidden.
- Browser must submit token with the request.
- Server verifies token belongs to current session before processing action.

Token requirements:

- Unpredictable.
- Session-bound.
- Rotated appropriately (for example, per form/request or per session policy).
- If the attacker tries to perfomr the same attack as before he fails, because he does not have the valid CSRF token. And even if the attacker queries a CSRF token from the legitimate server, it will not map with the victim's session token.

## Defense: Origin/Referer validation

- Browser often sends `Origin` and/or `Referer` headers.
- Server checks request came from trusted site.
- If header missing, policy decision is needed:

	- Fail-closed is safer.
	- Fail-open may preserve compatibility but increases risk.

## Defense: SameSite cookie attribute

- `SameSite` restricts cross-site cookie sending.
- Modes:

	- `Strict`: do not send on cross-site requests.
	- `Lax`: send on top-level safe navigation, block most cross-site POSTs.
	- `None`: allow cross-site, but must also set `Secure`.
- However, this is not implemented on all modern browsers.

# XSS (Cross-Site Scripting)

- Attacker injects malicious JavaScript into trusted site content.
- Victim browser executes it with trusted site's origin/privileges.
- These subvert the same origin policy.
- Because evil.com's javascript won't affect bank.com, as the origin is different.
- However if attacker can inject javascript into bank.com, then when the user loads bank.com, the browser will run attacker's javascript with origin of bank.com

## Stored XSS

- Payload is stored server-side (for example, comment/post/profile field).
- Every viewer of that content runs attacker script.
- For example, attacker made a post: `<script>alert(1)</script>` on instagram. Now if instagram does not validate this, it can be assumed to be valid js, and will pop up an alert for whoever loads this post.

## Reflected XSS

- Payload is in request and reflected immediately in response.
- Typical vector: malicious link with script payload in query parameter.
- Example: Google Search: www.google.com/search?&q=`<script>alert(1)</script>`. When this loads, and search query was not properly sanitized, then the webpage will show `You Searched For: ` and will then show the alert popup.

## Defense: Context-aware output encoding

- Primary defense: encode untrusted data at output based on context (HTML, attribute, JS, URL).
- Avoid manual blacklist-style filtering.
- If HTML input is required, sanitize with trusted allowlist-based sanitizer.

Why naive sanitization fails:

- JavaScript can execute without `<script>` tags, for example event handlers: <br> `<img src=1 href=1 onerror="alert('XSS')" />`
- Example of bad sanitization: Say the server removes the `<script>` tags, then, attacker can send:
- `<scr<script>ipt>alert("XSS")</scr<script>ipt>`
- Hence often better to use url encoded input.

## Defense: CSP (Content Security Policy)

- Specifies a list of allowed domains from where scripts can be loaded.
- Eg. google.com might allow scripts to be loaded from *.google.com, and *.meta.com.
- These are defined by a webserver and enforced by the browser. In the http response, the webserver attaches a header, `Content-Secure-Policy`.
- Enabling CSP, will not allow us to run any embedded script in the HTML.
- Scripts can only be loaded from external locations as allowed by the CSP.
- Hence attacker, even if embeds the script somehow using XSS, it will not run on the victim's browser.
 
