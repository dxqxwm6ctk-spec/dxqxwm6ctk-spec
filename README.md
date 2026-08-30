<!--
  Written by hand, kept honest: every claim on this page maps to something
  you can open — a store listing, a live URL, a repo, or a badge.
  If it isn't linked, it isn't claimed.
-->

<div align="center">
  <img src="assets/banner.svg" alt="Alhasan Farag — Software Engineer, Mobile and Platforms, Amman, Jordan" width="100%">
</div>

<div align="center">
  <a href="https://alhasanfaragdev.netlify.app"><b>Portfolio</b></a> &nbsp;·&nbsp;
  <a href="https://play.google.com/store/apps/developer?id=Alhasan+Labs"><b>Google Play</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/alhasan-farag-93b719397"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:alhasanfarg3@gmail.com"><b>Email</b></a> &nbsp;·&nbsp;
  <a href="https://t.me/alhasanfarag1"><b>Telegram</b></a>
</div>

---

## About

I build mobile apps that reach production, and the platforms that run behind them.

Most of my work is Flutter on the front, a typed API and a real database behind it, and an admin dashboard someone actually runs the business from. I publish to Google Play under **Alhasan Labs**, treat Arabic-first RTL as a design decision rather than a translation pass, and I'm studying Software Engineering in Amman (expected 2028).

What I care about is the part side projects usually skip: the state nobody planned for, the empty screen, the order that fails halfway, the release that still has to go out on a Tuesday.

---

## Featured Work

### GasGo — home gas delivery platform

A full delivery product for home gas cylinders in Jordan, built in 2026 with a friend: a customer app, a driver app, and role-based dashboards for the platform owner and for every licensed agency.

**The problem** — ordering gas means a phone call and then waiting blind: no confirmed price, no ETA, no idea where the driver is. Behind the counter, each licensed agency runs its own drivers, orders and cash with no shared system.

**The approach** — one product across three surfaces on a single API, so an order moves through one lifecycle (`pending → assigned → loading → on the way → delivered`) that every role sees from its own view.

**The build** — NestJS and Prisma over PostgreSQL, with socket.io pushing order status and driver location live. Both apps are Flutter, Arabic RTL, using OpenStreetMap for address pinning and tracking. Order lifecycle and revenue split are enforced server-side, never in the client.

- **Role** — product build across mobile, API and dashboards
- **Platform** — Android / iOS (Flutter) with web dashboards
- **Stack** — Flutter · Dart · NestJS · Prisma · PostgreSQL · socket.io · OpenStreetMap · Docker
- **Deployment** — Railway, as one production stack: PostGIS-enabled PostgreSQL, Redis, and the API
- **Status** — running in production; both apps build against the live environment

