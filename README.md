# Analisis RAT/TDS: Kampanye Pengiriman Malware

## Definisi

- **RAT (Remote Access Trojan)** adalah malware yang memberikan akses kendali
  jarak jauh kepada penyerang, termasuk eksekusi perintah, transfer file,
  pengambilan data, dan pemeliharaan persistensi.
- **TDS (Traffic Distribution System)** adalah lapisan perutean lalu lintas
  yang mengklasifikasikan pengunjung dan mengarahkan korban bertarget ke
  halaman berikutnya, sementara bot, scanner, atau akses langsung menerima
  respons netral.

## Ringkasan Eksekutif

Analisis statis ini mendokumentasikan dua kampanye pengiriman malware yang
ditemukan di lingkungan lab terisolasi. Tidak ada payload yang dieksekusi
selama analisis. Seluruh indikator di dalam repositori ini telah di-defang,
dengan pengecualian `06-panduan/urlblocklist.reg` dan
`06-panduan/hosts-blocklist.txt` yang memuat string domain secara persis
untuk konfigurasi pemblokiran; kedua file tersebut bukan hyperlink aktif.

Analisis memetakan jalur dari lure dan malvertising hingga indikator payload
akhir, dengan fokus pada:

1. Cara lure dan malvertising mengarahkan korban ke landing page.
2. Cara TDS/cloaker memisahkan bot, scanner, dan korban bertarget.
3. Cara loader menyiapkan payload dan persistensi.
4. Indikator yang dapat digunakan untuk deteksi dan threat hunting.

## Temuan Utama

- URL yang dianalisis bukan host RAT secara langsung, melainkan lapisan
  **TDS/cloaker dan loader** yang memiliki kemiripan dengan
  Satacom/LegionLoader (CurlyGate/RobotDropper).
- Permintaan dari bot, scanner, atau akses langsung menerima respons
  `52 byte "File not found"` atau `502` pada apex. Hanya korban bertarget
  yang memenuhi kombinasi token, geo, User-Agent, dan fingerprint yang
  menerima payload JS phishing/loader.
- Terdapat **dua kampanye terpisah**:
  - **Kampanye A - TDS/Cloaker:** `mangatraffichub[.]pics`,
    `animetrafficpro[.]pics`, dan `animearbacademy[.]pics`.
  - **Kampanye B - ClickFix:** verifikasi Cloudflare palsu, eksekusi
    PowerShell melalui `curl.exe`, pengunduhan `munlq.txt` dan `Z308.ps1`,
    pemasangan Chrome Native Messaging, lalu ekstensi palsu
    "Save to Google Drive".
- Ketiga domain inti terdaftar pada **2026-12-03** dalam rentang
  **31 detik**.
- Sertifikat TLS Let's Encrypt **YE1** untuk `animetrafficpro[.]pics` dan
  `mangatraffichub[.]pics` diterbitkan pada **2026-12-04**, pukul
  `10:33:25Z` dan `10:34:24Z`.
