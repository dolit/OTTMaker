(README.md)

# OTTMaker — Self-Hosted White-Label OTT & IPTV Platform

OTTMaker is an all-in-one, self-hosted white-label software platform for live streaming and video on demand (VOD). Built for regional OTT/IPTV operators, solution providers, ISPs, content rights holders, and private-network projects (hospitality, healthcare, education, sports, and similar sectors), it combines a web-based content management system (CMS), multi-platform native client apps, streaming and transcoding delivery, peer-to-peer (P2P) acceleration, proprietary content encryption, and multi-tier reseller billing in a single distributed architecture.

OTTMaker is deployed as standalone software on your own cloud servers or on-premises data center, with **zero per-user fees, zero revenue sharing, and no limit on the number of user accounts**.

> **Product Boundary Notice:** OTTMaker provides software technology only. It does **not** supply video content, TV channels, or licensed media libraries, and it does not operate a streaming service.

## Quick Specifications

| Attribute                      | Details                                                                                                             |
|:------------------------------ |:------------------------------------------------------------------------------------------------------------------- |
| **Deployment Model**           | 100% self-hosted (customer cloud servers such as AWS / Alibaba Cloud, or on-premises data center)                   |
| **System Architecture**        | Distributed: CMS node + Live Streaming node(s) + VOD node(s) + Multi-Platform White-Label Client Apps               |
| **Licensing Model**            | One-time license purchase prioritized, with flexible modular pricing based on required modules and target platforms |
| **Usage Fees & Limits**        | Zero per-user fees, zero revenue sharing, unlimited user accounts                                                   |
| **Standard Baseline**          | Web CMS + Client App                                                                                                |
| **Content Encryption**         | Built-in proprietary end-to-end encryption protocol (no per-play fees for third-party commercial DRM)               |
| **P2P Acceleration**           | Built-in proprietary Live & VOD P2P delivery engine (supported on Android and iOS)                                  |
| **Standard Delivery Timeline** | Typically ~3 business days to go live after servers, domains, and branding assets are ready                         |

## Intended Use Cases & Product Boundaries

**Built for:**

- **Regional OTT/IPTV Operators & Solution Providers:** Organizations that need multi-tier reseller distribution, offline top-up card settlement, flexible local payment options, and long-term control over bandwidth and margins.
- **ISPs & Set-Top Box (STB) Operators:** Businesses that want to run the client app directly as a set-top box desktop launcher with a built-in private app store.
- **Content Rights Holders & Vertical Media Providers:** Organizations that value independent branding, domain and subscriber data ownership, multi-platform playback, and protection against unauthorized stream use.
- **Private-Network Projects (Hotel Chains, Hospital Groups, Education):** Organizations that need headquarters to manage a shared content library while branch or location sub-accounts configure independent startup greetings and announcements, or require e-book and VR viewing support.

**Not designed for:**

- Buyers seeking a platform pre-loaded with movies or TV channels to resell accounts as an agent.
- Lightweight subscription sites built solely for individual creator courses or fan communities in European or North American markets.
- Businesses whose primary goal is managed syndication to third-party FAST platforms such as Pluto TV or Samsung TV Plus.

## Six-Layer Full-Stack Architecture

OTTMaker connects backend streaming infrastructure directly to multi-platform white-label apps across six integrated layers:

