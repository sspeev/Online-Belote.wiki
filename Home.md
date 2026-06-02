<p align="center">
  <img src="https://online-belote-sspeevs-projects.vercel.app/favicon.svg" width="100" alt="Online Belote Logo">
</p>

<h1 align="center">Belote Redefined Wiki Hub</h1>

<p align="center">
  <strong>Welcome to the official developer and player documentation hub for Online Belote!</strong><br>
  A real-time multiplayer Belote card game split into two dedicated service layers.
</p>

<p align="center">
  <a href="https://online-belote-sspeevs-projects.vercel.app/" target="_blank">
    <img src="https://img.shields.io/badge/Play%20Now-Live%20Demo-orange?style=for-the-badge&logo=vercel" alt="Live Demo">
  </a>
</p>

### 💻 Code Repositories
* **🎨 Frontend (React 19 / Vite):** [GitHub - Online-Belote](https://github.com/sspeev/Online-Belote)
* **⚙️ Backend (SignalR / .NET 8):** [GitHub - BeloteEngine](https://github.com/sspeev/BeloteEngine)

---

## 📡 Current Status & Releases

### ⚠️ Release v1.0.0 (Known Connection Bug)
> [!WARNING]
> **Known Issue: Session Validation Failure on Strict Browsers**
>
> In the stable `v1.0.0` release, players using browsers with strict third-party cookie blocking enabled by default (such as **Samsung Internet**, **Safari / iOS Browsers**, and **Brave**) will experience a `Session validation failed` error when attempting to join or create a lobby.
>
> **Why this happens:** The current production deployment uses a split domain setup (Vercel for frontend, Cloud Run for backend), which causes browsers to flag our session cookies as "third-party". 

---

### 🚀 Release v1.0.1 (Hotfix - Deployed & Resolved)
> [!NOTE]
> **Status: Hotfix Deployed!**
> 
> We have fully resolved the browser-specific connection issues in the **v1.0.1** patch.
> 
> * **The Fix:** We successfully transitioned the session validation layer from domain-restricted cookies to a robust **cookie-less token validation** architecture. 
> * **Result:** The game now runs flawlessly on all modern browsers, including Samsung Internet, Safari, Brave, and Chrome.
> * *For full implementation details, see the [v1.0.1 Hotfix Details Page](v1.0.1).*

---

## 🎯 Future Roadmap: Version v1.1.0

We are actively working on the next feature release, **v1.1.0**. Here is a preview of the premium additions planned:

### 🌟 Planned Features
* **💬 In-Lobby & In-Game Chat:** Live interactive messaging so you can converse and strategist with teammates.
* **🛡️ Private Password-Protected Lobbies:** Host private matches exclusively for your friends.
* **🤖 Smart AFK Bot Stand-ins:** If a player disconnects mid-game, a smart AI Bot will immediately step in and take over their hand so the game never breaks.
* **🎨 Sound Effects & Haptic Feedback:** High-quality card shuffle, dealing, and bidding sounds to elevate game immersion.
* **📊 Player Stats & History:** Track your match wins, bidding history, and game stats.

---

## 📖 Wiki Navigation

Use these links to navigate through our engineering manuals and developer guides:

* **🎨 [Frontend Development Setup Guide](https://github.com/sspeev/Online-Belote/blob/main/CLAUDE.md)**
* **⚙️ [Backend Engine Setup Guide](https://github.com/sspeev/BeloteEngine/blob/main/CLAUDE.md)**
* **📋 [Security Policy & SemVer Conventions](https://github.com/sspeev/Online-Belote/blob/main/SECURITY.md)**
* **🚀 [Release Notes: v1.0.1 (Cookie-less hotfix)](v1.0.1)**
* **🎯 [Roadmap: v1.1.0 (Upcoming features)](v1.1.0)**
