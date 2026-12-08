\clearpage
# Web

- URI: Uniform Resource Identifier.
- URI has two common types: URN and URL.
- URN: Uniform Resource Name.
- URL: Uniform Resource Locator.

## URL

- Every resource on web is identifiable by its URL.
- Example URL: `http://evanbot@www.cool.org:431/whoami?k1=v1&k2=v2#section2`

    - Protocol/Scheme (`http`): defines sequence, semantics, and timing of exchanged messages.

        - Examples: `git+ssh`, `git`, `ssh`, `https`, `ftp`.
    - Username (`evanbot`) (optional): appears between scheme and domain.
    - Domain (`www.cool.org`): tells browser which web server to contact.
    - Port (`431`) (optional): distinguishes applications on same host.
    - Path (`/whoami`): tells browser which server resource to request (should at least have `/`).
    - Arguments (`k1=v1&k2=v2`) (optional): key-value pairs separated by `&`.
    - Anchor/Fragment (`section2`) (optional): not sent to server; browser can use it for in-page navigation.
- Location = username + domain + port.

## HTTP (Hypertext Transfer Protocol)

- HTTP follows request-response model.
- Client sends request; server sends response.
- Each HTTP request/response has: start line, headers, blank line, then optional body.
- In request, first line contains method, request path, and HTTP version.
- Header format is `Key: Value`.
- Blank line marks start of body; body continues until end of message.
- HTTP is stateless: each request is independent and does not inherently carry prior session state.

## GET vs POST

- GET requests can have a body, but this is discouraged and often ignored.
- GET is intended for retrieval and should not be used for state-changing actions.
- Data is typically passed through URL arguments.
- POST requests usually have a body.
- POST is commonly used for state-changing operations.

## HTML | CSS | JavaScript

- HTML creates webpage structure.
- We can embed other webpages (for example with `iframe`).
- But cross-origin interaction between page and iframe is restricted by browser security policy.
- CSS controls appearance (fonts, spacing, layout, colors, external assets).
- JavaScript runs in browser and is very powerful.
- It can arbitrarily modify HTML/CSS using DOM APIs.
- Browser parses HTML into DOM, JavaScript modifies DOM, and browser renders final output.
- JavaScript is sandboxed so websites cannot freely read local filesystem or other tabs.
- Modern JavaScript engines use JIT (just-in-time) compilation, which dynamically converts JS to machine code and executes.

