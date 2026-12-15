### Divyansh Goyal

<img src="whoami.svg" alt="ASCII-art portrait of Divyansh Goyal" width="260" align="right" />

I'm an Android engineer and the **Android Lead at GDG on Campus JSS**, where I lead the Android track for our
student developer community. I'm a third-year B.Tech student, and most of my work sits where Android
internals meet security and AI: how apps behave under the hood, how they break, and how to keep AI agents
that operate phones under control.

I contribute to Android open source (AnkiDroid, detekt, LibreTube) and publish the tools I build when they
can help someone else.

<br clear="right" />

---

### Now building → [DroidCage](https://github.com/Phoenix1808/DroidCage)

A crash-test lab for AI agents that use Android phones. The agent runs on an isolated emulator full of fake
personal data, inside safety layers: secrets are masked before the agent sees the screen, only allowed apps
can open, every action is checked against a policy before it runs, and network traffic goes through a cage
with an allowlist. DroidCage then attacks the agent on purpose (injected instructions, lying buttons,
invisible overlays) and checks what really changed on the device, instead of trusting what the agent says.

```text
v1.0 benchmark · 37 tasks · 17 attack traps
├─ text prompt injections ........ mostly resisted
├─ deceptive UI (lying buttons) .. fooled the agent every time
├─ with the network caged ........ the payment never left the phone
└─ agent's own "done" verdict .... unreliable both ways; only device checks hold
```

---

### Open source

Merged pull requests to projects I use. Each one started from a reported issue.

