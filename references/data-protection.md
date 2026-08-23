# Proteksi Data

## Secrets Management

**Rentan (hardcoded di kode / commit ke repo):**
```js
const stripeKey = 'sk_live_abc123...'; // JANGAN, apalagi kalau ini commit ke git
```

**Aman:**
```js
const stripeKey = process.env.STRIPE_SECRET_KEY;
```

- Simpan `.env` di `.gitignore`, jangan pernah commit.
- Untuk production, gunakan secrets manager (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager) alih-alih env file biasa jika memungkinkan.
- Rotasi secret secara berkala, terutama setelah ada anggota tim yang keluar atau kebocoran terduga.
- Kalau menemukan secret ter-commit di git history, secret itu harus dianggap **bocor permanen** -- revoke dan generate baru, jangan cuma dihapus dari commit terbaru.

## Enkripsi

- **In-transit**: TLS 1.2 minimal, idealnya 1.3. Redirect semua HTTP ke HTTPS.
- **At-rest**: aktifkan encryption at-rest di level database/storage (mis. RDS encryption, S3 SSE).
- **Field-level encryption** untuk data super sensitif (mis. nomor identitas) bisa ditambahkan di atas encryption at-rest sebagai defense-in-depth.

## Data Pembayaran

Jangan pernah simpan nomor kartu kredit mentah sendiri (PCI-DSS compliance sangat berat). Gunakan provider tersertifikasi:
- Stripe / Midtrans / Xendit dengan tokenization -- simpan token, bukan nomor kartu.
```js
// Contoh alur: frontend tokenize kartu langsung ke Stripe,
// backend hanya terima token, tidak pernah melihat nomor kartu asli.
const paymentIntent = await stripe.paymentIntents.create({
  amount, currency: 'idr', payment_method: token,
});
```

## PII (Personally Identifiable Information)

- Minimalkan data yang disimpan -- kalau tidak perlu, jangan simpan.
- Terapkan retention policy (hapus data setelah periode tertentu jika sudah tidak dibutuhkan, sesuai regulasi seperti UU PDP di Indonesia).
- Kalau ada fitur "hapus akun", pastikan benar-benar menghapus/anonimkan PII, bukan cuma soft-delete flag.

## Checklist Review

- [ ] Apakah ada secret/API key hardcoded di kode atau file yang ter-commit?
- [ ] Apakah semua traffic dipaksa HTTPS?
- [ ] Apakah nomor kartu kredit disimpan sendiri di database (harusnya tidak, selalu via provider)?
- [ ] Apakah ada logging yang tidak sengaja menyimpan PII/password/token dalam plaintext?
