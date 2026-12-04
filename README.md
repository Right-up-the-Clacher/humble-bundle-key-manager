# Humble Bundle Key Manager & Auto-Redeemer (Nov 2026+ Redesigned Site)

An all-in-one Windows tool built for **Humble Bundle's redesigned library (Nov 2026+)** that audits your entire collection—from **Steam games, DLC, and soundtracks to graphic novels, comics, and eBooks**—organizes everything into a color-coded **Excel workbook**, and automatically reveals & redeems unowned Steam keys safely.

---

## Features at a Glance

* **Built for the Nov 2026+ Humble Redesign:** Uses a dedicated Microsoft Edge profile (`humble_profile/`) so you sign in once (email codes & Steam Guard supported).
* **Smart Steam & Playnite Matching:** Checks `playnite-library.csv` first (if present), falls back to your live Steam library / Steam Web API / resilient profile XML, and normalizes `®`, `™`, punctuation, and edition names (*Deluxe*, *GOTY*, *Complete*, *Remastered*, *ROW*, *EU*) without needing SteamDB.
* **Clean Giveaway Shortlist:** On first run, previously revealed keys for games you already own on Steam are filed under `Owned (Previously Revealed)` so your **`Give Away`** tab only shows verified unused spare keys.
* **Hands-Free Auto-Reveal & Safe Steam Redemption:** Auto-learns and caches Humble's reveal action (`humble_reveal_cache.json`) and redeems unowned keys in safe **50-key batches** with automatic **65-minute pauses** to avoid Steam rate limits (Error 53).
* **Out-of-Stock Tracking:** Detects keys Humble marks as *"temporarily unavailable"*, logs them to a dedicated **`Out of Stock`** Excel tab, and automatically claims them on a future run once Humble restocks.
* **Open-Excel Safety Guard & Toast Notifications:** Detects if `humble_keys.xlsx` is open in Excel, shows a popup with a **Close File & Continue** button and a 5-minute countdown (exiting cleanly and logging to `humble_keys_run.log` if left unattended), and sends native Windows 10/11 Toast notifications.

---
## Paypal Donate

