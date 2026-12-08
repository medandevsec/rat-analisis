# URL dan Hosts Blocklist - Edge/Chrome

Konfigurasi defensif untuk memblokir 13 hostname kampanye RAT/TDS. File
`urlblocklist.reg` memuat string domain persis agar dapat diimpor ke policy
browser; string tersebut bukan hyperlink aktif. File
`hosts-blocklist.txt` menyediakan entri hosts literal untuk lapisan DNS
lokal.

## Cakupan 13 Hostname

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

Wildcard di `.reg` mencakup apex dan seluruh subdomain. Entri `www` dan
subdomain tetap dicantumkan secara eksplisit agar cakupan dapat diaudit.
`hosts-blocklist.txt` memuat 26 baris IPv4/IPv6 untuk 13 hostname tersebut.

## Pola URLBlocklist

Untuk setiap domain, pasang dua nilai:

```text
domain
[*.]domain
```

`[*.]domain` mencakup apex dan seluruh subdomain. Di file `.reg`, notasi
defang `[.]` ditulis sebagai titik biasa agar policy dapat membaca domain
yang sebenarnya.

## Registry

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Edge\URLBlocklist
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\URLBlocklist
```

## Import

Jalankan dari folder ini sebagai Administrator:

```powershell
reg import ".\urlblocklist.reg"
```

Atau klik dua kali `urlblocklist.reg` lalu setujui UAC.

Setelah import, tutup dan buka ulang Edge/Chrome.

## Hosts

Gabungkan isi `hosts-blocklist.txt` ke file hosts sistem:

```text
C:\Windows\System32\drivers\etc\hosts
```

Entri hosts menggunakan `0.0.0.0` (IPv4) dan `::1` (IPv6). Jangan
menambahkan wildcard ke hosts karena format tersebut tidak mendukung
wildcard; subdomain yang sudah diketahui sudah dicantumkan satu per satu.

## Verifikasi

Policy browser:

```powershell
reg query "HKLM\SOFTWARE\Policies\Microsoft\Edge\URLBlocklist"
reg query "HKLM\SOFTWARE\Policies\Google\Chrome\URLBlocklist"
```

Lapisan DNS:

```powershell
Resolve-DnsName mangatraffichub.pics
Resolve-DnsName random-test-123.mangatraffichub.pics
```

Hasil yang diharapkan pada hosts adalah `0.0.0.0` atau `::1`, bukan alamat
asli.

## Catatan

- `urlblocklist.reg` hanya mengatur browser policy Edge/Chrome; hosts
  diterapkan secara terpisah.
- Browser atau aplikasi yang memakai DoH sendiri dapat melewati blokir DNS.
- Jangan mengubah IOC di dokumentasi menjadi tautan aktif.
