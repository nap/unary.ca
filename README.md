nap.github.io
==============
Landing page for unary.ca, served by GitHub Pages from `main` behind
Cloudflare's proxy (DNS in the homelab repository's `terraform/dns/unary.ca`).

One static page, no build step and no JavaScript:

| File | |
|---|---|
| `index.html` | The page; its CSS is inline |
| `favicon.svg` | The `>_` tab icon |
| `ssh.txt` | Public SSH key (ed25519, `SHA256:z7vuebccNGIzuLG/4y8XUrlI5gVXW7dTnvfN9s6RfE0`); `.txt` so browsers show it rather than download it |
| `fonts/` | Inter and JetBrains Mono, Latin subset, weights 400–500, self-hosted under the SIL Open Font License (`OFL-*.txt`) |
| `CNAME` | The custom domain for GitHub Pages |
