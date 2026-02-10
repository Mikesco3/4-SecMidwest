# 🖥️ RustDesk: Sec-MidWest Presentation
> **Repository Status:** Temporary resources for the RustDesk session at Sec-MidWest.

This repository contains configurations and guides used during the live demonstration. To follow along, you can use the official client configured to our lab environment.

---

## 🚀 Getting Started
I'f you'd like to test the server we talked about, follow these steps to configure your client.

### 1. Download the Client
Obtain the official RustDesk binaries (v1.4.5) for your platform:
👉 **[Download RustDesk v1.4.5](https://github.com/rustdesk/rustdesk/releases/tag/1.4.5)**

### 2. Configure Lab Server Settings
To connect to the presentation lab, you must point your client to our custom relay:

1. Open RustDesk and click the **Hamburger Menu** (≡) in the top-right corner.
2. Navigate to **Settings** → **Network**.
3. Click **Unlock Network Settings** (requires admin/sudo).
4. Enter the following credentials:

| Field | Value |
| :--- | :--- |
| **ID Server** | `https://rustdesk.mikesco3.com` |
| **Key** | `b051CUNJ3lDd9Cx5PUGjsM6PFCfeIgVYZ8kdcFT5Ky4=` |

---

## 🏠 Self-Hosting Guide
Ready to run your own? I wrote a guide for setting up a private RustDesk server:

🔗 **[Self-Hosting RustDesk Server Guide](https://mikesco3.github.io/posts/selfhost-rustdesk-server/)**

### Quick Start with Docker
For a fast deployment, this repository includes a sample `compose.yml` file. This is the recommended way to manage your relay and signaling servers (HBBS/HBBR) with persistent storage and automatic restarts.

```bash
## To launch the lab on your server, run:
`docker-compose up -d && docker compose logs -f`