| Architecture Layer                           | Core Modules                                                                     | Key Technical Capabilities                                                                                                                                                                                                                                                                                                                                                                                                       |
|:-------------------------------------------- |:-------------------------------------------------------------------------------- |:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Content Management & Ingest**           | Live TV, VOD, Bulk Ingest, Multimedia Extensions                                 | Supports HLS (M3U8), RTMP, HTTP, and RTSP; EPG, catch-up TV / time-shifted viewing, and multi-source live failover; VOD formats including MP4, FLV, M3U8, MKV, RMVB, AVI, and MPG; 3-layer multilingual localization (UI, title/synopsis metadata, external `.srt` subtitles, and multi-audio switching); CMS API, scheduled M3U synchronization, and automatic TMDB metadata completion; e-books and digital library management |
| **2. Streaming Delivery & Cost Control**     | Streaming & Transcoding, Proprietary P2P Engine, Bandwidth Monitoring            | Optional proprietary streaming server supporting video transcoding, multi-server cluster load balancing, and self-hosted CDN delivery; built-in P2P acceleration for Live and VOD; real-time network ingress monitoring with configurable 80%–90% red-alert thresholds                                                                                                                                                           |
| **3. Content Encryption & Risk Control**     | Proprietary Encryption, Concurrent Device Limits, Device Audit                   | Full-chain proprietary protocol encryption for live streams and VOD; per-account concurrent device limits with automatic disconnection of the earliest logged-in device; device-level auditing by account, user group, MAC, IP, country/region, serial number, and CPUID with limit adjustment, password reset, and ban controls                                                                                                 |
| **4. Multi-Platform Apps & Experience**      | White-Label Player, WYSIWYG Real-Time Editor, Delegated Admin, Hardware Launcher | Proprietary player core with adaptive hardware/software decoding; visual CMS layout editor with live updates (no app rebuilds or store re-submissions); independent branding and announcements for master admin and reseller/branch sub-accounts; STB desktop launcher and built-in private app store                                                                                                                            |
| **5. Monetization, Resellers & Advertising** | Flexible Billing, Content Paywalls, Multi-Tier Resellers, Full-Scenario Ads      | Prepaid packages, recharge/permission/channel/trial cards, single-title VVIP purchases, and short-form/series per-episode VIP paywalls (first N episodes free); unlimited reseller tiers with dual settlement modes; live, VOD, and UI ad placements                                                                                                                                                                             |
| **6. Data, Open Integration & Services**     | Multi-Dimensional Reporting, Open CMS API, Customization & Engineering           | Real-time reporting on user growth, viewing behavior, and revenue; open CMS API for integrating existing content libraries, local payment methods, and third-party systems; direct engineering deployment, on-demand customization, and technical support                                                                                                                                                                        |

## Cross-Platform Device Coverage

Content is uploaded once in the web CMS and reused across all target platforms. User accounts, entitlements, and reporting are managed centrally in the same backend, while TV and Mobile layouts are configured separately in the visual editor.

| Device Category            | Supported Platforms                                                                                    |
|:-------------------------- |:------------------------------------------------------------------------------------------------------ |
| **Mobile**                 | Android (phones & tablets), iOS (iPhone & iPad)                                                        |
| **Smart TV & Set-Top Box** | Android TV / STB, Apple TV (tvOS), Samsung Smart TV (Tizen), LG Smart TV (webOS), Roku, Amazon Fire TV |
| **Web**                    | Web Browser / H5                                                                                       |
| **Specialized Devices**    | VR Headsets                                                                                            |

## Web CMS: 12 Core Modules & Technical Specifications

### 1. Dashboard & Login Security

- Slider verification login with automatic 1-hour lockout after 5 consecutive failed password attempts.
- Multi-language admin interface supporting Simplified Chinese, English, and additional languages.
- Real-time homepage overview of user counts, VOD/live library status, and server CPU, memory, and disk usage.

### 2. Role-Based Access Control (`Permission`)

- Module-level role configuration supporting multiple administrators per role (such as Live Admin, VOD Admin, and User Admin).

### 3. Live TV Management (`Live Channel`)

- **Protocols & Metadata:** Supports HLS (M3U8), RTMP, HTTP, and RTSP; channel categories with multilingual names, sort order, category passwords, visibility controls, and VIP tier bindings; channel logos, EPG, catch-up TV (TV Review), and time-shift.
- **Two Live Ingest Paths:**
  - **Server Processing:** Routed through the streaming server for relay, catch-up/time-shift recording, encryption, and scheduled auto-restarts.
  - **Direct Import:** Imported directly into the CMS when origin streams already handle high concurrency and do not require encryption or catch-up.
- **Multi-Source Failover:** Each channel supports multiple backup stream URLs; if the primary source stalls or fails, the client app automatically switches to the next available backup URL.

### 4. VOD & Digital Library Management (`VOD Management`)

- **Formats & Structure:** Supports MP4, FLV, M3U8, MKV, RMVB, AVI, and MPG; two-level category hierarchy (Level-2 categories support viewing passwords) plus custom **Labels** for cross-category thematic collections.
- **Bulk Ingest & Migration:** Supports CMS API batch imports, scheduled M3U playlist synchronization, automatic TMDB metadata and poster completion, batch category creation, and template imports.
- **Localization & Subtitles:** Multilingual titles and synopses, per-language stream URLs per title, direct `.srt` subtitle uploads (bound to stream sources), automatic embedded multi-audio track switching, and offline caching.
- **Flexible Paywalls:** Multi-resolution and encrypted source binding per episode; VIP access configurable for an entire series or individual episodes (such as first N episodes free, remaining episodes VIP).
- **Multimedia Extensions:** Supports e-books and digital library management alongside audio and video.

### 5. Streaming Delivery, P2P Acceleration & Server Monitoring (`Server Management`)

