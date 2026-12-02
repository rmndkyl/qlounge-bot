# Q Lounge Bot — MQP Point Farmer

Bot harian untuk Q Lounge (DJ MAXREX, Korea). Akun dibuat sekali di app Android,
setelah itu rutinitas harian dijalankan bot ini lewat API resmi app-nya — tanpa
perlu membuka HP lagi.

- Reward: poin **MQP**, menurut proyek dikonversi ke **$MQX** (BEP-20, BNB Smart Chain) saat TGE
- Modal: **Rp 0** — semua aksi hanya HTTPS biasa, tanpa transaksi on-chain
- Chain: BNB Smart Chain (hanya untuk MQX nanti; bot tidak menyentuh wallet-mu)

## Mulai cepat (3 langkah)

```
1. Salin config.json.example  ->  config.json
2. Isi email + password akun Q Lounge kamu di config.json
3. Jalankan JALANKAN.bat (Windows) atau ./JALANKAN.sh (Linux/Mac)
```

Saat pertama dijalankan, bot menampilkan layar **LYID LICENSE ACTIVATION**.
Tempel license key `LYID-XXXX-XXXX-XXXX` yang kamu terima dari @OG_LYID_bot.
Key terikat 1 device (HWID). Mau pindah device? Pakai `/transfer` di bot, jangan install ulang.

Di menu JALANKAN ada pilihan **1. Cek setup** — pakai itu dulu kalau ragu. Dia memberi
tahu persis bagian mana yang belum benar, sebelum bot dijalankan.

## PENTING: akun harus sudah ada

Bot ini **tidak bisa mendaftarkan akun**. Pendaftaran Q Lounge hanya tersedia lewat
app Android di Play Store:

```
https://play.google.com/store/apps/details?id=com.djmaxrex.qlounge
```

Tidak ada pendaftaran lewat web sama sekali. Alurnya:

1. Install app Q Lounge di HP
2. Daftar pakai email, verifikasi email, catat 12 kata recovery phrase
3. Kalau ada kolom kode undangan, isi kode dari yang mengundangmu (+100 MQP untuk kalian berdua)
4. Set nickname (+30 MQP)
5. Baru setelah itu akun dipakai di bot ini

Kalau kamu belum punya akun, bot akan berhenti dengan pesan "config.json belum lengkap"
— itu bukan error, memang harus begitu.

## Isi config.json

```json
{
  "api_base": "https://qlounge.io/v1",
  "invite_code": "",
  "humanize": {
    "min_gap_sec": 18,
    "max_gap_sec": 70,
    "skip_chance": 0.08,
    "account_stagger_sec": [45, 150],
    "run_jitter_sec": [0, 240],
    "long_pause_chance": 0.12
  },
  "accounts": [
    { "label": "akun1", "email": "emailkamu@gmail.com", "password": "passwordkamu" }
  ]
}
```

| Field | Arti |
|---|---|
| `label` | nama bebas untuk akun itu, dipakai di log dan untuk `--label` |
| `email` | email yang kamu pakai login di app Q Lounge |
| `password` | password akun itu |
| `invite_code` | opsional, tidak dipakai saat menjalankan rutin |
| `humanize` | jeda acak. Boleh dibiarkan apa adanya |

**Banyak akun:** ulangi blok `{ ... }` dipisah koma di dalam `accounts`.

**Catatan nama file:** config bot ini ada di `config.json`, bukan `accounts.json`.
Kalau kamu punya `accounts.json` dari catatanmu sendiri, pindahkan isinya ke bagian
`accounts` di dalam `config.json`.

## Proof it runs

Setiap gambar di bawah adalah output nyata bot ini — bukan mockup. Nickname, email, dan alamat wallet disamarkan; angka MQP, level, XP dan streak tidak diubah. Tanggal run tertulis di kartu.

**Saldo dibaca dari server, bukan dari catatan lokal. Tiga angka dipisah karena bonus daftar + undangan ditahan 7 hari oleh Q Lounge — total 2.080 = 980 available + 1.100 locked, dan check-in sudah tercatat untuk keempat akun.**

![Saldo dibaca dari server, bukan dari catatan lokal. Tiga angka dipisah karena bonus daftar + undangan ditahan 7 hari oleh Q Lounge — total 2.080 = 980 available + 1.100 locked, dan check-in sudah tercatat untuk keempat akun.](docs/screenshots/status.png)

**Run pertama pada akun baru: setiap post hanya bisa diklaim sekali per akun selamanya, jadi seluruh katalog ditarik dalam satu jalan. Tiga akun baru masing-masing naik 230 → 445 MQP (+215), lalu server menolak klaim ulang dengan COMMUNITY_ALREADY_READ.**

![Run pertama pada akun baru: setiap post hanya bisa diklaim sekali per akun selamanya, jadi seluruh katalog ditarik dalam satu jalan. Tiga akun baru masing-masing naik 230 → 445 MQP (+215), lalu server menolak klaim ulang dengan COMMUNITY_ALREADY_READ.](docs/screenshots/backfill.png)

**Pemeriksa bawaan paket: memastikan config lengkap, menolak password yang masih placeholder, dan mengetes server sebelum bot dijalankan. Ini yang membuat pembeli tahu bagian mana yang salah tanpa membaca kode.**

![Pemeriksa bawaan paket: memastikan config lengkap, menolak password yang masih placeholder, dan mengetes server sebelum bot dijalankan. Ini yang membuat pembeli tahu bagian mana yang salah tanpa membaca kode.](docs/screenshots/setup.png)