[Screens and write-up](https://alhasanfaragdev.netlify.app/#works)

### Block Siege — published mobile game

A strategic block-defense game, live on Google Play. Tower-defense mechanics with siege combat, a dark-fantasy visual identity, and a full release cycle behind it: signed build, store listing, policy compliance, production rollout.

- **Role** — solo: game, art direction, publishing
- **Platform** — Android
- **Stack** — Unity · C#
- **Status** — live on Google Play

[Google Play](https://play.google.com/store/apps/details?id=com.onesec.late.onesecondlate)

### Alhasan Code — learn-to-code platform

An interactive web platform for learning programming: structured paths, practical lessons, and a responsive interface built for self-paced study.

- **Role** — solo: product, UI, build, deployment
- **Platform** — web
- **Stack** — React · Netlify
- **Status** — live

[alhasancode.netlify.app](https://alhasancode.netlify.app/)

### Cloud Toys — online toy store

An e-commerce storefront serving customers in Jordan: browsing, cart and order placement in a deliberately quiet, uncluttered flow.

- **Role** — solo: storefront build and deployment
- **Platform** — web
- **Stack** — TypeScript · React · Netlify
- **Status** — live

[cloudtoys.netlify.app](https://cloudtoys.netlify.app)

### Unimove — campus transit app

A ride app for private university students in Jordan: students request on-campus shuttle rides, and fleet leaders assign buses to loading zones in real time. Sign-in is restricted to university Microsoft accounts through Entra ID.

- **Role** — mobile app and fleet-leader dashboard
- **Platform** — mobile
- **Stack** — Flutter · Microsoft Entra ID
- **Status** — built in 2026, not publicly listed

---

## What I Build

- **Mobile applications** — Flutter, Arabic-first RTL, published to Google Play
- **Delivery and logistics platforms** — orders, drivers, live tracking, role-based operations
- **Location-based products** — map pinning, live position streams, route context
- **Business dashboards** — the operator side of a product, not only the customer side
- **E-commerce and learning platforms** — storefronts and structured content on the web
- **Telegram bots** — webhook services with real conversation state, not command scripts

<!-- Nothing is on this list without a project behind it. That's the whole rule. -->

---

## Tech Stack

- **Mobile** — Flutter · Dart · Android
- **Web** — React · TypeScript · Tailwind CSS
- **Backend** — NestJS · Node.js · REST · socket.io
- **Bots** — Telegram Bot API · webhooks · inline keyboards · deep links · n8n
- **Database** — PostgreSQL · Prisma · Firebase Realtime Database
- **Game** — Unity · C#
- **Maps** — OpenStreetMap · geolocation and live tracking
- **Deployment** — Railway · Netlify · Docker · App Store Connect · Google Play Console
- **Tools** — Git · GitHub Actions · Postman · n8n
- **Environments** — Windows (in depth) · macOS · Linux · WSL · virtual machines

---

## Release Engineering

Publishing is part of the build, not a step bolted on after it. I take releases through both stores.

**Apple App Store** — Xcode archive, validate and upload through App Store Connect, with certificates, provisioning profiles and capabilities kept in order. TestFlight for internal and external testers, Beta App Review before an external group goes live. App Review Guidelines in practice: App Privacy details, in-app account deletion, permission purpose strings, export compliance. Screenshots per device class, localized metadata, phased release — and rejections read properly and resubmitted, not guessed at.

**Google Play** — signed AAB/APK releases with Play App Signing, store listing and ASO assets, the Data Safety form and policy declarations, internal/closed/open testing tracks, staged production rollouts, and post-launch crash and update management.

---

## How I Work

**01 — Ship the whole loop.**<br>
A feature isn't finished at the happy path. It's finished when the failure, the empty state and the retry are handled too.

**02 — The server decides.**<br>
Money, state and permissions live behind the API. Clients render; they don't get to be trusted.

**03 — Arabic is not a translation layer.**<br>
RTL, numerals and typography are decided at the start of a design, never patched in at the end.

---

## Certifications

[![Microsoft Certified: Azure Fundamentals](https://img.shields.io/badge/Microsoft-Azure_Fundamentals-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)](https://www.credly.com/badges/0fd3ff20-797d-45c0-ba89-df85a9b544dd/public_url)
[![Cisco Certified: Network Defense](https://img.shields.io/badge/Cisco-Network_Defense-1BA0D7?style=flat-square&logo=cisco&logoColor=white)](https://www.credly.com/badges/9970a0d0-2cd1-4498-a7f1-bbe09acbf25f/public_url)

Both verifiable on Credly.

---

## Contact

Open for internships, freelance work, and collaboration.

[alhasanfarg3@gmail.com](mailto:alhasanfarg3@gmail.com) · [LinkedIn](https://www.linkedin.com/in/alhasan-farag-93b719397) · [Telegram](https://t.me/alhasanfarag1) · [Portfolio](https://alhasanfaragdev.netlify.app)

<div align="center">
  <sub>Amman, Jordan — building things that ship</sub>
</div>

<!--
  $ git log --reverse --oneline | head -1
  2020  an Arabic grammar app built in Sketchware, before I could write real code.
  Everything above is the same curiosity with better tools.
-->
