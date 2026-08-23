# Isolasi Multi-Tenant

Ini adalah jantung dari keamanan SaaS. Kebocoran data lintas tenant adalah salah satu insiden paling merusak reputasi.

## Anti-Pattern: Percaya tenant_id dari Client

**Rentan:**
```js
app.get('/api/orders', requireAuth, async (req, res) => {
  const tenantId = req.query.tenant_id; // BAHAYA: bisa diubah user!
  const orders = await db.orders.find({ tenant_id: tenantId });
  res.json(orders);
});
```

**Aman:**
```js
app.get('/api/orders', requireAuth, async (req, res) => {
  const tenantId = req.user.tenant_id; // dari session/JWT tervalidasi
  const orders = await db.orders.find({ tenant_id: tenantId });
  res.json(orders);
});
```

## Row-Level Security (RLS) di Postgres

RLS memberi lapisan proteksi tambahan di level database, jadi walau ada bug di kode aplikasi, kebocoran lintas tenant tetap dicegah.

```sql
-- Aktifkan RLS di tabel
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Buat policy: user hanya bisa lihat baris dengan tenant_id miliknya
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
```

Lalu di aplikasi, set context sebelum query:
```js
await db.query('SET app.current_tenant_id = $1', [req.user.tenant_id]);
const orders = await db.query('SELECT * FROM orders'); // otomatis terfilter oleh RLS
```

## Strategi Isolasi Data (pilih sesuai skala & compliance)

1. **Shared database, shared schema + tenant_id column** -- termurah, butuh disiplin ketat di setiap query + RLS sebagai safety net.
2. **Shared database, schema per tenant** -- isolasi lebih kuat, kompleksitas migrasi meningkat.
3. **Database per tenant** -- isolasi terkuat, cocok untuk enterprise/compliance ketat (mis. healthcare, finance), tapi mahal & kompleks di skala besar.

## Checklist Review

- [ ] Apakah ada satu pun endpoint yang menerima `tenant_id`/`organization_id` dari body/query/header tanpa validasi silang ke session?
- [ ] Apakah RLS aktif di tabel-tabel sensitif (kalau pakai Postgres)?
- [ ] Apakah ada test otomatis yang memverifikasi isolasi tenant (mis. integration test "tenant A query, hasil tidak boleh mengandung data tenant B")?
- [ ] Apakah background job/cron yang memproses data lintas tenant tetap menghormati batas tenant (tidak accidental loop semua data tanpa filter)?
