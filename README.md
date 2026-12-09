# F-Tatkal Pro

Personal desktop assistant for IRCTC Tatkal & General bookings on Windows — featuring a network-synced IST clock, Direct API + Web DOM engines, automatic Client IP retry, UPI QR phone webhooks, and automatic PNR capture.

> **Strictly for personal use.** Commercial resale or agent bulk use is prohibited and blocked.

---

## 1. Requirements & Browser Install `[Required]`

1. **Operating System:** Windows 10 or Windows 11 (64-bit / x64).
2. **Chromium Browser:** Install at least one of:
   - **Google Chrome** *(Recommended)* — https://www.google.com/chrome/
   - **Brave Browser** — https://brave.com/
   - **Microsoft Edge** *(built into Windows 11)*
   - `[Optional]` If you use a portable browser, you can browse directly to its `.exe` in **Settings → Default browser**.
3. **Activation ID & Password:**
   - Request a personal ID at **https://f-tatkal.pages.dev/request.html**, or check **https://f-tatkal.pages.dev** for the **Public Demo** credentials (`DEMO` / `demo`) when enabled.

---

## 2. Download & First Launch `[Required]`

1. Download the latest Windows build from **[GitHub Releases](https://github.com/ADIxxDEV/f-tatkal-download/releases/latest)**:
   - `F-Tatkal-Pro-1.0.0.exe` — Standard Windows installer *(Recommended)*
   - `F-Tatkal-Pro-Portable-1.0.0.exe` — Single-file portable app (no install needed)
2. If Windows SmartScreen appears, click **More info → Run anyway**.
3. Enter your **Activation ID** and **Password** on the sign-in screen.

---

## 3. Basic Setup (Every User)

Follow these 4 steps once before your booking:

### Step A — Browser & Clock Check `[Required]`
1. Open **Settings** from the left sidebar.
2. Under **Browsers and slots**, click **Auto-detect** (or **Browse** to select `chrome.exe` / `brave.exe` / `msedge.exe`).
3. Leave **Sync the IST clock over the network** checked so the app aligns with IRCTC server time automatically on startup.

### Step B — Add Your IRCTC Account `[Required]`
1. Open **Accounts** in the sidebar.
2. Enter your IRCTC **Username** and **Password**, save, and mark it **Active**.

### Step C — Add Passengers `[Required]`
1. Open **Passengers** in the sidebar.
2. Add passenger Name, Age, Gender, Berth Preference, and Food Choice (up to **4 passengers** for Tatkal `TQ`/`PT`, or **6** for `GN`).
3. **Tick the checkbox** next to the passengers you want included (or select them per journey).

### Step D — Create a Journey & Payment `[Required]`
1. Open **Journeys** in the sidebar.
2. Fill in **Train No**, **From**, **To**, **Date (`DD/MM/YYYY`)**, **Class** (`3A`, `2A`, `SL`, etc.), **Quota** (`TQ`, `PT`, or `GN`), and a valid **10-digit mobile number**.
3. Choose your **Payment preset** (e.g., `Paytm UPI QR`, `PhonePe QR`, `IRCTC iPay QR`, or `IRCTC eWallet`) and `[Optional]` **Backup payment 1 & 2** for automatic failover.
4. `[Optional — IRCTC eWallet only]` If you choose **IRCTC eWallet (`IRCWA`)**, enter your **IRCTC eWallet Txn Password** in the Journey form.

---

## 4. Running a Booking

- **Standard Tatkal Windows (IST):**
  - **AC Classes (`1A`, `2A`, `3A`, `3E`, `CC`, `EC`):** `09:59:59` IST
  - **Non-AC (`SL`, `2S`):** `10:59:59` IST
  - **General (`GN`):** `07:59:59` IST
- **Auto-Arm Timing `[Optional]`:** In **Settings → Engine timing**, **Auto-arm before open (seconds)** defaults to `180s` (3 minutes) so the app prepares your session early.
- **Custom / Test Time `[Optional]`:** If you change `AC / SL / GN open time` to a custom time today for testing, the engine waits until your scheduled time before querying availability or entering the IRCTC passenger-submit gate (`minPsgnInputTime`).
- **Start at least `2:59` (~3 minutes) before window open `[Recommended]`:** Click **Start** on the **Runner** tab at least **2 min 59 sec before `10:00` / `11:00`**. If Akamai blocks or a login error occurs, you still have enough time to **Stop / Exit and launch again** cleanly before the window opens. Solve the login/review CAPTCHA in the floating popup when prompted, then scan the UPI QR to complete payment.

---

## 5. Optional Power-User Features

### A. Proxies / Indian VPS `[Optional — Recommended for Peak Windows]`
- Shared home broadband and mobile CGNAT connections frequently trigger IRCTC `510 / Client IP` blocks at 10:00 AM.
- Using a clean **Indian Residential Proxy** (configured in **Proxies**) or running on a low-latency **Indian VPS** improves booking reliability by **50%+**.

### B. Phone Direct UPI Pay & Webhook (`ntfy.sh` / Telegram / Discord) `[Optional]`
Located in **Settings → Webhook & Phone Direct UPI Pay** (with an inline Quick Setup Guide):
- **ntfy.sh *(Recommended, works on mobile data)*:**
  1. Install the **ntfy** app on Android/iOS and subscribe to a unique private topic (e.g. `ftatkal-rahul-992`).
  2. In **Settings**, paste `https://ntfy.sh/ftatkal-rahul-992` into **Webhook URL**, choose **ntfy.sh**, tick **Send live UPI QR**, save, and click **Test Webhook & Phone Push**.
- **Phone Wi-Fi QR Connect (Same LAN):** Keep PC and phone on the same Wi-Fi, enable **Phone Wi-Fi QR Connect (LAN)**, and click **Connect Phone (Show QR)**.

### C. Experimental Anti-Block & Network Tuning `[Optional]`
Found under **Settings → Run behaviour**:
- **Akamai bot-block reduction:** keeps browser assets intact, adds natural settle & jitter, and hides automation flags.
- **Smart network & anti-510 pacing:** uses preconnect hints, IPv4-fast sockets, and jittered polling to reduce Client IP / WAF blocks.

---

## 6. Sidebar Account, Reset & Bug Reporting

- **Sidebar Account Card:** Shows your logged-in **Account ID**, **Expiry date**, **Remaining uses**, **Renew** link, and **Logout** button.
- **Reset Misconfigured Settings:** Go to **Settings** and click **Reset settings to default** to restore clean defaults at any time.
- **Report a Bug:** Click **Report a Bug** in the sidebar → click **Export All Logs** (credentials and secrets are automatically redacted) → email the exported `.txt` file to **`techdesh5@gmail.com`**.

---

## 7. Developer / Source Build

```bash
npm install
npm test              # unit + e2e mock IRCTC suite
npm start             # run from source (development)
npm run dist          # standard Windows installer + portable exe
npm run dist:locked   # encrypted V8 bytecode + AES-256-GCM + fused exe (dist-locked/)
```
