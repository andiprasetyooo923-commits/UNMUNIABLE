# ⛏️ Z-MINING-UNMINEABLE

CPU Mining package on **Android / Termux**.

* **Created by:** ANDI ENCOE
* **Telegram:** https://t.me/AndiENCOE
* **Support (TRX):** `THbREaD5o9Ru48PpELKZngjW4NPpLzbp34`

---

## ✨ KEY CAPABILITIES

* Multi-coin RandomX mining support
* Adjustable CPU core allocation
* Custom worker / device naming
* Lightweight terminal launcher

---

## 📋 REQUIREMENTS

* **Device:** Android phone (2 GB RAM or higher recommended)
* **Environment:** Latest Termux (Disable Battery Saver / Battery Optimization)
* **Network:** Stable internet connection

---

## 📥 DOWNLOAD TERMUX

* **Termux APK:** https://sfile.co/qs62rLpT8d4

---

## 🚀 INSTALLATION & FIRST RUN

* **Step 1 — Update Termux & Install Packages:**

```bash
yes | pkg update && pkg upgrade -y && pkg install git libuv hwloc openssl -y
```

* **Step 2 — Clone Repository:**

```bash
git clone [https://github.com/andiprasetyooo923-commits/UNMUNIABLE.git](https://github.com/andiprasetyooo923-commits/UNMUNIABLE.git)
```

* **Step 3 — Enter Folder, Set Permissions & Launch:**

```bash
cd ~/UNMUNIABLE/Z-MINING-UNMINEABLE && chmod +x UNMINEABLE run && ./run
```

* **First-Run Prompts:**
  * Enter Coin Code (UPPERCASE, e.g., `TRX`, `DOGE`, `LTC`)
  * Enter Wallet Address
  * Enter Worker Name
  * Enter CPU Core Count

---

## 🔄 MANUAL RUN

```bash
cd ~/UNMUNIABLE/Z-MINING-UNMINEABLE && ./run
```

---

## ⚡ ENABLE AUTO START (OPTIONAL)

*(Complete **First-Run Prompts** first before enabling Auto Start)*

```bash
echo 'cd ~/UNMUNIABLE/Z-MINING-UNMINEABLE && printf "1\n" | ./run' >> ~/.bashrc
```

*(Restart Termux completely to apply).*

---

## ❌ DISABLE AUTO START

```bash
nano ~/.bashrc
```

*(Remove the line `cd ~/UNMUNIABLE/Z-MINING-UNMINEABLE && printf "1\n" | ./run`, save with `CTRL + X` → `Y` → `Enter`, then restart Termux).*

* **Verify Auto Start Removed:**

```bash
grep "Z-MINING-UNMINEABLE" ~/.bashrc
```

---

## 🛑 STOP & OPERATIONAL NOTES

* **Stop Miner:** Press `CTRL + C`
* **Supported Coin Examples:** `LTC`, `DOGE`, `TRX`, `SHIB`, `XRP`, `USDT`, `ADA`, `SOL`, `XMR`
* **Operational Checkpoints:**
  * Use UPPERCASE coin codes
  * Leave at least 1 CPU core free for system stability
  * Stop mining if the phone overheats and avoid prolonged mining while charging

---

## ⚠️ DISCLAIMER & DEVELOPER

* **Disclaimer:** Provided for educational and personal use. Third-party components remain subject to their respective licenses. The creator is not responsible for hardware damage, overheating, or misuse.
* **Support (TRX):** `THbREaD5o9Ru48PpELKZngjW4NPpLzbp34`
* **Developer:** ANDI ENCOE
* **Telegram:** https://t.me/AndiENCOE
