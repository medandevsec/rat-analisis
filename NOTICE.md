# Notice

Repositori ini berisi analisis threat intelligence defensif untuk kampanye
pengiriman malware. Tujuannya adalah detection engineering, incident
response, dan threat hunting.

- Tidak ada payload malware atau executable yang disertakan.
- IOC jaringan di-defang (contoh: `example[.]com`).
- Pengecualian: `06-panduan/urlblocklist.reg` dan
  `06-panduan/hosts-blocklist.txt` memuat string domain persis untuk
  konfigurasi blocklist; keduanya bukan hyperlink aktif.
- IP korban diredaksi.
- Analisis dilakukan secara statis; tidak ada payload yang dieksekusi.
- Jangan mengaktifkan kembali atau menyalahgunakan indikator.
- Screenshot yang memuat brand atau konten pihak ketiga tidak disertakan.

Jika Anda pemilik sistem yang terdampak: rotasi kredensial, periksa ekstensi
browser dan native messaging host, lalu kumpulkan artefak forensik sebelum
remediasi.
