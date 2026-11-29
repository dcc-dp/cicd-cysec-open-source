# 🛡️ DCC Core DevSecOps & Monitoring Pipelines

Pusat orkestrasi *Reusable GitHub Actions Workflows* terstandarisasi untuk organisasi. Repositori ini menyediakan modul modular untuk pemantauan status CI/CD, audit keamanan otomatis (*vulnerability scanning*), dan pengiriman alert terstruktur ke Discord.

---

## Kontributor

Terima kasih kepada seluruh kontributor yang telah membantu mengembangkan ekosistem DevSecOps ini:

<!-- readme: collaborators,contributors -start -->
<table>
	<tbody>
		<tr>
            <td align="center">
                <a href="https://github.com/dayattt111">
                    <img src="https://avatars.githubusercontent.com/u/144255390?v=4" width="60;" alt="dayattt111"/>
                    <br />
                    <sub><b>Muhammad Amin Hidayat</b></sub>
                </a>
            </td>
		</tr>
	<tbody>
</table>
<!-- readme: collaborators,contributors -end -->
## Kanal Monitoring Discord

---

Notifikasi dan log aktivitas GitHub dipisahkan ke dalam 4 kanal terstruktur di server Discord organisasi pada kategori **GITHUB DEV DCC**:

| Nama Kanal | Fungsi dan Deskripsi |
| :--- | :--- |
| `#git-feed` | Menampilkan log event push commit, merge branch, dan pull request secara real-time dari GitHub Webhook. |
| `#git-releases` | Menampilkan informasi publikasi versi rilis aplikasi, milestone, dan tag baru. |
| `#git-ops-audit` | Menampilkan log audit sistem, aktivitas operasional runner, dan perubahan konfigurasi infrastruktur. |
| `#git-ci-alerts` | Menampilkan embed status terpadu Reusable Workflow (hasil build/test aplikasi serta alert kegagalan audit keamanan Trivy). |

---

### Akses Kanal Khusus
Kategori ini dikonfigurasi secara private untuk mencegah spam dan menjaga keamanan data internal. Anggota tim atau kontributor yang membutuhkan akses monitoring dapat menghubungi administrator organisasi untuk meminta penambahan role **GitHub Dev** pada akun Discord masing-masing.

---

## Arsitektur

Repositori ini menggunakan pendekatan **Hub-and-Spoke**:
* **Core Hub (`cicd-cysec-open-source`):** Menyimpan engine pemindai, template alert, dan orkestrator.
* **Client Spokes (Repo Proyek):** Cukup memanggil satu pintu utama `core-dcc.yml` tanpa perlu mengonfigurasi ulang scanner atau integrasi Discord.

```text
cicd-cysec-open-source/
└── .github/
    └── workflows/
        ├── core-dcc.yml          # Entrypoint / Orchestrator utama
        ├── notify-discord.yml    # Modul pengirim status build/test ke Discord
        └── scan-trivy.yml        # Modul pemindai celah keamanan (Trivy)	
```
Architecture :
```
┌────────────────────────────────────────────────────────┐
│             Repo Proyek (Caller Repos)                 │
│      (Cukup pasang 1 file .github/workflows/ci.yml)    │
│  - Jalankan test/build lokal sesuai bahasa             │
│  - Panggil 'core-pipeline.yml' dari repo pusat         │
└──────────────────────────┬─────────────────────────────┘
                           │ uses: dcc-dp/cicd-cysec-open-source
                           ▼
┌────────────────────────────────────────────────────────┐
│            Repo Pusat (cicd-cysec-open-source)         │
│          File: .github/workflows/core-pipeline.yml     │
│  1. SAST & Celah Dependensi (Trivy)                    │
│  2. Deteksi Kebocoran API Key/Secret (Gitleaks)        │
│  3. Notifikasi Status Terpadu ke Discord               │
└────────────────────────────────────────────────────────┘
```

## To add with Any Project Repo :

```
name: Project CI & Security Audit

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  # 1. Jalankan testing aplikasi lokal (sesuai stack proyek)
  test-suite:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run App Tests
        run: |
          echo "Menjalankan unit test proyek..."

  # 2. Panggil Core DCC Pipeline Engine
  dcc-pipeline:
    needs: test-suite
    if: always()
    uses: dcc-dp/cicd-cysec-open-source/.github/workflows/core-dcc.yml@main
    with:
      job_status: ${{ needs.test-suite.result }}
      job_title: "My Project CI"
      enable_notify: true
      enable_security_scan: true
    secrets:
      DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK_CI }}
```


## Panduan Kontribusi (Menambahkan Modul Baru)
Kami menyambut kontribusi internal untuk memperkaya kemampuan audit dan otomasi pipeline ini.

Langkah Menambahkan Engine / Fitur Baru:
Fork atau Buat Branch Baru:
`git checkout -b feat/tambah-modul-gitleaks`
Buat File Modul Baru di `.github/workflows/`:
Buat file modular baru (misal: `scan-gitleaks.yml`) dengan trigger on: workflow_call:

```
YAML
name: Module - Gitleaks Secret Scanner

on:
  workflow_call:
    secrets:
      DISCORD_WEBHOOK:
        required: true

jobs:
  leak-detect:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: gitleaks/gitleaks-action@v2
      - name: Alert on Leak
        if: failure()
        uses: sarisia/actions-status-discord@v1
        with:
          webhook: ${{ secrets.DISCORD_WEBHOOK }}
          status: ${{ job.status }}
          title: "🚨 Secret Leak Detected: ${{ github.repository }}"
Daftarkan Modul ke Orkestrator (core-dcc.yml):

Tambahkan parameter toggle di bagian inputs:

YAML
enable_secret_scan:
  description: "Aktifkan Gitleaks Scanner"
  required: false
  type: boolean
  default: false
Tambahkan job pemanggil di bagian jobs:

YAML
trigger-secret-scan:
  if: inputs.enable_secret_scan
  uses: dcc-dp/cicd-cysec-open-source/.github/workflows/scan-gitleaks.yml@main
  secrets:
    DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK }}
```

Buat Pull Request (PR):
Push branch Anda dan buat PR ke branch main.
Tunggu review dari maintainer sebelum di-merge

made by [Dayaa](https://github.com/dayattt111)
