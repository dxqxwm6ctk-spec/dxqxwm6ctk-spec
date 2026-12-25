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
  <a href="https://apps.apple.com/jo/developer/alhasan-farag/id6806400782?l=ar"><b>App Store</b></a> &nbsp;·&nbsp;
  <a href="https://play.google.com/store/apps/developer?id=Alhasan+Labs"><b>Google Play</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/alhasan-farag-93b719397"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="mailto:alhasanfarg3@gmail.com"><b>Email</b></a> &nbsp;·&nbsp;
  <a href="https://t.me/alhasanfarag1"><b>Telegram</b></a>
</div>

---

## About

I build mobile apps that reach production, and the platforms that run behind them.

Most of my work is Flutter on the front, a typed API and a real database behind it, and an admin dashboard someone actually runs the business from. I also make games in Unity. I publish on the App Store under **Alhasan Farag** and on Google Play under **Alhasan Labs**, treat Arabic-first RTL as a design decision rather than a translation pass, and I'm studying Software Engineering in Amman (expected 2028).

What I care about is the part side projects usually skip: the state nobody planned for, the empty screen, the order that fails halfway, the release that still has to go out on a Tuesday.

---

## Featured Work

### Emberfin — underwater arcade game

<img src="assets/emberfin.jpg" alt="Emberfin title lit up in a dark sea" width="100%">

The sea went dark. You are a small fish that eats light: eat what is smaller, avoid what is not, and choose a new power every time you grow. 216 dives across eighteen seas, five playable fish, in English and Arabic.

- **Role** — solo: game design, code, art pipeline
- **Platform** — Android / iOS, by touch, keyboard, mouse or gamepad
- **Stack** — Unity 6 · C# · URP · Blender
- **Status** — complete, store release on the way

