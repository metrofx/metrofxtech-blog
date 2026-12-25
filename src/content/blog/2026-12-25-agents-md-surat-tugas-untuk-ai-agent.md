---
title: "AGENTS.md: Surat Tugas untuk AI Agent"
description: "Folder proyek menentukan tempat AI agent bekerja. AGENTS.md menjelaskan cara dan batas kerjanya. Keduanya mengubah prompt yang lepas menjadi delegasi yang dapat diulang."
date: 2026-12-25
tags: ["AI Agent", "AGENTS.md", "Workflow", "Produktivitas", "Manajemen Proyek"]
image: "/images/agents-md-surat-tugas-hero.jpg"
lang: "id"
draft: false
---

AI agent bisa tampak sangat cakap pada menit pertama, lalu melakukan kesalahan dengan penuh keyakinan. Ia mengubah bagian yang tidak seharusnya disentuh, mencampur bahan dari pekerjaan lain, atau berhenti setelah menghasilkan keluaran yang belum diperiksa. Penampilannya meyakinkan. Hasilnya belum tentu dapat dipakai.

Salah satu penyebabnya sederhana: pelaksana datang tanpa ruang kerja dan tanpa surat tugas.

Keduanya dapat disediakan bahkan sebelum prompt pertama ditulis.

## Meja kerja sebelum prompt pertama

Folder proyek adalah ruang lingkup tugas dalam bentuk paling sederhana. Ia menjawab pertanyaan pertama: pekerjaan ini berada di mana?

Kebiasaan membuat folder sebelum bekerja dengan agent tampak administratif. Padahal, keputusan ini menentukan kualitas lingkungan kerjanya. Sebuah folder bernama `riset-pasar-q1`, misalnya, memberi tempat yang jelas bagi bahan bacaan, catatan, dan draf laporan. Agent bekerja di antara berkas yang memang berkaitan dengan satu tujuan.

Bandingkan jika pekerjaan dimulai dari folder unduhan. Foto pribadi, arsip lama, dokumen klien, dan installer aplikasi berada dalam satu ruang. Agent mungkin tetap menemukan berkas yang diminta. Namun, manusia kehilangan batas yang jelas tentang bahan mana yang termasuk pekerjaan dan mana yang kebetulan berada di dekatnya.

Karena itu, **satu proyek sebaiknya memiliki satu rumah.**

Beri nama folder sesuai hasil yang ingin dicapai. Buka agent dari folder tersebut. Simpan bahan dan seluruh keluaran di dalamnya. Jika pekerjaan berkembang menjadi proyek baru, pisahkan sejak awal.

Folder khusus tidak otomatis mencegah agent membaca atau mengubah lokasi lain. Ia tetap membutuhkan batas yang lebih keras. Namun, folder memberi titik awal yang jelas, mempersempit konteks, dan memudahkan manusia memeriksa apa yang terjadi.

Setelah tempat kerjanya jelas, pertanyaan berikutnya adalah bagaimana pekerjaan itu harus dijalankan.

## Perintah harian dan surat tugas tetap

**Prompt adalah perintah untuk pekerjaan hari ini. `AGENTS.md` adalah surat tugas tetap selama agent bekerja dalam sebuah proyek.**

Prompt dapat berbunyi, "Ringkas bahan riset ini menjadi laporan tiga halaman." Perintah tersebut menjelaskan pekerjaan saat ini, tetapi tidak selalu menjelaskan konvensi proyek, cara memverifikasi hasil, atau bagian yang tidak boleh diubah.

`AGENTS.md` mengisi kekosongan itu. Berkas ini umumnya diletakkan di akar proyek dan dibaca oleh agent yang mendukungnya. Isinya bukan daftar kemajuan harian, melainkan konteks dan aturan kerja yang perlu diketahui berulang kali.

Dengan pemisahan ini, percakapan tidak harus dimulai dari nol pada setiap sesi. Agent tidak hanya menerima perintah, tetapi juga memahami lingkungan tempat perintah tersebut dijalankan.

## Surat tugas yang mengurangi ruang menebak

Surat tugas yang lemah terdengar masuk akal, tetapi sulit dijalankan: "Jaga kualitas proyek dan jangan merusak apa pun."

Kalimat itu tidak menjelaskan kualitas menurut standar siapa, bagian mana yang boleh disentuh, atau bagaimana kerusakan diperiksa.

