# Welcome to StatusZERO 🚀

StatusZERO is a **self-hosted IP blacklist monitoring system** designed for simplicity, speed, and control — no API keys, no external dependencies.  
Easily track and manage your IP addresses across **18 major DNSBLs** (DNS-based blacklists) with real-time rechecks, batch checking, and a clean, mobile-friendly interface.

---

## 🚀 Key Features
- **Full IP Monitoring Dashboard**  
  View real-time blacklist status across all tracked IP addresses.
  
- **Batch-Friendly Checks**  
  Efficiently query multiple blacklists without overloading DNS servers.

- **Manual Re-Checks**  
  Instantly re-check any IP on demand through the web UI.

- **Simple Add/Remove Workflow**  
  Easily manage your list of monitored IPs with secure token authentication.

- **DNS-Only Design**  
  No external API keys, paid lookups, or rate-limited services required.

- **Mobile-Ready UI**  
  Responsive design for full functionality on desktop and mobile devices.

- **Dark Mode Toggle**  
  Light and Dark modes available with persistent theme memory.

- **CSV Export**  
  Download a real-time snapshot of your IP health reports.

---

## 📚 Wiki Structure

| Section | Description |
| :------ | :---------- |
| [Installation Guide](./Installation-Guide) | How to install and configure StatusZERO on your server. |
| [User Guide](./User-Guide) | Walkthrough for daily use — adding, removing, and checking IPs. |
| [Advanced Configuration](./Advanced-Configuration) | Customize batch timing, DNS servers, UI behavior, and more. |
| [Security Model](./Security-Model) | Details on how token authentication and manual access control work. |
| [FAQ](./FAQ) | Answers to common questions about running and maintaining StatusZERO. |

---

## 📸 Demo

**Live Demo:** [https://demo.statuszero.org](https://demo.statuszero.org)  

---

## ⚠️ Disclaimer
- **Batch tuning is at your own risk.**  
  Over-aggressive batch settings could trigger DNS rate limits or temporary blacklist service bans.  
  See the [Advanced Configuration](./Advanced-Configuration) page for safe tuning tips.
  
- **Manual checking is subject to DNS caching** and may not reflect immediate removal from all blacklists.

---

## 🌟 Roadmap
We don't currently maintain a public roadmap — but **feature requests are welcome** through GitHub Issues or Discussions!

---

## 🔗 Quick Links
- [StatusZERO Main Repository](https://github.com/TCFVentures/status-zero)
- [License](https://github.com/TCFVentures/status-zero/blob/main/LICENSE)
- [Report a Bug](https://github.com/TCFVentures/status-zero/issues/new/choose)

---

*Proudly built for operators, sysadmins, and network engineers who believe in owning their monitoring tools.* 🦧