# SaaS Security Guardian

Skill AI agent untuk membantu membangun dan mereview aplikasi SaaS multi-tenant secara aman. Kompatibel dengan **Claude** (Claude Code, Claude.ai, Cowork) dan **Google Antigravity**.

Skill ini bukan scanner otomatis — ia bekerja sebagai *checklist & guardrail* yang dikonsultasikan agent setiap kali menulis atau mereview kode yang menyentuh area sensitif: autentikasi, isolasi tenant, API, database, payment, infrastruktur, dan logging.

## Kenapa Ini Dibuat

Kebocoran data paling umum di aplikasi SaaS bukan karena serangan canggih, tapi karena hal-hal dasar yang terlewat: IDOR (user A bisa akses data user B), `tenant_id` yang dipercaya begitu saja dari request client, secret yang ter-commit ke repo, atau password yang di-hash dengan algoritma lemah. Skill ini mengkodifikasi kesalahan-kesalahan umum tersebut jadi checklist yang otomatis dicek AI agent, bukan mengandalkan ingatan developer semata.

## Struktur

```
saas-security-guardian/
├── SKILL.md                        # Entry point: checklist inti 7 domain + format laporan
└── references/
    ├── auth.md                     # Hashing password, deteksi IDOR, session & MFA
    ├── multi-tenant.md             # Isolasi tenant, contoh RLS Postgres
    ├── api-security.md             # Rate limiting, validasi input, SQL injection, CORS
    ├── data-protection.md          # Secrets management, enkripsi, data payment/PII
    ├── infrastructure.md           # IAM least privilege, dependency scanning, container
    ├── logging-monitoring.md       # Audit log, masking data sensitif, alerting anomali
    └── process-compliance.md       # Security review, pentest, incident response, SOC 2
```

`SKILL.md` dibaca lebih dulu oleh agent untuk menentukan domain mana yang relevan dengan permintaan, lalu file di `references/` dibuka sesuai kebutuhan — jadi konteks yang dimuat tetap ringkas dan spesifik.

## Cara Install

### Claude (Claude Code / Claude.ai / Cowork)
Gunakan file `.skill` yang sudah dipaketkan, lalu import lewat menu skill di Claude, **atau** taruh folder ini langsung di direktori skills project kamu.

### Google Antigravity
Extract folder ini ke `.agents/skills/saas-security-guardian/` di root workspace kamu. Antigravity akan otomatis mendeteksi `SKILL.md` lewat frontmatter `name` dan `description`.

```bash
git clone <repo-ini> .agents/skills/saas-security-guardian
```

## Cara Kerja

Skill punya dua mode:

- **Mode Build** — saat kamu minta agent menulis fitur baru (endpoint, auth, query database), agent menerapkan guardrail dari checklist *sebelum* menulis kode, bukan sesudah.
- **Mode Review/Audit** — saat kamu minta agent mereview kode/PR, agent menjalankan checklist secara sistematis dan melaporkan temuan dengan format:

```
## [Nama Domain]
- ✅ Sudah baik: ...
- ⚠️ Perlu diperbaiki: ...
- 🔴 Kritis: ...
```

Temuan berlabel 🔴 Kritis (terutama IDOR, isolasi tenant, dan secret hardcoded) ditandai sebagai blocker sebelum rilis.

## Contoh Penggunaan

```
"Review endpoint /api/invoices/:id ini, apakah ada masalah keamanan?"
"Buatkan endpoint untuk update profil tenant, ikuti panduan security kita."
"Audit query database di file order.service.js ini untuk isolasi tenant."
```

## Batasan

- Bukan pengganti penetration testing profesional atau vulnerability scanner otomatis (Snyk, Burp Suite, dll) — gunakan sebagai lapisan pertama, bukan satu-satunya lapisan.
- Contoh kode di `references/` menggunakan Node.js/Postgres sebagai referensi utama; sesuaikan pattern-nya ke stack kamu (Django, Laravel, dll) — prinsip keamanannya tetap sama.
- Skill ini fokus pada *defensive review*, bukan untuk membuat exploit.

## Kontribusi

Kalau menemukan celah keamanan baru yang sering terjadi di SaaS kamu dan belum tercakup, tambahkan sebagai item checklist baru di `SKILL.md` dan detail teknisnya di file referensi yang sesuai (atau buat file referensi baru kalau domainnya belum ada).

## Lisensi

Gunakan dan modifikasi bebas sesuai kebutuhan internal tim/organisasi kamu.
