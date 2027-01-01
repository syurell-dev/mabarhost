<p align="center">
  <img src="logo-banner.svg" alt="MabarHost" width="800" />
</p>

**MabarHost** adalah peluncur game HTML multiplayer berbasis browser yang berjalan sepenuhnya dalam satu file (`index.html`). Layar besar (TV atau laptop) berperan sebagai **Host**, sementara ponsel setiap pemain berperan sebagai **Controller** yang terhubung langsung melalui kode room 4 karakter atau QR code—tanpa perlu server backend khusus.

---

## Fitur Utama

### Mode Host (TV / Laptop)
- **Room Instan & QR Code**: Membuat kode room 4 karakter acak (`A–Z`, `2–9` tanpa karakter mirip seperti `0`/`O`/`1`/`I`), QR code, serta tautan gabung otomatis.
- **Koneksi P2P WebRTC (PeerJS)**: Menghubungkan Host dan HP secara langsung dengan kanal ganda—kanal *reliable* untuk tombol, pelepasan input, dan pesan sistem, serta kanal cepat (*unordered*, `maxRetransmits: 0`) untuk input kontinu seperti joystick atau trackpad.
- **Unggah & Tempel Kode Game**: Mendukung unggah file `.html`/`.htm` (maks. 2 MB) dengan *drag-and-drop* atau tempel kode HTML langsung.
- **3 Game Bawaan Siap Main & Unduh**:
  - **Cerdas Cermat** (`buzzer`): Penekan bel tercepat mendapat poin; ronde baru otomatis setelah 3 detik.
  - **Balap Tekan** (`buttons`): Pemain pertama yang mencapai 50 tekanan menang; skor otomatis di-reset setelah 5 detik.
  - **Buru Koin** (`joystick`): Gerakkan karakter dengan joystick untuk mengumpulkan koin.
- **Pemuatan Otomatis dari GitHub Pages**: Saat di-host di domain `*.github.io`, MabarHost otomatis memindai file `.html`/`.htm` lain di root repositori (selain `index.html`) melalui GitHub API dan menyimpannya ke cache lokal sebagai cadangan saat *rate-limit* atau koneksi bermasalah.
- **Penyimpanan Game Kustom**: Game yang diunggah atau ditempel dari layar Host disimpan otomatis di `localStorage` (maks. 8 game terbaru) serta dapat diunduh ulang atau dihapus.
- **Pencarian, Game Acak & Utilitas Panggung**: Dilengkapi kotak pencarian game, tombol *Pilih game acak*, layar penuh, *Wake Lock* (mencegah layar mati saat diklik), papan skor (pintasan keyboard `P`), tombol *Bagikan*, *Reset game*, *Ganti game*, log pesan JSON terlipat (hingga 30 entri terakhir), dan suara notifikasi saat pemain bergabung atau mengirim game.
- **Persetujuan Game dari HP**: Permintaan game `.html` yang dikirim pemain akan muncul di antrean layar Host (*Terima* / *Tolak*) dan hanya dijalankan di memori sementara (tidak disimpan ke perangkat Host).
- **Mode Uji 1 Layar**: Menyediakan 2 controller virtual (`Sim P1` dan `Sim P2`) untuk menguji game dan semua mode input langsung di satu layar tanpa perlu HP tambahan.

### Mode Controller (HP)
- **Mobile-First & Reconnect Otomatis**: Gabung lewat kode room dan nama pemain (maks. 16 karakter), lengkap dengan indikator jeda/ping (`ms`) setiap 1,5 detik dan upaya sambung ulang otomatis saat terputus.
- **15 Mode Input Dinamis**: Tampilan controller HP otomatis menyesuaikan konfigurasi yang dikirim game.
- **Menu HP Tambahan**:
  - **Kirim game (`.html`)** ke Host untuk meminta persetujuan (maks. 2 MB).
  - **Pilih game** langsung dari daftar (khusus pemain pertama yang bergabung).
  - **Reaksi emoji** (`👍`, `😂`, `🔥`, `👏`) yang tampil melayang di layar Host.
  - **Layar penuh** untuk kenyamanan bermain.

### Kalibrasi Sensor & Kamera Lokal
Halaman khusus untuk menguji dan menyimpan preferensi ke `localStorage`:
- **Giroskop dan setir**: offset netral, zona mati (*deadzone*), rentang sudut, *smoothing*, dan balik sumbu X/Y.
- **Gerak dan guncang**: ambang batas guncang, jeda (*cooldown*), dan uji getaran (*haptic*).
- **Kamera lokal**: pilihan kamera depan/belakang, cermin horizontal, serta uji deteksi gerak, warna target, dan zona virtual (diproses sepenuhnya di browser tanpa mengirim video).
- **Sentuh dan joystick**: *deadzone* joystick virtual, sensitivitas trackpad, dan laju kirim data (`sendHz`: 15, 20, 30, atau 60 Hz; bawaan 60 Hz).

