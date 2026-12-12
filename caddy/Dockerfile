# Build Caddy with the Cloudflare DNS provider for DNS-01 ACME challenges.
# Official multi-stage images: https://hub.docker.com/_/caddy
FROM caddy:2-builder AS builder

RUN xcaddy build \
    --with github.com/caddy-dns/cloudflare

FROM caddy:2

COPY --from=builder /usr/bin/caddy /usr/bin/caddy
