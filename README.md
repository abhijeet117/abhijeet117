
<p align="center">
  <a href="https://x.com/abhijeet117_"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow on X"></a>&nbsp;
  <a href="https://www.linkedin.com/in/abhijeet-kumar-sah-35890a353"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn"></a>&nbsp;
  <a href="https://instagram.com/abhijeet117_"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Follow on Instagram"></a>&nbsp;
  <img src="https://komarev.com/ghpvc/?username=abhijeet117&style=for-the-badge&color=58A6FF&label=PROFILE+VIEWS" alt="Profile views counter">
</p>


## Abhijeet

I'm a software developer who enjoys working on existing codebases, figuring out why something breaks, and fixing it properly.
I've contributed fixes to projects like Redis, TensorFlow, OpenClaw, ZeroClaw, and Undici. Outside open source, I build full-stack applications and work on my own products

[Portfolio](https://abhijeet.aiviny.com) &middot; [Email](mailto:justabhijeet69@gmail.com) &middot; 
> Green squares are cheap. Merged diffs in repos people actually run are the ledger.

| Highlights | |
|---|---|
| **41 merged PRs** in 12 open-source projects | [OpenClaw](https://github.com/openclaw/openclaw) &middot; [TensorFlow](https://github.com/tensorflow/tensorflow) &middot; [node-redis](https://github.com/redis/node-redis) &middot; [undici](https://github.com/nodejs/undici) &middot; [meriyah](https://github.com/meriyah/meriyah) |
| **7 products in production** | 961 changes shipped since March 2026: CRM, hosting panels, WordPress tooling |
| **On the bench** | [lovellylilly](https://github.com/abhijeet117/lovellylilly), a reasoning model experiment in JavaScript |

### Where I go deep

**[node-redis](https://github.com/redis/node-redis)** is the official Node.js client for Redis. **17 merged PRs.**
I audited its reply types against the Redis command reference and fixed every place they lied: [ACL GETUSER flags typed as RESP3 sets](https://github.com/redis/node-redis/pull/3417), [all replica states in ROLE](https://github.com/redis/node-redis/pull/3420), [NOKEY in MIGRATE](https://github.com/redis/node-redis/pull/3419), [XADD TRIM strategy checked against the command grammar](https://github.com/redis/node-redis/pull/3418). Plus one real bug: [DoublyLinkedList removing the wrong node as head](https://github.com/redis/node-redis/pull/3320).

**[TensorFlow](https://github.com/tensorflow/tensorflow)**: 9 merged PRs in `experimental.numpy`, closing the gap with NumPy itself. [`var` with `ddof` returns a real dtype](https://github.com/tensorflow/tensorflow/pull/125962), [`arange` at full float precision](https://github.com/tensorflow/tensorflow/pull/125961), [`signbit` uses the IEEE sign bit](https://github.com/tensorflow/tensorflow/pull/125954), [`concatenate` with `axis=None`](https://github.com/tensorflow/tensorflow/pull/125959).

**[meriyah](https://github.com/meriyah/meriyah)** is a JavaScript parser. **4 merged PRs**, all parser correctness: [counting line terminators in JSXText](https://github.com/meriyah/meriyah/pull/645), [`async of` in for-await-of](https://github.com/meriyah/meriyah/pull/633), [`yield`/`await` behind a nested function boundary in arrow parameters](https://github.com/meriyah/meriyah/pull/746), [ending the statement before a token after a block-body arrow](https://github.com/meriyah/meriyah/pull/757).

### A few other fixes

| Project | &#9733; | Fix |
|---|---|---|
| [openclaw #3304](https://github.com/openclaw/openclaw/pull/3304) | 396k | Subprocess helper piped stderr but never read it, so a noisy child filled the pipe buffer and hung forever. Swift, +3/&minus;2 |
| [zeroclaw #5790](https://github.com/zeroclaw-labs/zeroclaw/pull/5790) | 34k | Telegram silently auto-denied every tool approval. Built the cross-crate approval flow with inline keyboard buttons. Rust, +444/&minus;7 |
| [undici #5709](https://github.com/nodejs/undici/pull/5709) | 7.8k | Socks5 proxy agent: destroy the socket when negotiation times out |
| [msgspec #1164](https://github.com/msgspec/msgspec/pull/1164) | 4.2k | `defstruct` with bases using a `StructMeta` subclass |
| [kombu #2588](https://github.com/celery/kombu/pull/2588) | 3.2k | `retry_over_time` never sleeps longer than `interval_max` |
| [reticle #526](https://github.com/reticlehq/reticle/pull/526) | 1.4k | Fold captured request bodies into the duplicate-request key |
| [icalendar #1723](https://github.com/PyCalendar/icalendar/pull/1723) | 1.2k | Reject control characters in TEXT values on parse |
| [croniter #267](https://github.com/pallets-eco/croniter/pull/267) | 568 | `AssertionError` in pytz ambiguous-time handling for negative-DST zones |

[All merged PRs &rarr;](https://github.com/pulls?q=is%3Apr+author%3Aabhijeet117+is%3Amerged+-user%3Aabhijeet117)

### Things I've built

| Project | What it does |
|---|---|
| **[mini-figma-editor](https://github.com/abhijeet117/mini-figma-editor)** | A browser-based visual design editor inspired by Figma: draggable elements, resizing, rotation, layers, multi-page layouts |
| **[movielly](https://github.com/abhijeet117/movielly)** | Full-stack movie review platform on the TMDB API. React, Redux Toolkit, Express, MongoDB, JWT, Docker Compose |
| **[lovellylilly](https://github.com/abhijeet117/lovellylilly)** | A reasoning model experiment: Express + React + LangChain across OpenAI, Google and Mistral |

### Day Job

I build, improve, and ship production software across seven closed-source products. Since March 2026, I've delivered **961 changes** spanning bug fixes, security, performance, and accessibility.

**Impact:** 62.5% Bug Fixes · 14.6% Security · 4.5% Performance · 3.1% Accessibility · 15.3% Other Changes.

**Stack:** TypeScript · JavaScript · Python · Swift · Rust · React · Next.js · Express · MongoDB · Supabase · LangChain · Docker · Stripe

**Upgrading Myself,**

<sub>The trailing comma is intentional. The sentence is not finished.</sub>
