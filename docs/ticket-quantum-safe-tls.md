# Ticket: Enable quantum-safe (hybrid ML-KEM) key exchange in TLS

**Type:** Security hardening · **Priority:** Low–medium · **Area:** Deploy / TLS

## Summary
The repo has no post-quantum cryptography. The only part exposed to "harvest now, decrypt
later" is the TLS key exchange, which is handled by the reverse proxy, not the app. Enable
the hybrid `X25519MLKEM768` group there.

## Findings
- **TLS:** terminated by the reverse proxy (production serves `nginx/1.30.x`; the repo also
  documents Caddy). No TLS groups or ciphers are configured in the repo. Certificates are
  classical (Let's Encrypt), which is acceptable.
- **Passwords:** Argon2id. No change needed.
- **Sessions:** JWT HS256, keys derived with HKDF-SHA256 from a 32+ char secret. Symmetric,
  considered quantum-resistant. No change needed.
- **Web Push:** VAPID with EC P-256. Standard for Web Push and not changeable on our side.
- **Data at rest:** no application-level encryption found.
- **Not verified:** what production negotiates today. The check from our dev sandbox goes
  through a TLS-intercepting proxy, so the result is meaningless. Needs to be run from a
  normal machine.

## Tasks
1. Run the check in `docs/quantum-safe-tls.md` step 1 against production and record the result.
2. Check which OpenSSL version nginx is built against (`nginx -V`). Needs 3.5 or newer.
3. If needed, upgrade OpenSSL/nginx build.
4. Add `ssl_ecdh_curve X25519MLKEM768:X25519:secp256r1;` to the HTTPS server block and
   reload. Mirror it in `docker/nginx-blurt.trade.conf` docs.
5. Verify again; confirm HTTP/3 still connects reliably (larger ClientHello).

## Acceptance criteria
- `openssl s_client -groups X25519MLKEM768` (OpenSSL 3.5+) negotiates `X25519MLKEM768`.
- Older clients still connect via X25519.
- Site still loads over h2 and h3.

## Out of scope
Post-quantum certificates/signatures, and replacing P-256 in Web Push (not supported by the standard).
