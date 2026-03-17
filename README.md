# 🔐 Cyb3r – Lightweight Security & Networking CLI Framework

A modular, terminal-based security toolkit built in Python for learning, testing, and experimenting with networking, reconnaissance, and security tools — all from one unified interface.

---

## 🚀 Features

* 🔎 **Reconnaissance**

  * Automated and manual scanning using Nmap
  * Smart attack suggestions based on open ports

* 📡 **Network Sniffing**

  * Live packet capture using TShark
  * DNS, HTTP, and device (ARP) monitoring

* 🔓 **Brute Force Tools**

  * Hydra (SSH brute force)
  * Medusa (multi-service brute force)
  * CUPP (password list generator)

* 🧠 **Hash Cracking**

  * Supports:

    * MD5
    * SHA256
    * SHA512
    * Yescrypt
  * Uses Hashcat + John the Ripper

* 🖥️ **Shell & Access Tools**

  * Reverse shell payload generator (Linux + Windows)
  * Netcat listener + tunneling (Ngrok, Cloudflare, Serveo)

* 🌐 **Wireshark Integration**

  * Launch GUI
  * CLI packet capture via TShark

* 🧰 **Built-in Terminal**

  * Interactive shell with colored prompt
  * Command history + tab completion

---

## 🧩 Modules

```bash
modules
```

### Recon

* `reconfull` – manual Nmap scan
* `reconsmart` – scan + attack suggestions

### Sniffing

* `sniff` – packet capture (DNS, HTTP, ARP)
* `wireshark` – GUI + CLI capture

### Bruteforce

* `hydra` – SSH brute force
* `medusa` – multi-protocol brute force
* `cupp` – password list generator

### Access

* `handler` – listener + tunneling
* `shell` – reverse shell payload generator

### Utilities

* `crack` – hash cracking
* `cmd` – interactive system shell

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/Cyb3r.git
cd Cyb3r
```

### 2. Install dependencies

Make sure you have the following tools installed:

```bash
sudo pacman -S nmap hydra medusa wireshark-qt tshark hashcat john netcat
```

Optional tools:

```bash
sudo pacman -S ngrok cloudflared
```

---

## ▶️ Usage

Run the CLI:

```bash
python main.py
```

View commands:

```bash
help
```

List modules:

```bash
modules
```

---

## 🧪 Example Workflow

```bash
>> reconsmart
>> hydra
>> sniff
>> shell
>> handler
```

---

## 🧠 Learning Purpose

This project is designed for:

* Cybersecurity learning
* Networking experimentation
* Building custom security tooling
* Understanding real-world workflows

---

## ⚠️ Disclaimer

This tool is intended **only for educational purposes and authorized testing**.

* Do **not** use it on networks or systems you do not own or have permission to test.
* The author is not responsible for misuse.

---

## 📌 Future Improvements

* `devices` → detect devices on network
* `webscan` → automated web recon
* `portscan` → fast scanning with masscan
* Metasploit-style module system (`use / set / run`)

---

## 👨‍💻 Author

Built by Naitik Verma 🚀
Linux • Python • Security Tooling

---

## ⭐ If you like the project

Give it a ⭐ on GitHub and feel free to fork and improve it!
