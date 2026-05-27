# 🔐 Password Strength Analyzer

<div align="center">

![HTML](https://img.shields.io/badge/HTML-100%25-orange?style=flat-square&logo=html5)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
![No Dependencies](https://img.shields.io/badge/Dependencies-None-brightgreen?style=flat-square)
![Client Side](https://img.shields.io/badge/Client--Side-Only-cyan?style=flat-square)
![Deployed on Render](https://img.shields.io/badge/Deployed%20on-Render-46E3B7?style=flat-square&logo=render)

**A cyberpunk-themed, real-time password strength analyzer built with pure HTML, CSS & JavaScript.**

🔗 **Live Demo:** [password-strength-checker-vllo.onrender.com](https://password-strength-checker-vllo.onrender.com/)

</div>

---

## 📸 Preview

> Cyberpunk-themed UI with animated grid background, glowing neon accents, and real-time analysis panels.

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🔍 **Real-time Analysis** | Instant score (0–100), entropy (bits), and crack time estimation |
| 🌈 **Visual Strength Meter** | Animated bar with color-coded levels: Weak → Very Strong |
| 🛡️ **Threat Assessment** | Brute Force, Dictionary, Credential Stuffing, Rainbow Table, Phishing & AI/ML risk cards |
| ⚙️ **Password Generator** | Custom length, character sets, exclude ambiguous chars, memorable passphrases |
| ⚖️ **Password Comparison** | Side-by-side metric comparison of two passwords |
| 📜 **Analysis History** | Tracks last 15 passwords (masked for privacy) |
| 🔒 **Zero Dependencies** | Runs 100% in the browser — no libraries, no server |

---

## 🚀 Live Demo

The app is deployed on Render:

👉 **[https://password-strength-checker-vllo.onrender.com/](https://password-strength-checker-vllo.onrender.com/)**

---

## 🛠️ Run Locally

No install or server needed — just open the file:

```bash
git clone https://github.com/Akashnukathoti-1104/Password-Strength-Checker.git
cd Password-Strength-Checker
```

Then open in your browser:

```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

---

## 📁 Project Structure

```
Password-Strength-Checker/
├── index.html      # Full app — HTML + CSS + JavaScript (single file)
├── README.md       # Project documentation
├── LICENSE         # MIT License
└── .gitignore      # Git ignore rules
```

---

## 🧠 How It Works

1. **Entropy Calculation** — measures randomness based on character set size and length
2. **Pattern Detection** — detects sequences, repeated chars, dictionary words, common passwords
3. **Score Engine** — combines entropy, variety, length bonuses and pattern penalties into a 0–100 score
4. **Crack Time Estimate** — calculates approximate brute-force time at 10 billion guesses/second
5. **Threat Cards** — classifies risk level for 6 real-world attack vectors

---

## 🛡️ Attack Vectors Covered

| Attack Type | Description |
|-------------|-------------|
| ⚡ **Brute Force** | Tries every possible combination systematically |
| 📚 **Dictionary Attack** | Uses wordlists of common passwords |
| 💾 **Credential Stuffing** | Uses leaked username/password pairs |
| 🌈 **Rainbow Table** | Pre-computed hash lookup tables |
| 🎭 **Phishing Risk** | Tricks users into revealing credentials |
| 🧠 **AI / ML Guess** | Probabilistic models trained on breached data |

---

## 🔐 Security Standards Referenced

- **NIST SP 800-63B** — 8+ chars; prefers length over complexity rules
- **OWASP** — 12+ chars, check against breach databases
- **ISO 27001** — Password policy as part of ISMS framework
- **GDPR** — Data protection mandates strong access controls
- **PCI DSS** — 7+ chars, changed every 90 days
- **HIPAA** — Unique user IDs and automatic log-offs required

---

## ⌨️ Keyboard Shortcut

| Shortcut | Action |
|----------|--------|
| `Ctrl + G` | Generate a new password instantly |

---

## 🔒 Privacy

> All analysis runs **100% client-side** in your browser.
> No passwords are ever sent to a server, logged, or stored outside your session.

---

## 👨‍💻 Author

**N. Akash**
3rd Year B.Tech CSE-B — Bapatla Engineering College
Cybersecurity & Ethical Hacking Intern — CODTECH IT Solutions Pvt. Ltd., Hyderabad

- 🪪 **Intern ID:** CITS2003
- GitHub: [@Akashnukathoti-1104](https://github.com/Akashnukathoti-1104)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