**Server Q Lounge sempat menjawab 502/503/504 beruntun pada 2 Des 2026 (terukur: empat kali 504 lalu 200 tanpa perubahan apa pun). Bot mengulang sendiri dan melaporkan per akun; yang gagal tidak menghentikan akun lain dan tidak pernah menampilkan traceback ke pembeli.**

![Server Q Lounge sempat menjawab 502/503/504 beruntun pada 2 Des 2026 (terukur: empat kali 504 lalu 200 tanpa perubahan apa pun). Bot mengulang sendiri dan melaporkan per akun; yang gagal tidak menghentikan akun lain dan tidak pernah menampilkan traceback ke pembeli.](docs/screenshots/resilience.png)

---

## Fitur

| Fitur | Keterangan | Reward |
|---|---|---|
| Login sesi | access token 12 jam + refresh token, auto-login kalau refresh mati | — |
| Check-in harian | jawab pertanyaan absensi hari itu, streak dilacak | +20 MQP, +2 XP |
| Milestone streak | bonus otomatis dari server saat streak tercapai | +100 MQP |
| Klaim post | semua post komunitas yang belum dibaca, sekali per post per akun | +5 MQP, +10 XP |
| Backfill | tarik seluruh katalog post di run pertama | terukur 39 post ≈ +195 MQP |
| Status | saldo total/available/locked, level, XP, streak, kalender bulan | — |
| Humanisasi | jeda acak antar aksi, stagger antar akun, jitter start | — |

## Perintah manual

```bash
python cek-setup.py                  # cek config + koneksi sebelum jalan
python -m src.main --status          # saldo, level, streak semua akun
python -m src.main --backfill        # run pertama: klaim semua post
python -m src.main --daily           # rutin harian
python -m src.main --daily --label akun1
python -m src.main --daily --dry     # rencana saja, tanpa menulis
python -m src.main --daily --no-jitter   # tanpa jeda acak (untuk tes)
```

Contoh keluaran `--status`:

```
[akun1] nicknamekamu <email@gmail.com>
  wallet 0x....
  MQP total 445.00000 | available 245.00000 | locked 200.00000
  level 1 STARTER | XP 397 -> 99 (LEARNER)
  check-in today DONE | streak 1d | month 1/31
```

## Rutin otomatis (opsional)

Satu kali sehari setelah pergantian hari server (00:00 UTC = 07:00 WIB):

```
0 7 * * *  cd ~/qlounge-bot && python -m src.main --daily >> data/cron.log 2>&1
```

Check-in dihitung per tanggal lokal server; menjalankannya dua kali dalam sehari
tidak menambah poin, jadi satu jadwal cukup.

## Struktur file

```
qlounge-bot/
  JALANKAN.bat         # menu klik-dua-kali (Windows)
  JALANKAN.sh          # menu (Linux/Mac)
  cek-setup.py         # cek config + koneksi server
  config.json.example  # template, SALIN jadi config.json
  config.json          # (kamu buat sendiri) email + password
  data/
    state.json         # token sesi per akun (dibuat otomatis, chmod 600)
    runs.jsonl         # riwayat setiap run
    last-run.txt       # log run terakhir
  src/
    main.py            # CLI + runner
    qlounge.py         # klien API
    humanize.py        # jeda acak
  docs/
    API-MAP.md         # peta endpoint yang sudah diverifikasi
```

## Batasan yang perlu diketahui

- **Poin tidak bisa dibeli, dijual, atau ditarik** sampai proyek membuka swap MQP → MQX.
  Landing page resmi menyebut MQP "not a cryptocurrency, is not traded, and has no cash value";
  notice 1 Desember 2026 menyatakan listing, swap, dan staking ditunda tanpa tanggal.
  Bot ini memanen poin; apakah nanti bernilai adalah janji proyek, bukan jaminan kami.
- Setiap post hanya bisa diklaim sekali per akun selamanya. Setelah katalog habis,
  pemasukan harian hanya dari check-in (+20) dan post baru yang diterbitkan proyek.
- Check-in memakai pertanyaan harian. Server menerima jawaban bebas, tetapi bot tetap
  mengirim kalimat yang masuk akal supaya log tidak terlihat seperti skrip.
- Satu akun = satu email. Jangan pakai satu email Google untuk beberapa akun.
- ToS Q Lounge melarang akun ganda dan bot. Kamu menanggung konsekuensinya sendiri.

## Troubleshooting

| Gejala | Sebab | Solusi |
|---|---|---|
| `config.json belum ada` | belum menyalin template | `copy config.json.example config.json` (Win) / `cp config.json.example config.json` |
| `accounts masih kosong` | `"accounts": []` belum diisi | isi satu blok akun, lihat contoh di atas |
| `password masih contoh template` | masih `PASTE_PASSWORD_HERE` | ganti dengan password asli |
| `config.json bukan JSON valid` | koma berlebih / kutip kurang | cek baris yang disebut pesan error |
| `AUTH_ACCOUNT_NOT_FOUND` | email belum terdaftar di Q Lounge | daftar dulu lewat app |
| `AUTH_INVALID_CREDENTIALS` | password salah | perbaiki di `config.json` |
| `posts skip: no unread posts left` | semua post sudah diklaim | normal, bukan error |
| Saldo tidak naik padahal check-in sukses | bonus masuk ke `locked` | lihat kolom locked, bukan available |
| `Permission denied` saat `./JALANKAN.sh` | file belum executable | `chmod +x JALANKAN.sh` |

Butuh bantuan: Telegram **@rmndkyl** · channel **@layerairdrop**.

## Lisensi

Paket ini berisi kode bot saja. Akun Q Lounge, email, wallet, dan recovery phrase
**tidak termasuk** — isi sendiri di `config.json`. License key terikat 1 device,
jangan dibagikan.