### Alat Pembuat Game & Dokumentasi Built-in
- Modal **Dokumentasi protokol** langsung di dalam aplikasi (Ringkasan alur, Daftar input & JSON, Template `template-game.html`, dan Checklist validasi).
- Tombol **Salin petunjuk untuk AI** berisi *master prompt* lengkap untuk membantu merancang dan membangun game HTML baru yang patuh pada protokol MabarHost.

---

## Cara Menggunakan

### 1. Deploy atau Jalankan Secara Lokal
Karena fitur kamera (`getUserMedia`) dan sensor gerak/giroskop di ponsel mewajibkan konteks aman (**HTTPS** atau **`localhost`**), gunakan salah satu cara berikut:

- **GitHub Pages (Disarankan)**
  1. Unggah `index.html` ke root repositori GitHub.
  2. Aktifkan **Settings → Pages** pada branch utama (`/` root).
  3. Buka URL GitHub Pages yang dihasilkan. File game `.html` tambahan yang diletakkan di root repositori akan otomatis muncul di daftar game Host.

- **Server Lokal (Contoh)**
  ```bash
  # Menggunakan Python 3
  python3 -m http.server 8000

  # Atau menggunakan Node.js (npx)
  npx serve .
  ```
  Lalu buka `http://localhost:8000` di browser.

### 2. Memulai Room & Bermain
1. Buka MabarHost di TV/laptop, lalu pilih **Layar game (TV / laptop)**.
2. Minta pemain memindai **QR code**, membuka tautan gabung, atau masuk ke menu **Controller (HP)** dan mengetik kode room 4 karakter.
3. Pilih game bawaan, game dari repositori, unggah file `.html`, atau tempel kode HTML game.
4. Untuk mencoba sendiri tanpa HP kedua, klik **Mode uji 1 layar**.

### Parameter URL
- `?room=KODE&mode=controller` (atau `?room=KODE`) — langsung membuka halaman Controller dengan kode room terisi.
- `?mode=calibration` — langsung membuka halaman Kalibrasi sensor dan kamera.

---

## Protokol Game (`postMessage`)

Setiap game berjalan di dalam `<iframe sandbox="allow-scripts">` (tanpa `allow-same-origin`). Komunikasi antara game dan Host dilakukan murni melalui `window.postMessage`.

### Game (iframe) → Host
```js
// 1. Konfigurasi controller (kirim saat dimuat & saat menerima 'join')
window.parent.postMessage({
  type: "config",
  title: "Nama Game", // dipotong maks. 40 karakter
  layout: { mode: "buzzer", label: "Tekan", message: "Siap bermain!" }
}, "*");

// 2. Pesan status ke HP pemain
window.parent.postMessage({ type: "status", target: "all", text: "Ronde dimulai!" }, "*");

// 3. Perbarui skor TOTAL pemain (wajib gunakan playerId spesifik, bukan "all")
window.parent.postMessage({ type: "score", target: playerId, value: 10 }, "*");

// 4. Getaran haptic di HP (jika diaktifkan pengguna)
window.parent.postMessage({ type: "vibrate", target: playerId, pattern: [40] }, "*");
```

### Host → Game (iframe)
```js
window.addEventListener("message", (event) => {
  const m = event.data;
  if (!m || typeof m !== "object") return;

  // m.type === "players" -> { players: [{ id, name, score }] }
  // m.type === "join"    -> { player: { id, name } }
  // m.type === "leave"   -> { playerId }
  // m.type === "input"   -> { playerId, control, data }
});
```

### Daftar 15 Mode Controller

