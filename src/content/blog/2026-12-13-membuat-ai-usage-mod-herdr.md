---
title: "Membuat AI Usage Mod di Herdr: Satu Status Bar untuk Semua Provider"
description: "Tiap provider AI punya dashboard sendiri. Saya bikin mod Herdr yang nampilin usage, spending, dan reset mingguan di satu status bar — dari Antigravity hingga OpenAI."
date: 2026-12-13
tags: ["AI", "Herdr", "Developer Tools", "Cost Tracking", "Multi-Provider"]
image: "/images/herdr-ai-usage-popup-hero.jpg"
lang: "id"
draft: false
---

13 Desember 2026. Saya duduk di depan Herdr, terminal workspace manager yang menjalankan Claude Code, Codex, dan OpenCode bersamaan. Di kanan layar, popup AI usage nampilin lima provider: Antigravity, OpenCode Go, OpenRouter, DeepSeek, OpenAI. Persentase usage, sisa credit, countdown reset mingguan — semuanya di satu tempat.

Ini bukan sekadar convenience. Ini **papan skor yang jujur** untuk siapa saja yang hidup di era multi-model.

---

## Masalah: Dashboard Berantakan

Mau cek quota Gemini? Buka Google AI Studio. OpenRouter? Dashboard web-nya. OpenAI? Platform OpenAI. DeepSeek? Console mereka sendiri. Tiap provider punya UI, metrik, dan siklus billing yang beda.

Saya pakai Herdr sehari-hari. Herdr itu `tmux` yang di-supercharge untuk agent coding: jalanin banyak agent bersamaan, organize ke spaces dan tabs, terminal tetap hidup meski window ditutup. Tapi Herdr buta soal biaya. Saya harus context-switch ke browser cuma mau tau "sisa quota berapa?"

---

## Solusi: Mod Herdr `ai-usage`

Mod Herdr cuma folder di `~/.config/herdr-app/mods/ai-usage/` dengan dua file:

```
ai-usage/
├── main.js      # UI: status bar + detail popup (GpUI)
└── usage.py     # Backend: fetch API tiap provider
```

Flow-nya simpel: status bar spawn `python3 usage.py <provider>` → fetch API → return JSON → render di UI. Polling tiap 60 detik. Cache lokal untuk weekly reset guard.

Hasilnya di tab bar Herdr:

```
[🤖 2%] [⚡ 10%] [🔀 0%] [🐋 0%] [🔵 0%]
```

Hover atau klik → buka popup detail per provider.

---

## Lima Provider, Lima Cara Berbeda

### Antigravity & OpenCode Go (Subscription)

Paling gampang. API return quota usage langsung. Tidak ada konsep credit balance. Persentase 7-hari, reset otomatis.

### DeepSeek & OpenRouter (Pay-as-you-go)

Keduanya expose credit balance. DeepSeek pakai `/user/balance`. OpenRouter butuh dua call: `/api/v1/key` (usage) + `/api/v1/credits` (balance). Credit = `total_credits - total_usage`.

Weekly budget ditrack lokal: capture balance tiap Senin 00:00 UTC. Kalau Herdr offline pas reset, fallback ke minggu sebelumnya.

### OpenAI — Yang Paling Ribet

| Endpoint | Return | API Key? |
|----------|--------|----------|
| `/v1/organization/costs` | Spend only | Admin key |
| `/v1/dashboard/billing/credit_grants` | Balance | **Browser session only** |

**OpenAI sengaja blok API key dari baca balance.** Admin key pun cuma bisa baca spend.

Solusi hybrid:
- Auto-track spend via `/v1/organization/costs` (Admin key)
- Manual config `OPENAI_STARTING_BALANCE` di `.env-apiusage`
- `remaining = starting_balance - total_spend`
- User update manual pas top-up

Ini pragmatis. Top-up jarang, update sekali cukup.

---

## Konfigurasi Satu File

```bash
# Antigravity & OpenCode Go — auto detect

OPENROUTER_API_KEY=sk-or-v1-...
DEEPSEEK_API_KEY=sk-...
OPENAI_API_KEY=sk-admin-...      # Admin key wajib
OPENAI_WEEKLY_BUDGET=1           # $1/minggu
OPENAI_STARTING_BALANCE=4.31     # Manual update pas top-up
OPENAI_ORG_ID=org-xxxxx          # Optional
DEEPSEEK_WEEKLY_BUDGET=1         # Optional, default $1
```

