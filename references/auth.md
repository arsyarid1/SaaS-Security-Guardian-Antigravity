# Autentikasi & Otorisasi

## Password Hashing

**Salah (jangan pernah lakukan ini):**
```js
const hash = crypto.createHash('sha1').update(password).digest('hex');
```

**Benar:**
```js
import bcrypt from 'bcrypt';
const hash = await bcrypt.hash(password, 12); // cost factor >= 12
const isValid = await bcrypt.compare(inputPassword, storedHash);
```

Atau gunakan `argon2` (lebih baru, lebih tahan terhadap GPU cracking):
```js
import argon2 from 'argon2';
const hash = await argon2.hash(password);
```

## Deteksi IDOR (Insecure Direct Object Reference)

IDOR adalah bug paling umum di SaaS multi-tenant. Contoh kasus nyata:

**Rentan (hanya cek login, tidak cek kepemilikan):**
```js
app.get('/api/invoices/:id', requireAuth, async (req, res) => {
  const invoice = await db.invoices.findById(req.params.id);
  res.json(invoice); // user A bisa akses invoice user B hanya dengan ganti ID!
});
```

**Aman (validasi kepemilikan resource):**
```js
app.get('/api/invoices/:id', requireAuth, async (req, res) => {
  const invoice = await db.invoices.findOne({
    id: req.params.id,
    tenant_id: req.user.tenant_id, // dari session, BUKAN dari request
  });
  if (!invoice) return res.status(404).json({ error: 'Not found' });
  res.json(invoice);
});
```

Checklist saat review endpoint:
- [ ] Apakah endpoint menerima ID resource dari URL/body?
- [ ] Apakah query ke database memfilter berdasarkan `tenant_id`/`owner_id` milik user yang login?
- [ ] Apakah ada test case eksplisit "user A tidak bisa akses data user B"?

## Session & Token Management

- Access token berumur pendek (mis. 15 menit), refresh token lebih panjang tapi disimpan aman (httpOnly cookie, bukan localStorage untuk token sensitif).
- Saat logout: invalidasi token di server (blacklist/revoke), jangan hanya hapus di client.
- Saat ganti password: invalidasi semua session aktif lain.
- Rate limit endpoint login untuk mencegah brute force (lihat `api-security.md`).

## MFA

- Minimal wajib untuk role admin/owner tenant.
- Gunakan TOTP standar (compatible dengan Google Authenticator/Authy), simpan secret terenkripsi.
- Sediakan backup codes untuk recovery, jangan bikin user terkunci total.