| Mode | Format `layout` | Format input (`control` & `data`) |
| :--- | :--- | :--- |
| `waiting` | `{ mode: "waiting", message? }` | Tanpa input |
| `buzzer` | `{ mode: "buzzer", label?, tone?, message? }` | `control: "buzzer"` — `{ action: "press" \| "release", ts }` |
| `dpad` | `{ mode: "dpad", actions?, message? }` (maks. 2 tombol; default 1 tombol `A` jika kosong) | Arah: `control: "dpad"` — `{ dir: "up" \| "down" \| "left" \| "right", action }`; Aksi: `control: id` — `{ action }` |
| `buttons` | `{ mode: "buttons", buttons: [{ id, label, tone? }], message? }` | `control: id` — `{ action: "press" \| "release" }` |
| `joystick` | `{ mode: "joystick", actions?, message? }` (maks. 2 tombol aksi) | Stik: `control: "joystick"` — `{ x, y, mag, angle }` (`-1..1`, `y` positif = bawah); Aksi: `control: id` — `{ action }` |
| `trackpad` | `{ mode: "trackpad", message? }` | `control: "trackpad"` — `{ x, y, dx, dy }`, `{ tap: true }`, atau `{ swipe: "left" \| "right" \| "up" \| "down" }` |
| `slider` | `{ mode: "slider", label?, min?, max?, step?, value?, message? }` | `control: "slider"` — `{ value }` |
| `text` | `{ mode: "text", placeholder?, message? }` | `control: "text"` — `{ value }` |
| `gyro` | `{ mode: "gyro", maxTilt?, message? }` (bawaan `35`) | `control: "gyro"` — `{ alpha, beta, gamma, tiltX, tiltY }` (tersedia pad geser cadangan) |
| `motion` | `{ mode: "motion", shakeThreshold?, message? }` (bawaan `15`) | `control: "motion"` — `{ ax, ay, az, mag, shake }` (tersedia tombol cadangan *Guncang HP*) |
| `steering` | `{ mode: "steering", message? }` | `control: "steering"` — `{ steering: -1..1 }`, `{ throttle: 0 \| 1 }`, atau `{ brake: 0 \| 1 }` |
| `camera_motion` | `{ mode: "camera_motion", message? }` | `control: "camera_motion"` — `{ energy, cx, cy }` |
| `camera_color` | `{ mode: "camera_color", message? }` | `control: "camera_color"` — `{ x, y, size, found }` *(lihat catatan di bawah)* |
| `camera_zones` | `{ mode: "camera_zones", zones?, message? }` | `control: "camera_zones"` — `{ activeZones }` *(lihat catatan di bawah)* |
| `custom` | `{ mode: "custom", widgets: [...], message? }` | Gabungan beberapa widget *(lihat catatan di bawah)* |

---

## Catatan Penting untuk Pembuat Game

- **Hindari loop `config` ↔ `players`**: Setiap kali menerima `config`, Host otomatis membalas dengan pesan `players`. Kirim `config` saat game dimuat dan saat menerima `join`, **jangan** mengirim `config` sebagai balasan atas `players`.
- **Semua pemain memakai layout global yang sama**: Pesan `config` menimpa layout Host dan disiarkan ke seluruh HP.
- **Jangan blokir `event.origin === "null"`**: Ini perilaku normal di dalam iframe `sandbox="allow-scripts"` tanpa `allow-same-origin`.
- **Skor selalu nilai total**: Kirim `value` berupa skor total pemain terbaru dengan `target: playerId`. Saat mereset ronde, kirim `value: 0` ke tiap pemain aktif (tombol *Reset game* di Host hanya memuat ulang `srcdoc` iframe tanpa menghapus daftar/skor pemain).
- **Kalibrasi vs Controller aktif**: Pada mode bermain aktif, controller HP memakai pengaturan `hapticEnabled` dan `sendHz` (dibatasi `10–60 Hz`). Pengaturan *deadzone*, offset, dan sensitivitas dari halaman Kalibrasi tidak diterapkan otomatis di controller aktif—game sebaiknya menerapkan *deadzone* dan *smoothing* sendiri.
- **Teks `"Menunggu host"`**: Bar status di layar HP otomatis disembunyikan apabila teksnya mengandung frasa persis `"Menunggu host"`.
- **Keterbatasan mode kamera & `custom`**:
  - Di controller bermain aktif, deteksi kamera langsung (`getUserMedia`) saat ini hanya memproses `camera_motion`; mode `camera_color` dan `camera_zones` baru bekerja melalui kanvas simulasi sentuh.
  - Mode `custom` merender widget dalam mode simulasi, sehingga tidak disarankan memasukkan `gyro`, `motion`, atau `camera_*` ke dalamnya.
- **Batas file**: Ukuran maksimal file `.html` yang diunggah (baik dari Host maupun HP) adalah **2 MB**.

---

## Privasi, Penyimpanan & Keamanan

- **Video kamera diproses lokal**: Aliran video hanya diolah di `<canvas>` browser perangkat pemain; hanya nilai numerik (seperti koordinat dan energi gerak) yang dikirim ke Host.
- **Isolasi iframe**: Game kustom berjalan di dalam `sandbox="allow-scripts"` tanpa akses ke DOM atau `localStorage` halaman Host.
- **Kunci `localStorage` yang digunakan**:
  - `mabarhost_calibration_v1` — preferensi kalibrasi.
  - `mabarhost_game` — riwayat game kustom tersimpan (maks. 8 item).
  - `mabarhost_repo_cache_v2:<owner>/<repo>` — cache daftar game GitHub Pages (maks. ~1,5 MB).

---

## Dependensi Eksternal (CDN)

- [PeerJS `1.5.4`](https://peerjs.com/) (cdnjs, dengan fallback unpkg) — pensinyalan & transport WebRTC.
- [Tailwind CSS](https://tailwindcss.com/) — utilitas tata letak dan styling.
- [QRCode.js `1.0.0`](https://github.com/davidshimjs/qrcodejs) — pembuatan QR code sisi klien (fallback ke `api.qrserver.com` jika pustaka gagal dimuat).
- [Google Fonts](https://fonts.google.com/) — `IBM Plex Sans`, `IBM Plex Mono`, dan `Chakra Petch`.

---

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE).