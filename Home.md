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
> **Session Validation Failure on Strict Browsers**
>
> In the stable `v1.0.0` release, players using browsers with strict third-party cookie blocking enabled by default (such as **Samsung Internet**, **Safari / iOS Browsers**, and **Brave**) will experience a `Session validation failed` error when attempting to join or create a lobby.
>
> **Why this happens:** The current production deployment uses a split domain setup (Vercel for frontend, Cloud Run for backend), which causes browsers to flag our session cookies as "third-party". 

> [!WARNING]
> **Config file bugs**
>
> In the stable `v1.0.0` release, players couldn't create or join lobbies due to CORs issue.

> [!WARNING]
> **Refreshing the page while in a lobby or game**
>
> The state will break and the player will lose access to the lobby. Also the other 3 will need to leave and create new lobby. We suggets not to refresh your page during the game for now!
---

### 🚀 Release v1.0.1 (Hotfix - Deployed & Resolved)
> [!NOTE]
> **Status: Hotfix Deployed!**
> 
> We have fully resolved the browser-specific connection issues in the **v1.0.1** patch.
> 
> * **The Fix:** CORs bugs were successfuly resolved and now the client establishes connection with the server

> [!NOTE]
> **About the session validation error!**
> 
> We suggest using browsers that are less strict towards third-party cookies like Chrome or Firefox. Avoid Safari or Samsung Browser

---

## 🎯 Future Roadmap: Version v1.1.0

We are actively working on the next feature release, **v1.1.0**. Here is a preview of the premium additions planned:

### 🌟 Planned Features
* **Combinations:** Bonus points that will affect the final result of every game.
* **Refreshing functionality fix:** A fix for the known bug with the refreshing and losing the player state.
* **Migration from npm to bun:** A new package manager will be used for faster package loading and better security.