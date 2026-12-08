\clearpage
# Same Origin Policy

- SOP isolates webpages in browser unless they share same origin.

## Origin

- origin = protocol + domain name + port.
- Two websites are same-origin only if all three match exactly.
- Default port for HTTP is `80`, and for HTTPS is `443`.

## Exceptions / Important cases

- JavaScript runs with the origin of the page that loads it.

	- Example: if `http://www.mysite.com:345` includes <br>`<script src="http://site.js/js.js"></script>`, script executes with origin `http://www.mysite.com:345`.
- Images can be loaded cross-origin (They have origin of the page they come from.).

	- Example: `<img src='http://site.img/img.png'>` on `http://mysite.com:345`.
	- Embedding page can render image, but script-level pixel access is restricted unless CORS rules allow it.
- Frames/iframes have the origin of URL loaded inside frame, not parent page origin.
- JavaScript `postMessage` allows cross-origin messaging but it is very limited.

# Cookies

To preserve state (logged-in status, theme choice, etc.), HTTP uses cookies stored by browser.

- These are small files which are stored in the user's browser.
- Server uses `Set-Cookie` header to set cookie.
- Each cookie is a name-value pair (for example `darkmode=true`).
- Browser does not send every cookie with every request.

## Cookie Attributes

- `Domain` and `Path` decide to which URLs cookie is sent.
- `Secure` sends cookie only over HTTPS.
- `HttpOnly` prevents JavaScript from reading/modifying cookie.
- `Expires`/`Max-Age` controls lifetime.

## Cookie Policy

Browser with cookie $C(domain=D_1,path=P_1)$ sends it to URL http://$D_2$/$P_2$ if:

- $D_1$ is suffix-match of $D_2$ (with domain-boundary rules), and
- $P_1$ is prefix of $P_2$.

For example, cookie `Domain=example.com` and `Path=/some/path` is included on request to `http://foo.example.com/some/path/index.html`, because the URL domain ends in the cookie domain, and the URL path begins with the cookie path.

## Setting Domain and Path

- If unchecked, malicious websites may try setting cookies for other sites.
- Cookie policy requires the cookie's domain will be the suffix of the sever's URL.
- Exception: browsers reject broad TLDs (for example `.com`, `.edu`, `.co.uk`, `evil.com` cannot set cookies for `.com`).
- `Path` can still be set to anything.

## Session Management

- Session management uses session-token cookies.
- User logs in to website.
- Server sends session token as cookie.
- Browser includes session cookie in subsequent requests.
- Server maps session token to user/session state.
- Session tokens should be random and unpredictable.
- `Secure` and `HttpOnly` should be set on session-token cookies.
- Session token is authentication secret; cookie is browser storage/transport mechanism.

## Cookie Policy vs Same Origin Policy

- Different origins can still receive same cookie if Domain/Path rules match.
- Example: `abc.iitgn.ac.in` and `meta.abc.iitgn.ac.in` are different origins, but cookies for the former will be sent to the latter but not vice versa.

Exploit idea:

- If attacker controls `abc.iitgn.ac.in`, they may try to set cookie for parent `iitgn.ac.in` (depends on deployment/policy).
- Then that cookie can be sent to `auth.iitgn.ac.in`.
- If two cookies share same name/domain but differ in path, they will be presented to the server in unspecified order.


