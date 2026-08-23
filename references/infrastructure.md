# Infrastruktur

## Least Privilege IAM

**Rentan:**
```json
{
  "Effect": "Allow",
  "Action": "*",
  "Resource": "*"
}
```

**Aman (spesifik sesuai kebutuhan service):**
```json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::app-uploads-bucket/*"
}
```

- Service account/API key untuk satu service jangan diberi akses ke resource service lain.
- Review IAM policy secara berkala, hapus yang tidak terpakai.

## Dependency Scanning

- Aktifkan Dependabot (GitHub) atau Snyk untuk scan otomatis kerentanan di `package.json`/`requirements.txt`/dll.
- Masukkan sebagai CI/CD gate: build gagal kalau ada kerentanan **critical/high** yang belum dipatch.
```yaml
# contoh GitHub Actions
- name: Audit dependencies
  run: npm audit --audit-level=high
```

## Container & Deployment

- Jangan jalankan container sebagai root kalau tidak perlu.
- Scan image Docker untuk kerentanan (Trivy, Grype) sebelum deploy.
- Pisahkan environment (dev/staging/production) dengan credential yang benar-benar berbeda -- jangan pernah pakai kredensial production di staging/dev.

## Network

- Database tidak boleh exposed langsung ke internet -- taruh di private subnet, akses hanya lewat VPC/bastion/application layer.
- Gunakan WAF (Web Application Firewall) di depan aplikasi untuk mitigasi serangan umum (SQLi, XSS pattern, bot traffic).

## Checklist Review

- [ ] Apakah ada IAM role/policy dengan wildcard (`*`) yang tidak perlu?
- [ ] Apakah dependency scanning berjalan otomatis di CI/CD?
- [ ] Apakah database bisa diakses langsung dari internet publik?
- [ ] Apakah credential production terpisah total dari staging/dev?
