# ⛏️ Z-MINING-UNMINEABLE-OLDPHONE

CPU Mining package on **Android / Termux**.

* **Created by:** ANDI ENCOE
* **Telegram:** https://t.me/AndiENCOE
* **Support (TRX):** `THbREaD5o9Ru48PpELKZngjW4NPpLzbp34`

---

## ✨ KEY CAPABILITIES

* Multi-coin RandomX mining support
* Bilingual interface (English / Bahasa Indonesia)
* Adjustable CPU core allocation
* Custom worker name & pool configuration
* Saved configuration & simple terminal menu
* Auto-start option on Termux launch

---

## 📋 REQUIREMENTS

* **Device:** ARM64 Android phone (2 GB RAM or higher recommended)
* **Environment:** Termux
* **Network:** Stable internet connection

---

## 📥 DOWNLOAD TERMUX

* **Termux APK:** https://sfile.co/qs62rLpT8d4

---

## 🚀 INSTALLATION & FIRST RUN

* **Step 1 — Update Termux & Install Git:**

```bash
yes | pkg update && pkg upgrade -y && pkg install git -y
```

* **Step 2 — Clone Repository:**

```bash
cd ~ && rm -rf UNMUNIABLE && git clone [https://github.com/andiprasetyooo923-commits/UNMUNIABLE.git](https://github.com/andiprasetyooo923-commits/UNMUNIABLE.git)
```

* **Step 3 — Launch:**

```bash
cd ~/UNMUNIABLE/Z-MINING-UNMINEABLE-OLDPHONE && chmod +x run.sh && ./run.sh
```

* **First-Run Prompts:**
  * Wait for initial environment preparation to complete (do not close Termux or press `CTRL + C`)
  * Select language (`[1]` Bahasa Indonesia / `[2]` English)
  * Enter Coin Code (e.g., `TRX`), Wallet Address, Worker Name (e.g., `rig01`), CPU Cores, and Pool (press `Enter` for default `rx-asia.unmineable.com:3333`)

---

## 🔄 MANUAL RUN

```bash
cd ~/UNMUNIABLE/Z-MINING-UNMINEABLE-OLDPHONE && ./run.sh
```

---

## 🎛️ MENU OVERVIEW

```bash
[1] START MINING
[2] CHANGE SETTINGS
[3] CHANGE LANGUAGE
[0] EXIT
```

* **1:** Start mining with saved settings
* **2:** Update coin, wallet, worker, CPU cores, or pool
* **3:** Switch language (ID / EN)
* **0:** Exit

---

## ⚡ ENABLE AUTO START (OPTIONAL)

*(Complete **First-Run Prompts** first before enabling Auto Start)*

```bash
echo 'cd ~/UNMUNIABLE/Z-MINING-UNMINEABLE-OLDPHONE && printf "1\n" | ./run.sh' >> ~/.bashrc
```

*(Restart Termux completely to apply).*

---

## ❌ DISABLE AUTO START

```bash
nano ~/.bashrc
```

*(Remove the line `cd ~/UNMUNIABLE/Z-MINING-UNMINEABLE-OLDPHONE && printf "1\n" | ./run.sh`, save with `CTRL + X` → `Y` → `Enter`, then restart Termux).*

* **Verify Auto Start Removed:**

```bash
grep "Z-MINING-UNMINEABLE-OLDPHONE" ~/.bashrc
```

---

## 🛑 STOP & OPERATIONAL NOTES

* **Stop Miner:** Press `CTRL + C`
* **Default Pool:** `rx-asia.unmineable.com:3333`
* **Supported Coin Examples:** `LTC`, `DOGE`, `TRX`, `SHIB`, `XRP`, `USDT`, `ADA`, `SOL`, `XMR`
* **Old Phone Checkpoints:**
  * Start with 2–4 CPU cores and leave at least 1 core free for system stability
  * Keep device ventilated and monitor temperature during continuous operation
  * Stop mining if the device overheats

---

## ⚠️ DISCLAIMER & DEVELOPER

* **Disclaimer:** Provided for educational and personal use. Third-party components remain subject to their respective licenses. The creator is not responsible for hardware damage, overheating, or misuse.
* **Support (TRX):** `THbREaD5o9Ru48PpELKZngjW4NPpLzbp34`
* **Developer:** ANDI ENCOE
* **Telegram:** https://t.me/AndiENCOE
* 
