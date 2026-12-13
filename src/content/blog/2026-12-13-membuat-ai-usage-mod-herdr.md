---
title: "Membuat AI Usage Mod di Herdr: Satu Status Bar untuk Semua Provider"
description: "Tiap provider AI punya dashboard sendiri. Saya membuat mod Herdr yang menampilkan usage, spending, dan reset mingguan di satu status bar — dari Antigravity hingga OpenAI."
date: 2026-12-13
tags: ["AI", "Herdr", "Developer Tools", "Cost Tracking", "Multi-Provider"]
image: "/images/herdr-ai-usage-hero-full.jpg"
lang: "id"
draft: false
---

Weekend ini saya duduk di depan [Herdr](https://herdr.dev), terminal workspace manager yang menjalankan Claude Code, Codex, dan OpenCode bersamaan. Di kiri layar, popup AI usage menampilkan lima provider: Antigravity, OpenCode Go, OpenRouter, DeepSeek, OpenAI. Persentase usage, sisa credit, countdown reset mingguan — semuanya di satu tempat.

Ini bukan sekadar convenience. Ini **papan skor yang jujur** untuk siapa saja yang hidup di era multi-model.

---

## Masalah: Dashboard Berantakan

Mau cek quota Gemini? Buka Google AI Studio. OpenRouter? Dashboard web-nya. OpenAI? Platform OpenAI. DeepSeek? Console mereka sendiri. Tiap provider punya UI, metrik, dan siklus billing yang beda.

Saya pakai Herdr sehari-hari. Herdr itu `tmux` yang di-supercharge untuk agent coding: menjalankan banyak agent bersamaan, terorganisir ke spaces dan tabs, terminal tetap hidup meski window ditutup. Tapi Herdr buta soal biaya. Saya harus context-switch ke browser hanya untuk mengetahui "sisa quota berapa?"

---

## Solusi: Mod Herdr `ai-usage`

Mod Herdr hanyalah folder di `~/.config/herdr-app/mods/ai-usage/` dengan dua file utama: `main.js` untuk UI (status bar dan detail popup berbasis GpUI) dan `usage.py` untuk backend (fetch data dari API tiap provider).

Flow-nya sederhana: status bar menjalankan `python3 usage.py <provider>` → fetch API → return JSON → render di UI. Polling tiap 60 detik. Cache lokal untuk weekly reset guard.

Hasilnya di tab bar Herdr:

```
[🤖 2%] [⚡ 10%] [🔀 0%] [🐋 0%] [🔵 0%]
```

Hover atau klik → buka popup detail per provider.

---

## Lima Provider, Lima Cara Berbeda

### Antigravity & OpenCode Go (Subscription)

Paling langsung. API mengembalikan quota usage langsung. Tidak ada konsep credit balance. Persentase 7-hari, reset otomatis.

### DeepSeek & OpenRouter (Pay-as-you-go)

Keduanya mengekspos credit balance. DeepSeek memakai endpoint `/user/balance`. OpenRouter butuh dua panggilan: `/api/v1/key` (usage) dan `/api/v1/credits` (balance). Credit dihitung sebagai `total_credits - total_usage`.

Weekly budget ditrack secara lokal: capture balance tiap Senin 00:00 UTC. Kalau Herdr offline saat reset, fallback ke minggu sebelumnya.

### OpenAI — Yang Paling Rumit

| Endpoint | Return | API Key? |
|----------|--------|----------|
| `/v1/organization/costs` | Spend only | Admin key |
| `/v1/dashboard/billing/credit_grants` | Balance | **Browser session only** |

**OpenAI sengaja memblokir API key dari membaca balance.** Admin key pun hanya bisa membaca spend.

Solusi hybrid:
- Auto-track spend via `/v1/organization/costs` (Admin key)
- Manual config `OPENAI_STARTING_BALANCE` di `.env-apiusage`
- `remaining = starting_balance - total_spend`
- User update manual saat top-up

Ini pragmatis. Top-up jarang, update sekali cukup.

---

## Weekly Reset Guard: Menangani Edge Case Reset Mingguan

Masalahnya sederhana: API tidak semuanya mengekspos "weekly spend". DeepSeek dan OpenRouter hanya memberikan balance *saat ini*. Kapan minggu dimulai? Senin 00:00 UTC.

Saya membuat cache lokal yang menangkap balance di moment reset. Logikanya: jika sudah lewat Senin 00:00 UTC, capture balance saat ini sebagai start balance minggu ini. Jika belum, gunakan start balance minggu lalu dari cache. Ini menangani kasus Herdr mati saat reset, atau baru pertama kali dijalankan. Local cache lebih andal dari API untuk weekly tracking.

---

## UI: Ikon SVG, Theme-Aware

Semua provider punya ikon 24×24 viewBox, `currentColor` fill agar mengikuti theme Herdr:
- Antigravity: "A" stylized
- Go: Gopher
- OpenRouter: Router shape
- DeepSeek: Whale
- OpenAI: "O" dengan 5 dots

Popup detail menampilkan progress bar visual dan angka exact. Provider subscription (Antigravity, Go) → tidak menampilkan credit balance. OpenAI → menampilkan jika `STARTING_BALANCE` di-set.

---

## Pelajaran dari 2 Jam Build dengan Pi

Saya menggunakan **[Pi](https://pi.dev)** (coding agent harness) untuk implementasi. Pi read/write files, run bash, fetch docs. Bukan "AI write code for me" — lebih seperti **pair programming dengan senior engineer yang punya akses penuh ke codebase**.

Lima pelajaran:

**1. Desain API tiap provider beda jauh.** Beberapa return balance, beberapa spend-only, beberapa butuh admin key, beberapa butuh browser session. Harus adaptasi per provider.

**2. Local cache > API untuk weekly tracking.** API tidak semuanya expose weekly spend. Capture balance at week-start lebih reliable.

**3. Manual config OK untuk edge case.** OpenAI starting balance manual config is pragmatic. User top-up jarang, update sekali cukup.

**4. Pi accelerate tapi butuh arahan.** Pi cepat generate code, tapi saya harus specify constraint, review logic, handle edge cases. Best sebagai pair programmer, bukan replacement.

**5. Herdr mod system powerful.** Hanya JS + Python, hot-reload via `herdr-app do app.restart`, akses penuh ke theme tokens & layout system.

---

## Hasil Akhir

Sekarang di tab bar Herdr:
- ✅ Melihat usage semua provider sekaligus
- ✅ Tahu kapan reset mingguan
- ✅ Melihat credit balance (kalau tersedia)
- ✅ Zero context-switch ke browser dashboard

---

## Next Steps (Kalau Mau Extend)

- Anthropic/Claude usage API
- Groq, Together.ai, Fireworks
- Cost projection: "At current rate, you'll hit budget in 3 days"
- Export CSV untuk accounting
- Notifikasi saat > 80% budget

---

## Penutup

Dulu saya buka lima tab browser hanya untuk cek "sisa quota berapa?" Sekarang satu status bar di terminal menjawab semuanya.

**Ini bukan soal hemat klik. Ini soal papan skor yang jujur** — supaya keputusan pakai model A vs model B didasari data, bukan tebakan.

Mod `ai-usage` ~300 lines Python + ~200 lines JS. Sebagian besar waktu di research API tiap provider dan handle edge cases (OpenAI balance, weekly reset guard). Code-nya simpel. Yang sulit: memaksa API yang tidak mau berbicara agar setidaknya berkata jujur.

---

*Sumber: Implementasi pribadi dengan bantuan Pi agent. Herdr: terminal workspace manager untuk coding agents.*