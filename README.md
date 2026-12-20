<p align="center">
  <img src="assets/banner.svg" alt="Awesome Mobile & Edge Data Synchronization Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Mobile-Edge-Data-Synchronization/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Mobile-Edge-Data-Synchronization?style=flat-square" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔄 Awesome Mobile & Edge Data Synchronization

## 🚀 Top Mobile & Edge Data Synchronization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Bidirectional Edge Replication, Offline-First Sync Engines, CRDT State Merge & Peer-to-Peer Mobile Data*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile & Edge Data Synchronization**. These systems synchronize structured records, documents, and binary blobs between mobile/edge clients (iOS, Android, React Native, Flutter, browsers, and IoT gateways) and cloud databases—handling intermittent connectivity, partial replication, delta streaming, and deterministic conflict resolution (CRDTs, operational transformation, and commit-log rebasing).

**Open-source emphasis**: This list highlights major active projects for self-hosted Postgres-to-SQLite sync engines, Rust/TypeScript commit-log synchronizers, CRDT extensions, peer-to-peer BLE/LAN/QUIC mobile sync libraries, and reactive offline stores — ideal for mobile engineers, edge architects, and local-first software developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global mobile & edge data synchronization and offline-first database market is estimated at **$4.5B–$6.5B+** (spanning mobile BaaS, edge replication, and real-time sync infrastructure), growing rapidly with AI-at-the-edge, IoT telemetry, and local-first applications. The sector is **moderately fragmented**: hyperscalers (AWS, Google) and incumbent database vendors (MongoDB, Couchbase) hold significant enterprise share, while agile open-core and local-first challengers (Supabase, PowerSync, ElectricSQL, Ditto) rapidly capture developer mindshare.

---

## ☁️ SaaS/Hosted Platforms

Sorted by **Company Size (Market Cap / Valuation / Revenue)** descending:

