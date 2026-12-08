DORK WEB V1.3 — Backend starter

WHAT IT DOES
- Keeps the original dark-green V1 style.
- Runs a small Node.js backend using Node built-in modules only.
- /api/search proxies Wikipedia encyclopedia search.
- /api/domain retrieves public DNS records (A, AAAA, MX, NS, TXT).
- Does not intentionally save search history or query logs in application code.

WHAT IT DOES NOT DO
- This is NOT a full independent web search engine. A full engine requires crawling/indexing the public web, substantial storage/compute, abuse controls, and ongoing maintenance.
- It does not make users anonymous or hide their IP from the host. The hosting provider can see visitor IPs. Upstream services see the server's IP for backend requests.
- It is not a vulnerability scanner. Domain feature is passive public DNS lookup only.

RUN LOCALLY
1. Install Node.js on a computer/server.
2. Extract this ZIP.
3. Open a terminal in the extracted folder.
4. Run: node server.js
5. Open: http://localhost:3000

PHONE-ONLY NOTE
A browser alone cannot host this backend continuously. To use it from a phone, deploy the folder to a Node.js hosting service or run it in a supported Android terminal environment. Hosting services may retain network logs; review their privacy and retention policies.

SECURITY
- Keep the server updated.
- Put it behind HTTPS before public deployment.
- Add rate limiting and request-size limits before public use.
- Do not expose administrative endpoints or secrets.
- Only research systems you own or have explicit permission to assess.