- Terdapat **13 hostname** yang tercakup dalam konfigurasi pemblokiran:
  tiga apex, tiga varian `www`, enam subdomain kampanye, dan satu domain
  afiliasi. Daftar lengkap tersedia di bagian
  [Cakupan Blokir Domain](#cakupan-blokir-domain).
- Payload akhir belum diperoleh, sehingga keluarga malware belum dapat
  dikonfirmasi dari sampel. Indikator yang tersedia mengarah kuat ke
  info-stealer/RAT.
- Klaim RAT dalam laporan ini didasarkan pada artefak dan telemetri yang
  teramati, bukan atribusi final keluarga malware.

## Alur Serangan

![Diagram alur serangan](02-diagram/alur-serangan.png)

### Kampanye A - TDS/Cloaker

1. Lure malvertising/SEO mengarahkan korban ke `animearbacademy[.]pics`
   melalui `indexactiverevenue.php` dengan `flow_id=109`.
2. FingerprintJS `f.js` dan ThumbmarkJS `t.js` digunakan untuk anti-bot dan
   fingerprinting.
3. Cloaker menentukan arah berdasarkan token, geo, User-Agent, dan
   fingerprint:
   - bot, scanner, atau akses langsung menerima `52 byte "File not found"`
     atau `502` pada apex;
   - korban bertarget diarahkan ke `1xtyq[.]mangatraffichub[.]pics` atau
     `uukz38[.]animetrafficpro[.]pics` dengan token.
4. Payload JS phishing/loader mengarah ke payload akhir, lalu melakukan
   eksfiltrasi ke C2.

### Kampanye B - ClickFix

1. Lure berupa verifikasi Cloudflare palsu.
2. Korban menjalankan perintah PowerShell `curl.exe` untuk mengunduh
   `munlq.txt` dan `Z308.ps1` dari `85[.]234[.]100[.]100`.
3. Loader `Z308.ps1` menjalankan payload di memori (AES menurut dokumen
   insiden) dan mengindikasikan drop RAT.
4. `host.bat`/`host.ps1` memasang Chrome Native Messaging
   `com.mxokkyqjfxtd`.
5. Ekstensi palsu "Save to Google Drive" dengan ID
   `cjidepdkoojipkagmkmaknboncpgojia`.
6. C2: `68[.]164[.]4[.]84` atau `158[.]140[.]174[.]67`.

> **Penting:** kedua kampanye terpisah. IOC dari Kampanye A dan Kampanye B
> tidak boleh digabungkan tanpa telemetri yang menghubungkan keduanya.

## Timeline

| Waktu (UTC) | Peristiwa |
|---|---|
| 2026-12-03 21:55:59 | Registrasi `animearbacademy[.]pics` |
| 2026-12-03 21:56:24 | Registrasi `animetrafficpro[.]pics` |
| 2026-12-03 21:56:30 | Registrasi `mangatraffichub[.]pics` |
| 2026-12-04 10:33:25 | TLS `animetrafficpro[.]pics` (Let's Encrypt YE1) |
| 2026-12-04 10:34:24 | TLS `mangatraffichub[.]pics` (Let's Encrypt YE1) |
| 2026-12-07 10:10:28 | urlscan Lithuania (Telia Lietuva) |
| 2026-12-07 18:24:38 | urlscan Peru (Algar Telecom) |
| 2026-12-08 | Re-analisis, validasi, pengarsipan, dan pembuatan diagram |

## Diagram dan Artefak

| File | Isi |
|---|---|
| [`02-diagram/alur-serangan.md`](02-diagram/alur-serangan.md) | Diagram Mermaid alur serangan |
| [`02-diagram/alur-serangan.svg`](02-diagram/alur-serangan.svg) | Diagram SVG (defanged) |
| [`02-diagram/alur-serangan.png`](02-diagram/alur-serangan.png) | Render PNG diagram |
| [`04-ioc/IOC.csv`](04-ioc/IOC.csv) | Daftar IOC lengkap |
| [`04-ioc/ioc-ringkas.md`](04-ioc/ioc-ringkas.md) | Ringkasan IOC |

## Struktur Repositori

| Path | Isi |
|---|---|
| `01-laporan/` | 11 dokumen Word (`.docx`) bernomor 01-11 |
| `02-diagram/` | Mermaid, SVG, dan PNG alur serangan |
| `04-ioc/` | `IOC.csv` dan `ioc-ringkas.md` |
| `05-hash/` | SHA-256 artefak |
| `06-panduan/` | Panduan push, URL blocklist, dan hosts blocklist |
| `07-tools-txt/` | Pseudocode loader dan native host; bukan file yang dapat dieksekusi |

## Paket Studi Loader

[`07-tools-txt/`](07-tools-txt/) berisi 10 file `.txt` yang tidak dapat
dieksekusi. Paket ini digunakan untuk mempelajari alur loader, native
messaging host, manifest ekstensi, dan matriks tindakan. Seluruh isinya
merupakan pseudocode atau rekonstruksi, bukan source asli. Source yang tidak
tersedia dicatat di
[`07-tools-txt/08_MISSING.txt`](07-tools-txt/08_MISSING.txt).

## Cakupan Blokir Domain

Konfigurasi pemblokiran mencakup **13 hostname** berikut:

| No | Hostname (defanged) | Peran |
|---|---|---|
| 1 | `mangatraffichub[.]pics` | Apex TDS |
| 2 | `www.mangatraffichub[.]pics` | Varian apex |
| 3 | `b0v.mangatraffichub[.]pics` | Landing langsung/token |
| 4 | `1xtyq.mangatraffichub[.]pics` | Landing korban bertarget |
| 5 | `tfvq.mangatraffichub[.]pics` | Subdomain teramati |
| 6 | `aobuy4.mangatraffichub[.]pics` | Subdomain teramati |
| 7 | `1lnbot.mangatraffichub[.]pics` | Subdomain teramati |
| 8 | `animetrafficpro[.]pics` | Apex TDS |
| 9 | `www.animetrafficpro[.]pics` | Varian apex |
| 10 | `uukz38.animetrafficpro[.]pics` | Landing korban bertarget |
| 11 | `animearbacademy[.]pics` | Landing/cloaker |
| 12 | `www.animearbacademy[.]pics` | Varian apex |
| 13 | `pearsonview[.]com` | Domain afiliasi (`source_subid`) |

Dokumentasi dan konfigurasi terkait:

- [`06-panduan/URLBLOCKLIST.md`](06-panduan/URLBLOCKLIST.md) - pola,
  path registry, dan cara impor.
- [`06-panduan/urlblocklist.reg`](06-panduan/urlblocklist.reg) - policy
  `URLBlocklist` untuk Edge/Chrome (memerlukan Administrator).
- [`06-panduan/hosts-blocklist.txt`](06-panduan/hosts-blocklist.txt) -
  entri hosts untuk 13 hostname di atas.

`urlblocklist.reg` memuat string domain secara persis untuk keperluan impor;
file tersebut bukan link aktif. Wildcard `[*.]` mencakup apex dan seluruh
subdomain, sedangkan `hosts-blocklist.txt` menyediakan entri literal untuk
lapisan DNS lokal.

## Cara Membaca

1. `README.md` (halaman ini) - ringkasan, definisi, dan alur serangan.
2. [`01-laporan/01-laporan-utama.docx`](01-laporan/01-laporan-utama.docx) -
   laporan lengkap.
3. [`02-diagram/alur-serangan.md`](02-diagram/alur-serangan.md) - diagram
   Mermaid alur serangan.
4. [`01-laporan/11-gap-analisis.docx`](01-laporan/11-gap-analisis.docx) -
   audit ulang, temuan baru, dan batasan analisis.
5. [`04-ioc/ioc-ringkas.md`](04-ioc/ioc-ringkas.md) - ringkasan IOC.
6. [`06-panduan/URLBLOCKLIST.md`](06-panduan/URLBLOCKLIST.md) - panduan
   pemblokiran domain di Edge/Chrome.

> Dokumen rinci disimpan sebagai `.docx`; README ini merupakan ringkasan
> yang dapat dibaca langsung.

## IOC Utama (Defanged)

| Tipe | Nilai | Konteks |
|---|---|---|
| Domain | `mangatraffichub[.]pics` | TDS (domain apex) |
| Domain | `animetrafficpro[.]pics` | TDS (domain apex) |
| Domain | `animearbacademy[.]pics` | Landing/cloaker |
| IP | `85[.]234[.]100[.]100` | Host payload ClickFix |
| IP | `68[.]164[.]4[.]84` | C2 ClickFix |
| IP | `158[.]140[.]174[.]67` | C2 ClickFix |
| SHA-256 | `6C06D9D3...F05FD7B` | File yang dijatuhkan (desktop) |
| SHA-256 | `E900047B...D7FC5E5` | File yang dijatuhkan (Android) |

Daftar IOC lengkap tersedia di [`04-ioc/IOC.csv`](04-ioc/IOC.csv).

## Catatan Validasi

- DNS, HTTP, TLS, dan hash artefak diperiksa secara statis.
- Payload akhir tidak dieksekusi dan tidak berhasil diambil.
- Laporan Hybrid Analysis untuk `8ab91074...` memberikan fragmen perilaku
  (`csc.exe`, `%TEMP%\3zz3ktiy`, `GET /yrjrs/ffap.bba`), bukan source penuh.
  Unduhan report/sample masih `401`, dan selisih antara
  `response_file_size` dan `Content-Length` belum diselesaikan.
- Kesimpulan RAT dibatasi pada indikator yang teramati; atribusi keluarga
  malware memerlukan sampel tambahan.

## Cakupan yang Tidak Disertakan

- Payload mentah, arsip internal, kunci akses, dan dokumen insiden asli.
- Source dan tool asli: `munlq.txt`, `Z308.ps1`, `host.bat`, `host.ps1`,
  `com.mxokkyqjfxtd.json`, JS ekstensi
  `cjidepdkoojipkagmkmaknboncpgojia`, `jucheck.exe`/`9V4F...exe`, serta
  `JavaUpdate.vbs`/`JavaUpdate.lnk`. Pseudocode-nya tersedia di
  `07-tools-txt/`.
- `HASHES_MASTER.txt` (arsip internal).
- Screenshot yang memuat brand atau konten pihak ketiga.

Catatan cakupan artefak: folder kerja `artifacts/` berisi 66 file, yaitu 64
artefak jaringan/HTTP/DNS/TLS yang di-hash di
`05-hash/artifacts-sha256.txt`, ditambah `INDEX.txt` dan `HASHES.txt` sebagai
metadata. Seluruh 64 hash telah diverifikasi dan cocok. Tool/loader asli
tidak terdapat dalam folder tersebut; repositori ini hanya memuat indikator
dan pseudocode yang tidak dapat dieksekusi di `07-tools-txt/`.

## Batasan

- `crt.sh` mengembalikan `[]` untuk ketiga domain, kemungkinan karena
  keterlambatan data; kontrol `google.com` berhasil.
- URLhaus/ThreatFox mengembalikan `Unauthorized`; OTX `passive_dns` dan
  `url_list` membutuhkan autentikasi.
- API hasil urlscan memerlukan login; metadata diambil dari hasil pemindaian
  yang tersedia.
- Tidak ada sampel payload akhir, sehingga atribusi dan keluarga malware
  belum pasti.
- Hasil pemindaian URL memuat IP korban; IP tersebut tidak dimasukkan ke IOC
  dan telah diredaksi di dokumen.

## Keamanan

- Jangan menjalankan artefak atau membuka payload di browser.
- Jangan menambahkan file mentah atau data sensitif ke dalam repositori.
- Screenshot yang memuat brand atau konten pihak ketiga tidak disertakan.
- `01-laporan/10-konteks-clickfix.docx` memuat konteks insiden; isinya sudah
  disanitasi.
- IOC sudah di-defang dan tidak boleh diaktifkan kembali.
