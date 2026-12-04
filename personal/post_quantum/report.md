# ICEbreaker: Post-Quantum Verification Summary

Date: 2026-12-03
Scope: source audit of the `ICEbreaker` repo (Express 5 + Socket.IO, hosted on Render, Turso/libSQL database) plus live checks against `https://icebreaker-u70b.onrender.com/`.

## Result at a glance

| Area | Status |
|---|---|
| Classical public-key crypto in app code | Verified: none |
| Node.js runtime version | Verified: 24.22.1 (set in Render) |
| TLS overrides that could block hybrid PQ | Verified: none |
| Inbound TLS (client to Render edge) | Verified: `X25519MLKEM768` over TLS 1.3 |
| Symmetric / hash primitives | Reviewed: no PQ concern |
| Outbound TLS (app to Turso) | **Not verified** (likely not covered by Node's TLS stack) |

## 1. Verified

### 1.1 No classical public-key cryptography in the codebase
Searched all source for `RS256`, `ES256`, `EdDSA`, `RSA`, `ECDSA`, `ECDH`, `Diffie-Hellman`, `jsonwebtoken`, `jose`, `generateKeyPair`, `createSign`, `createVerify`, `createECDH`, `createDiffieHellman`. No matches.

Direct dependencies in `package.json`: `@libsql/client`, `bcrypt`, `better-sqlite3`, `bootstrap`, `cookie-parser`, `express`, `express-rate-limit`, `helmet`, `socket.io`, `socket.io-client`. None implement their own signature or key-exchange schemes.

The app uses opaque session tokens, not JWTs, so there are no signed tokens that a future quantum computer could forge.

### 1.2 No TLS configuration that would block hybrid post-quantum key exchange
Searched for `ecdhCurve`, `ciphers`, `minVersion`, `rejectUnauthorized`, `https.Agent`, `tls.` and `NODE_TLS_REJECT_UNAUTHORIZED`. None are set anywhere in the repo, so the platform defaults apply.

### 1.3 Node.js runtime meets the threshold
The requirement is Node 22.20+ or 24.5+, which bundle OpenSSL 3.5+ and support the `X25519MLKEM768` hybrid group for outbound TLS made through Node.

- `NODE_VERSION = 24.22.1` is set in the Render dashboard.
- The repo does not record this itself (see section 3).

### 1.4 Inbound TLS to Render supports the hybrid post-quantum group
Command (run from the developer laptop, OpenSSL 3.5+):

```bash
openssl s_client -connect icebreaker-u70b.onrender.com:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep -E "Negotiated TLS1.3 group|Protocol"
```

Output:

```
Negotiated TLS1.3 group: X25519MLKEM768
Protocol: TLSv1.3
```

This shows that browser-to-Render traffic, including session cookies and WebSocket handshakes, can be protected by hybrid post-quantum key exchange for any client that offers the group. Current mainstream browsers do.

Note: Render's edge terminates this TLS session. The result reflects Render's infrastructure, not the Node process.

### 1.5 Symmetric and hash primitives
- Passwords: bcrypt, cost 12.
- Session tokens: 256 bits from `crypto.randomBytes(32)`, expanded through SHA-512.
- Symmetric and hash primitives are only weakened to roughly half their bit strength by Grover's algorithm. 256-bit tokens and bcrypt remain comfortably safe, so no change is needed for post-quantum reasons.

## 2. Not verified

### 2.1 Outbound TLS from the app to Turso
With `USE_TURSO_DATABASE=true`, the server loads `tracked-SQL.cjs`, which uses the native `libsql` embedded-replica addon (`require('libsql')`, opened with `syncUrl` and `authToken`).

- The addon performs its network I/O in native code (Rust), outside Node's OpenSSL. If so, the Node 24.22.1 upgrade does **not** make this leg post-quantum.
- This is inferred from how the library is structured. It was not confirmed from the library source or by observing the handshake.
- `@libsql/client` is listed in `package.json` but is never imported in the code. It is the only libSQL package that would route through Node's TLS stack, so it currently contributes nothing.

Treat the Turso connection as classical TLS for now. It is not a vulnerability. It means this leg can't be claimed as post-quantum safe.

### 2.2 Transitive dependencies
The audit covered the repo source only. `node_modules` was not available, so transitive packages (for example `ws`, `@libsql/hrana-client`) were not inspected.

## 3. Recommended follow-ups

1. **Pin the runtime in the repo** so the Render setting can't silently drift:
   - `package.json`: `"engines": { "node": ">=24.5.0" }`
   - Add a `.node-version` file containing `24.22.1`.
2. **Remove the unused dependency:** `npm rm @libsql/client`.
3. **Resolve the Turso question** by one of:
   - Checking the `libsql` project's documentation or source for its TLS backend and supported key-exchange groups.
   - Running a small outbound-TLS test from the Render shell to see what Node negotiates. This covers Node-based requests only, not the native addon.
   - Asking Turso whether their endpoints accept `X25519MLKEM768`.
4. **If Turso PQ is a hard requirement,** the Node-side transport (`@libsql/client` over `libsql://`) runs on Node's OpenSSL. Using it means giving up the embedded replica and its local reads.

## 4. Reproducing the live checks

Inbound group negotiation (needs OpenSSL 3.5 or newer):

```bash
openssl s_client -connect icebreaker-u70b.onrender.com:443 -groups X25519MLKEM768 </dev/null 2>&1 | grep -E "Negotiated TLS1.3 group|Protocol"
```

The `curl --curves X25519MLKEM768` form was tried and failed locally with `failed setting curves list`. That is a limitation of the local curl build (OpenSSL older than 3.5), not a Render problem.

## 5. Limitations of this audit
- Render dashboard settings were checked only for what the owner reported (`NODE_VERSION`).
- The live test covers one client and one hostname at one point in time.
- No packet capture or traffic analysis of outbound connections was done.