<div align="center">

# Orchard7 Factory

**Notion template factory with auto-listing pipeline**

![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Notion](https://img.shields.io/badge/Notion_API-000?logo=notion&logoColor=white)
![Etsy](https://img.shields.io/badge/Etsy-F16521?logo=etsy&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/StrawLighter/orchard7-factory)

</div>

---

> **Status:** 🟡 In Progress

## Overview

Orchard7 Factory is a production pipeline for designing, packaging, and auto-listing Notion templates to marketplaces. Design templates in a visual editor, generate preview images, write SEO-optimized listings, and publish directly to Etsy and Gumroad — all from one dashboard.

## Features

- **Template Designer** — Visual editor for Notion template creation and packaging
- **Auto-Preview Generation** — Automated mockup and thumbnail creation
- **SEO Listing Engine** — AI-generated titles, descriptions, and tags optimized for marketplace search
- **Multi-Marketplace Publishing** — One-click listing to Etsy, Gumroad, and Lemonsqueezy
- **Sales Analytics** — Unified revenue tracking across all storefronts
- **Version Control** — Template versioning with automatic update notifications to buyers

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React, Tailwind CSS |
| API Layer | Node.js, Express |
| Template Engine | Notion API |
| Marketplace | Etsy API, Gumroad API |
| Image Generation | Puppeteer + Sharp |
| Database | PostgreSQL |
| Deployment | Vercel + Railway |

## Screenshot

> *Screenshot coming soon*

## Getting Started

```bash
git clone https://github.com/StrawLighter/orchard7-factory.git
cd orchard7-factory
npm install
cp .env.example .env.local
# Add your Notion and Etsy API keys
npm run dev
```

## License

MIT

---

<div align="center">
  <sub>Built by <a href="https://github.com/StrawLighter">Orchard 7</a></sub>
</div>
