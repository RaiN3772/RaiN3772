<a href="https://qutrek.com"><img src="assets/banner.svg" width="100%" alt="Amir Alatrash. Software engineer and systems architect. Architecture, platform engineering and automation, end to end."></a>

## Flagship: Qutrek

**[Qutrek](https://qutrek.com)** is my main product: the world's social exploration platform. People tag locations, share their experiences, and discover the world through the people who've been there. I designed its architecture, built every part of it, and run and maintain it in production, from the servers to the app stores.

<a href="https://qutrek.com"><img src="assets/qutrek-og.png" width="49%" alt="Qutrek: the world's social exploration platform"></a>&nbsp;<a href="https://map.qutrek.com"><img src="assets/qutrek-map-og.jpg" width="49%" alt="Qutrek map: the treks people share, around the world"></a>

**[qutrek.com](https://qutrek.com)** · **[map.qutrek.com](https://map.qutrek.com)**

<a href="https://apps.apple.com/app/id6758816650"><img src="assets/app-store-badge.svg" height="40" alt="Download on the App Store"></a> <a href="https://play.google.com/store/apps/details?id=com.qutrek.app"><img src="assets/google-play-badge.png" height="40" alt="Get it on Google Play"></a>

<img src="assets/architecture.svg" width="100%" alt="Qutrek architecture. Clients: iOS and Android app, map.qutrek.com, qutrek.com, admin console. Services: edge feature flags, the Qutrek API with job workers, self-hosted map tiles. Data: PostgreSQL, Redis, S3 storage, ClickHouse analytics, Firebase.">

## Systems I've designed

<table>
<tr>
<td width="50%" valign="top">
<a href="https://frog.ps"><img src="assets/frog-og.png" width="100%" alt="FROG"></a>
<h3><a href="https://frog.ps">FROG</a></h3>
<p>Booking platform for barbers, nail studios, spas and makeup artists in Bethlehem and Beit Sahour. Customers see the times that are actually free, book in a few taps and pay at the shop.</p>
<p><b>Designed and built:</b> booking API with location search and background workers, iOS and Android app, admin portal, website.</p>
<p><a href="https://apps.apple.com/us/app/frog-ps/id6806606496"><img src="assets/app-store-badge.svg" height="40" alt="Download on the App Store"></a> <a href="https://play.google.com/store/apps/details?id=com.frog.ps"><img src="assets/google-play-badge.png" height="40" alt="Get it on Google Play"></a></p>
</td>
<td width="50%" valign="top">
<a href="https://arc.ps"><img src="assets/arc-og.jpg" width="100%" alt="ARC, Abu Rumman Center"></a>
<h3><a href="https://arc.ps">ARC · Abu Rumman Center</a></h3>
<p>Online store for a family clothing shop in Beit Jala, with delivery across the West Bank, Jerusalem and the 48 areas. Arabic and English.</p>
<p><b>Designed and built:</b> commerce API with job queues, storefront and admin panel.</p>
<p><a href="https://arc.ps"><b>Shop at arc.ps →</b></a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://abodayya.com"><img src="assets/abodayya-og.png" width="100%" alt="Abu Dayya Butcher"></a>
<h3><a href="https://abodayya.com">Abu Dayya Butcher</a></h3>
<p>Local meat from the family's own farms, cut fresh to order, with home delivery or pickup. Orders come in online and at the counter, and the shop keeps selling when the internet drops.</p>
<p><b>Designed and built:</b> API, iOS and Android app, offline-first desktop point of sale, website.</p>
<p><a href="https://abodayya.com"><b>Visit abodayya.com →</b></a></p>
</td>
<td width="50%" valign="top">
<img src="assets/farm-card.svg" width="100%" alt="Abu Dayya Farm">
<h3>Abu Dayya Farm</h3>
<p>Livestock operations for the family's farms. Herd counts, weighing, moves, treatments and milk are recorded in the barn with no signal, and sync when the phone is back online. Animals arriving by truck are received head by head into their barns, and every sales and purchase invoice is on the phone.</p>
<p><b>Designed and built:</b> API, offline web app for the office, and an offline field app for iOS and Android built around tasks, icons and numbers.</p>
<p><sub>Private system, in daily use by the farm's staff on iOS and Android.</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/green-card.svg" width="100%" alt="Green Delivery: customer, branch, driver, admin and support apps">
<h3>Green Delivery</h3>
<p>Food delivery platform in Jerusalem. Customers ordered from nearby restaurants for delivery or pickup, booked tables, paid from an in-app wallet, and bought every ingredient for a recipe with one tap. The customer, driver and admin apps shipped on the App Store in 2025.</p>
<p><b>Designed and built:</b> the platform API and five apps: customer, branch app for restaurants, driver, admin panel, and customer support.</p>
</td>
<td width="50%" valign="top">
<img src="assets/rita-card.svg" width="100%" alt="Rita, salon point of sale">
<h3>Rita · salon point of sale</h3>
<p>A desktop till for a salon that runs the whole counter: services and products, prices per stylist, commissions and payouts, schedules, and a loyalty program. A second screen faces the client, showing the menu, a product shelf and a 3D prize wheel tuned to run smoothly on the salon's own hardware.</p>
<p><b>Designed and built:</b> the API with role-based permissions and a full audit log, and the desktop app wired to the card terminal, receipt printer and client display, each with a live status light. It updates itself from a release pipeline, and the data is backed up encrypted every night.</p>
<p><sub>Private system, in daily use at the salon.</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/taksim-card.svg" width="100%" alt="Taksim, import back office">
<h3>Taksim · import back office</h3>
<p>Back office for a company that imports building materials and interior finishes and sells them locally. It follows goods from shared shipping containers, costed by the cubic metre, into warehouses, and on to counter, wholesale and contract sales paid in cash, by cheque or on credit.</p>
<p><b>Designed and built:</b> an offline-first Arabic app for Android tablets and iOS, and its API: purchases and orders, stock that can never go below zero, client files with a contract per apartment, cheques by due date, staff pay, and branded PDF documents. Built to stay fast with 80,000 products.</p>
<p><sub>Private system, used by the company's own staff.</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/vet-card.svg" width="100%" alt="Veterinary clinic system">
<h3>Veterinary clinic system</h3>
<p>Practice management for veterinary centers that treat animals in the clinic and on visits to farms and homes. One system covers visits, vaccinations, the lab, an animal hotel, stock, debts and the till. Arabic-first.</p>
<p><b>Designed and built:</b> a .NET API with real-time notifications and scheduled jobs, a clinic web app with a point of sale, and a signed Windows app that reads results straight from the lab's blood and chemistry analyzers, prints invoices and receipts, and prepares PDFs to send on WhatsApp.</p>
<p><sub>Private system, in daily use at the clinics.</sub></p>
</td>
</tr>
</table>

## How I design systems

The principles behind every system I architect.

- **Offline-first where it matters.** When the network can't be trusted, the local device is the source of truth: work continues with no connection and syncs safely when it returns.
- **Slow work stays off the request path.** Notifications, media processing, imports and reports run on background job queues, so APIs answer fast and scale independently of the heavy lifting.
- **Own the critical path.** Anything a product can't live without (analytics, feature flags, maps, media) is designed to be self-hosted rather than rented, so no outside vendor can take the product down.
- **Contracts before code.** Data models, events and APIs are defined once and generated into typed clients and servers, and behavior is pinned with test vectors so it can't silently drift.
- **Design for the person using it.** Interfaces are modeled around the tasks people perform, not around database tables, with clear states and as little reading as possible.
- **A written plan first.** Every system starts with an architecture document, a decision log and a clickable prototype before the first line of code.

## Native engineering

When a library isn't good enough, I go native. Qutrek's short-video feed runs on **qutrek-video**, a video engine I wrote in Swift and Kotlin and connected to React Native through C++.

<img src="assets/video-engine.svg" width="100%" alt="qutrek-video, a native video engine: three player slots (previous kept warm, current playing, next prerolled on its first frame). iOS in Swift with AVFoundation, Android in Kotlin with Media3 and AV1 via dav1d, bridged with C++ through Nitro.">

- **Instant swipes.** A pool of three players keeps the previous video warm and loads the next one off screen, paused on its first frame, so a swipe doesn't wait on the network.
- **iOS:** Swift on AVFoundation, with a byte-range disk cache so replays don't download again.
- **Android:** Kotlin on Media3, with custom buffering control and AV1 decoding through dav1d for smaller files at the same quality.
- **Built for real phones.** ThumbHash previews while a video loads, cleanup under memory pressure, and unit tests for the engine on both platforms.
- **Smaller native modules** in Kotlin for feature flags and gesture insets.

## Pipelines and automation

Releases are pipelines, not rituals. Every system ships the same way.

- **One push, every device updated.** Release pipelines verify the version is new, format and analyze the code, build, package and sign the installer, roll it out to every machine in the field, and clean up old releases.
- **Servers as code.** Nginx, systemd, PM2, PostgreSQL, Redis, backups, cron jobs, log rotation and kernel tuning live in version control next to the code they serve, so any server can be rebuilt from scratch.
- **Checks that stop bad deploys.** CI fails the build if the database schema and its migrations ever drift apart.
- **Generated, not hand-written.** Typed SDKs, server contracts and documentation are generated from a single source of truth, so clients and servers can't disagree.
- **Mobile releases on rails.** iOS and Android builds and over-the-air updates ship through Expo EAS.

## How I run engineering

Every project I take on runs on the same engineering platform: the standards, tooling and infrastructure that keep a multi-repo system shippable.

- **One engineering standard across every repo.** A single rulebook for architecture, code style and process is synced into each repository automatically, so every API, app and admin panel follows the same conventions.
- **Automated guardrails.** Workflow hooks block any change aimed at production and refuse to close out work until the type check and lint pass.
- **In-house tooling.** Scripted workflows for releases, production handovers, performance tracing and on-device testing, plus an independent verification step that re-checks every bug finding and every fix before it ships.
- **A dedicated device lab.** A Mac mini build-and-test machine for iOS that wakes over the network on demand.
- **Infrastructure I own.** Production runs on AWS, Cloudflare's edge and private servers, with supervised processes, log rotation and backups. Where it matters, analytics, feature flags and maps are self-hosted instead of rented.

## By the numbers

<img src="assets/impact.svg" width="100%" alt="11,172 commits since 2023 across 45 repositories. 6,608 contributions and 258 active days in the last 12 months. 9 products shipped, 2 apps on iOS and Android. Commits by product: Qutrek 6,783, Abu Dayya Farm 749, Abu Dayya Butcher 184, ARC 520, FROG 545, Rita 715, Taksim 1,290, Vet clinics 288. Languages: TypeScript 60.5%, Dart 24.5%, C# 4.5%, CSS 3.5%.">

## Toolbox

<img src="assets/stack.svg" width="100%" alt="backend: Bun, Express 5, Prisma, PostgreSQL/PostGIS, Redis, BullMQ. web: React 19, HeroUI, TanStack, Astro, Tailwind 4. mobile: Expo / React Native, Flutter, Firebase. native: Swift, Kotlin, C++ (JSI / Nitro), AVFoundation, Media3. offline: PowerSync, SQLite. ship: AWS, Cloudflare, private servers, Expo EAS.">

## Upstream

I fix the libraries my products run on.

<!-- upstream:start -->
**Merged pull requests**

| Project | Change |
|---|---|
| [**Expo**](https://github.com/expo/expo/pull/45096) · ⭐ 54.3k | Run the notifications foreground handler on the main thread, fixing an iOS 16 crash |
| [**Expo**](https://github.com/expo/expo/pull/51955) · ⭐ 54.3k | Keep tab content mounted when `hidden` changes on Android (expo-router native tabs) |
| [**Expo**](https://github.com/expo/expo/pull/53668) · ⭐ 54.3k | Guard `axisBehavior` on the iOS 27.1 SDK, so the dev launcher builds on Xcode 27 |
| [**Expo**](https://github.com/expo/expo/pull/54595) · ⭐ 54.3k | Load the image again only when `allowDownscaling` or `decodeFormat` changes on Android |
| [**Expo**](https://github.com/expo/expo/pull/54596) · ⭐ 54.3k | Share one memory cache entry between views that do not downscale on Android |
| [**MMKV (Tencent)**](https://github.com/Tencent/MMKV/pull/1693) · ⭐ 18.8k | Fix `importFrom()` into an encrypted instance freeing memory it doesn't own |
| [**React Native Keyboard Controller**](https://github.com/kirillzyusko/react-native-keyboard-controller/pull/1695) · ⭐ 3.8k | Reset the keyboard offset once the keyboard fully closes in `KeyboardChatScrollView` |
| [**Argent**](https://github.com/software-mansion/argent/pull/2004) · ⭐ 3.4k | Start the Android launcher activity with the MAIN action and its launcher category |
| [**Argent**](https://github.com/software-mansion/argent/pull/2006) · ⭐ 3.4k | Keep the children of a zero-area view on a scroll window's edge in automated flows |
| [**Argent**](https://github.com/software-mansion/argent/pull/2041) · ⭐ 3.4k | Never bind a device ID that Metro doesn't list to the only other connected device |
| [**Argent**](https://github.com/software-mansion/argent/pull/2239) · ⭐ 3.4k | Treat Android's `Status: timeout` as a started app when launching |
| [**Argent**](https://github.com/software-mansion/argent/pull/2237) · ⭐ 3.4k | Stream every end-to-end run, so tests longer than 5 minutes aren't cut off |
| [**op-sqlite**](https://github.com/OP-Engineering/op-sqlite/pull/484) · ⭐ 1.1k | Delete a database's `-wal`, `-shm` and `-journal` files in `delete()` |

<sub>Plus 7 pull requests in review and 5 open bug reports in Expo, Reanimated, VisionCamera, React Native MMKV, Legend State and 3 more projects.</sub>

**Crashes I tracked down that maintainers fixed**

| Project | Bug |
|---|---|
| [**Expo**](https://github.com/expo/expo/issues/44032) · ⭐ 54.3k | iOS crash in `ModuleRegistry.post(event:)` from unsynchronized dictionary access |
| [**Expo**](https://github.com/expo/expo/issues/46106) · ⭐ 54.3k | `JavaScriptPromise.init` force-try traps the app on iOS (expo-modules-jsi) |
| [**HeroUI**](https://github.com/heroui-inc/heroui/issues/6445) · ⭐ 31.5k | Table corners and pagination arrows render wrong in right-to-left layouts |
| [**VisionCamera**](https://github.com/margelo/react-native-vision-camera/issues/3916) · ⭐ 9.7k | iOS 26 crash in `capturePhoto` |
| [**VisionCamera**](https://github.com/margelo/react-native-vision-camera/issues/3773) · ⭐ 9.7k | Race-condition crash in `HybridCameraSession.start()` |
| [**React Native Video**](https://github.com/TheWidlarzGroup/react-native-video/issues/4844) · ⭐ 7.8k | iOS crash: `AVPlayer.replaceCurrentItem` called from background threads |
| [**Argent**](https://github.com/software-mansion/argent/issues/1642) · ⭐ 3.4k | iOS flows read a text field as empty because the view hierarchy hides its value |
| [**Argent**](https://github.com/software-mansion/argent/issues/2027) · ⭐ 3.4k | Screenshots from a physical Android phone on Linux froze after the first second (H.264 decoder flushed mid-stream) |
| [**Unistyles**](https://github.com/jpudysz/react-native-unistyles/issues/1169) · ⭐ 3k | Generated header name collides with other Nitro modules and breaks iOS builds |
| [**Unistyles**](https://github.com/jpudysz/react-native-unistyles/issues/1179) · ⭐ 3k | Reproducible heap corruption in `ShadowTreeManager::updateShadowTree` on iOS |
<!-- upstream:end -->

## Contact

**Email:** [alatrashamir3772@gmail.com](mailto:alatrashamir3772@gmail.com)
