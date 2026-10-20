<div align="center">

# Hi, I build things that ship.

**Founder of [Punctez.ro](https://punctez.ro)** · AI pipelines · Wallet & payments integrations · Full-stack web

<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" />

</div>

---

## 🏆 Flagship

### 💳 [Punctez.ro](https://punctez.ro) → [`punctez-wallet-kit`](https://github.com/EduardAndreiNiculescu/punctez-wallet-kit)

A live SaaS that replaces paper stamp cards with **real Apple Wallet and Google Wallet passes** for cafés, bakeries and salons. Customers scan a QR at the counter and get a pass in seconds, and their stamps update on the lock screen with every visit.

The product is closed. Its **wallet engine is open**: one `CardConfig` renders both wallets, with detached **PKCS#7 signing** of `.pkpass` files, a hand-written ZIP writer, **APNs pushes over HTTP/2** with ES256 tokens, a Google Wallet REST client with backoff and 409 → PATCH upserts, and SSRF-guarded image processing. About 800 lines of TypeScript, 2 dependencies, **17 tests**, with signatures verified by OpenSSL in the test suite.

<p align="center">
  <img src="https://raw.githubusercontent.com/EduardAndreiNiculescu/punctez-wallet-kit/main/docs/landing.png" width="80%" alt="Punctez.ro" />
</p>

---

## 🎟️ Event tech, battle-tested at a business gala

The stack behind a regional business awards: a public vote with **22,765 votes and 136 nominees**, paid tickets, a participant dashboard and the night itself. I split it into four reusable kits, rebuilt with tests and with the production bugs fixed.

<table>
<tr>
<td width="55%" valign="top">

### 🗳️ [vote-guard](https://github.com/EduardAndreiNiculescu/vote-guard)
Fraud-resistant public voting. **The database is the referee**: unique vote per account and category, a deadline enforced by RLS against the server clock, trigger-only counters. **Network rate limiting** that reads the trusted end of `X-Forwarded-For` (the left end is spoofable), with keyed HMACs instead of stored IPs. A Python **fraud audit** catches Gmail alias inboxes, `ion1…ion70` account series, throwaway domains and vote bursts, and exports anonymised data. **11 tests**

### 💺 [seating-optimizer](https://github.com/EduardAndreiNiculescu/seating-optimizer)
Who sits with whom: parties never split, blocks by person or company, mutual wishes, industry mix. Greedy + **2-opt local search**, 48 parties planned in ~40 ms, zero dependencies. **7 tests**

</td>
<td width="45%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/EduardAndreiNiculescu/seating-optimizer/main/docs/demo-plan.svg" width="100%" alt="Seating plan" />
<img src="https://raw.githubusercontent.com/EduardAndreiNiculescu/vote-guard/main/docs/chart.svg" width="100%" alt="Vote audit" />
</td>
</tr>
</table>

### 🔐 [passwordless-portal](https://github.com/EduardAndreiNiculescu/passwordless-portal)
A customer portal that opens **only for people who paid**: OTP and magic links on Supabase Auth, no buyer enumeration, entitlements across tickets, passes and memberships, conflict-safe identity linking, signed invitation links minted at click time, and a **one-click post-checkout login that can't be abused with a leaked order id**. **6 tests**

### ✉️ [drip-automations](https://github.com/EduardAndreiNiculescu/drip-automations)
Behaviour-triggered e-mail sequences with no workflow tool: a cron plus a unique-keyed log, **claim → send → compensate**. No double sends across overlapping runs, automatic retries, and stale reminders superseded, never sent late. **9 tests**

---

## 🤖 AI & automation

<table>
<tr>
<td width="50%" valign="top">

### 🎬 [Smart Video Sorter](https://github.com/EduardAndreiNiculescu/smart-video-sorter)
From a drive of unnamed event footage to **sorted folders, transcripts and captioned vertical shorts**, 100% local.
**Whisper** detects real speech, a **local vision model** (Ollama + moondream) votes on 9 frames per B-roll clip, highlights are scored, clips are cut, and shorts get **karaoke word-by-word captions** with a face-aware 9:16 crop. Resumable SQLite catalog, network-drive fallback.

`Python` `faster-whisper` `Ollama` `FFmpeg` `OpenCV` `Typer` `Rich` · **10 tests**

</td>
<td width="50%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/EduardAndreiNiculescu/smart-video-sorter/main/docs/caption-demo.gif" width="200" alt="Karaoke captions demo" />
</td>
</tr>
</table>

### 🧾 [Plăți AI](https://github.com/EduardAndreiNiculescu/plati-ai)
An **AI back office for small businesses**: forward a supplier invoice on WhatsApp and it is read by **Gemini with structured outputs**, booked and scheduled for payment. Voice notes are transcribed locally, an **AI copilot answers questions with read-only SQL**, and payments go out through **Open Banking (Salt Edge, tested with a real payment)**. A mock engine lets every integration run end to end before credentials exist.
`FastAPI` `PostgreSQL` `Gemini` `faster-whisper` `Salt Edge` `Twilio` `React 19` `shadcn/ui`

### 👂 [Social Listening Pipeline](https://github.com/EduardAndreiNiculescu/social-listening-pipeline)
Finds out what a market complains about, in its own words. It collects Reddit and TikTok, filters out ads, emoji spam and other languages, transcribes the top videos with Whisper and ranks everything in one schema. **First run: 3,351 records across 8 topics, 150 transcripts.** Privacy by design: usernames are never stored.
`Python` `Apify` `Whisper` `yt-dlp` · **4 tests**

### 📚 [Book RAG Toolkit](https://github.com/EduardAndreiNiculescu/book-rag-toolkit)
Structure-aware RAG for long-form books. Sentence-level chunks carry their **section, chapter and page range**, a **dependency-free BM25** search indexes them, and framework prompts (offer design, outreach, virality, persuasion) are filled with the retrieved passages. No vector DB needed.
`Python` `BM25` `MarkItDown` · **5 tests**

### 🎯 [Ad Creative Lab](https://github.com/EduardAndreiNiculescu/ad-creative-lab)
Reverse-engineers winning short-form ads (frames + Whisper transcripts) into a **playbook of 10 ad formats**, each with consumer psychology, an image prompt and a motion prompt, plus the ads generated from it for Punctez.

### 📺 [YouTube Channel Archiver](https://github.com/EduardAndreiNiculescu/youtube-channel-archiver)
Turns an entire channel into a **Markdown knowledge base**: description, resource links and timestamped transcript per video, an index, and public Google Docs pulled from descriptions. Resumable for 1,000+ video channels.

---

## 🌐 Web & product

<table>
<tr>
<td width="50%" valign="top">

### 📖 [UAR Oltenia: 3D Heritage Book](https://github.com/EduardAndreiNiculescu/uar-3d-book)
A concept site for the Union of Romanian Architects, built around a **3D book** of Craiova's landmark buildings. Every page is a **bone-rigged `SkinnedMesh`** that curls like paper.
`React 19` `Three.js` `React Three Fiber` `Jotai`

</td>
<td width="50%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/EduardAndreiNiculescu/uar-3d-book/main/docs/book-demo.gif" width="100%" alt="3D book" />
</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎾 [Tennis & Sports Club](https://github.com/EduardAndreiNiculescu/tenis-club-site)
A booking site where every request lands as a **pre-filled WhatsApp message** to the owner, with time-of-day pricing and no backend. Vanilla HTML/CSS/JS.

</td>
<td width="50%" valign="top" align="center">
<img src="https://raw.githubusercontent.com/EduardAndreiNiculescu/tenis-club-site/main/docs/hero.png" width="100%" alt="Tennis club site" />
</td>
</tr>
</table>

### 🧹 [CRM WhatsApp Cleaner](https://github.com/EduardAndreiNiculescu/crm-whatsapp-cleaner)
Merges a messy CRM export with a WhatsApp bulk-send log: removes junk, normalises phones to E.164, merges duplicates and tags who was actually reached. A zero-build dashboard shows the result. *Sample: 139 rows → 106 clean contacts.*

### 📣 [metamanager](https://github.com/EduardAndreiNiculescu/metamanager)
A zero-framework **Java 21** client for the Meta Marketing API, with a field report on **two requirements the docs don't spell out** (EU DSA fields on ad sets, budget-sharing flag on campaigns) and why page creation is blocked for Development-mode apps.

### 🖨️ [Full-Page Screenshot → PDF](https://github.com/EduardAndreiNiculescu/chrome-fullpage-screenshot-pdf)
A Chrome MV3 extension with **no libraries**: it scroll-captures the page, stitches the slices on an `OffscreenCanvas` and writes the **PDF byte by byte** with embedded JPEGs.

---

<div align="center">

**How I work:** real users first, tests on the parts that can break, and I write down the bugs the docs never warned me about.

[🌐 punctez.ro](https://punctez.ro)

</div>
