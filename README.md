# 🎮 Memory Galaxy — Game Memory Card

Game memory card berbasis web dengan tema galaksi luar angkasa.
Dibuat menggunakan HTML, CSS, dan JavaScript murni (Vanilla JS) — tanpa framework atau library eksternal.

---

## 📁 Struktur Folder

```
memory-galaxy/
├── index.html     → Struktur halaman (HTML)
├── style.css      → Tampilan & animasi (CSS)
├── script.js      → Logika game (JavaScript)
└── README.md      → Dokumentasi proyek ini
```

---

## 🌟 Fitur Game

- **8 Level progresif** — jumlah kartu dan waktu bertambah setiap level
- **24 jenis kartu** berisi gambar emoji hewan & benda
- **Sistem skor** — poin bertambah tiap pasang cocok + bonus waktu tersisa
- **Highscore** — disimpan otomatis di browser (localStorage)
- **Timer countdown** — waktu habis = Game Over
- **Efek suara lengkap** — flip, benar, salah, level up, game over, champion
- **Musik latar** — chiptune loop otomatis (Web Audio API)
- **Menu ⋯** — mute efek, pause musik, restart, menu utama

---

## 🛠️ Teknologi

| File        | Teknologi        | Fungsi                            |
|-------------|------------------|-----------------------------------|
| index.html  | HTML5            | Struktur elemen & layout halaman  |
| style.css   | CSS3             | Styling, animasi, flip kartu 3D   |
| script.js   | JavaScript (ES6) | Logika game, audio, state manager |

---

## 🎨 Teknik CSS yang Digunakan

- **CSS Custom Properties** (variabel warna tema)
- **CSS 3D Transform** — efek flip kartu (`rotateY`, `perspective`, `backface-visibility`)
- **CSS Animation & Keyframes** — animasi bintang, kartu, tombol
- **CSS Grid** — susunan papan kartu responsif (4/5/6 kolom)
- **Backdrop Filter** — efek blur pada panel

---

## 🔊 Teknik Audio (Web Audio API)

Semua suara dibuat secara programatik menggunakan **Web Audio API**
(tanpa file audio eksternal):

- `OscillatorNode` — generator gelombang suara (sine, triangle, sawtooth, square)
- `GainNode` — mengatur volume & fade out
- Loop BGM dibangun dari array nada melodi + bass

---

## 🧠 Logika Game (script.js)

```
doStartGame()      → Inisialisasi game & mulai level 1
buildLevel()       → Buat deck kartu, atur grid, mulai timer
onCard(card)       → Handle klik kartu, cek pasangan cocok/tidak
doLevelComplete()  → Hitung bonus, tampilkan modal level selesai
doGameOver()       → Tampilkan modal game over
doWin()            → Tampilkan modal champion (semua level selesai)
restartGame()      → Reset ke level 1
backToMenu()       → Kembali ke layar start
```

---

## ▶️ Cara Menjalankan

1. Pastikan ketiga file (`index.html`, `style.css`, `script.js`) ada dalam **satu folder**
2. Buka file `index.html` di browser (Chrome / Firefox / Edge)
3. Klik tombol **MULAI GAME** dan mainkan!

> ⚠️ Suara memerlukan interaksi pengguna terlebih dahulu (klik tombol)
> karena kebijakan autoplay browser modern.

---

## 📊 Konfigurasi Level

| Level | Pasangan Kartu | Waktu  |
|-------|---------------|--------|
| 1     | 4 pasang (8 kartu)   | 60 detik |
| 2     | 6 pasang (12 kartu)  | 75 detik |
| 3     | 8 pasang (16 kartu)  | 90 detik |
| 4     | 10 pasang (20 kartu) | 100 detik |
| 5     | 12 pasang (24 kartu) | 110 detik |
| 6     | 15 pasang (30 kartu) | 120 detik |
| 7     | 18 pasang (36 kartu) | 140 detik |
| 8     | 20 pasang (40 kartu) | 150 detik |

---

*Dibuat dengan HTML · CSS · JavaScript*
