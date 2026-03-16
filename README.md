# 🔬 StickerDev Bot

> **The ultimate Telegram bot for sticker & emoji technical analysis.**  
> Built for developers who need raw data fast — codepoints, Bot API JSON, ZWJ breakdown, encoding, skin tone variants and more.

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10%2B-blue?style=flat-square&logo=python" />
  <img src="https://img.shields.io/badge/python--telegram--bot-20.*-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" />
  <img src="https://img.shields.io/badge/Telegram-%40stickersdevsbot-26A5E4?style=flat-square&logo=telegram" />
</p>

---

## 🚀 Try it live

**[@stickersdevsbot](https://t.me/stickersdevsbot)**

---

## 📋 What it does

Send any **sticker** and get a full 12-section technical report:

| Section | Data |
|---------|------|
| 🆔 Identifiers | `file_id`, `file_unique_id`, raw bytes, type byte |
| 📋 Type & Format | Regular / Mask / Custom Emoji · WEBP / TGS / WEBM |
| 📐 Geometry | Width, height, aspect ratio, area, diagonal, compression ratio |
| 💾 File | Size in bytes, bit-per-pixel, compression ratio vs raw RGBA |
| 😀 Emoji | Shortcode, codepoints, UTF-16 length *(correct for `MessageEntity`)*, ZWJ, skin tone |
| 📦 Sticker Set | `set_name`, add link, API call snippet |
| ✨ Custom Emoji | `custom_emoji_id`, `get_custom_emoji_stickers` snippet |
| 🖼 Thumbnail | `file_id`, dimensions, file size |
| 🎭 Mask Position | Point, x/y shift, scale *(mask stickers only)* |
| ⭐ Premium Animation | `file_id`, file size |
| 💻 Python Snippets | Ready-to-use `python-telegram-bot` code |
| 📄 JSON Response | Full Bot API JSON formatted exactly as the API returns it |

Send any **emoji** or text containing emoji and get:

- Unicode name, category, block
- Codepoints (`U+XXXX` format)
- UTF-8 / UTF-16 / UTF-32 encoding (hex + bytes)
- UTF-16 length → correct value for `MessageEntity` `offset` / `length`
- ZWJ sequence breakdown (component by component)
- Skin tone variants with Fitzpatrick codes
- All representations: HTML decimal/hex, CSS, JavaScript, Python, Base64, URL encoded

---

## 💬 Commands

```
/emoji   <emoji>      → Full Unicode breakdown of any emoji
/packinfo <PackName>  → Complete sticker set analysis
/compare  <e1> <e2>   → Side-by-side emoji comparison
/skinvariants <emoji> → All 6 Fitzpatrick skin tone variants with codepoints
/zwjinfo  <emoji>     → ZWJ sequence structure and components
/encode   <emoji>     → Every encoding format (UTF-8/16/32, Base64, URL, HTML, CSS, JS)
/emojilist            → Emoji category catalog
/plans                → PRO & ULTRA plans (Telegram Stars)
```

Or just **send a sticker directly** — no command needed.

---

## 📦 How to find a sticker pack name

1. Open the sticker pack on Telegram
2. Tap the pack title → **Share**
3. You'll get a link like `https://t.me/addstickers/HotCherry`
4. Copy only the last part: `/packinfo HotCherry`

---

## 🔧 Self-hosting

### Requirements

```bash
pip install "python-telegram-bot[job-queue]==20.*" emoji
```

### Setup

1. Create a bot via [@BotFather](https://t.me/BotFather) and get your token
2. Add the bot as **admin** to your gate channel (for subscription check)
3. Enable **Telegram Stars payments** via @BotFather → `/mybots` → Payments
4. Get your Telegram user ID from [@userinfobot](https://t.me/userinfobot)
5. Edit the config section in `stickerbot_v3.py`:

```python
BOT_TOKEN  = "YOUR_BOT_TOKEN"
CHANNEL_ID = "@yourchannel"     # gate channel
ADMIN_IDS  = {123456789}        # your Telegram user ID
```

### Run

```bash
python stickerbot_v3.py
```

### Production (VPS)

```bash
# Run in background
nohup python stickerbot_v3.py > bot.log 2>&1 &

# Or as a systemd service (recommended)
# create /etc/systemd/system/stickerdev.service
```

Example systemd service:

```ini
[Unit]
Description=StickerDev Bot
After=network.target

[Service]
WorkingDirectory=/home/youruser/stickerdev
ExecStart=/usr/bin/python3 stickerbot_v3.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

---

## ⭐ Plans (Telegram Stars)

| Plan | Price | Features |
|------|-------|----------|
| 🆓 FREE | Free forever | 5 analyses/day · basic sections |
| 🚀 PRO | 25 ⭐ / month | Unlimited · full JSON · bilingual ITA/ENG |
| 💎 ULTRA | 75 ⭐ / month | Everything PRO + skin variants · ZWJ · encoding |
| ♾️ LIFETIME | 250 ⭐ one-time | ULTRA forever · all future updates |

---

## 🌍 Bilingual

The bot supports **Italian 🇮🇹** and **English 🇬🇧**.  
Switch language anytime with the toggle button in the menu.

---

## 🏗 Architecture

- **Zero disk persistence** — all user state lives in RAM with TTL auto-cleanup
- **Fully async** — `concurrent_updates=True`, handles many users in parallel
- **Stateless payments** — Telegram Stars verified natively, no external payment gateway
- **Admin dashboard** — `/admin` command shows live stats (users, analyses, conversion rate, uptime)

---

## 📁 Project structure

```
stickerbot_v3.py   ← single-file bot, no external dependencies beyond PTB + emoji
```

---

## 🤝 Contributing

PRs welcome. If you find a missing Bot API field, an encoding edge case, or a ZWJ sequence that breaks the parser — open an issue.

---

## 📄 License

MIT — free to use, modify and self-host.

---

<p align="center">
  Made with 💛 by <a href="https://t.me/florvexofficial">@florvexofficial</a>
  &nbsp;·&nbsp;
  <a href="https://t.me/florvexchannel">Channel</a>
  &nbsp;·&nbsp;
  <a href="https://t.me/stickersdevsbot">Try the bot</a>
</p>

