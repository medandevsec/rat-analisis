# IOC Ringkas (Defanged)

Daftar ini adalah ringkasan. IOC lengkap ada di [`IOC.csv`](IOC.csv).

## Infrastruktur

| Tipe | Nilai (defanged) | Konteks |
|---|---|---|
| Domain | `mangatraffichub[.]pics` | TDS/apex, Cloudflare |
| Domain | `animetrafficpro[.]pics` | TDS/apex/affiliate |
| Domain | `animearbacademy[.]pics` | landing/cloaker |
| Domain | `pearsonview[.]com` | affiliate `source_subid` |
| Subdomain | `www[.]mangatraffichub[.]pics` | varian apex |
| Subdomain | `b0v[.]mangatraffichub[.]pics` | direct/token |
| Subdomain | `1xtyq[.]mangatraffichub[.]pics` | targeted landing |
| Subdomain | `tfvq[.]mangatraffichub[.]pics` | subdomain teramati |
| Subdomain | `aobuy4[.]mangatraffichub[.]pics` | subdomain teramati |
| Subdomain | `1lnbot[.]mangatraffichub[.]pics` | subdomain teramati |
| Subdomain | `www[.]animetrafficpro[.]pics` | varian apex |
| Subdomain | `uukz38[.]animetrafficpro[.]pics` | targeted landing |
| Subdomain | `www[.]animearbacademy[.]pics` | varian apex |
| IP | `85[.]234[.]100[.]100` | ClickFix payload host |
| IP | `68[.]164[.]4[.]84` | ClickFix C2 |
| IP | `158[.]140[.]174[.]67` | ClickFix C2 |
| IP | `188[.]114[.]96[.]3` | Cloudflare edge AS13335 (shared) |
| IP | `104[.]16[.]184[.]241` | Cloudflare edge AS13335 (shared) |

## Host / payload

| Tipe | Nilai | Konteks |
|---|---|---|
| SHA-256 | `6C06D9D32008889F8C0D20A96A0B4372600768B00B8D055A7C88B6564F05FD7B` | desktop dropped file |
| SHA-256 | `E900047B47EDD70FE3EEAE4F49C525EB6DB46A9BE0E33A0B28F11B2A4D7FC5E5` | Android dropped file |
| SHA-256 | `CE887876E307F203872B667AFBE313BB45ECA624F6D8ABF5451E7397C1B24734` | `ffap.bba` loader-fetched blob |
| SHA-256 | `81B5B622234B5C53F5B9F5498F7522D521AEC0D7561C28766AD953AC6371869A` | `ffap.bba` variant |
| SHA-256 | `B1617C27735930C6F90D01ECA2C6780C9941578B792AB619161D96B2249E72AE` | `Z308.ps1` loader sample (VT metadata) |
| SHA-256 | `8AB91074FD71F5479D06289C68F3A06A45712F4EF2AA6B5C73A5495BEE21CA56` | `Z308.ps1` variant (HA 85/100) |
| File | `Z308.ps1` | ClickFix loader |
| File | `munlq.txt` | ClickFix payload |
| File | `ffap.bba` | loader-fetched data blob |
| File | `host.bat`, `host.ps1` | native messaging host installer |
| Native host | `com.mxokkyqjfxtd` | Chrome native messaging |
| Extension | `cjidepdkoojipkagmkmaknboncpgojia` | fake "Save to Google Drive" |
| Detection | `Trojan:JS/Phish.AKP!ams` | Microsoft Defender |

## HTTP / TLS

| Tipe | Nilai | Konteks |
|---|---|---|
| Path | `/indexactiverevenue.php` | TDS/cloaker entry |
| Path | `/yrjrs/ffap[.]bba` | `Z308.ps1` loader-fetched blob |
| Param | `flow_id=109` | TDS flow |
| Param | `conversion=T1/T2` | tracker conversion |
| Header | `x-np-proto`, `x-np-t`, `x-served-by` | origin fingerprint |
| Cookie | `auth` | tracker session, `Max-Age=600` |
| TLS issuer | `Let's Encrypt YE1` | certificate |
| TLS SAN | `*.mangatraffichub[.]pics` | certificate |
| TLS serial | `056E36862502BFE68F08B3B290B573922E77` | certificate |

## Pola hunt

- DNS/proxy: ketiga apex + subdomain di atas; prioritaskan domain/SNI/Host,
  bukan seluruh range Cloudflare.
- HTTP: `indexactiverevenue.php`, `flow_id=109`, `x-served-by`.
- Endpoint: host yang mengembalikan skeleton 835/847 byte dengan `<script>`
  kosong; payload disuntik hanya untuk korban bertarget.
- Host: `Z308.ps1`, `munlq.txt`, `ffap.bba`, native host `com.mxokkyqjfxtd`,
  extension `cjidepdkoojipkagmkmaknboncpgojia`.
- Proses: `powershell.exe -f "C:\Z308.ps1"`, lalu `csc.exe`
  (`/noconfig /fullpaths @"%TEMP%\3zz3ktiy\3zz3ktiy.cmdline"`) dan
  `cvtres.exe`; output `%TEMP%\3zz3ktiy\3zz3ktiy.dll`.
- HTTP: `GET /yrjrs/ffap.bba HTTP/1.1` ke `85[.]234[.]100[.]100:80`
  tanpa User-Agent, `Connection: Keep-Alive`.
- `ffap.bba`: blob `data` tanpa deteksi AV di Hybrid Analysis (0/100);
  perlakukan sebagai payload terenkripsi/unknown, bukan file benign.
