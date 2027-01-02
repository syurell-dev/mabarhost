<p align="center">
  <img src="logo-banner.svg" alt="MabarHost" width="800" />
</p>

**MabarHost** adalah peluncur game HTML multiplayer berbasis browser yang berjalan dalam satu file (`index.html`). Layar besar (TV atau laptop) berperan sebagai **Host**, sementara ponsel setiap pemain berperan sebagai **Controller** yang terhubung melalui kode room 4 karakter atau QR code, tanpa server backend khusus.

Repositori ini juga memuat **Game Tester**, penguji otomatis untuk game yang akan dimainkan di MabarHost.

---

## Isi Repositori

| Berkas | Fungsi |
| :--- | :--- |
| `index.html` | Situs MabarHost |
| `penguji/index.html` | Game Tester |

> Simpan penguji di dalam folder `penguji/`. Setiap file `.html` lain di root dianggap sebagai game oleh MabarHost.

---

## Fitur Utama

### Mode Host (TV / Laptop)
- **Room instan dan QR code:** kode room 4 karakter tanpa karakter yang mirip, serta tautan gabung otomatis.
- **Koneksi P2P WebRTC (PeerJS):** kanal *reliable* untuk tombol dan pesan sistem, serta kanal cepat untuk input kontinu.
- **Unggah dan tempel kode game:** file `.html`/`.htm` maksimal 2 MB, mendukung *drag-and-drop*.
- **3 game bawaan:**
  - **Cerdas Cermat** (`buzzer`): penekan bel tercepat mendapat poin.
  - **Balap Tekan** (`buttons`): pemain pertama yang mencapai 50 tekanan menang.
  - **Buru Koin** (`joystick`): kumpulkan koin dengan joystick.
- **Game dari GitHub Pages:** file `.html`/`.htm` lain di root repositori dimuat otomatis dan disimpan di cache.
- **Game kustom tersimpan:** maksimal 8 game di `localStorage`, dapat diunduh atau dihapus.
- **Utilitas:** pencarian, game acak, layar penuh, *Wake Lock*, papan skor (tombol `P`), bagikan, reset dan ganti game, log pesan JSON, serta suara notifikasi.
- **Persetujuan game dari HP:** kiriman pemain dapat diterima atau ditolak, dan tidak disimpan di perangkat Host.
- **Mode uji 1 layar:** dua controller virtual tanpa HP tambahan.

### Mode Controller (HP)
- Gabung dengan kode room dan nama (maksimal 16 karakter), dengan indikator jeda dan sambung ulang otomatis.
- 15 mode input yang menyesuaikan konfigurasi game.
- Menu tambahan: kirim game, pilih game (pemain pertama), reaksi emoji, dan layar penuh.

### Kalibrasi Sensor dan Kamera
- **Giroskop dan setir:** posisi netral, *deadzone*, rentang sudut, *smoothing*, dan balik sumbu.
- **Gerak dan guncang:** ambang guncang, *cooldown*, dan uji getaran.
- **Kamera lokal:** kamera depan/belakang, cermin, deteksi gerak, warna target, dan zona virtual.
- **Sentuh dan joystick:** *deadzone*, sensitivitas trackpad, dan laju kirim data (15, 20, 30, atau 60 Hz).

### Dokumentasi Built-in
- Modal **Dokumentasi protokol** berisi ringkasan alur, daftar input, template, dan checklist.
- Tombol **Salin petunjuk untuk AI** berisi *master prompt* pembuatan game.

---

## Cara Menggunakan

### 1. Deploy atau Jalankan Lokal
Kamera dan sensor ponsel memerlukan **HTTPS** atau **`localhost`**.

- **GitHub Pages (disarankan):** unggah berkas, lalu aktifkan **Settings → Pages** pada branch utama, folder `/` (root).
- **Server lokal:**
  ```bash
  python3 -m http.server 8000
  # atau
  npx serve .
  ```

### 2. Bermain
1. Buka MabarHost di TV/laptop, lalu pilih **Layar game (TV / laptop)**.
2. Pemain memindai QR code, membuka tautan gabung, atau memasukkan kode room di **Controller (HP)**.
3. Pilih game bawaan, game dari repositori, unggah file, atau tempel kode.

### Parameter URL
- `?room=KODE&mode=controller` atau `?room=KODE`: membuka Controller dengan kode terisi.
- `?mode=calibration`: membuka halaman Kalibrasi.

---

## Game Tester

Buka `https://namapengguna.github.io/mabarhost/penguji/`.

1. Pilih atau seret satu berkas game `.html`.
2. Tunggu sekitar 1–2 menit tanpa berpindah tab.
3. Baca hasilnya. Jika **TIDAK LOLOS**, tekan **Salin untuk AI** untuk meminta perbaikan.

**Yang diperiksa:**
- **Kode:** sintaks dan fitur yang diblokir di dalam bingkai game.
- **Aturan pesan:** `config`, skor, dan susunan kendali.
- **Pemain:** 8 pemain, serta keluar dan masuk di tengah permainan.
- **Stabilitas:** reset, galat JavaScript, layar kosong, dan kelancaran animasi.

**Batasan:** lolos uji bukan jaminan 100% kompatibel. Koneksi antarperangkat hanya ditiru, sedangkan aturan main, sensor, kamera, TV, dan HP asli perlu dicoba langsung. Penguji memakai salinan kode MabarHost, sehingga perlu diperbarui jika MabarHost berubah.

