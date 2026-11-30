# Nebula Patrol Pinball

A single-file canvas pinball game. No build step — pure HTML/CSS/JS.

## Deploy to Render

Render Blueprint defined in `render.yaml` (static site).

**Dashboard:** <https://dashboard.render.com> → **New** → **Blueprint** → connect this repo → **Apply**

**API** (replace `YOUR_KEY`):

```bash
curl -X POST https://api.render.com/v1/blueprints \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"repo":"https://github.com/kepalakuda98/nebula-patrol-pinball","branch":"main","autoDeploy":true}'
```

## Run locally

Open `index.html`, or `npx serve .`
