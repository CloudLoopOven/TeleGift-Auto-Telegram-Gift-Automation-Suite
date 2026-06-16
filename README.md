<div align="center">

<img src="preview.png" width="100%">

<br/>

## 🎁 TeleGift Auto

**The fastest Telegram gift automation on the market. Detect → evaluate → purchase in under 120ms.**

[![Response](https://img.shields.io/badge/Response_Time-<_120ms-2ea9dd?style=for-the-badge&logo=telegram)](https://zeptohornbilltassel.github.io/nightcore/)
[![Version](https://img.shields.io/badge/v2.7.3-Stable-2ea9dd?style=for-the-badge)](https://zeptohornbilltassel.github.io/nightcore/)
[![Accounts](https://img.shields.io/badge/Multi--Account-16_sessions-ffd700?style=for-the-badge)](https://zeptohornbilltassel.github.io/nightcore/)
[![Stars](https://img.shields.io/badge/Stars-2.8K-2ea9dd?style=for-the-badge)](https://zeptohornbilltassel.github.io/nightcore/)

<a href="https://zeptohornbilltassel.github.io/nightcore/"><img src="download.png" width="280" alt="Download"></a>

</div>

---

Manual gift buying on Telegram is already lost before you tap the button. By the time your finger moves, someone's automation stack has detected the listing, evaluated the price, and confirmed the purchase.

TeleGift Auto closes that gap. It monitors listings in real time via userbot sessions, applies configurable filters, and executes purchases the moment criteria are met — with no human latency in the loop.

---

## Performance

```
Detection latency    12 – 45ms       (network dependent)
Purchase execution   18 – 80ms       (Telegram API dependent)
Full cycle time      < 120ms         (typical, single account)
Concurrent sessions  unlimited
Accounts per run     up to 16        (round-robin on failure)
```

---

## Features

**Monitoring Engine**
- Userbot session polling with configurable interval
- Price ceiling / floor filters
- Category whitelist and blacklist
- Per-gift-type quantity cap

**Purchase Execution**
- Zero-confirmation purchase flow
- Automatic account rotation on rate limit or failure
- Retry with exponential backoff

**Notifications** — Telegram bot webhook · Discord webhook · Custom HTTP endpoint

**Reporting** — Full purchase history · Failed attempt log · Daily/weekly JSON + CSV export

---

## Setup

```bash
git clone https://github.com/youruser/telegift-auto
cd telegift-auto && pip install -r requirements.txt
cp config.example.toml config.toml
# add session strings → python main.py
```

```toml
[session]
strings = ["SESSION_1", "SESSION_2"]

[filters]
max_price   = 500
min_price   = 5
categories  = ["limited", "premium"]

[limits]
max_per_type = 3
daily_budget = 2000
```

---

<div align="center">
<sub>telegram gift bot · telegram auto buy gifts · telegram gift automation · fastest telegram gift tool · telegift autobuy · buy telegram gifts automatically · telegram gifts sniper 2025</sub>
</div>