---

## Protokol Game (`postMessage`)

Game berjalan di dalam `<iframe sandbox="allow-scripts">` tanpa `allow-same-origin`.

### Game → Host
```js
// Kirim saat dimuat dan saat menerima 'join'
window.parent.postMessage({
  type: "config",
  title: "Nama Game", // maks. 40 karakter
  layout: { mode: "buzzer", label: "Tekan", message: "Siap bermain!" }
}, "*");

window.parent.postMessage({ type: "status", target: "all", text: "Ronde dimulai!" }, "*");
window.parent.postMessage({ type: "score", target: playerId, value: 10 }, "*"); // skor TOTAL
window.parent.postMessage({ type: "vibrate", target: playerId, pattern: [40] }, "*");
```

### Host → Game
```js
window.addEventListener("message", (event) => {
  const m = event.data;
  if (!m || typeof m !== "object") return;
  // "players" -> { players: [{ id, name, score }] }
  // "join"    -> { player: { id, name } }
  // "leave"   -> { playerId }
  // "input"   -> { playerId, control, data }
});
```

### 15 Mode Controller

| Mode | Format `layout` | Input (`control` dan `data`) |
| :--- | :--- | :--- |
| `waiting` | `{ mode, message? }` | Tanpa input |
| `buzzer` | `{ mode, label?, tone?, message? }` | `buzzer`: `{ action, ts }` |
| `dpad` | `{ mode, actions?, message? }` (maks. 2 tombol; tombol `A` jika `actions` tidak dikirim) | `dpad`: `{ dir, action }`; aksi `id`: `{ action }` |
| `buttons` | `{ mode, buttons: [{ id, label, tone? }], message? }` | `id`: `{ action }` |
| `joystick` | `{ mode, actions?, message? }` (maks. 2 tombol) | `joystick`: `{ x, y, mag, angle }`; aksi `id`: `{ action }` |
| `trackpad` | `{ mode, message? }` | `trackpad`: `{ x, y, dx, dy }`, `{ tap }`, atau `{ swipe }` |
| `slider` | `{ mode, label?, min?, max?, step?, value?, message? }` | `slider`: `{ value }` |
| `text` | `{ mode, placeholder?, message? }` | `text`: `{ value }` |
| `gyro` | `{ mode, maxTilt?, message? }` (bawaan 35) | `gyro`: `{ alpha, beta, gamma, tiltX, tiltY }` |
| `motion` | `{ mode, shakeThreshold?, message? }` (bawaan 15) | `motion`: `{ ax, ay, az, mag, shake }` |
| `steering` | `{ mode, message? }` | `steering`: `{ steering }`, `{ throttle }`, atau `{ brake }` |
| `camera_motion` | `{ mode, message? }` | `camera_motion`: `{ energy, cx, cy }` |
| `camera_color` | `{ mode, message? }` | `camera_color`: `{ x, y, size, found }` |
| `camera_zones` | `{ mode, zones?, message? }` | `camera_zones`: `{ activeZones }` |
| `custom` | `{ mode, widgets: [...], message? }` | Gabungan beberapa widget |

---

## Catatan untuk Pembuat Game

- **Hindari putaran `config` ↔ `players`:** Host membalas setiap `config` dengan `players`, jadi jangan mengirim `config` saat menerima `players`.
- **Layout bersifat global:** semua pemain memakai layout yang sama.
- **`event.origin === "null"`** adalah hal normal, jangan diblokir.
- **Skor adalah nilai total** dengan `target: playerId`. Saat reset, kirim `value: 0` ke tiap pemain.
- **Kalibrasi:** controller aktif hanya memakai `hapticEnabled` dan `sendHz`, sehingga game perlu menerapkan *deadzone* sendiri.
- **Teks `"Menunggu host"`** menyembunyikan bar status di HP.
- **Kamera:** kamera asli hanya memproses `camera_motion`. `camera_color` dan `camera_zones` baru bekerja lewat simulasi sentuh.
- **Mode `custom`:** jangan memasukkan `gyro`, `motion`, atau `camera_*`.
- **Batas file:** 2 MB.

---

## Privasi, Penyimpanan, dan Keamanan

- Video kamera diproses di browser pemain. Hanya angka yang dikirim ke Host.
- Game berjalan terisolasi tanpa akses ke DOM atau `localStorage` Host.
- Kunci `localStorage`:
  - `mabarhost_calibration_v1`: preferensi kalibrasi.
  - `mabarhost_game`: game tersimpan (maks. 8). Penguji berbagi kunci ini, sehingga game uji dapat muncul di daftar MabarHost pada browser yang sama.
  - `mabarhost_repo_cache_v2:<owner>/<repo>`: cache daftar game GitHub Pages.

---

## Dependensi Eksternal (CDN)

- [PeerJS 1.5.4](https://peerjs.com/), dengan fallback unpkg.
- [Tailwind CSS](https://tailwindcss.com/).
- [QRCode.js 1.0.0](https://github.com/davidshimjs/qrcodejs), dengan fallback `api.qrserver.com`.
- [Google Fonts](https://fonts.google.com/): IBM Plex Sans, IBM Plex Mono, dan Chakra Petch.

---

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE).