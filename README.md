# Zaid Selmi

I build backends in Node.js and TypeScript, and lately a lot of things with AI agents.

## Things I've built

**[Engine Swap Audio](https://zaid4kspr.github.io/engine-swap-audio/)** makes a car sound like a different engine.
- Reads live rpm, load, pedal and boost from the car over Web Bluetooth
- Synthesizes the sound in real time in an AudioWorklet, with 38 engine profiles
- Predicts rpm up to 150 ms ahead to hide the Bluetooth audio delay
- Learned a private adapter protocol from a Bluetooth capture

**Permission service.** Replaced a slow Keycloak check with direct SQL. 10 times faster, down to 8 ms per request.
`Node.js` `TypeScript` `PostgreSQL` `GraphQL` `gRPC`

**Real-time order pipeline** for an in-store point of sale.
`NestJS` `Kafka` `Redis`

**LLM assistant** that drafts replies using vector search over past conversations. A person approves each one.
`Node.js` `RAG` `LLM`

**Subscription store migration** from BigCommerce to Shopify, with a nightly pipeline moving 100,000+ orders to BigQuery.
`TypeScript` `Shopify` `Azure` `BigQuery`

**Delivery platform** handling thousands of parcels a day, with live driver tracking.
`Node.js` `MongoDB` `Microservices`

## Toolbox

| | |
|---|---|
| **Backend** | Node.js, TypeScript, NestJS, Express, GraphQL, gRPC, Kafka |
| **Data** | PostgreSQL, MongoDB, Redis, BigQuery |
| **AI** | LLM integration, RAG, Claude Code, MCP, multi-agent workflows |
| **Cloud** | AWS, Azure, Docker, Kubernetes, CI/CD |
| **Frontend** | React, Next.js, Web Audio, Web Bluetooth |

[LinkedIn](https://www.linkedin.com/in/zaid-selmi-b45a83135)