Simpan di `.env-apiusage`. Herdr load otomatis.

---

## Weekly Reset Guard: Logika yang Ngembangin Malam

Masalahnya sederhana: API tidak semuanya expose "weekly spend". DeepSeek dan OpenRouter cuma kasih balance *sekarang*. Kapan minggu dimulai? Senin 00:00 UTC.

Saya bikin cache lokal yang capture balance di moment reset:

```python
def get_week_start_balance(current_balance):
    now = time.time()
    this_monday = utc_midnight_monday(now)
    week_key = this_monday.strftime("%Y-%W")

    cache = load_cache()

    # Sudah punya start balance minggu ini?
    if week_key in cache:
        return cache[week_key], next_monday_ts

    # Sudah lewat reset? Capture sekarang jadi start balance
    if now >= this_monday_ts:
        cache[week_key] = {"week_start_balance": current_balance}
        save_cache(cache)
        return current_balance, next_monday_ts

    # Belum reset, pakai minggu lalu
    last_week = (this_monday - 7 days).strftime("%Y-%W")
    if last_week in cache:
        return cache[last_week], next_monday_ts

    return current_balance, next_monday_ts
```

Ini handle edge case: Herdr mati pas reset, atau baru pertama kali jalan. Local cache > API untuk weekly tracking.

---

## UI: Ikon SVG, Theme-Aware

Semua provider punya icon 24×24 viewBox, `currentColor` fill biar ikut theme Herdr:
- Antigravity: "A" stylized
- Go: Gopher
- OpenRouter: Router shape
- DeepSeek: Whale
- OpenAI: "O" dengan 5 dots

Popup detail nampilin progress bar visual + angka exact. Provider subscription (Antigravity, Go) → tidak nampilin credit balance. OpenAI → nampilin kalau `STARTING_BALANCE` di-set.

---

## Pelajaran dari 2 Jam Build dengan Pi

Saya pakai **Pi** (coding agent harness) untuk implementasi. Pi read/write files, run bash, fetch docs. Bukan "AI write code for me" — lebih seperti **pair programming dengan senior engineer yang punya akses full ke codebase**.

Lima pelajaran:

**1. API design bervariasi wild.** Beberapa return balance, beberapa spend-only, beberapa butuh admin key, beberapa butuh browser session. Harus adapt per provider.

**2. Local cache > API untuk weekly tracking.** API tidak semuanya expose weekly spend. Capture balance at week-start lebih reliable.

**3. Manual config OK untuk edge case.** OpenAI starting balance manual config is pragmatic. User top-up jarang, update sekali cukup.

**4. Pi accelerate tapi butuh arahan.** Pi cepat generate code, tapi saya harus specify constraint, review logic, handle edge cases. Best sebagai pair programmer, bukan replacement.

**5. Herdr mod system powerful.** Cuma JS + Python, hot-reload via `herdr-app do app.restart`, akses full ke theme tokens & layout system.

---

## Hasil Akhir

Sekarang di tab bar Herdr:
- ✅ Liat usage semua provider sekaligus
- ✅ Tau kapan reset mingguan
- ✅ Liat credit balance (kalau tersedia)
- ✅ Zero context-switch ke browser dashboard

---

## Next Steps (Kalau Mau Extend)

- Anthropic/Claude usage API
- Groq, Together.ai, Fireworks
- Cost projection: "At current rate, you'll hit budget in 3 days"
- Export CSV untuk accounting
- Notifikasi pas > 80% budget

---

## Penutup

Dulu saya buka lima tab browser cuma mau cek "sisa quota berapa?" Sekarang satu status bar di terminal jawab semuanya.

**Ini bukan soal hemat klik. Ini soal papan skor yang jujur** — supaya keputusan pakai model A vs model B didasari data, bukan tebakan.

Mod `ai-usage` ~300 lines Python + ~200 lines JS. Sebagian besar waktu di research API tiap provider dan handle edge cases (OpenAI balance, weekly reset guard). Code-nya simpel. Yang sulit: memaksa API yang tidak mau berbicara agar setidaknya berkata jujur.

---

*Sumber: Implementasi pribadi dengan bantuan Pi agent. Herdr: terminal workspace manager untuk coding agents.*