| Platform | Description | Starting Price | Free Tier Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS AppSync](https://aws.amazon.com/appsync/)** | Serverless GraphQL & Pub/Sub API gateway with offline mobile sync and automated conflict resolution via AWS Amplify. | **$4.00** per 1M query/mutation ops + **$2.00** per 1M real-time updates | **12-month AWS Free Tier**: 250k query/mutation ops, 250k real-time updates, and 600k connection-minutes/mo | **~$2.0T+** Market Cap (Amazon / AWS ~$100B+ ARR) |
| **[Firebase Realtime DB & Firestore](https://firebase.google.com/)** | Managed Google Cloud NoSQL databases with built-in mobile disk persistence, offline write queuing, and real-time listeners. | **Blaze Plan**: $0.06/100k reads (Firestore) & $5/GB stored (RTDB) | **Spark Plan (Forever Free)**: 1 GiB storage, 50k reads/day, 20k writes/day (Firestore); 100 concurrent connections (RTDB) | **~$2.0T+** Market Cap (Alphabet / Google) |
| **[ElectricSQL Cloud](https://electric-sql.com/)** | PostgreSQL logical-replication sync layer streaming partial data ("Shapes") over HTTP into local web and mobile stores. | **Pro Plan**: $249/mo (Scale $1,999/mo); PAYG $1/1M writes | **Forever Free Open-Source** self-hosted engine; Cloud bills under $5/mo historically waived | **~$190B** Valuation (Acquired by Databricks in Aug 2026) |
| **[MongoDB Atlas & Realm SDKs](https://www.mongodb.com/)** | Mobile object database and cloud data platform supporting offline local persistence and reactive data sync on iOS, Android, and RN. | **Atlas Dedicated**: $57/mo (M10); Device Sync $0.08/1M ops | **M0 Forever Free**: 512 MB storage, 100 max connections, and 10 GB/mo data transfer | **~$20B+** Market Cap (~$1.9B+ ARR) |
| **[Supabase Realtime](https://supabase.com/)** | PostgreSQL platform delivering WebSocket Postgres Changes, Broadcast, Presence, and native integrations with sync engines. | **Pro Plan**: $25/mo (500 peak concurrent connections, 5M messages) | **Forever Free**: 200 peak concurrent connections, 2M messages/mo, and 500 MB database | **~$2B+** Valuation |
| **[Couchbase Mobile (Capella)](https://www.couchbase.com/)** | Unified cloud-to-edge-to-device database combining Couchbase Lite embedded storage, Sync Gateway, and P2P mobile replication. | **Capella App Services**: ~$0.45/hr (~$328/mo) per node | **30-day Free Trial** (50 GB storage, 1 node) + **Forever Free** self-hosted Community Edition | **~$1B+** Market Cap (~$200M+ ARR) |
| **[Ditto](https://ditto.live/)** | Edge-native P2P CRDT sync platform replicating data directly across mobile and IoT devices via BLE, Wi-Fi Aware, and LAN. | **Pro / Enterprise**: Sales-quoted by concurrent cloud connections | **Forever Free Developer Tier**: Up to 10 concurrent cloud device connections, 2 GB storage, 5 GB transfer | **$462M** Valuation (Series B, $145M+ raised) |
| **[PowerSync Cloud](https://www.powersync.com/)** | Managed bidirectional sync service replicating PostgreSQL, MongoDB, MySQL, and SQL Server into client-side SQLite. | **Pro Plan**: $49/mo (30 GB synced, 10 GB hosted, 1,000 peak clients) | **Forever Free**: 2 GB/mo synced, 500 MB hosted, 50 peak concurrent clients, 2 instances | **Private** (Early-stage startup, Journey Mobile, Inc.) |
| **[RxDB Premium](https://rxdb.info/)** | Local-first reactive NoSQL database offering commercial replication connectors and high-performance SQLite/OPFS storages. | **Commercial License**: Per-app paid licensing for Premium plugins | **Forever Free (Apache-2.0 Core)**: Unlimited local IndexedDB/Dexie.js storage & standard sync plugins | **Private** (Open-core independent) |
| **[WatermelonDB (DIY Sync)](https://watermelondb.dev/)** | High-performance lazy-loading SQLite framework for React Native and web built around a clean pull/push JSON delta sync protocol. | **$0 Software License** (Self-hosted backend infra cost only) | **Forever Free (MIT)**: Unlimited local SQLite records and full client-side `synchronize()` engine | **Private** (Nozbe / Open-source) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by **GitHub_Stars** descending:

- **[RxDB (`pubkey/rxdb`)](https://github.com/pubkey/rxdb)** [![GitHub_Stars](https://img.shields.io/github/stars/pubkey/rxdb?style=social&color=white)](https://github.com/pubkey/rxdb/stargazers)  
  Apache-2.0 reactive, offline-first NoSQL database for JavaScript, React Native, Capacitor, and Electron backed by IndexedDB, SQLite, or OPFS.

- **[Yjs (`yjs/yjs`)](https://github.com/yjs/yjs)** [![GitHub_Stars](https://img.shields.io/github/stars/yjs/yjs?style=social&color=white)](https://github.com/yjs/yjs/stargazers)  
  High-performance modular CRDT framework for building collaborative offline-first and peer-to-peer applications.

- **[PouchDB (`pouchdb/pouchdb`)](https://github.com/pouchdb/pouchdb)** [![GitHub_Stars](https://img.shields.io/github/stars/pouchdb/pouchdb?style=social&color=white)](https://github.com/pouchdb/pouchdb/stargazers)  
  Battle-tested open-source JavaScript database inspired by Apache CouchDB that persists data locally offline and replicates seamlessly with CouchDB-compatible servers.

- **[WatermelonDB (`Nozbe/WatermelonDB`)](https://github.com/Nozbe/WatermelonDB)** [![GitHub_Stars](https://img.shields.io/github/stars/Nozbe/WatermelonDB?style=social&color=white)](https://github.com/Nozbe/WatermelonDB/stargazers)  
  Open-source reactive database framework built on SQLite for React Native and web apps, engineered for tens of thousands of records and custom pull/push sync.

- **[ElectricSQL (`electric-sql/electric`)](https://github.com/electric-sql/electric)** [![GitHub_Stars](https://img.shields.io/github/stars/electric-sql/electric?style=social&color=white)](https://github.com/electric-sql/electric/stargazers)  
  Open-source Elixir-based PostgreSQL sync engine streaming logical replication changes over HTTP into local client databases and PGlite.

- **[Automerge (`automerge/automerge`)](https://github.com/automerge/automerge)** [![GitHub_Stars](https://img.shields.io/github/stars/automerge/automerge?style=social&color=white)](https://github.com/automerge/automerge/stargazers)  
  Rust/WASM JSON CRDT library enabling local-first data structures with automatic conflict-free merging across mobile and web devices.

- **[Loro (`loro-dev/loro`)](https://github.com/loro-dev/loro)** [![GitHub_Stars](https://img.shields.io/github/stars/loro-dev/loro?style=social&color=white)](https://github.com/loro-dev/loro/stargazers)  
  High-performance Rust CRDT library supporting rich text, list, map, and tree structures for local-first and edge collaboration.

- **[TinyBase (`tinyplex/tinybase`)](https://github.com/tinyplex/tinybase)** [![GitHub_Stars](https://img.shields.io/github/stars/tinyplex/tinybase?style=social&color=white)](https://github.com/tinyplex/tinybase/stargazers)  
  Lightweight reactive data store and CRDT sync engine for TypeScript/JavaScript supporting Expo SQLite, PGlite, IndexedDB, Yjs, and WebSocket synchronizers.

- **[cr-sqlite (`vlcn-io/cr-sqlite`)](https://github.com/vlcn-io/cr-sqlite)** [![GitHub_Stars](https://img.shields.io/github/stars/vlcn-io/cr-sqlite?style=social&color=white)](https://github.com/vlcn-io/cr-sqlite/stargazers)  
  C/Rust loadable SQLite extension enabling multi-writer Conflict-Free Replicated Data Types (CRDTs) and cell-level delta merging across edge devices.

- **[LiveStore (`livestorejs/livestore`)](https://github.com/livestorejs/livestore)** [![GitHub_Stars](https://img.shields.io/github/stars/livestorejs/livestore?style=social&color=white)](https://github.com/livestorejs/livestore/stargazers)  
  Next-generation event-sourced local-first state management framework powered by reactive SQLite and a built-in synchronization engine.

- **[Zero (`rocicorp/mono`)](https://github.com/rocicorp/mono)** [![GitHub_Stars](https://img.shields.io/github/stars/rocicorp/mono?style=social&color=white)](https://github.com/rocicorp/mono/stargazers)  
  Open-source general-purpose sync engine from the creators of Replicache syncing PostgreSQL into client-side SQLite WASM with instant optimistic mutations.

- **[Triplit (`aspen-cloud/triplit`)](https://github.com/aspen-cloud/triplit)** [![GitHub_Stars](https://img.shields.io/github/stars/aspen-cloud/triplit?style=social&color=white)](https://github.com/aspen-cloud/triplit/stargazers)  
  Open-source full-stack database and sync engine synchronizing structured relational data between server and browser/mobile clients in real time.

- **[SQLSync (`orbitinghail/sqlsync`)](https://github.com/orbitinghail/sqlsync)** [![GitHub_Stars](https://img.shields.io/github/stars/orbitinghail/sqlsync?style=social&color=white)](https://github.com/orbitinghail/sqlsync/stargazers)  
  Rust collaborative offline-first SQLite wrapper syncing state across devices and edge workers.

- **[Evolu (`evoluhq/evolu`)](https://github.com/evoluhq/evolu)** [![GitHub_Stars](https://img.shields.io/github/stars/evoluhq/evolu?style=social&color=white)](https://github.com/evoluhq/evolu/stargazers)  
  Privacy-first, end-to-end encrypted local-first SQLite platform with typed schemas and CRDT synchronization for React, React Native, and Expo.

- **[sqlite-sync (`sqliteai/sqlite-sync`)](https://github.com/sqliteai/sqlite-sync)** [![GitHub_Stars](https://img.shields.io/github/stars/sqliteai/sqlite-sync?style=social&color=white)](https://github.com/sqliteai/sqlite-sync/stargazers)  
  CRDT-based offline-first sync extension for SQLite synchronizing mobile, desktop, and AI agent databases automatically with PostgreSQL, Supabase, or SQLite Cloud.

- **[PowerSync Service (`powersync-ja/powersync-service`)](https://github.com/powersync-ja/powersync-service)** [![GitHub_Stars](https://img.shields.io/github/stars/powersync-ja/powersync-service?style=social&color=white)](https://github.com/powersync-ja/powersync-service/stargazers)  
  Open-source sync engine and Apache-2.0 client SDKs (Flutter, React Native, Swift, Kotlin, JS) bi-directionally syncing Postgres, MongoDB, and MySQL with local SQLite.

- **[Syncular (`syncular/syncular`)](https://github.com/syncular/syncular)** [![GitHub_Stars](https://img.shields.io/github/stars/syncular/syncular?style=social&color=white)](https://github.com/syncular/syncular/stargazers)  
  Offline-first SQL synchronization engine with TypeScript and Rust cores keeping local SQLite databases in sync across Swift, Kotlin, Flutter, React Native, and OPFS via a server commit log.

- **[Jazz (`garden-co/jazz`)](https://github.com/garden-co/jazz)** [![GitHub_Stars](https://img.shields.io/github/stars/garden-co/jazz?style=social&color=white)](https://github.com/garden-co/jazz/stargazers)  
  MIT-licensed distributed state and local-first sync framework providing end-to-end encrypted collaborative values (`CoValues`) across mobile and web.

- **[SyncUp (`siddarthkay/syncup`)](https://github.com/siddarthkay/syncup)** [![GitHub_Stars](https://img.shields.io/github/stars/siddarthkay/syncup?style=social&color=white)](https://github.com/siddarthkay/syncup/stargazers)  
  Open-source React Native + GoMobile Syncthing client synchronizing edge files across iOS and Android.

- **[Loomabase (`JustVugg/loomabase`)](https://github.com/JustVugg/loomabase)** [![GitHub_Stars](https://img.shields.io/github/stars/JustVugg/loomabase?style=social&color=white)](https://github.com/JustVugg/loomabase/stargazers)  
  Auditable Rust offline-first synchronization engine connecting client SQLite databases with PostgreSQL using column-level LWW CRDT registers and Lamport clocks.

- **[self-sync (`michaelshimeles/self-sync`)](https://github.com/michaelshimeles/self-sync)** [![GitHub_Stars](https://img.shields.io/github/stars/michaelshimeles/self-sync?style=social&color=white)](https://github.com/michaelshimeles/self-sync/stargazers)  
  Lightweight TypeScript local-first sync engine over IndexedDB, Postgres, and MySQL.

- **[synclets (`tinyplex/synclets`)](https://github.com/tinyplex/synclets)** [![GitHub_Stars](https://img.shields.io/github/stars/tinyplex/synclets?style=social&color=white)](https://github.com/tinyplex/synclets/stargazers)  
  Minimalist TypeScript synclets for local-first applications.

- **[Syncable (`Mr-Pepe/syncable`)](https://github.com/Mr-Pepe/syncable)** [![GitHub_Stars](https://img.shields.io/github/stars/Mr-Pepe/syncable?style=social&color=white)](https://github.com/Mr-Pepe/syncable/stargazers)  
  Open-source Flutter library providing offline-first multi-device data synchronization between local Drift SQLite databases and Supabase backends.

- **[Android-Offline-First-Supabase-Library](https://github.com/novumlogic/Android-Offline-First-Supabase-Library)** [![GitHub_Stars](https://img.shields.io/github/stars/novumlogic/Android-Offline-First-Supabase-Library?style=social&color=white)](https://github.com/novumlogic/Android-Offline-First-Supabase-Library/stargazers)  
  Kotlin Android synchronization library managing offline consistency, network change triggers, and conflict resolution between local Room SQLite and Supabase.

- **[Android P2P Sync (`opensrp/android-p2p-sync`)](https://github.com/opensrp/android-p2p-sync)** [![GitHub_Stars](https://img.shields.io/github/stars/opensrp/android-p2p-sync?style=social&color=white)](https://github.com/opensrp/android-p2p-sync/stargazers)  
  Open-source Android library wrapping Google Nearby Connections API to synchronize SQLite records directly peer-to-peer between field devices without internet.

**Frameworks for building custom systems**: Combine **PowerSync / ElectricSQL / Syncular** with **PostgreSQL**, **WatermelonDB / Drift / Expo SQLite**, **cr-sqlite**, and **Google Nearby Connections / WebRTC** for resilient cloud-to-edge and peer-to-peer mobile synchronization.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Mobile-Edge-Data-Synchronization&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Mobile-Edge-Data-Synchronization&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Mobile-Edge-Data-Synchronization&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Mobile-Edge-Data-Synchronization&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Mobile & Edge Data Synchronization**! If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new sync engines or updates
- 📢 **Sharing** it with your team and fellow mobile/edge engineers

If you'd like to support my open-source work, you can buy me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)**!

---

## ⚖️ Disclaimer

This list is for informational purposes only. Pricing, valuations, Stars_Counts, and product features are subject to change—always verify directly with the respective providers.
