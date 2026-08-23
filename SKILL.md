---
name: saas-security-guardian
description: Panduan keamanan wajib untuk aplikasi SaaS multi-tenant, mencakup autentikasi, isolasi tenant, API security, proteksi data, infrastruktur, logging, dan proses/compliance. WAJIB dipakai setiap kali user meminta membuat, mereview, mengaudit, atau mendeploy fitur/kode untuk aplikasi SaaS -- termasuk saat menulis endpoint API baru, query database, autentikasi/login, manajemen tenant, integrasi payment, upload file, atau konfigurasi infrastruktur (Docker, IAM, secrets). Gunakan skill ini juga ketika user menyebut kata seperti "secure", "aman", "security review", "audit keamanan", "IDOR", "multi-tenant", "vulnerability", atau menanyakan apakah kode/fiturnya sudah aman -- bahkan jika mereka tidak secara eksplisit menyebut nama skill ini.
---

# SaaS Security Guardian

Skill ini adalah checklist dan panduan actionable untuk memastikan aplikasi SaaS aman secara menyeluruh: dari kode, arsitektur, sampai proses operasional. Skill ini dipakai dalam dua mode:

1. **Mode Build** -- saat menulis kode/fitur baru, terapkan guardrail di bawah SEBELUM menulis kode, bukan sesudah.
2. **Mode Review/Audit** -- saat diminta mereview kode, PR, atau arsitektur yang sudah ada, jalankan checklist di bawah secara sistematis dan laporkan temuan dalam format yang disediakan di akhir file ini.

Jangan hanya membaca sekilas -- untuk topik yang relevan dengan permintaan user, buka file referensi terkait di `references/` untuk detail teknis dan contoh kode.

## Cara Kerja

1. Identifikasi bagian mana dari sistem yang sedang disentuh (auth? API? database? infra? upload file? payment?).
2. Buka referensi yang relevan di `references/` -- jangan menebak dari memori, karena detail implementasi (contoh: query RLS Postgres, konfigurasi rate limiter) sudah disiapkan di sana.
3. Terapkan (mode build) atau periksa (mode review) satu per satu item checklist.
4. Kalau menemukan pelanggaran serius (terutama isolasi tenant/IDOR, secret hardcoded, atau injection), **tandai sebagai kritis** dan jangan lanjutkan fitur sampai ini diperbaiki -- jangan cuma dicatat di akhir laporan.

## Checklist Inti (7 Domain)

### 1. Autentikasi & Otorisasi
- MFA tersedia, wajib untuk role admin/owner tenant.
- Password di-hash dengan bcrypt/argon2/scrypt -- **tidak pernah** MD5/SHA1/plaintext.
- Session/token: masa berlaku jelas, refresh token dirotasi, invalidasi saat logout/ganti password/reset akses.
- **Cek IDOR di setiap endpoint**: apakah kode memvalidasi bahwa resource yang diminta benar-benar milik user/tenant yang login, bukan cuma "apakah user sudah login"?
- Baca `references/auth.md` untuk pattern kode dan contoh kasus IDOR.

### 2. Isolasi Multi-Tenant
- `tenant_id` **tidak boleh** diambil dari input client (body/query/header yang bisa dimanipulasi) -- harus dari session/JWT tervalidasi server-side.
- Setiap query database ke tabel yang mengandung data tenant harus difilter `tenant_id`, idealnya diperkuat dengan Row-Level Security (RLS) di level database, bukan cuma di level aplikasi.
- Baca `references/multi-tenant.md` untuk contoh RLS Postgres dan anti-pattern umum.

### 3. API Security
- Rate limiting per endpoint & per tenant/user.
- Validasi input pakai schema validation (zod/joi/pydantic/dll) di server, bukan cuma di frontend.
- Cek CORS, jangan `*` untuk endpoint yang butuh kredensial.
- Baca `references/api-security.md`.

### 4. Proteksi Data
- TLS minimal 1.2 (idealnya 1.3) untuk semua koneksi eksternal.
- Data sensitif (PII, payment) dienkripsi at-rest; kartu kredit jangan disimpan sendiri -- serahkan ke provider tersertifikasi (Stripe/Midtrans/dll dengan tokenization).
- Secrets (API key, DB credential) **tidak boleh** hardcoded atau commit ke repo -- pakai env var + secrets manager (Vault, AWS Secrets Manager, dll).
- Baca `references/data-protection.md`.

### 5. Infrastruktur
- Least privilege untuk IAM role/service account.
- Dependency discan otomatis (Dependabot/Snyk) dan dipatch rutin.
- Baca `references/infrastructure.md`.

### 6. Logging & Monitoring
- Audit log untuk aksi sensitif: login, perubahan permission, akses/ubah data lintas tenant.
- **Jangan log data sensitif** (password, token, PII) dalam bentuk plaintext.
- Ada alerting untuk anomali (login lokasi aneh, spike request, brute force).
- Baca `references/logging-monitoring.md`.

### 7. Proses & Kepatuhan
- Security review sebelum rilis fitur yang menyentuh data lintas tenant.
- Pentest berkala + incident response plan yang jelas.
- Kalau target enterprise: mulai siapkan SOC 2 / ISO 27001 sejak awal (prosesnya panjang).
- Baca `references/process-compliance.md`.

## Format Laporan (Mode Review/Audit)

Saat diminta mereview/audit, sajikan temuan dengan format ini per domain yang relevan (skip domain yang tidak relevan dengan kode yang direview):

```
## [Nama Domain]
- ✅ Sudah baik: ...
- ⚠️ Perlu diperbaiki: ... (jelaskan risiko + lokasi kode/file)
- 🔴 Kritis: ... (jelaskan risiko + lokasi kode/file + rekomendasi perbaikan konkret)
```

Akhiri laporan dengan ringkasan prioritas: item 🔴 Kritis harus disebutkan pertama dan ditegaskan sebagai blocker sebelum rilis.

## Batasan Skill Ini

- Skill ini membantu *code-level & architectural review*, bukan pengganti pentest profesional atau automated vulnerability scanner sungguhan.
- Untuk kode yang berpotensi jadi malware/exploit (bukan defensive review), tetap ikuti kebijakan Claude yang berlaku -- skill ini untuk **mengamankan**, bukan membuat exploit.
