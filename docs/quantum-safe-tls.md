# Quantum-safe TLS (hybrid ML-KEM) for blurt.trade

Goal: protect today's traffic against "harvest now, decrypt later" by negotiating the
hybrid key exchange `X25519MLKEM768` in TLS 1.3. Certificates stay classical
(ECDSA/RSA); post-quantum certificates aren't practical in the web PKI yet, and they
don't matter for harvest-now-decrypt-later.

## 1. Check what the server negotiates today

From any machine with OpenSSL 3.5 or newer (older versions can't name the group):

    openssl s_client -connect blurt.trade:443 -servername blurt.trade -groups X25519MLKEM768 </dev/null 2>&1 | grep -E "Negotiated TLS1.3 group|Server Temp Key"

- `X25519MLKEM768` → already quantum-safe key exchange, nothing to do.
- `X25519` → classical only. Continue below.

Browser check: Chrome/Edge DevTools → Security → Connection says "X25519MLKEM768",
or use an online TLS test that lists the negotiated group.

## 2. Check that nginx can do it

On the server:

    nginx -V 2>&1 | grep -i "built with OpenSSL"
    openssl version

ML-KEM needs nginx built against **OpenSSL 3.5 or newer**. Ubuntu 24.04 ships 3.0.x, which
can't do it. Options: upgrade to a release with OpenSSL 3.5+, or use an nginx build linked
against it (e.g. build with `--with-openssl=`). The nginx.org packages use the system OpenSSL.

## 3. Configure nginx

In the HTTPS `server` block (the one certbot added; see `docker/nginx-blurt.trade.conf`):

    ssl_protocols TLSv1.3 TLSv1.2;
    ssl_ecdh_curve X25519MLKEM768:X25519:secp256r1;

Classical groups stay in the list so older clients still connect. The setting also covers
HTTP/3 (QUIC) on the same server.

Then:

    sudo nginx -t && sudo systemctl reload nginx

and repeat the check from step 1.

## 4. Caveats

- The hybrid key share is ~1.2 kB larger in the ClientHello. Fine for TCP; for QUIC it
  can push the first flight over one packet. Watch HTTP/3 connection success after rollout.
- Clients without ML-KEM (older browsers, curl without OpenSSL 3.5) fall back to X25519.
- If the server is behind a CDN or load balancer that terminates TLS, the setting belongs
  there instead.
- `deploy/Caddyfile` is the alternative setup: recent Caddy (Go 1.24+) enables
  X25519MLKEM768 by default, with no config needed.