Surat tugas yang lebih baik menjawab enam hal. Proyek ini apa dan mengapa ia ada. Bagian mana yang termasuk ruang lingkup. Konvensi apa yang harus diikuti. Tindakan apa yang memerlukan izin. Bagaimana hasil diverifikasi. Kapan agent harus berhenti dan bertanya.

Untuk sebuah blog, surat tugas dapat menjelaskan lokasi artikel, format metadata, pengelolaan gambar, dan kewajiban menjalankan build sebelum publikasi. Untuk pekerjaan riset, isinya dapat mengatur asal bahan, cara mencatat sumber, serta larangan mengubah dokumen asli.

Bentuknya berbeda, tetapi tujuannya sama: **mengurangi ruang interpretasi.**

Dokumen semacam ini tidak harus panjang. Aturan yang terlalu umum membuat agent menebak. Aturan yang terlalu banyak dan saling tumpang tindih dapat membuat pengarahan sulit dipelihara. Yang dibutuhkan adalah instruksi yang benar-benar mengubah cara kerja.

## Satu proyek, banyak proyek

Untuk satu proyek, kombinasi folder khusus dan `AGENTS.md` sudah memberi fondasi yang kuat. Folder menjelaskan wilayah kerja. Surat tugas menjelaskan perilaku di dalamnya.

Pada banyak proyek, persoalannya berkembang menjadi konsistensi. Setiap proyek mungkin membutuhkan lokasi berkas dan prosedur build yang berbeda, tetapi semuanya tetap memerlukan prinsip yang sama: verifikasi hasil, lindungi data sensitif, dan jangan melakukan tindakan berisiko tanpa izin.

Standar bersama dapat disediakan melalui templat, lalu disesuaikan dengan kebutuhan masing-masing proyek. Bagian lokal tetap penting karena tidak semua aturan layak disamaratakan.

Satu `AGENTS.md` tidak otomatis menjadi surat tugas untuk banyak proyek. Jika proyek-proyek berada dalam repositori terpisah, agent harus menerima atau menemukan aturan bersama tersebut. Jika berada dalam satu repositori besar, dukungan terhadap instruksi di direktori induk atau subfolder bergantung pada perkakas yang digunakan.

Prinsipnya tetap sederhana: **standar bersama untuk hal yang berulang, lampiran lokal untuk hal yang khusus.**

## Folder adalah konteks, bukan kurungan

Ada batas penting yang tidak boleh dikaburkan. Folder proyek membantu menjelaskan ruang lingkup, tetapi tidak menegakkannya.

Selama agent memiliki izin untuk menjangkau lokasi lain, wilayah di luar folder tetap dapat tersentuh. Begitu pula instruksi "jangan deploy" tidak sama dengan mencabut akses deploy. Instruksi "jangan baca rahasia" tidak sama dengan menyembunyikan rahasia dari agent.

`AGENTS.md` mengarahkan perilaku. Ia bukan sistem perizinan.

Untuk tindakan yang berdampak besar, gunakan pembatasan akses, lingkungan terisolasi, dan persetujuan manusia. Surat tugas melengkapi pengaman tersebut, bukan menggantikannya. Larangan tertulis dapat disalahpahami. Kewenangan yang tidak diberikan jauh lebih sulit disalahgunakan.

## Mandat yang bisa diwariskan

Ketika AI agent semakin banyak digunakan, kualitas pekerjaan tidak hanya ditentukan oleh kemampuan model. Ia juga ditentukan oleh cara organisasi menyerahkan mandat.

Pola ini sebenarnya sudah dikenal dalam manajemen manusia. Pelaksana baru yang cakap tetap membutuhkan ruang kerja, batas kewenangan, dan kriteria hasil. Tanpa ketiganya, ia akan mengisi kekosongan dengan asumsi.

AI agent melakukan hal serupa, hanya dengan kecepatan dan skala yang berbeda.

Folder proyek dan `AGENTS.md` tidak membuat agent lebih pintar. Yang satu memberi tempat berpijak, yang lain memberi arah. Keduanya membuat pekerjaan lebih sulit disalahpahami dan lebih mudah diperiksa.

Pekerjaan yang baik dengan agent dimulai sebelum prompt pertama ditulis: sediakan tempatnya, lalu tuliskan surat tugasnya.
