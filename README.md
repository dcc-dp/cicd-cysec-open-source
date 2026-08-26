# Testing Cycsec


To Setup workflows in Repo

```
name: Test & Build

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Masukkan step test/build sesuai stack repo ini
      - name: Run Build / Test
        run: |
          echo "Running tests for this stack..."

  # Panggil reusable workflow dari repo public pusat
  notify-discord:
    needs: build
    if: always()
    uses: NAMA_ORGANISASI_ANDA/ci-workflows/.github/workflows/notify-discord.yml@main
    with:
      job_status: ${{ needs.build.result }}
      job_title: "Build & Test Status"
    secrets:
      DISCORD_WEBHOOK: ${{ secrets.DISCORD_WEBHOOK_CI }}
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