- **Bandwidth & Concurrency Reference:** At an average bitrate of `2 Mbps`, `1 Gbps` of bandwidth theoretically supports approximately **500 concurrent streams**.
- **Real-Time Monitoring & Alerts:** Monitors server disk, CPU, memory, and network ingress/egress rates. Admins can set an ingress alert threshold (recommended `80%–90%` of provider ingress capacity) that highlights overloaded servers in red, and configure scheduled auto-restart intervals (in hours).
- **Proprietary P2P Acceleration Engine:** Built on over 10 years of P2P kernel development, supporting Live and VOD P2P delivery on **Android and iOS** clients:
  - **Live P2P:** ~1-minute latency with up to ~90% sharing rate under high concurrency.
  - **VOD P2P:** 95%–98% sharing rate on popular titles.

### 6. Content Encryption & Device Risk Control

- **Proprietary Encryption:** End-to-end proprietary protocol encryption for live streams and VOD content to prevent unauthorized player hotlinking and stream capture, with no per-play fees for third-party commercial DRM.
- **Concurrent Device Limits:** Configure per-account simultaneous online device limits (such as 1, 2, or 3 devices) in `User Management`; exceeding the limit automatically disconnects the earliest logged-in device.
- **Device-Level Audit:** Search suspicious devices in `User Management → Device Management` by account, user group, MAC address, IP, country/region, serial number, or CPUID, with direct controls to adjust limits, reset passwords, or disable accounts.

### 7. WYSIWYG Real-Time Interface Editor & App Controls (`App Interface` & `APP Setting`)

- **Live Updates Without Rebuilds:** Operators visually edit homepage layouts and poster links (channels, categories, episodes, URLs, or images) in the CMS. Changes take effect on app reload without rebuilding or resubmitting to app stores.
- **TV Safe Zone & Components:** Recommended TV viewport safe zone of `1200 × 600 px`. Includes **5 page styles** (*Style1-Cards*, *Style2-Immersive* with up to 20 manual Trending items plus Keep Watching / New Releases, *Style3-Waterfall*, *Channel List*, and *Match* with external data integration) and **8 poster types** (Image/GIF, text overlay variants, scrolling news, text, image carousel, square image, video window, and `1200 px` horizontal carousel).
- **Startup Branding & Upgrade Controls:** Independent TV and Mobile startup screens (image carousel or `≤ 10 MB` MP4). APK updates support 3 rollout modes by user group (**No Upgrade**, **Optional Update**, **Force Upgrade**), plus idle auto-close/restart timers to reduce unnecessary concurrent load.

### 8. Multi-Branch Delegated Management & Hardware Ecosystem (`App Market`)

- **Delegated Branding:** Master admins, resellers, or branch sub-accounts (such as hotel chains or hospital groups) can configure independent boot images, logos, welcome messages, and targeted text/image/video popup announcements while sharing a centralized content library.
- **STB Launcher & App Store:** The app can run as a set-top box desktop launcher and includes a built-in private app store supporting categorized local APK uploads or external app links.

### 9. User Management & Subscriber Migration (`User List`)

- **Two Account Provisioning Modes:** Supports **Auto-Provisioning** (automatically issues an account by device MAC on first launch, with an optional default trial card such as 3 hours or 1 day) and **Manual Provisioning** (admin or reseller creates and tops up credentials manually).
- **Bulk Operations & Diagnostics:** Batch subscriber import via MAC `.txt` lists or Excel templates, group-based batch top-ups, and per-account remote app log uploads for troubleshooting.

### 10. Monetization & Full-Scenario Advertising (`Users Recharge` & `Ad Management`)

- **Billing & Cards:** Prepaid packages billed by day, time period, or hour; Permission Cards (VIP tier access), Live Channel Cards, Single-Unit Purchase (VVIP), short-form/series per-episode VIP paywalls, and one-time Trial Cards (1 per account). Supports both auto-renewal and non-recurring prepaid renewals, as well as QR code and local payment integrations.
- **Advertising Placements:**
  - *Live TV:* Channel-switch / pre-roll image ads, customizable marquee text ads (color, speed, interval), and corner overlay image ads.
  - *VOD:* Pre-roll and mid-roll ads (image or video), pause ads, corner overlays, and text ads.
  - *App UI:* Homepage and content detail-page image banner placements.

### 11. Multi-Tier Reseller Distribution (`Agent List`)

- Supports unlimited reseller tiers with isolated sub-dashboards, custom credit pricing, invitation-code customer assignment (existing users remain assigned to the main platform by default), and free trials that do not deduct reseller credits.
- **Dual Settlement Modes** (supporting both online payments and offline reseller collection):
  1. **Package Card + Account Quota:** Admin allocates account creation quotas and specific recharge cards to resellers.
  2. **Prepaid Wholesale Credits:** Admin sets credit values per recharge card and tops up reseller credit balances for flexible redemption.