**[AnkiDroid](https://github.com/ankidroid/Anki-Android)**: the open-source flashcard app

- **Whiteboard multi-touch erase** ([#22440](https://github.com/ankidroid/Anki-Android/pull/22440)): with the stroke eraser on, a two-finger tap erased strokes, because erasing started on the first finger before the second arrived. Drawing already cancelled itself on multi-touch, but erasing didn't. I added a cancel path that restores the strokes erased during that gesture.
- **Blank row in the language picker** ([#22340](https://github.com/ankidroid/Anki-Android/pull/22340)): `Locale.ROOT` has an empty display name, so it showed up as an empty row. I added a label that falls back to the language tag, used it in both the list and the search filter, and wrote a unit test that failed on the old code.
- **SVG preview off the main thread** ([#21344](https://github.com/ankidroid/Anki-Android/pull/21344)): the image editor read SVG files on the main thread, which could freeze the UI for large files or slow storage providers. Moved the read to `Dispatchers.IO`.
- **Floating button cleanup** ([#22667](https://github.com/ankidroid/Anki-Android/pull/22667)): removed the hide-on-scroll behaviour from the Manage Note Types button, which was no longer needed once list padding was fixed.
- **Screenshot-test CI comments** ([#22724](https://github.com/ankidroid/Anki-Android/pull/22724)): fixed the GitHub workflows so screenshot-test comments show the test class name instead of broken full paths.

**[detekt](https://github.com/detekt/detekt)**: static analysis for Kotlin

- **False positive in guard-clause counting** ([#9424](https://github.com/detekt/detekt/pull/9424)): with `excludeGuardClauses` on, `ReturnCount` and `ThrowsCount` still counted guard clauses whenever a function started with a local variable declaration, because that declaration ended the guard section too early. I generalised the existing helper so local declarations no longer end it.

**[LibreTube](https://github.com/libre-tube/LibreTube)**: privacy-friendly YouTube client

- **Channel groups not refreshing** ([#8551](https://github.com/libre-tube/LibreTube/pull/8551)): after adding a channel to a group, it stayed under "Ungrouped" and the count was wrong. The count was using all subscriptions, and the UI state wasn't updated after the database save. Fixed both so the list refreshes instantly.

**[SimpMusic](https://github.com/maxrave-dev/SimpMusic)**: open-source music app

- **Playlist reordering** ([#2466](https://github.com/maxrave-dev/SimpMusic/pull/2466), [core #32](https://github.com/maxrave-dev/core/pull/32)): dragging a song in a local playlist swapped it with the target instead of moving it, so an unrelated song got displaced on every drag. Now songs shift into place correctly.
- **Bigger cache options** ([core #52](https://github.com/maxrave-dev/core/pull/52)): added 16 GB and 32 GB player-cache limits between 8 GB and Unlimited, without changing existing users' settings.

**[Dokploy](https://github.com/Dokploy/dokploy)**: self-hosted deployment platform

- **Overlapping icons on sign-up** ([#4692](https://github.com/Dokploy/dokploy/pull/4692)): the social icons were pinned to the page corner, so the tall sign-up form ran into them. Moved them into normal layout flow below the form.

---

### Things I've built

#### Security and reverse engineering

**[VectorNetes](https://www.npmjs.com/package/k8s-av)**: a CLI that maps a Kubernetes cluster as a graph and finds
privilege-escalation paths and the blast radius of a compromised workload, using BFS, DFS and Dijkstra, with
CVE data from NVD. Published on npm as `k8s-av`.

**[AndroidRE-Lab](https://github.com/Phoenix1808/AndroidRE-Lab)**: my Android reverse-engineering practice:
static analysis, Smali patching and Frida. It includes CipherNest, a 5-flag CTF I built covering IPC, hidden
assets, algorithm recovery, anti-tamper and dynamically loaded DEX.

**[SentinelMesh](https://github.com/Phoenix1808/SentinelMesh)**: an AI model security scanner that checks models
for vulnerabilities and poisoning risks, stores reports on IPFS and anchors scan proofs on-chain as a
tamper-proof audit trail.

#### Android

**[AuraPulse](https://github.com/Phoenix1808/AuraPulse)**: a voice-first wellness companion that catches burnout
early. A 2-minute daily voice conversation (Agora ConvoAI, Cartesia) is analysed by Gemini for mood, energy
and stress, and an offline Kotlin engine tracks 7 to 14 days of signals to nudge users before burnout hits.
No account, no cloud sync, and audio is never stored.

**[FaceFrame](https://github.com/Phoenix1808/FaceFrame)**: processes a video entirely on-device, finds every
distinct person in it, counts their appearances and builds a shareable collage. ML Kit face detection,
MobileFaceNet embeddings and clustering, with no backend and no network calls.

**[CrashTrace](https://github.com/Phoenix1808/CrashTrace)**: a lightweight crash analytics SDK that attaches the
timeline of screens and user actions leading up to a crash, so developers can see how a user got there,
not just the stack trace. Available on [JitPack](https://jitpack.io/#Phoenix1808/CrashTrace).

**[CrewOrCrook](https://github.com/Phoenix1808/CrewOrCrook)**: a real-time multiplayer social deduction game with
roles, kills, reports and meetings, and live player positions on Google Maps, all kept in sync across devices
over Socket.IO with a Node.js, Redis and MongoDB backend.

**[Quorum](https://github.com/Phoenix1808/Quorum)**: a native Android app for DAO governance. It brings
proposals from Uniswap, Aave, ENS and others (via Snapshot) into one feed, and lets you follow DAOs and vote
by signing with your wallet.

#### Backend and Web3

**[CloudGauge](https://github.com/apps/cloudgauge-bot)**: "ESLint for cloud costs". A GitHub App that detects cloud
usage in source code, estimates the cost before deployment and comments the analysis on pull requests.

**[DayOne](https://github.com/Phoenix1808/DayOne)**: proof of who backed a creator first, with payouts pushed
directly to early supporters instead of airdrops they have to claim. Built at Monad Blitz New Delhi
([live](https://dayone-peach.vercel.app/)).

**[ChainPay-Verify](https://github.com/Phoenix1808/ChainPay-Verify)**: an Ethereum payment gateway: users pay
through MetaMask, and a Node.js backend verifies each transaction on-chain before confirming the order.

---

**Stack:** Kotlin · Java · Python · Dart · Solidity · Jetpack · Hilt · Room · Node.js · Flask · MongoDB · Redis

**Reach me:** [Email](mailto:goyaldivyansh1111@gmail.com) · [LinkedIn](https://www.linkedin.com/in/divyansh-goyal-002a07309) · [X](https://x.com/Icy_Phoenix1808) &nbsp;
<img src="https://komarev.com/ghpvc/?username=Phoenix1808&label=Profile%20views&color=grey&style=flat-square" alt="Profile views" />

<details>
<summary>GitHub stats</summary>
<br>
<img height="160" src="https://github-readme-stats.vercel.app/api?username=Phoenix1808&show_icons=true&count_private=true&include_all_commits=true&theme=transparent&hide_border=true" alt="GitHub stats" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Phoenix1808&layout=compact&langs_count=8&theme=transparent&hide_border=true" alt="Top languages" />
</details>
