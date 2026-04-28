````md id="z4k8pm"
# 🚀 Multi Worker Automation Setup

Powerful multi-worker automation setup using:

- 🐍 Python Flask API
- ⚡ Node.js Workers
- 🌌 Stellar SDK
- 🔐 Bip39 & HD Wallet
- 📡 Express API
- 📝 Environment Support
- 🔄 Background Process with `nohup`

---

# 📦 Requirements

Before starting, make sure your VPS/server has:

- Ubuntu/Debian Linux
- Python 3
- Node.js & NPM
- Internet Connection
- Root or sudo access

---

# ⚙️ Installation

## 1️⃣ Update System

```bash
apt update
````

---

## 2️⃣ Install Python VENV

```bash
apt install python3.12-venv -y
```

---

## 3️⃣ Create Virtual Environment

```bash
python3 -m venv venv
```

---

## 4️⃣ Activate Virtual Environment

```bash
source venv/bin/activate
```

---

## 5️⃣ Install NPM

```bash
apt install npm -y
```

---

# 📚 Install Dependencies

## Node.js Packages

```bash
npm install stellar-sdk bip39 ed25519-hd-key express dotenv node-fetch
```

## Python Packages

```bash
pip install flask flask-cors requests stellar-sdk mnemonic python-dotenv
```

---

# 🛠️ Project Setup

Create required files:

```bash
nano bump.txt
nano app.py
nano index.js
```

Create data directory:

```bash
mkdir data
```

Create users database:

```bash
nano data/users.json
```

---

# ▶️ Run Services

## Start Flask API

```bash
nohup python app.py > app.log 2>&1 &
```

---

# ⚡ Start Workers

## Worker 1

```bash
nohup node index.js Worker1 > worker-1.log 2>&1 &
```

## Worker 2

```bash
nohup node index.js Worker2 > worker-2.log 2>&1 &
```

## Worker 3

```bash
nohup node index.js Worker3 > worker-3.log 2>&1 &
```

## Worker 4

```bash
nohup node index.js Worker4 > worker-4.log 2>&1 &
```

## Worker 5

```bash
nohup node index.js Worker5 > worker-5.log 2>&1 &
```

## Worker 6

```bash
nohup node index.js Worker6 > worker-6.log 2>&1 &
```

## Worker 7

```bash
nohup node index.js Worker7 > worker-7.log 2>&1 &
```

## Worker 8

```bash
nohup node index.js Worker8 > worker-8.log 2>&1 &
```

## Worker 9

```bash
nohup node index.js Worker9 > worker-9.log 2>&1 &
```

## Worker 10

```bash
nohup node index.js Worker10 > worker-10.log 2>&1 &
```

---

# 📜 Logs & Monitoring

## View All Logs

```bash
tail -f *.log
```

## View Specific Worker Log

```bash
tail -f worker-1.log
```

## View API Log

```bash
tail -f app.log
```

---

# 🛑 Stop Services

## Stop Worker

```bash
pkill -f "node index.js Worker1"
```

## Stop Flask API

```bash
pkill -f "python app.py"
```

---

# 📂 Example Folder Structure

```bash
project/
│
├── app.py
├── index.js
├── bump.txt
├── package.json
├── requirements.txt
│
├── data/
│   └── users.json
│
├── app.log
├── worker-1.log
├── worker-2.log
└── ...
```

---

# 🔥 Features

✅ Multi Worker Support
✅ Flask REST API
✅ Stellar SDK Integration
✅ Background Process
✅ Real-time Logs
✅ Lightweight Setup
✅ VPS Friendly
✅ Environment Variables Support

---

# ⚠️ Important Notes

* Always activate virtualenv before running Python app.
* Use `nohup` so processes stay alive after terminal closes.
* Recommended VPS RAM: **2GB+**
* Recommended Ubuntu Version: **22.04**
* Monitor logs regularly to avoid storage overload.

---

# 👨‍💻 Developer

Telegram: [@zendshost](https://t.me/zendshost)

---