### 12. Multi-Dimensional Analytics & Open CMS API

- Built-in analytics for user growth, active sessions, viewing behavior, and revenue.
- Open CMS API for integrating existing content libraries, external payment gateways, and third-party systems.

## Client Deployment Prerequisites Checklist

Before OTTMaker engineers begin remote deployment, please prepare the following servers, domains, certificates, and branding assets:

### 1. Server Configuration Reference

> *Adjust server specifications and node counts based on your channel count, VOD library size, and planned concurrency. Provide server IP addresses and `root` / SSH login credentials for remote deployment.*

| Server Role                  | Recommended OS | CPU              | Memory         | Hard Disk                       | Sizing Notes                                                                   |
|:---------------------------- |:-------------- |:---------------- |:-------------- |:------------------------------- |:------------------------------------------------------------------------------ |
| **CMS Server** (1 node)      | Ubuntu Linux   | 8 cores or above | 16 GB or above | 500 GB or above                 | Scale based on subscriber count and database size                              |
| **Live Streaming Server(s)** | Ubuntu Linux   | 8 cores or above | 32 GB or above | 4 TB or above (SSD recommended) | ~200–300 live channels per server; disk stores catch-up/playback data          |
| **VOD Server(s)**            | Ubuntu Linux   | 8 cores or above | 32 GB or above | 20 TB or above                  | Scale server count based on VOD library volume and initial planned concurrency |

### 2. Domains & HTTPS Certificates

- **CMS Main Domain:** 1 primary domain name for the main CMS server.
- **Live Streaming Server Domains:** 2 domain names per live streaming server (1 to speed up `.m3u8` file loading, 1 for live streaming server API access).
- **VOD Server Domains:** 1 domain name per VOD server.
- **HTTPS Certificates:** Apply for valid HTTPS certificates for all domains listed above.

### 3. App Branding & Packaging Assets

- **App Desktop Icons**
- **APK / App Display Name**
- **App Package Name**
- **App Launch / Splash Screen Image**

### 4. Content & EPG Test Data

- **EPG:** Provide the EPG website.
- **Sample Data:** Provide a small set of sample live streaming and VOD test data.

## Standard Delivery & Launch Workflow

1. **Requirements & Architecture Scoping:** Share your expected concurrent users, live channel count, VOD library size, and target platforms to finalize the module list and server topology.
2. **Client Preparation:** Prepare servers, domains, HTTPS certificates, branding assets, EPG source, and sample streams using the checklist above.
3. **Remote Deployment & App Packaging:** OTTMaker engineers remotely deploy the CMS, live streaming, and VOD services and build your white-label client apps. *(Once all prerequisites are ready, standard system product deployment typically goes live in ~3 business days.)*
4. **Handover & Acceptance:** Receive admin credentials, client app packages, and operational documentation for acceptance testing against agreed requirements.
5. **Commercial Launch & Support:** Begin onboarding subscribers and resellers with technical support and on-demand customization from the OTTMaker engineering team.

## Frequently Asked Questions (FAQ)

**Does OTTMaker provide TV channels, movie libraries, or licensed content?**
No. OTTMaker provides software technology only. Operators supply their own licensed live streams, VOD libraries, and EPG sources.

**How much origin bandwidth can P2P acceleration save, and which platforms support it?**
P2P acceleration is currently supported on Android and iOS clients. Under high concurrency, Live P2P (~1-minute latency) achieves around a 90% sharing rate, while popular VOD titles can reach 95%–98%.

**How should I estimate server bandwidth and capacity for live streaming?**
As a baseline estimate at an average bitrate of `2 Mbps`, `1 Gbps` of bandwidth theoretically supports roughly 500 concurrent viewers. One standard live streaming server (8+ cores, 32 GB+ RAM, 4 TB+ disk) typically handles 200–300 live channels.

**Can I migrate an existing content library and subscriber base into OTTMaker?**
Yes. Content can be migrated via scheduled M3U sync, automatic TMDB metadata and poster completion, batch template imports, or the open CMS API. Existing subscribers can be imported in bulk via MAC `.txt` lists or Excel templates and topped up by user group.

**What if I need local payment integrations or custom UI/feature development?**
OTTMaker supports project-based customization—including local payment methods, custom UI/UX, set-top box launcher adaptations, and third-party API integrations—evaluated and delivered directly by our technical team.

## Contact & Demo

To request a live CMS demonstration, architecture recommendation, or modular pricing estimate, visit **[https://ottmaker.com/](https://ottmaker.com/)** to contact the OTTMaker technical team.