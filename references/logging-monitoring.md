# Logging & Monitoring

## Audit Log untuk Aksi Sensitif

Wajib dicatat minimal:
- Login (berhasil & gagal), termasuk IP dan user agent.
- Perubahan permission/role user.
- Akses atau perubahan data lintas tenant (mis. admin melihat data tenant lain untuk support).
- Perubahan billing/payment.

```js
async function auditLog(event) {
  await db.audit_logs.create({
    tenant_id: event.tenantId,
    actor_id: event.actorId,
    action: event.action, // mis. 'user.role_changed'
    target: event.target,
    ip: event.ip,
    timestamp: new Date(),
  });
}
```

## Jangan Log Data Sensitif

**Rentan:**
```js
logger.info(`Login attempt: email=${email} password=${password}`); // JANGAN
```

**Aman:**
```js
logger.info(`Login attempt: email=${email}`); // tanpa password/token
```

- Masking otomatis untuk field sensitif di logging library kalau tersedia (mis. `pino` redact).
```js
const logger = pino({
  redact: ['req.headers.authorization', 'body.password', 'body.token'],
});
```

## Alerting untuk Anomali

Contoh trigger yang sebaiknya diberi alert:
- Login berhasil dari lokasi/negara yang tidak biasa untuk user tersebut.
- Spike request dari satu IP/user dalam waktu singkat (indikasi brute force/scraping).
- Percobaan akses resource di luar tenant sendiri (indikasi eksploitasi IDOR).
- Perubahan permission ke role admin secara tiba-tiba.

## Checklist Review

- [ ] Apakah aksi sensitif (login, ubah permission, akses lintas tenant) tercatat di audit log?
- [ ] Apakah ada password/token/PII yang ter-log dalam plaintext?
- [ ] Apakah ada mekanisme alerting untuk aktivitas mencurigakan?
