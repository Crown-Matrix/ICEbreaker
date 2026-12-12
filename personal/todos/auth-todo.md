# ICEbreaker Authentication — Remediation TODO

Re-audited against current codebase. Original review covered `singlePlayer.js`,
`SQL.cjs`, `auth.js` — those have since been split/renamed to
`server-core.cjs` + `singlePlayerServer.cjs`, `SQL.cjs` + `tracked-SQL.cjs`,
and `auth.cjs`. File references below use current names.

## Status legend
| Status | Meaning |
|---|---|
| `OPEN` | Still applies, unchanged from original audit |
| `PARTIAL` | Partially addressed — follow-up recommended |



---

## [1] Minimum password length
- **Status:** PARTIAL
- **File(s):** `SQL.cjs`, `tracked-SQL.cjs` — `createUser()`
- **Current state:** A minimum now exists: `if (password.length < 8) return {ErrorCode: 2, ...}`. The original "no minimum at all" gap is closed.
- **Remaining gap:** 8 is below the 12-character modern baseline the original audit recommended (NIST SP 800-63B floor is 8, but 12 is the safer default for a game holding in-app currency).
- **Fix (optional follow-up):**
  ```js
  const MIN_PASSWORD_LENGTH = 12;
  if (password.length < MIN_PASSWORD_LENGTH) {
    return { ErrorCode: 2, ErrorMessage: 'Password must be at least 12 characters' };
  }
  ```
- **Priority:** LOW — real fix already landed, this is a hardening tweak.

## [2] Timing-based username enumeration in passwordMatch()
- **Status:** OPEN — unchanged
- **File(s):** `SQL.cjs` (sync `passwordMatch`), `tracked-SQL.cjs` (async `passwordMatch`)
- **Problem:** Both implementations still return immediately when the user isn't found, skipping `bcrypt.compareSync`:
  ```js
  const user = getUserByUsername(username);
  if (!user) return false;          // ~0ms — no bcrypt call
  return bcrypt.compareSync(password_attempt, user.password);  // ~100ms
  ```
  The timing gap lets an attacker determine whether a username is registered without logging in.
- **Fix:**
  ```js
  // once, at module load:
  const DUMMY_HASH = bcrypt.hashSync('dummy-sentinel-value', 12);

  const passwordMatch = (username, password_attempt) => {
      const user = getUserByUsername(username);
      const hashToCompare = user ? user.password : DUMMY_HASH;
      const result = bcrypt.compareSync(password_attempt, hashToCompare);
      return user ? result : false;
  };
  ```
  Apply to both `SQL.cjs` and `tracked-SQL.cjs` — they've drifted into separate implementations, so this needs to land in both.
- **Priority:** CRITICAL

## [3] Sign-up / checkForUsername response enumeration
- **Status:** OPEN — unchanged
- **File(s):** `server-core.cjs` — `POST /sign-up`, `GET /auth/checkForUsername/:username`
- **Problem:** Sign-up still returns an explicit `409 { message: 'username already taken!' }`. `checkForUsername` still directly returns `{ available: !user }`. Either alone confirms account existence; together with no username-specific throttling (see [4]), bulk enumeration is easy.
- **Fix options (unchanged from original):**
  - **A (simple):** collapse to a generic message on conflict, vary only status code.
  - **B (preserve UX):** keep descriptive errors but rate-limit both endpoints specifically and tightly (tighter than the current global limiter — see [5]).
- **Priority:** HIGH

## [4] Rate limiting on auth routes
- **Status:** PARTIAL
- **File(s):** `server-core.cjs`
- **Current state:** Rate limiting now exists and is real — `express-rate-limit` is wired up with IP-based and session-token-based limiters (low/high cost × short/long term), applied globally before `/log-in`, `/sign-up`, and `/auth/checkForUsername` are declared. `trust proxy` is configured via `PROXY_HOP_AMOUNT` env var, addressing the original doc's proxy-header concern.
- **Configured limits** (`rateLimitConfig.json`):
  | Tier | Window | Limit |
  |---|---|---|
  | highCost longTerm | 15 min | 500 req/IP |
  | highCost shortTerm | 15 sec | 45 req/IP |
- **Remaining gap:** These are generic, shared across all "high cost" routes — not dedicated to auth. 500 attempts per 15 minutes per IP is loose for credential stuffing specifically (original recommendation was 10 login attempts / 15 min).
- **Fix (optional follow-up):** layer a dedicated stricter limiter on `/log-in` on top of the existing global one:
  ```js
  const loginLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    max: 10,
    skipSuccessfulRequests: true,
    message: { message: 'Too many login attempts. Please try again later.' },
  });
  app.post('/log-in', loginLimiter, async (req, res) => { ... });
  ```
- **Priority:** HIGH (was CRITICAL — downgraded since baseline protection now exists)

## [5] Persistent structured logging
- **Status:** OPEN — unchanged
- **File(s):** `server-core.cjs`, `tracked-SQL.cjs`
- **Verification:** No `winston` or `pino` in `package.json` or anywhere in the codebase. All logging is still `console.log` / `console.warn` / `console.error`, lost on restart, no structured/searchable audit trail.
- **Fix:** unchanged from original — add `winston`, log structured events (`login_failed`, `login_success`, `account_created`, `ban_applied`, `tamper_detected`, etc.) with `{ event, ip, UUID }` fields.
- **Priority:** MEDIUM

## [6] Breached password check at sign-up
- **Status:** OPEN — unchanged
- **File(s):** `SQL.cjs` / sign-up route (new dependency)
- **Verification:** No `hibp` dependency in `package.json`, no pwned-password check anywhere.
- **Fix:** unchanged from original — `hibp` package, k-anonymity API call in the sign-up route before `createUser()`, reject on `pwnedCount > 0`.
- **Priority:** LOW-MEDIUM

]