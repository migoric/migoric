<!-- assets 钉在 commit SHA 上：jsdelivr 对分支路径有最长 12h 缓存，钉住可立即生效；
     以后改了 assets/*.svg 需把这里的 SHA 一起更新 -->
<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/migoric/migoric@a48d298a305425ef03c2f3d9fadfb407b10c0f08/assets/header.svg" width="100%" alt="migoric — building small, sharp tools for the desktop and the agent era"/>
</p>

<p align="center">
  <a href="https://github.com/migoric?tab=followers"><img src="https://img.shields.io/github/followers/migoric?style=flat-square&label=followers&labelColor=151412&color=DD4C4F&logo=github&logoColor=EDE8E0" alt="followers"/></a>
  <a href="https://github.com/migoric?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2Fmigoric&query=%24.public_repos&label=repos&style=flat-square&labelColor=151412&color=DD4C4F&logo=github&logoColor=EDE8E0" alt="public repos"/></a>
  <a href="https://migoric.github.io/blog"><img src="https://img.shields.io/badge/Blog-migoric.github.io-DD4C4F?style=flat-square&labelColor=151412&logo=rss&logoColor=EDE8E0" alt="blog"/></a>
</p>

### About

I build **agent-native** software — native Apple apps and TypeScript services where the model does only what a model can and the machine does the rest. Bring-your-own-key, tools that run on-device, and a working fallback for when the model isn't there. Every run should be able to explain itself — and if an agent is going to rewrite its own instructions, it should have to prove the rewrite against evidence first.

**agentia** is the through-line: a declarative framework for building agent services, a business host that makes them deployable, an evaluation harness that gates self-improvement with held-out evidence, and a site that documents the whole stack — framework → service → harness → feedback. The same idea shows up on the desktop in Meditor and in the embedded store behind mstore.

### Projects

- **[Meditor](https://github.com/migoric/Meditor)** — an agent-native document workstation for people who write technical docs on macOS. Point it at a repo and the agent drafts the design doc, the changelog, the weekly report; the preview renders instantly and you iterate together. MCP both ways, BYOK, under 10 MB, no Electron. `Swift` `SwiftUI`
- **[agentia](https://github.com/migoric/agentia)** — a declarative framework for agent services. Four kinds of capability declared with decorators and DI; every run yields a structured result and an observable call tree that carries its own cost. One package, zero runtime dependencies, on npm. `TypeScript`
- **[agentia-harness](https://github.com/migoric/agentia-harness)** — the eval and self-improvement loop that sits outside those services. Multi-turn eval cases, a train/holdout gate, and a decision ledger that records what a change predicted *before* it was tried. The loop may rewrite its own prompt assets, but only when a real evaluation says they got better, and it rolls the change back when they later stop working. `TypeScript`
- **[agentia-service](https://github.com/migoric/agentia-service)** — the multi-agent business host on top of agentia: tenants, auth, A2A, an OpenAI-compatible surface and intent routing. `TypeScript`
- **[agentia-site](https://github.com/migoric/agentia-site)** — the bilingual site for the agentia ecosystem; docs and version numbers are read live from the three repos at build time. `Astro` `JavaScript`
- **[mstore](https://github.com/migoric/mstore) / [mstore-db](https://github.com/migoric/mstore-db)** — a single-file embedded store for Node/TS: KV, bitmap-indexed business tables and large bodies in one file, group commit, zero runtime dependencies — plus its native macOS client with a bitmap query builder. `TypeScript` `Swift`
- **[jianxun · 简讯](https://github.com/migoric/jianxun)** — an AI news digest across 48 Chinese and English sources: classified, summarised and clustered into narrative threads, with an agent that reads the day's news for shippable product ideas. `TypeScript` `Cloudflare`
- **aquarelle** — an iOS watercolour studio. A tool-using agent drives on-device Core Image analysis, then hands off to a renderer, falling back to a fully local path when no key is configured. Private, work in progress. `Swift` `SwiftUI`

### Stack

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro"/>
  <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/macOS-555555?style=flat-square&logo=apple&logoColor=white" alt="macOS"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/MCP-151412?style=flat-square&logoColor=DD4C4F" alt="Model Context Protocol"/>
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare"/>
</p>

### Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.jsdelivr.net/gh/migoric/migoric@output/.github/output/github-contribution-grid-snake-dark.svg"/>
    <img src="https://cdn.jsdelivr.net/gh/migoric/migoric@output/.github/output/github-contribution-grid-snake.svg" width="100%" alt="contribution graph"/>
  </picture>
</p>
