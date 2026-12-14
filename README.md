# Synkrocast — Public Architecture & Documentation Showcase

> **Notice:** This is a **public architecture & documentation showcase** for **[Synkrocast](https://synkrocast.dev)**.
> **No proprietary source code is included in this repository.** The production codebase is maintained in a private repository.

---

## Overview

**Synkrocast** is a multi-tenant social media publishing engine, creator studio, and developer API platform built for creators, agencies, and engineering teams.

- **Live Platform:** https://synkrocast.dev
- **Interactive Docs:** https://docs.synkrocast.dev
- **Hosted MCP Server:** https://synkrocast.dev/mcp

---

## High-Level Architecture

```text
synkrocast/
├── src/
│   ├── adapters/        # Platform publishing adapters (YouTube, Instagram, LinkedIn, X, etc.)
│   ├── api/             # Express REST API, Studio & Console dashboards, MCP server
│   ├── auth/            # Scrypt + Pepper auth, Email OTP, AES-256-GCM OAuth 2.0 PKCE vault
│   ├── db/              # PostgreSQL & Redis persistence layer
│   ├── queue/           # Scheduled post & async job workers
│   └── utils/           # Cloudflare R2 presigned streaming, Wallet & AI Waterfall routing
├── public/              # Static assets & favicons
└── docker-compose.yml   # Containerized production stack (App, Redis, n8n, Nginx)
```

---

## Core Tech Stack

- **Runtime & Backend:** Node.js, TypeScript, Express
- **Database & Cache:** PostgreSQL, Redis
- **Storage & Media:** Cloudflare R2 (presigned direct uploads & zero-retention auto-purge)
- **Payments & Billing:** Razorpay, PayPal, Pay-per-post Wallet
- **Infrastructure:** Docker, Docker Compose, Nginx, Linux VPS

---

*© 2026 Synkrocast. All rights reserved.*
