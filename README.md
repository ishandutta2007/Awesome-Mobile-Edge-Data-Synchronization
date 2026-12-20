# Awesome-Mobile-Edge-Data-Synchronization

# Top Mobile & Edge Data Synchronization Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Bidirectional Edge Replication, Offline-First Sync Engines, CRDT State Merge & Peer-to-Peer Mobile Data*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Mobile & Edge Data Synchronization**. These systems synchronize structured records, documents, and binary blobs between mobile/edge clients (iOS, Android, React Native, Flutter, browsers, and IoT gateways) and cloud databases—handling intermittent connectivity, partial replication, delta streaming, and deterministic conflict resolution (CRDTs, operational transformation, and commit-log rebasing).

**Examples** include MongoDB Atlas Device Sync, PowerSync, ElectricSQL, RxDB, Couchbase Mobile, Firebase Realtime Database, AWS AppSync, Ditto, WatermelonDB, and Supabase Realtime (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted Postgres-to-SQLite sync engines, Rust/TypeScript commit-log synchronizers, CRDT extensions, peer-to-peer BLE/LAN/QUIC mobile sync libraries, and reactive offline stores — ideal for mobile engineers, edge architects, and local-first software developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas & Realm Device SDKs](https://mongodb.com)**  
  Mobile object database and cloud data platform supporting offline local persistence and reactive data synchronization on iOS, Android, and React Native.

- **[PowerSync Cloud](https://powersync.com)**  
  Managed bidirectional sync service replicating PostgreSQL, MongoDB, MySQL, and SQL Server into client-side SQLite for Flutter, React Native, Swift, Kotlin, and web.

- **[ElectricSQL Cloud](https://electric-sql.com)**  
  Managed PostgreSQL logical-replication sync layer streaming partial data ("Shapes") over HTTP into local web and mobile stores with sub-millisecond reactivity.

- **[RxDB (Premium Sync & Replication Plugins)](https://rxdb.info)**  
  Local-first reactive NoSQL database offering managed-ready replication connectors for GraphQL, CouchDB, Firestore, Supabase, and WebRTC peer-to-peer sync.

- **[Couchbase Mobile (Capella App Services & Edge Server)](https://www.couchbase.com/blog/mobile-peer-to-peer-data-sync/)**  
  Unified cloud-to-edge-to-device database ecosystem combining Couchbase Lite embedded storage, Sync Gateway, and peer-to-peer mobile replication.

- **[Firebase Realtime Database & Cloud Firestore](https://google.com)**  
  Managed Google cloud NoSQL databases providing built-in mobile disk persistence, offline write queuing, and low-latency multi-device listeners.

- **[AWS AppSync](https://amazon.com)**  
  Serverless GraphQL and Pub/Sub API gateway offering offline mobile data synchronization, local caching, and automated conflict resolution via AWS Amplify.

- **[Ditto](https://ditto.live)**  
  Edge-native peer-to-peer CRDT sync platform replicating data directly across mobile and IoT devices via Bluetooth LE, Wi-Fi Aware, LAN, and cloud without internet.

- **[WatermelonDB (Enterprise Sync Adapters)](https://watermelondb.dev)**  
  High-performance lazy-loading SQLite framework for React Native and web built around a clean pull/push JSON delta synchronization protocol.

- **[Supabase Realtime & Self-Hosted Stack](https://supabase.com)**  
  PostgreSQL platform delivering WebSocket Postgres Changes, Broadcast, Presence, and native integrations with PowerSync, ElectricSQL, and SQLite-Sync.

## Open-Source GitHub Projects

- **[PowerSync Service & Client SDKs](https://github.com)**  
  Open-source sync engine and Apache-2.0 client SDKs (Flutter, React Native, Swift, Kotlin, JS) bi-directionally syncing Postgres, MongoDB, and MySQL with local SQLite.

- **[ElectricSQL](https://github.com)**  
  Open-source Elixir-based PostgreSQL sync engine streaming logical replication changes over HTTP into local client databases and PGlite.

- **[WatermelonDB](https://github.com)**  
  Open-source reactive database framework built on SQLite for React Native and web apps, engineered for tens of thousands of records and custom pull/push sync.

- **[RxDB (Core)](https://github.com)**  
  Apache-2.0 reactive, offline-first NoSQL database for JavaScript, React Native, Capacitor, and Electron backed by IndexedDB, SQLite, or OPFS.

- **[Syncular (`syncular/syncular`)](https://github.com/syncular/syncular)**  
  Offline-first SQL synchronization engine with TypeScript and Rust cores keeping local SQLite databases in sync across Swift, Kotlin, Flutter, React Native, and OPFS via a server commit log.

- **[Zero (`rocicorp/mono`)](https://github.com)**  
  Open-source general-purpose sync engine from the creators of Replicache syncing PostgreSQL into client-side SQLite WASM with instant optimistic mutations.

- **[sqlite-sync (`sqliteai/sqlite-sync`)](https://github.com/sqliteai/sqlite-sync)**  
  CRDT-based offline-first sync extension for SQLite synchronizing mobile, desktop, and AI agent databases automatically with PostgreSQL, Supabase, or SQLite Cloud.

- **[cr-sqlite (`vlcn-io/cr-sqlite`)](https://github.com)**  
  C/Rust loadable SQLite extension enabling multi-writer Conflict-Free Replicated Data Types (CRDTs) and cell-level delta merging across edge devices.

- **[Loomabase (`JustVugg/loomabase`)](https://github.com/JustVugg/loomabase)**  
  Auditable Rust offline-first synchronization engine connecting client SQLite databases with PostgreSQL using column-level LWW CRDT registers and Lamport clocks.

- **[Triplit (`aspen-cloud/triplit`)](https://github.com)**  
  Open-source full-stack database and sync engine synchronizing structured relational data between server and browser/mobile clients in real time.

- **[PouchDB](https://github.com)**  
  Battle-tested open-source JavaScript database inspired by Apache CouchDB that persists data locally offline and replicates seamlessly with CouchDB-compatible servers.

- **[TinyBase (`tinyplex/tinybase`)](https://github.com)**  
  Lightweight reactive data store and CRDT sync engine for TypeScript/JavaScript supporting Expo SQLite, PGlite, IndexedDB, Yjs, and WebSocket synchronizers.

- **[LiveStore (`livestorejs/livestore`)](https://github.com)**  
  Next-generation event-sourced local-first state management framework powered by reactive SQLite and a built-in synchronization engine.

- **[Jazz (`garden-co/jazz`)](https://github.com)**  
  MIT-licensed distributed state and local-first sync framework providing end-to-end encrypted collaborative values (`CoValues`) across mobile and web.

- **[Evolu (`evoluhq/evolu`)](https://github.com)**  
  Privacy-first, end-to-end encrypted local-first SQLite platform with typed schemas and CRDT synchronization for React, React Native, and Expo.

- **[Android P2P Sync (`opensrp/android-p2p-sync`)](https://github.com/opensrp/android-p2p-sync)**  
  Open-source Android library wrapping Google Nearby Connections API to synchronize SQLite records directly peer-to-peer between field devices without internet.

- **[Android-Offline-First-Supabase-Library](https://github.com/novumlogic/Android-Offline-First-Supabase-Library)**  
  Kotlin Android synchronization library managing offline consistency, network change triggers, and conflict resolution between local Room SQLite and Supabase.

- **[Syncable (`Mr-Pepe/syncable`)](https://github.com/Mr-Pepe/syncable)**  
  Open-source Flutter library providing offline-first multi-device data synchronization between local Drift SQLite databases and Supabase backends.

### Additional Strong Open-Source Options

- **[Automerge](https://github.com)**, **[Yjs](https://github.com)**, and **[Loro](https://github.com)** for high-performance JSON/tree/text CRDT engines powering offline peer-to-peer collaboration.
- **[SyncUp (`siddarthkay/syncup`)](https://github.com/siddarthkay/syncup)** for an open-source React Native + GoMobile Syncthing client synchronizing edge files across iOS and Android.
- **[SQLSync (`orbitinghail/sqlsync`)](https://github.com)** for a Rust collaborative offline-first SQLite wrapper syncing state across devices and edge workers.
- **[self-sync (`michaelshimeles/self-sync`)](https://github.com)** and **[synclets (`tinyplex/synclets`)](https://github.com)** for lightweight TypeScript local-first sync engines over IndexedDB, Postgres, and MySQL.
- **[AMPLI-SYNC (SQLite-Sync)](https://github.com)** for bidirectional offline-first reconciliation between edge SQLite databases and PostgreSQL, MySQL, MS SQL, and Oracle.

**Frameworks for building custom systems**: Combine **PowerSync / ElectricSQL / Syncular** with **PostgreSQL**, **WatermelonDB / Drift / Expo SQLite**, **cr-sqlite**, and **Google Nearby Connections / WebRTC** for resilient cloud-to-edge and peer-to-peer mobile synchronization.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
