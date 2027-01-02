<h1 align="center">Hi, I'm Batorshikh 👋</h1>
<p align="center"><b>AI / Forward Deployed / Platform Engineer</b> · AI agents · Kubernetes · Full-stack in any language</p>
<p align="center">
  <a href="https://www.linkedin.com/in/batorshih-gombojav-b2310b173/">LinkedIn</a> ·
  <a href="mailto:orshihorshhoo@gmail.com">orshihorshhoo@gmail.com</a>
</p>

> [!NOTE]
> 🟢 **I'm open to work.** I'm looking for my next role as an **AI Engineer**, **Forward Deployed Engineer** or **Platform Engineer**.
> If your team is hiring, email me at [orshihorshhoo@gmail.com](mailto:orshihorshhoo@gmail.com) or message me on [LinkedIn](https://www.linkedin.com/in/batorshih-gombojav-b2310b173/).

## What I can do for your team

- **AI engineering:** I build agents that do real work, not demos. I wrote and maintain a Go port of the Claude Agent SDK (hooks, tool permissions, in-process MCP tools, sessions) and run it in production services: an app builder where Claude Code builds and publishes apps inside per-project gVisor sandboxes, a security scanner that has an agent confirm findings before a human approves the report, and a RAG support assistant on pgvector that streams replies and hands over to a person. MCP servers, tool calling, human approval before risky steps, Mastra pipelines for bank-statement classification
- **Forward deployed:** I work with the customer, find the real problem and ship the fix. As founding engineer at MFlow I took Wellzo from an empty repo to the App Store in about 2.5 months: architecture, six Fastify APIs, four Next.js apps, iOS and Android apps, four payment providers and the eBarimt tax integration. Before that: an ERP (projects, purchasing, warehouse, HR) for a local company, POS backends wired into Khan Bank, QPay and eBarimt, and data integration for Oyu Tolgoi with the client's own teams
- **Platform / DevOps:** I own production delivery end to end. At Wellzo: dev, staging and prod environments, tracing and metrics with OpenTelemetry and SigNoz, and mobile releases with EAS Build and OTA updates (channels, runtime versions, TestFlight, Play bundles). At Andorean: a KubeEdge fleet of Raspberry Pi nodes mounted on excavators, streaming sensor data over MQTT and Kafka, plus Kubernetes and Jenkins CI/CD for the backend. Kubernetes, Argo CD GitOps, Envoy Gateway, PostgreSQL and Redis operations, Docker, Google Cloud, Linux. 8+ years in production, led a team of 3
- **Full-stack, any language:** I'm not tied to one stack and pick up new languages fast. Shipped production code in Go, TypeScript/JavaScript, Python, Java (Spring Boot, Quarkus), Rust and SQL, from backends and APIs to Next.js, React, Svelte, React Native and Electron front ends

## Open source

### 🇲🇳 Built for Mongolia
- [**mn-sms**](https://github.com/orshih6/mn-sms): send SMS through any Mongolian mobile operator from one package
- [**ebarimtv3**](https://github.com/orshih6/ebarimtv3): ready-to-run setup for Mongolia's eBarimt tax receipt system
- [**meetctl**](https://github.com/orshih6/meetctl): record in-person meetings on a Mac and get speaker-named transcripts and notes in Mongolian + English
- [**uneguictl**](https://github.com/orshih6/uneguictl): search unegui.mn, Mongolia's classifieds site, from the terminal
- [**emartmallctl**](https://github.com/orshih6/emartmallctl): search Emart Mongolia's prices, discounts and orders from the terminal

### 🤖 AI agents & MCP
- [**claude-agent-sdk-go**](https://github.com/orshih6/claude-agent-sdk-go): Claude Agent SDK for Go, an unofficial port of Anthropic's Python and TypeScript SDKs, with the official tests ported
- [**tinycode**](https://github.com/orshih6/tinycode): a very small coding agent in Go, standard library only, written to learn how an agent harness works: the agent loop, tools, permissions, context, memory, sub-agents and MCP, each explained in the docs
- [**iphone-mirror-mcp**](https://github.com/orshih6/iphone-mirror-mcp): lets an AI assistant see and use a real iPhone
- [**claude-mem-rs**](https://github.com/orshih6/claude-mem-rs): memory across Claude Code sessions, self-hosted and free in one Rust binary, with keyword + vector search over past work
- [**claude-handoff**](https://github.com/orshih6/claude-handoff): move an AI coding session to a server and back without losing it
- [**claude-tg**](https://github.com/orshih6/claude-tg): answer Claude Code's permission prompts, questions and plans from Telegram, and queue new work for it while it's busy
- [**metaadsctl**](https://github.com/orshih6/metaadsctl): manage Facebook and Instagram ads from the terminal or an AI assistant
- [**zeroclaw-ui**](https://github.com/orshih6/zeroclaw-ui): a Claude-style web UI for the ZeroClaw agent

### 🎬 Media APIs from the terminal
- [**pikactl**](https://github.com/orshih6/pikactl): run every Pika API operation (video, image, audio), with a price quote before spending
- [**vigglectl**](https://github.com/orshih6/vigglectl): Viggle's motion transfer, video, images and 3D, with the price shown before spending
- [**ytctl**](https://github.com/orshih6/ytctl): upload and manage YouTube videos from the terminal

### 🧱 Infrastructure & products
- [**webmail**](https://github.com/orshih6/webmail): a fast, secure IMAP/SMTP email client (Rust + Svelte), the webmail of my email hosting product
- [**billing**](https://github.com/orshih6/billing): multi-tenant billing in Go with a double-entry ledger and signed webhooks
- [**meetify**](https://github.com/orshih6/meetify): local-first Electron app that records meetings, transcribes live and summarises with AI agents

### 🍎 Apps
- [**eyelevel**](https://github.com/orshih6/eyelevel): macOS menu-bar app that warns when your head stays tilted or turned
- [**react-native-platform-face-detector**](https://github.com/orshih6/react-native-platform-face-detector): face detection for React Native with Apple Vision on iOS and ML Kit on Android
- [**tvctl**](https://github.com/orshih6/tvctl): control a Samsung TV from Telegram, including plain-language requests
