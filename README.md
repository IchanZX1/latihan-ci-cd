# Latihan CI/CD — Standarisasi Coding

![CI - Code Quality](https://github.com/IchanZX1/latihan-ci-cd/actions/workflows/ci.yml/badge.svg)

## Deskripsi

Project latihan Automasi dan CI/CD (Pertemuan 12) yang menerapkan:

- **Latihan 1** — pre-commit hook (`ruff`, `ruff-format`) yang memblokir commit dengan kode tidak standar.
- **Latihan 2** — pipeline GitHub Actions (lint, format check, test) dan branch protection pada `main`.
- **Latihan 3 & Tugas Akhir** — coverage gate minimal 80% pada workflow, pull request yang gagal lalu diperbaiki, dan dokumentasi.

Modul: `main.py` berisi fungsi `tambah(a, b)` dan `kurang(a, b)`. Test: `test_main.py`.

## Cara Menjalankan Lint dan Test Secara Lokal

Prasyarat: Python 3.11+ (diuji pada Python 3.13.14) dan Git.

```bash
python -m venv venv
source venv/bin/activate        # Windows (PowerShell): venv\Scripts\Activate.ps1
                                # Windows (cmd):        venv\Scripts\activate.bat
pip install -r requirements.txt
pre-commit install
```

Menjalankan pemeriksaan standar:

```bash
# Lint
ruff check .

# Format check
black --check .

# Test dengan coverage gate 80%
pytest --cov=main --cov-report=term-missing --cov-fail-under=80

# Semua hook pre-commit untuk seluruh file
pre-commit run --all-files
```

## Ringkasan Pipeline CI

Workflow `.github/workflows/ci.yml` (`CI - Code Quality`) berjalan pada `push` ke `main` dan setiap `pull_request` ke `main`. Job `quality` menjalankan langkah berikut pada `ubuntu-latest`:

| No | Langkah | Perintah |
|---|---|---|
| 1 | Checkout code | `actions/checkout@v4` |
| 2 | Setup Python 3.11 + cache pip | `actions/setup-python@v5` |
| 3 | Install dependencies | `pip install -r requirements.txt` |
| 4 | Lint (Ruff) | `ruff check .` |
| 5 | Format Check (Black) | `black --check .` |
| 6 | Run Tests with Coverage | `pytest --cov=main --cov-report=xml --cov-report=term-missing --cov-fail-under=80` |
| 7 | Upload coverage artifact | `actions/upload-artifact@v4` (`coverage.xml`) |

Pipeline bersifat *fail fast*: jika lint atau format gagal, langkah test tidak dijalankan.

## Threshold Coverage

- Ambang batas: **80%** diukur pada modul sumber `main.py` (`--cov=main`), ditetapkan langsung di workflow dengan `--cov-fail-under=80`.
- File test (`test_main.py`) tidak dihitung agar angka coverage tidak menggelembung.
- Coverage saat ini: **100%** (2 statement, 2 test lulus).
- Bukti gate bekerja: PR dengan fungsi `kurang()` tanpa test hanya mencapai 75% sehingga pipeline gagal; setelah `test_kurang()` ditambahkan, coverage 100% dan pipeline hijau.
- Integrasi Codecov bersifat opsional dan belum diaktifkan karena memerlukan akun/token; `coverage.xml` tetap dihasilkan dan diunggah sebagai artifact.

## Pre-commit Hook

`.pre-commit-config.yaml` memakai `astral-sh/ruff-pre-commit` rev `v0.1.6` dengan hook `ruff` (`--fix`) dan `ruff-format`. Hook dipasang dengan `pre-commit install`.

- Commit dengan kode tidak rapi (import tidak terpakai, variabel tidak terpakai, spasi salah) **gagal** dan file dimodifikasi otomatis oleh hook.
- Setelah pelanggaran diperbaiki dan file di-stage ulang, commit berhasil.

## Branch Protection

Branch `main` dilindungi dengan aturan:

- Wajib pull request sebelum merge (`required_pull_request_reviews`).
- Wajib status check `quality` lulus (`required_status_checks`, strict / branch harus up to date).
- `enforce_admins` aktif, force push dan penghapusan branch dilarang.
- Percobaan `git push origin main` langsung ditolak GitHub dengan pesan `GH006: Protected branch update failed`.

Pull request yang gagal check tidak dapat di-merge; tombol merge terblokir sampai pipeline hijau.

## Hasil Latihan

| Tahap | Hasil |
|---|---|
| Pre-commit hook | Commit kode tidak standar gagal; setelah diperbaiki commit lulus |
| PR #1 (`fitur-rusak`) | Gagal pada Format Check (Black); setelah `black .` di-push, hijau dan di-merge |
| Coverage gate | PR #2 (`tugas-akhir`) gagal pada Run Tests with Coverage (75% < 80%) |
| Perbaikan | `test_kurang` ditambahkan; coverage 100%; pipeline hijau dan PR #2 di-merge |
| Pipeline akhir `main` | Lint, format, 2 test lulus, coverage 100%, artifact `coverage.xml` terunggah |

## Struktur Proyek

```text
latihan-ci-cd/
├── .github/workflows/ci.yml   # workflow CI - Code Quality
├── .pre-commit-config.yaml    # hook ruff dan ruff-format
├── .gitignore
├── main.py                    # fungsi tambah dan kurang
├── test_main.py               # unit test pytest
├── pyproject.toml             # konfigurasi ruff dan black
├── requirements.txt           # versi tools yang di-pin
└── README.md
```
