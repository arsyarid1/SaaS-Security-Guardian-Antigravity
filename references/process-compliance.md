# Proses & Kepatuhan

## Security Review Sebelum Rilis

Checklist minimal sebelum merge/deploy fitur yang menyentuh:
- Autentikasi/otorisasi baru
- Query lintas tenant baru
- Endpoint API publik baru
- Integrasi third-party baru (payment, storage eksternal, dll)

Pertanyaan wajib ditanyakan:
1. Siapa yang seharusnya BISA akses fitur ini, dan apakah kode benar-benar membatasi hanya ke mereka?
2. Apa yang terjadi kalau input dimanipulasi (ID diganti, field ditambah, tipe data diubah)?
3. Apakah ada test yang membuktikan isolasi tenant tetap terjaga?

## Penetration Testing

- Lakukan pentest internal minimal setiap kuartal untuk fitur besar baru.
- Pentest eksternal (third-party) minimal setahun sekali, atau sebelum kontrak enterprise besar.
- Simpan hasil pentest dan tracking remediasi -- banyak calon customer enterprise akan meminta laporan ini.

## Incident Response Plan

Minimal harus punya jawaban jelas untuk:
1. Siapa yang dihubungi pertama kali saat terdeteksi breach/insiden?
2. Langkah mitigasi awal (isolasi sistem terdampak, revoke credential, dll)?
3. Siapa yang bertanggung jawab komunikasi ke customer, dan dalam waktu berapa lama (banyak regulasi mewajibkan notifikasi dalam 72 jam)?
4. Bagaimana proses post-mortem dan pencegahan berulang?

## Compliance (SOC 2 / ISO 27001)

- Kalau target pasar enterprise, mulai proses ini jauh-jauh hari -- SOC 2 Type II saja butuh observasi minimal 3-6 bulan operasional sebelum audit.
- Mulai dari dasar: kebijakan tertulis (access control, incident response, data retention), lalu baru masuk audit formal.
- Di Indonesia, perhatikan juga kepatuhan terhadap UU PDP (Perlindungan Data Pribadi) terkait consent, retention, dan hak subjek data.

## Checklist Review

- [ ] Apakah ada proses review keamanan formal sebelum fitur sensitif dirilis?
- [ ] Apakah incident response plan terdokumentasi dan diketahui tim?
- [ ] Kalau target enterprise, apakah roadmap compliance (SOC 2/ISO 27001) sudah dimulai?
