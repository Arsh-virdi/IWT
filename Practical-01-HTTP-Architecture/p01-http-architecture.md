# Experiment 1: Protocol & DevTools Lab Specification

- **Specification ID:** `LAB-01-HTTP-TRACE`
- **Component:** Client-Server HTTP/HTTPS Request-Response Lifecycle & Chromium DevTools Inspection
- **Target Endpoints:** `https://www.wikipedia.org` (public TLS host) and local static HTTP preview (`localhost` / `127.0.0.1`)
- **Transport Ports:** TCP `80` (plaintext HTTP), TCP `443` (HTTPS over TLS)
- **Verification:** DevTools **Network** waterfall inspection across `Headers`, `Response`, and `Timing` tabs

---

## 1. Participating Roles & Transaction Sequence

- **Client (Requester):** Browser runtime (Chromium, Firefox, Safari) that initiates name resolution, opens transport sockets, emits HTTP request frames, parses received HTML/CSS/JS payloads, and dispatches subresource requests.
- **Server (Responder):** Origin HTTP daemon listening on port `80` or `443` that resolves target URIs, applies routing or authentication checks, and streams status metadata plus response body bytes back to the requester.

### Numbered Transaction Steps
1. **Address Resolution (DNS):** Client queries DNS to map the target domain name to an origin IP address.
2. **Transport & TLS Session Setup:** Client completes the TCP 3-way handshake and, when connecting on port `443`, validates the server TLS certificate before exchanging application data.
3. **Request Framing:** Browser sends the HTTP request line (`GET`, `POST`, target URI, protocol version) followed by request headers (`Host`, `User-Agent`, `Accept-Language`).
4. **Response & Subresource Cascade:** Server returns a status line (`200`, `301`, `404`), response headers (`Content-Type`, `Content-Length`, `Content-Encoding`), and document bytes. Parsing the HTML triggers follow-up requests for linked stylesheets, scripts, and media files.

---

## 2. DevTools Capture Runbook

1. Launch a Chromium browser window and open DevTools (`F12` or `Ctrl+Shift+I`).
2. Switch to the **Network** panel and confirm the recording button is active (red dot).
3. Load `https://www.wikipedia.org` (or reload a local static file via `Ctrl+R`) to populate the request waterfall.
4. Click the primary document row (`www.wikipedia.org`) and verify three panels:
   - **Headers:** Inspect Request Method, Status Code, Remote Address, and Protocol.
   - **Response:** Confirm raw HTML markup received from the server over the wire.
   - **Timing:** Measure Queueing, DNS Lookup, Initial Connection, SSL/TLS negotiation, Waiting for server response (TTFB), and Content Download phases.

---

## 3. Packet & Header Field Breakdown (`https://www.wikipedia.org`)

- **Request Line:**
  - Method: `GET`
  - Target Path: `/`
  - Scheme & Authority: `https://www.wikipedia.org`
- **Response Status:**
  - Status Code: `200 OK` (origin served the requested HTML document directly without redirect)
- **Transport Layer:**
  - Negotiated Protocol: `h2` (HTTP/2 multiplexed framing over TLS on TCP port `443`)
- **Cache & MIME Fields:**
  - Media Type: `Content-Type: text/html; charset=UTF-8`
  - Wire Compression: `Content-Encoding: gzip` or `br` (Brotli)
  - Payload Framing: Byte length and cache headers governing browser storage and revalidation

---

## 4. Observation Record

- **Primary Document Check:** Initial `GET /` document request resolves with `200 OK` over `h2` before stylesheet, script, and image subrequests begin.
- **Character Encoding Alignment:** `Content-Type: text/html; charset=UTF-8` header matches UTF-8 document decoding in the browser parser.
- **Connection Reuse:** Initial navigation incurs DNS, TCP, and TLS setup latency prior to TTFB; subsequent asset fetches reuse the established `h2` connection.
