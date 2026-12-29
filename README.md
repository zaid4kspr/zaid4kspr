<a href="https://zaid4kspr.github.io/engine-swap-audio/"><img src="hero.svg" width="100%" alt="Zaid Selmi. Backends in Node.js and TypeScript, AI agents, and a browser that revs."></a>

### 🏎️ I taught a browser to sound like a different engine

It pulls live rpm, load, pedal and boost out of a real car over Web Bluetooth, then synthesizes another engine through the speakers, sample by sample.

- **38 engines**, generated in an AudioWorklet
- Bluetooth audio lags, so it **predicts the rpm up to 150 ms ahead**
- One adapter spoke a private protocol, so the app **learned it from a Bluetooth capture**

**[▶ Start an engine](https://zaid4kspr.github.io/engine-swap-audio/)** · no car needed, there's a demo mode

### ⚡ I made a permission check 10 times faster

<img src="race.svg" width="100%" alt="The new check finishes ten times for every one of the old check, at 8 ms per request">

Every request waited on Keycloak. I swapped that for my own service with direct SQL. The race above is to scale.

### 📦 I moved in-store orders to real time

<img src="pipeline.svg" width="100%" alt="Order pipeline from shop floor to Kafka to Redis to checkout">

### 🧪 Also from the workshop

| | |
|---|---|
| 🤖 **LLM care assistant** | Drafts replies from past conversations with vector search. A human always has the last word. |
| 🛒 **Store transplant** | BigCommerce to Shopify, with thousands of live subscriptions carried over. |
| 🌙 **Night shift** | A job that moves 100,000+ orders to BigQuery while everyone sleeps. |
| 🛵 **Delivery platform** | Thousands of parcels a day, hundreds of drivers, tracked live. |

<details>
<summary><b>🧰 Open the toolbox</b></summary>
<br>

**Backend** Node.js, TypeScript, NestJS, Express, GraphQL, gRPC, Kafka<br>
**Data** PostgreSQL, MongoDB, Redis, BigQuery<br>
**AI** RAG, LLM integration, Claude Code, MCP, multi-agent workflows<br>
**Cloud** AWS, Azure, Docker, Kubernetes, CI/CD<br>
**Browser** React, Next.js, Web Audio, Web Bluetooth

</details>

<p align="center"><a href="https://www.linkedin.com/in/zaid-selmi-b45a83135">LinkedIn</a></p>