[![Donate](https://img.shields.io/badge/Donate-PayPal.Me-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/paypalme/adamclacher)
---

## What You Need Before Starting

* **Windows 10 or Windows 11**
* **Microsoft Edge** (pre-installed on Windows)
* **Python 3.10 or newer** *(the setup script checks for this and can install it automatically via `winget`)*
* Your **Humble Bundle** and **Steam** logins (have your email / Steam Guard app ready for the first run)

---

## Step-by-Step Setup (Dummies Guide)

### Step 1: Download & Unzip
1. Click the green **Code** button at the top of this page → **Download ZIP**.
2. Extract the ZIP into a permanent folder (for example, `C:\Tools\HumbleKeyManager` or `Documents\HumbleKeyManager`).
   > **Tip:** Do not run the `.bat` files from inside the ZIP—extract all files first.

### Step 2: Install Prerequisites (One-Time Only)
1. Double-click **`1_Setup_Prerequisites.bat`**.
2. If Python isn't installed yet, type **`Y`** when asked to install Python 3.12 via Windows `winget` (or download it from [python.org](https://www.python.org/downloads/) and tick **"Add python.exe to PATH"**).
   * *If Python was just installed, close the window and double-click `1_Setup_Prerequisites.bat` one more time.*
3. Wait until you see **`SETUP COMPLETE!`** and press any key to close.

### Step 3: First Run — Sign In & Safe Preview (Recommended)
1. Double-click **`2_Run_Audit_Only.bat`**.
   * This mode is **100% read-only**—it will **not** reveal or redeem any keys yet.
2. A separate **Microsoft Edge** window will open to Humble Bundle (using its own isolated `humble_profile/` folder so your normal browser is untouched).
3. **Sign in to Humble Bundle** (including the email verification code if asked). Once your library appears, click back into the black command window and press **Enter**.
4. A second tab will open to **Steam**. **Sign in to Steam** (including Steam Guard). Once your Steam account page appears, click back into the command window and press **Enter**.
   * Your logins are saved locally in `browser_session.json` and `humble_profile/` for future runs.
5. When finished, open **`humble_keys.xlsx`** to inspect your library.

### Step 4: Auto-Reveal & Redeem Unowned Steam Keys
Once you're happy with the preview (and have **closed `humble_keys.xlsx` in Excel**):
1. Double-click **`3_Run_Full_Sync_and_Redeem.bat`**.
2. The script will pull any new purchases, cross-check Steam, auto-reveal unowned primary Steam keys, redeem them in safe 50-key batches, update **`humble_keys.xlsx`**, print any **Out of Stock** or **Failed** items in the console, and pop up a **Windows Toast Notification** when finished.

### Step 5: Monthly / New Bundle Runs (Hands-Free)
Whenever you buy a new bundle or Humble Choice, just double-click **`3_Run_Full_Sync_and_Redeem.bat`**—or schedule it automatically in Windows Task Scheduler.

---

## What Each Excel Tab Means

| Tab | What's Inside |
| :--- | :--- |
| **`Keys`** | Complete Humble library (Steam keys, other platforms, DLC, soundtracks, graphic novels, eBooks) with color coding and dropdowns. |
| **`Give Away`** | Clean shortlist of guaranteed unused spare keys for games you already own on Steam. |
| **`Expiring Soon`** | Unredeemed keys expiring within the next 7 days. |
| **`Out of Stock`** | Keys Humble marked as *"temporarily unavailable"*. Future runs re-check these automatically and claim them once Humble restocks. |
| **`Missed (Expired)`** | Keys that expired before being claimed (kept for reference). |
| **`Errors & Duplicates`** | Duplicate keys and Steam errors (e.g., `Needs base game`, `Key already used`). |
| **`Summary`** | Live formula dashboard with totals across your whole collection. |

---

## Optional Extras

### Faster Matching with Playnite
If you use [Playnite](https://playnite.link/), export your library as **`playnite-library.csv`** into this folder. The script checks it first (Tier 1) and auto-detects Playnite's local Steam plugin config for live Steam Web API fallback (Tier 2).

### Schedule Monthly Runs (Windows Task Scheduler)
1. Open **Task Scheduler** → **Create Basic Task** → Name it `Humble Key Manager`.
2. Choose **Monthly** (or Weekly).
3. Action: **Start a program** → Browse to **`3_Run_Full_Sync_and_Redeem.bat`**.
4. **Important:** Set **Start in (optional)** to the folder containing the script (e.g., `C:\Tools\HumbleKeyManager`).
5. *(Optional)* Open `3_Run_Full_Sync_and_Redeem.bat` in Notepad and set `LOG_TO_FILE=1` to save background run output to `humble_last_run_console.log`.

---

## Useful Command-Line Options (Advanced)

| Command / Flag | What It Does |
| :--- | :--- |
| `py humble_keys.py --no-interaction --export` | Safe read-only sync & Excel export (no revealing or redeeming). |
| `py humble_keys.py --no-interaction --reveal needed --steam` | Full hands-free sync, auto-reveal of unowned Steam keys, and timed redemption. |
| `py humble_keys.py --from-excel --export` | Fast refresh against Playnite CSV / live Steam without scraping Humble. |
| `py humble_keys.py --check-revealed --export` | Legacy mode: flags previously revealed owned keys as `Check` instead of assuming used. |
| `--toast-mode simple` / `--no-start-toast` | Switch finish toast to `"Job complete"` or disable startup toasts. |
| `--lock-timeout 300` | Seconds to wait when an Excel file is open before exiting (default `300` = 5 mins). |
| `--forget-login` | Clears `browser_session.json` so you can sign in fresh. |

---

## Troubleshooting

* **"Excel file is currently open" popup:** Close `humble_keys.xlsx` manually or click **Close File & Continue**. The script resumes automatically within 1 second.
* **Humble or Steam asks to log in again:** Browser cookies expire every few weeks. Run `2_Run_Audit_Only.bat` manually once to refresh your session, or pass `--forget-login`.
* **Humble updated their site and auto-reveal stopped working:** Delete `humble_reveal_cache.json` and run `3_Run_Full_Sync_and_Redeem.bat`—the script will automatically re-learn the new Reveal action.

---

## Privacy, Security & Disclaimer

* **100% Local:** This tool runs entirely on your PC using your own Microsoft Edge session. Your logins, API keys, and game keys are never sent anywhere except directly to Humble Bundle and Steam.
* **Never share or commit generated files** (already blocked by `.gitignore`): `humble_keys.xlsx`, `humble_keys.backup.xlsx`, `steam_keys_to_redeem.txt`, `browser_session.json`, `humble_profile/`, `humble_reveal_cache.json`, and `config.json`.
* **Unofficial Project:** Not affiliated with, endorsed by, or connected to Humble Bundle, Valve, Steam, or Playnite. Use responsibly and at your own discretion.
