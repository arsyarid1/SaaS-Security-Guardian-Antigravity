# API Security

## Rate Limiting

Contoh dengan `express-rate-limit`:
```js
import rateLimit from 'express-rate-limit';

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 menit
  max: 5, // maksimal 5 percobaan login per IP
  message: 'Terlalu banyak percobaan login, coba lagi nanti.',
});
app.post('/api/login', loginLimiter, loginHandler);

// Rate limit lebih longgar untuk endpoint umum, tapi tetap per tenant/user
const apiLimiter = rateLimit({
  windowMs: 60 * 1000,
  max: 100,
  keyGenerator: (req) => req.user?.tenant_id || req.ip,
});
app.use('/api/', apiLimiter);
```

## Validasi Input (Schema Validation)

**Rentan (tidak ada validasi, langsung ke database):**
```js
app.post('/api/users', async (req, res) => {
  await db.users.create(req.body); // bisa inject field arbitrary, tipe salah, dll
});
```

**Aman:**
```js
import { z } from 'zod';

const createUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  role: z.enum(['member', 'admin']),
});

app.post('/api/users', async (req, res) => {
  const parsed = createUserSchema.safeParse(req.body);
  if (!parsed.success) {
    return res.status(400).json({ error: parsed.error.flatten() });
  }
  await db.users.create(parsed.data);
});
```

## SQL Injection

Selalu gunakan parameterized query / ORM, jangan concatenate string:

**Rentan:**
```js
db.query(`SELECT * FROM users WHERE email = '${email}'`);
```

**Aman:**
```js
db.query('SELECT * FROM users WHERE email = $1', [email]);
```

## CORS

```js
import cors from 'cors';

// Jangan pakai origin: '*' kalau endpoint butuh credential/cookie
app.use(cors({
  origin: ['https://app.namadomainkamu.com'],
  credentials: true,
}));
```

## Checklist Review

- [ ] Apakah endpoint publik (terutama login/register/reset password) punya rate limiting?
- [ ] Apakah setiap endpoint yang menerima body/query divalidasi dengan schema di server?
- [ ] Apakah ada raw SQL string concatenation dari input user?
- [ ] Apakah konfigurasi CORS terlalu longgar untuk endpoint yang butuh kredensial?
