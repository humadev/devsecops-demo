# ticket-pulse-devsecops-demo

Proyek demonstrasi perkuliahan **DevSecOps** berbasis **Node.js (ESM)** untuk aplikasi **Ticket Pulse** (Sistem Reservasi Tiket Event). Proyek ini dirancang agar dosen dapat mendemonstrasikan secara langsung di depan kelas bagaimana 4 lapisan pengamanan otomatis bekerja di **GitHub Actions** sebelum kode atau container image lolos ke tahap rilis.

---

## Arsitektur 4 Lapisan DevSecOps

Pipeline pada [`.github/workflows/devsecops.yml`](file:///Users/humaprathama/development/teaching-material/devops-12-devsecops/.github/workflows/devsecops.yml) membagi pemeriksaan keamanan ke dalam 3 job yang mencakup 4 lapisan:

```
  git push (branch: main)
         │
         ├──► [Job 1: secret-and-iac-audit]
         │       ├── Lapisan 1: Gitleaks (fetch-depth: 0) -> scan seluruh riwayat komit
         │       └── Lapisan 3: Trivy Config (`trivy config .`) -> Dockerfile & Terraform
         │
         ├──► [Job 2: dependency-audit]
         │       └── Lapisan 2: `npm --prefix backend audit --omit=dev --audit-level=high`
         │
         ▼ (needs: [secret-and-iac-audit, dependency-audit])
      [Job 3: container-security-gate]
         └── Lapisan 4: `docker build` + Trivy Image Gate (`CRITICAL,HIGH`, `exit-code: 1`)
                        + unggah laporan SARIF (`if: always()`)
```

| Lapisan                      | Job GitHub Actions        | Tool / Perintah                                              | Tujuan Demonstrasi                                                                                                             |
| :--------------------------- | :------------------------ | :----------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| **1. Secret Scanning**       | `secret-and-iac-audit`    | `gitleaks/gitleaks-action@v2` (`fetch-depth: 0`)             | Membuktikan rahasia yang sudah dihapus di `HEAD` tetap terdeteksi pada riwayat Git (Commit #2).                                |
| **2. Dependency Audit**      | `dependency-audit`        | `npm --prefix backend audit --omit=dev --audit-level=high`   | Memastikan dependensi produksi (`express`, `pg`) bebas CVE tingkat `HIGH` / `CRITICAL`.                                        |
| **3. Misconfiguration Scan** | `secret-and-iac-audit`    | `aquasecurity/trivy-action@0.28.0` (`scan-type: 'config'`)   | Mendeteksi container berjalan sebagai `root` (`AVD-DS-0002`) dan firewall membuka port `5432` ke `0.0.0.0/0` (`AVD-DIG-0001`). |
| **4. Container Image Gate**  | `container-security-gate` | `aquasecurity/trivy-action@0.28.0` (`exit-code: '1'`, SARIF) | Memblokir image Docker lokal dengan CVE `CRITICAL`/`HIGH` dan menyimpan laporan SARIF.                                         |

---

## Struktur Proyek

```text
.
├── .github/
│   └── workflows/
│       └── devsecops.yml           # Pipeline 4 lapisan DevSecOps (3 jobs)
├── .gitignore                      # Mengabaikan node_modules/, .env, *.sarif
├── README.md
├── backend/
│   ├── Dockerfile                  # Versi awal tanpa USER node (sengaja rentan untuk demo)
│   ├── package.json                # Node.js ESM + express ^4.19.2 + pg ^8.11.5
│   └── src/
│       ├── config/
│       │   └── db.js               # Pool PostgreSQL dari process.env.DATABASE_URL
│       └── server.js               # REST API: GET /healthz & GET /api/tickets
├── infra/
│   └── terraform/
│       └── security.tf             # Firewall DigitalOcean membuka port 5432 ke 0.0.0.0/0 (sengaja rentan)
└── scripts/
    └── setup-demo-history.sh       # Pembentuk 4 komit otomatis untuk demo riwayat Git
```

---

## Menjalankan Aplikasi Secara Lokal

### 1. Instalasi Dependensi & Audit Lokal

```bash
npm --prefix backend install
npm --prefix backend audit --omit=dev --audit-level=high
```

### 2. Menjalankan Server API

Tanpa `DATABASE_URL`, service tetap dapat berjalan dalam mode **demo fallback** (katalog tiket in-memory) sehingga mudah diuji di kelas tanpa harus menyalakan database PostgreSQL terlebih dahulu:

```bash
npm --prefix backend start
```

Untuk menguji dengan PostgreSQL nyata, berikan `DATABASE_URL` melalui environment variable (tanpa menyimpan password di kode sumber):

```bash
DATABASE_URL="postgres://appuser:password_anda@localhost:5432/tickets" npm --prefix backend start
```

### 3. Menguji Endpoint

```bash
curl -s http://localhost:3000/healthz
curl -s http://localhost:3000/api/tickets
```

Contoh respons `GET /healthz`:

```json
{
  "status": "ok",
  "service": "ticket-pulse-api",
  "version": "1.0.0",
  "database": {
    "configured": false,
    "status": "fallback-in-memory"
  },
  "timestamp": "2026-12-16T00:00:00.000Z"
}
```

---

## Persiapan Demo Multi-Komit Sebelum Perkuliahan

Jalankan skrip berikut untuk menginisialisasi repositori Git lokal dengan 4 komit berurutan:

```bash
chmod +x scripts/setup-demo-history.sh
./scripts/setup-demo-history.sh
```

_(Gunakan `./scripts/setup-demo-history.sh --force` jika ingin menghapus `.git` lama dan mengulang skenario dari awal.)_

Skrip akan membentuk 4 komit berikut pada branch `main`:

1. **`feat: initialize ticket-pulse event service`** — Menambahkan kerangka awal proyek, `package-lock.json`, dan `backend/src/server.js`.
2. **`chore: add temporary database connection config`** — Secara sengaja menyisipkan file `backend/.env.backup` berisi kredensial PostgreSQL dan AWS sintetis.
3. **`chore: remove temporary env backup file`** — Menghapus `backend/.env.backup` dengan `git rm` (simulasi developer mengira rahasia sudah aman karena file tidak lagi ada di `HEAD`).
4. **`ci(security): add devsecops security gate workflow`** — Menambahkan `db.js`, `Dockerfile`, `security.tf`, dan `.github/workflows/devsecops.yml`.

> **Penting untuk Dosen:** Jangan menjalankan `git add scripts/setup-demo-history.sh` ke repositori demo yang di-push ke GitHub, karena skrip tersebut berisi string kredensial sintetis pembangkit `backend/.env.backup`. Biarkan skrip tersebut tidak terlacak (_untracked_) secara lokal agar Gitleaks hanya menyoroti file yang sudah dihapus pada Commit #2.

---

## Panduan Demonstrasi di Depan Kelas

### Babak 1: Membongkar Kebocoran Rahasia di Riwayat Multi-Komit (Gitleaks) — 7 Menit

**Korelasi Slide:** Slide 5, 6, dan 16.

1. **Tunjukkan Kondisi Direktori Kerja di VS Code:**
   - Buka panel Explorer VS Code dan tunjukkan kepada mahasiswa bahwa **tidak ada file `.env.backup`** di folder proyek saat ini.
   - Jalankan `git log --oneline` di terminal untuk menunjukkan 4 riwayat komit (`Commit 2` menambahkan `.env.backup`, dan `Commit 3` sudah menghapusnya dengan `git rm`).
2. **Buka Tab GitHub Actions di Browser:**
   - Klik log **Gitleaks Secret Detection** yang berwarna merah.
   - Tunjukkan bahwa Gitleaks berhasil menangkap `AWS_SECRET_ACCESS_KEY` dan `DATABASE_URL` yang tersembunyi di **Commit #2** meskipun file-nya sudah dihapus pada **Commit #3**.
3. **Narasi Penjelasan ke Mahasiswa:**
   > _"Lihat teman-teman, di folder proyek kita sekarang file `.env.backup` sudah tidak ada karena sudah dihapus pada komit ketiga. Tapi mengapa Gitleaks tetap memblokirnya? Karena Git menyimpan seluruh sejarah perubahan seperti mesin waktu (**immutable object store**), dan di `.github/workflows/devsecops.yml` kita memasang `fetch-depth: 0` sehingga Gitleaks memindai seluruh riwayat komit dari awal. Jika ini terjadi di proyek nyata, langkah pertama bukan sekadar menghapus file, melainkan **segera mengganti (revoke) password/token tersebut**."_
4. **Simulasi Pembersihan Riwayat & Cabang Baru:**
   Buat cabang baru yang bersih dari riwayat komit kotor untuk melanjutkan demonstrasi berikutnya:
   ```bash
   git checkout --orphan clean-main
   git add .
   git commit -m "feat: clean baseline without leaked credentials"
   git branch -M clean-main main
   git push -f origin main
   ```
   _(Catatan: Jelaskan kepada mahasiswa bahwa `git push -f` hanya dilakukan pada demo ini setelah kredensial lama di-revoke; pada alur PR tim, cukup lakukan `git rebase -i` / squash pada cabang fitur sebelum merge ke `main`.)_

---

### Babak 2: Mendeteksi Miskonfigurasi `Dockerfile` (`root`) & Terraform (`0.0.0.0/0`) — 6 Menit

**Korelasi Slide:** Slide 9 dan 16.

1. **Buka Tab GitHub Actions pada Run Terbaru:**
   - Kini langkah **Gitleaks Secret Scan** berubah menjadi **hijau ($\checkmark$)**!
   - Namun, langkah berikutnya—**Trivy IaC & Dockerfile Misconfiguration Scan** (`trivy config .`)—otomatis **gagal (merah)**!
2. **Bedah Temuan pada Log Trivy Config:**
   - Tunjukkan dua peringatan `HIGH / CRITICAL` di log:
     1. `backend/Dockerfile`: _Specify at least 1 USER command in Dockerfile with non-root user as argument_ (kontainer berjalan sebagai `root`).
     2. `infra/terraform/security.tf`: _Security group rule allows ingress from public internet (`0.0.0.0/0`) to port `5432`_.
3. **Narasi Penjelasan ke Mahasiswa:**
   > _"Perhatikan bagaimana `trivy config .` memeriksa arsitektur infrastruktur kita bahkan sebelum server atau kontainer dibuat. Ia menangkap dua kelalaian klasik: pertama, Dockerfile lupa diberi `USER node` sehingga aplikasi berjalan dengan hak akses `root`; kedua, aturan firewall Terraform membuka port database PostgreSQL `5432` ke seluruh internet (`0.0.0.0/0`)."_
4. **Perbaikan (Remediation) via Pull Request:**
   Buat cabang fitur perbaikan:
   ```bash
   git checkout -b fix/harden-docker-and-terraform
   ```

   - Tambahkan `USER node` sebelum `CMD` di `backend/Dockerfile`.
   - Hapus blok `inbound_rule` port `5432` pada `infra/terraform/security.tf` (sisakan hanya port `22` dan `80`).
   - Commit, push, dan buka **Pull Request** ke `main`—tunjukkan bahwa `secret-and-iac-audit` kini **lulus hijau ($\checkmark$)**!

---

### Babak 3: Menguji _Dependency Audit_ (`npm audit`) & _Container Image CVE Gate_ (`trivy image`) — 10 Menit

**Korelasi Slide:** Slide 7, 8, 10, 11, dan 18.

1. **Demonstrasi Blokir Dependency Rentan (`npm audit`):**
   - Pada cabang PR yang sama, suntikkan versi pustaka lawas yang memiliki kerentanan publik (misalnya `lodash@4.17.15` atau `axios@0.21.1`) ke `backend/package.json`:
     ```bash
     npm --prefix backend install axios@0.21.1 --save-exact
     git add backend/package.json backend/package-lock.json
     git commit -m "feat(http): add axios client library"
     git push
     ```
   - Buka halaman **Pull Request** di GitHub: Tunjukkan bahwa job `dependency-audit` langsung memblokir PR karena `npm audit --omit=dev --audit-level=high` menemukan kerentanan `HIGH/CRITICAL` (_SSRF / ReDoS_) pada `axios@0.21.1`.
   - Perbaiki dengan memperbarui ke versi aman (`npm --prefix backend install axios@latest`), lalu commit & push.
2. **Demonstrasi Blokir Container Image CVE Gate (`trivy image`):**
   - Ubah baris pertama `backend/Dockerfile` menjadi _base image_ Debian lawas yang penuh kerentanan:
     `FROM node:18.12.0-bullseye`
   - Commit dan push perubahan tersebut ke PR:
     ```bash
     git add backend/Dockerfile
     git commit -m "chore(docker): test legacy bullseye base image"
     git push
     ```
   - Buka log job **`container-security-gate`**:
     - Tunjukkan tabel Trivy yang mendeteksi puluhan kerentanan `HIGH` dan `CRITICAL` pada paket OS di dalam image `node:18.12.0-bullseye`.
     - Tunjukkan bahwa berkat parameter **`exit-code: '1'`**, job ini berhenti dengan status gagal dan mencegah image cacat dipublikasikan ke registry.
3. **Pemulihan Akhir & Green Merge:**
   - Kembalikan baris pertama `backend/Dockerfile` ke `FROM node:20-alpine`, commit, dan push.
   - Tunjukkan di halaman **Pull Request** bahwa seluruh ketiga gerbang keamanan (`secret-and-iac-audit`, `dependency-audit`, dan `container-security-gate`) kini **berwarna hijau ($\checkmark$)** dan siap di-_Squash and merge_ ke `main`.
