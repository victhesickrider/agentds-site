# AgentDS public site

Static homepage, privacy policy, and terms for the AgentDS OAuth app
(Google Cloud project `dshai-519322`, account `victhesickai@gmail.com`).

- `index.html` — application home page
- `privacy.html` — privacy policy
- `terms.html` — terms of service
- `style.css` — shared styles

## Hosting

Served publicly at <https://proto.vikmur.com/> by the user service
`deploy/agentds-site.service` (static files on `127.0.0.1:8799`, exposed
through the existing `cloudflared` tunnel route for `proto.vikmur.com`).

A GitHub Pages workflow (`.github/workflows/pages.yml`) is also included; it
publishes the same files to <https://victhesickrider.github.io/agentds-site/>.
