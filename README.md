📂 Repository layout

`
binary-options-bot/
├── bot.py
├── README.md
└── requirements.txt
`

---

🐍 bot.py
This is the Python bot file. Paste the full code I gave you earlier here. It contains:
- Signal generation (EMA + RSI + volatility filter)  
- Guardrails (daily loss cap, cooldown, no martingale)  
- Manual confirmation before demo trades  

---

📘 README.md
`markdown

Binary Options Signal Bot

This bot generates trading signals with strict guardrails.  
⚠️ Use demo accounts only until you have logged hundreds of trades.

---

Features
- EMA + RSI + volatility filter for signals
- Daily loss cap and cooldown timers
- Manual confirmation before demo trades
- Logs all signals to signals_log.csv

---

Requirements
- Python 3.10+
- Termux or desktop Python environment
- Demo account credentials

---

Installation
`bash
pkg update && pkg upgrade -y
pkg install python git -y
pip install -r requirements.txt
`

---

Usage
`bash
python bot.py
`

- The bot prints signals (CALL/PUT).
- Type YES to confirm demo trades.
- Trades are logged in signals_log.csv.

---

Safety
- Demo only until proven stable.
- No martingale logic.
- Guardrails enforced: daily loss cap, max consecutive losses, cooldown.

---

Customization
Edit bot.py config section:
- ASSET → e.g. "EURUSD"
- EXPIRY_MIN → option expiry horizon
- STAKE → fixed stake per trade
`

---

📦 requirements.txt
`text
requests
`
