# Diagram Alur Serangan - RAT/TDS `mangatraffichub` & ClickFix

> Analisis statis. Tidak ada payload yang dieksekusi.

## 1. Kampanye A - TDS/Cloaker (mangatraffichub)

```mermaid
flowchart TD
    A["Lure / malvertising / SEO<br/>query: contec ead, check exam results"] --> B["animearbacademy[.]pics<br/>indexactiverevenue.php<br/>flow_id=109 (TDS/cloaker)"]
    B --> C["FingerprintJS f.js<br/>ThumbmarkJS t.js<br/>(anti-bot / fingerprint)"]
    B --> D{"Cloaker decision<br/>token + geo + UA + fingerprint"}
    D -->|bot / scanner / direct| E["52 B 'File not found'<br/>atau apex 502"]
    D -->|targeted victim| F["1xtyq[.]mangatraffichub[.]pics<br/>uukz38[.]animetrafficpro[.]pics<br/>?token"]
    F --> G["Injected JS payload<br/>Defender: Trojan:JS/Phish.AKP!ams"]
    G --> H["Final payload<br/>info-stealer / malicious ext / RAT"]
    H --> I["C2 / exfiltration"]

    classDef lure fill:#fff3cd,stroke:#d39e00,color:#000;
    classDef tds fill:#cfe2ff,stroke:#0d6efd,color:#000;
    classDef fp fill:#e2d9f3,stroke:#6f42c1,color:#000;
    classDef dec fill:#ffe5d0,stroke:#fd7e14,color:#000;
    classDef bot fill:#e5e5e5,stroke:#6c757d,color:#000;
    classDef bad fill:#f8d7da,stroke:#dc3545,color:#000;
    classDef c2 fill:#f5c2c7,stroke:#b02a37,color:#000;
    class A lure; class B tds; class C fp; class D dec; class E bot; class F,G,H bad; class I c2;
```

## 2. Kampanye B - ClickFix (dokumen insiden)

```mermaid
flowchart TD
    J["ClickFix lure<br/>fake Cloudflare verification"] --> K["User runs PowerShell<br/>curl.exe -> munlq.txt + Z308.ps1<br/>85[.]234[.]100[.]100 (1441424484)"]
    K --> L["Z308.ps1 loader<br/>AES payload -> in-memory -> drop RAT"]
    L --> M["host.bat / host.ps1<br/>Chrome Native Messaging<br/>com.mxokkyqjfxtd"]
    M --> N["Fake 'Save to Google Drive'<br/>ext cjidepdkoojipkagmkmaknboncpgojia"]
    N --> O["C2: 68[.]164[.]4[.]84 / 158[.]140[.]174[.]67"]

    classDef lure fill:#fff3cd,stroke:#d39e00,color:#000;
    classDef exec fill:#d1e7dd,stroke:#198754,color:#000;
    classDef load fill:#cfe2ff,stroke:#0d6efd,color:#000;
    classDef ext fill:#f8d7da,stroke:#dc3545,color:#000;
    classDef c2 fill:#f5c2c7,stroke:#b02a37,color:#000;
    class J lure; class K exec; class L load; class M,N ext; class O c2;
```

## 3. Catatan penting

- **Dua kampanye terpisah.** Jangan menggabungkan IOC ClickFix dengan IOC `.pics` tanpa telemetry yang menghubungkan.
- **Cloaking.** Halaman tracker mengembalikan skeleton 835/847 byte dengan `<script>` kosong (hanya spasi). Payload disuntik server-side hanya untuk korban bertarget.
- **Cloudflare.** IP `188[.]114[.]96[.]3` / `104[.]16[.]184[.]241` adalah edge Cloudflare (AS13335, shared). Blokir berbasis domain/SNI/Host, bukan seluruh range IP.
- **Bukti kunci.** 2 scan urlscan, TLS Let's Encrypt YE1 (2026-12-04), Defender `Trojan:JS/Phish.AKP!ams`, domain terdaftar 2026-12-03 dalam 31 detik.