[Screens](https://alhasanfaragdev.netlify.app/#project-emberfin)

### GasGo — home gas delivery platform

A full delivery product for home gas cylinders in Jordan, built in 2026 with a friend: a customer app, a driver app, and role-based dashboards for the platform owner and for every licensed agency.

**The problem** — ordering gas means a phone call and then waiting blind: no confirmed price, no ETA, no idea where the driver is. Behind the counter, each licensed agency runs its own drivers, orders and cash with no shared system.

**The approach** — one product across three surfaces on a single API, so an order moves through one lifecycle (`pending → assigned → loading → on the way → delivered`) that every role sees from its own view.

**The build** — NestJS and Prisma over PostgreSQL, with socket.io pushing order status and driver location live. Both apps are Flutter, Arabic RTL, using OpenStreetMap for address pinning and tracking. Order lifecycle and revenue split are enforced server-side, never in the client.

- **Role** — product build across mobile, API and dashboards
- **Platform** — Android / iOS (Flutter) with web dashboards
- **Stack** — Flutter · Dart · NestJS · Prisma · PostgreSQL · socket.io · OpenStreetMap · Docker
- **Deployment** — Railway, as one production stack: PostGIS-enabled PostgreSQL, Redis, and the API
- **Status** — both apps live on the App Store and Google Play

[GasGo Customer — App Store](https://apps.apple.com/jo/app/gasgo-jo/id6806400779?l=ar) &nbsp;·&nbsp; [GasGo Customer — Google Play](https://play.google.com/store/apps/details?id=com.gasgo.customer)<br>
[GasGo Driver — App Store](https://apps.apple.com/jo/app/gasgo-driver-jo/id6806401394?l=ar) &nbsp;·&nbsp; [GasGo Driver — Google Play](https://play.google.com/store/apps/details?id=com.gasgo.driver) &nbsp;·&nbsp; [Screens & write-up](https://alhasanfaragdev.netlify.app/#project-gazGo)

### Qarya Farm — a Jordanian village farm game

<img src="assets/qarya-farm.jpg" alt="Qarya Farm: grandparents by a stone house, a market stall and vegetable beds" width="100%">

Your grandfather left you land, a stone house and a stubborn donkey. Plant, press your own oil, bake in the taboon, and bring a whole village back to life at your own pace. 7 crops, 26 recipes, a story in six chapters, four seasons, Ramadan and Eid. Plays offline, in Arabic.

- **Role** — game design, code, art pipeline
- **Platform** — Android / iOS
- **Stack** — Unity 6 · C# · URP
- **Status** — store release on the way

[Screens](https://alhasanfaragdev.netlify.app/#project-qaryaFarm)

### WattWise — AI energy agent

<img src="assets/wattwise.jpg" alt="WattWise 3D house waiting for approval to turn off the bedroom AC" width="100%">

An AI agent that cuts a building's electricity use, and asks before it switches anything off. Give it a goal; it plans the steps, reads one power meter and the room sensors, spots waste, asks for approval, switches the load, then checks the saving on the meter. The safety rules live in code, outside the language model.

- **Role** — built with team AI Geeks for RoboCraft 2.0.0, organized by IEEE RAS at Jadara University (green economy and energy track)
- **Platform** — web dashboard, 3D house, Flutter phone app, ESP32 sensor kit
- **Stack** — Python · FastAPI · SQLite · Flutter · ESP32
- **Status** — competition entry; the online demo runs on simulated data

[Live demo](https://wattwise-79dq.onrender.com/index.html)

### Skillora — student skill exchange

<img src="assets/skillora.jpg" alt="Skillora landing page in Arabic, with a skill match card" width="100%">

A web platform where students trade skills instead of paying for courses: teach an hour of what you know, learn an hour of what you don't. Matches with a score, then request, accept, chat, complete and review, with an admin dashboard behind it.

- **Role** — built in a team of four for the Web Engineering course at Isra University, 2026
- **Platform** — web, Arabic, phone and desktop
- **Stack** — ASP.NET Core · C# · EF Core · PostgreSQL · Firebase Auth
- **Status** — university project, hosted online

[Live demo](https://skillora-shoj.onrender.com/) · [Screens](https://alhasanfaragdev.netlify.app/#project-skillora)

### Three Arabic-first apps, live on the App Store

| App | What it does | Stack |
|---|---|---|
| [**Sakina**](https://apps.apple.com/jo/app/id6839736048?l=ar) | A calm Quran app: the full Mushaf, recitation, tafsir and prayer times, offline | Flutter · SQLite |
| [**Thimmah**](https://apps.apple.com/us/app/thimmah-%D8%B0%D9%85-%D8%A9/id6811123305) | Who owes you, who you owe, and where your money goes | Flutter · Firebase |
| [**Ramz**](https://apps.apple.com/jo/app/id6847371701?l=ar) | Scan and create QR codes, with history that never leaves the phone | Flutter · StoreKit |

### Block Siege — published mobile game

A strategy board game, live on Google Play. Deploy your pieces, then box in your opponent's to capture them. Quick matches, 2v2 teams and a daily puzzle, with a full release cycle behind it: signed build, store listing, policy compliance, production rollout.

- **Role** — solo: game, art direction, publishing
- **Platform** — Android
- **Stack** — Flutter · Dart · Supabase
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

<!--
### Unimove — campus transit app

A ride app for private university students in Jordan: students request on-campus shuttle rides, and fleet leaders assign buses to loading zones in real time. Sign-in is restricted to university Microsoft accounts through Entra ID.

- **Role** — mobile app and fleet-leader dashboard
- **Platform** — mobile
- **Stack** — Flutter · Microsoft Entra ID
- **Status** — built in 2026, not publicly listed
-->

---

## What I Build

- **Mobile applications** — Flutter, Arabic-first RTL, published to the App Store and Google Play
- **Games** — Unity and C#, from the art pipeline to the store listing
- **Delivery and logistics platforms** — orders, drivers, live tracking, role-based operations
- **Location-based products** — map pinning, live position streams, route context
- **Business dashboards** — the operator side of a product, not only the customer side
- **E-commerce and learning platforms** — storefronts and structured content on the web
- **Telegram bots** — webhook services with real conversation state, not command scripts

<!-- Nothing is on this list without a project behind it. That's the whole rule. -->

---

## Tech Stack

- **Mobile** — Flutter · Dart · Android · iOS
- **Web** — React · TypeScript · Tailwind CSS
- **Backend** — NestJS · Node.js · REST · socket.io
- **Bots** — Telegram Bot API · webhooks · inline keyboards · deep links · n8n
- **Database** — PostgreSQL · Prisma · Firebase Realtime Database
- **Game** — Unity · C# · URP · Blender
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
