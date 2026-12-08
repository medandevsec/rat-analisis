# Panduan Push ke GitHub

Repositori target: **`medandevsec/rat-analisis`**.

> Status: repositori lokal sudah diinisialisasi dan di-commit; remote belum
> dibuat. Langkah 2 hanya diperlukan untuk membangun ulang dari nol.

## 1. Periksa isi

```powershell
Get-ChildItem -Recurse
git status
```

## 2. Inisialisasi dan commit

```powershell
git init
git config user.name "medandevsec"
git config user.email "medandevsec@users.noreply.github.com"
git add .
git commit -m "RAT/TDS analysis"
git branch -M main
```

## 3. Buat repositori dan push

```powershell
gh repo create medandevsec/rat-analisis --source=. --remote=origin --push
```

Pada mode noninteraktif, tambahkan flag visibilitas yang sesuai
(`--public` atau `--private`). Jika repositori sudah ada:

```powershell
git remote add origin https://github.com/medandevsec/rat-analisis.git
git push -u origin main
```

## Catatan

- Jangan commit kunci akses, arsip internal, payload mentah, atau dokumen
  insiden asli.
- Screenshot yang memuat brand atau konten pihak ketiga tidak disertakan.
- IOC sudah di-defang; jangan mengubahnya menjadi tautan aktif.
- `06-panduan/urlblocklist.reg` dan `06-panduan/hosts-blocklist.txt` adalah
  konfigurasi defensif; string domain di dalamnya bukan hyperlink.
