# ⚡ Synkrocast — Architecture & Documentation Showcase

> **Notice:** This is the **public architecture & product overview repository** for **[Synkrocast](https://synkrocast.dev)**.
> **No proprietary source code or installation scripts are included here.** The production codebase is maintained in a private repository.

- **Live Platform:** https://synkrocast.dev
- **Interactive Docs:** https://docs.synkrocast.dev
- **Hosted MCP Server:** https://synkrocast.dev/mcp

---

## 🌟 What is Synkrocast?

**Synkrocast** is a high-performance, multi-tenant social media & commerce publishing, scheduling, and analytics engine (`https://synkrocast.dev`). It provides unified REST endpoints (`/v1/...`), a **built-in Model Context Protocol (MCP) Server (`/mcp`)**, **1-click multi-account OAuth across 22+ platforms**, and a modern Studio & Console Dashboard.

---

## 🚀 Key Features

* **1-Click Multi-Account OAuth**: Connect multiple accounts per platform (YouTube, Instagram, Facebook, LinkedIn, X/Twitter, Threads, Bluesky AT Protocol, Pinterest, Reddit, Snapchat, Discord, Slack, Google Business Profile, Google Ads, Shopify, Wix Studio, and more).
* **Built-in MCP Server (`/mcp`)**: Standards-compliant Model Context Protocol (JSON-RPC 2.0 / Streamable HTTP) endpoint enabling AI agents (Claude, Cursor, Antigravity) to list connected channels, inspect platform limits, and validate/publish posts.
* **Plan Quotas, Wallet & Multi-Currency Billing**: Built-in SaaS tier enforcement, pay-per-post Wallet for paid APIs, and Razorpay / PayPal checkout.
* **Multi-Tenant Profiles (`/v1/profiles`)**: Isolate connected channels, campaigns, and posts by user, client, or brand with strict authentication & `Bearer` API key isolation.
* **Unified Publishing (`/v1/posts`)**: Publish immediately or schedule at an exact future timestamp across connected channels with a single API call.
* **Resumable & Zero-Retention Media Pipeline**: Cloudflare R2 presigned uploads and HTTP 206 Byte-Range streaming with automatic post-publish cleanup.
* **Real-Time Analytics (`/v1/analytics/posts/:id`)**: Live views, likes, comments, and engagement directly queried from official platform APIs.
* **Unified Inbox & Comments (`/v1/inbox`)**: Aggregate comments across platforms in one feed, with 1-click programmatic reply dispatch.
* **HMAC Webhooks (`/v1/webhooks`)**: Real-time event notifications (`post.published`, `post.failed`, `account.connected`) signed with SHA-256 HMAC secrets.
* **Pre-Flight Validator (`/v1/tools/validate/post`)**: Check character limits, aspect ratios, and media constraints before posting.

---

## 🏗️ High-Level Architecture

```text
                       ┌─────────────────────────────────────────┐
                       │       Client Apps / AI Agents / SDK     │
                       └────────────────────┬────────────────────┘
                                            │
                                            ▼
               ┌────────────────────────────────────────────────────────┐
               │         Synkrocast Engine (Express + TS)               │
               ├────────────────────────────────────────────────────────┤
               │  • Studio Web Dashboard & Console Platforms UI         │
               │  • MCP Server (/mcp — JSON-RPC 2.0 Streamable HTTP)    │
               │  • Multi-Tenant Profiles (/v1/profiles)                │
               │  • Pre-Flight Validator (/v1/tools/validate)           │
               │  • Media Vault (Cloudflare R2 + 206 Range Stream)      │
               │  • Job Queue & Delayed Scheduler                       │
               │  • Real-Time Analytics (/v1/analytics)                 │
               │  • HMAC Webhook Dispatcher (/v1/webhooks)              │
               └───────────┬──────────────┬──────────────┬──────────────┘
                           │              │              │
           ┌───────────────▼┐      ┌──────▼────────┐   ┌─▼──────────────┐
           │ YouTube Engine │      │  Meta Engine  │   │ Twitter / X v2 │
           │ Resumable V3   │      │ rupload Reels │   │  API & UGC LI  │
           └────────────────┘      └───────────────┘   └────────────────┘
```

---

*© 2026 Synkrocast. All rights reserved.*
