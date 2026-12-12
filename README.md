# UAS Keamanan dan Integritas Data: Mengirim Dokumen Rahasia

Repositori ini berisi implementasi proyek **UAS Keamanan dan Integritas Data (KID)** pada notebook [`UAS_KID_Notebook_ID.ipynb`](UAS_KID_Notebook_ID.ipynb), yang mencakup pengujian hash kriptografis, enkripsi simetris terautentikasi, tanda tangan digital, verifikator, paket dokumen terpadu, serta tantangan opsional (*blockchain* versi dokumen dan tanda tangan *post-quantum*).

## Identitas Kelompok

- **Kelompok:** Kelompok 7 (`KELOMPOK = "Kelompok_7"`)
- **Anggota:**
  1. **Kezia Afiya Aulia** — `25031554031`
  2. **Zahida Amanda Rahma** — `25031554033`
  3. **Thesalonica Alexandra** — `25031554084`

---

## Ringkasan Isi Notebook

| Bagian | Topik | Skenario Pengujian | Ringkasan Implementasi |
|---|---|---|---|
| **Persiapan** | Inisialisasi & File Uji | — | Membuat 3 file uji di folder `uas_kid/`: `dokumen.pdf`, `nilai.csv`, dan `surat.txt` |
| **Bagian A** | Hash SHA-256 | — | Fungsi `sidik_jari()` menghitung hash SHA-256 semua file uji dan mendemonstrasikan perubahan hash akibat ubah 1 huruf (`surat_ubah.txt`) |
| **Bagian B** | Enkripsi AES-GCM | Skenario 1 & 2 | Enkripsi/dekripsi AES-256-GCM (`12 byte nonce + ciphertext + tag`) ke format `*.enc` |
| **Bagian C** | Tanda Tangan Digital Ed25519 | — | Membuat pasangan kunci `kunci_privat.pem` (terenkripsi PKCS8) & `kunci_publik_Kelompok_7.pem`, serta menandatangani semua file uji (`*.sig`, 64 byte) |
| **Bagian D** | Verifikator | Skenario 3, 4, & 5 | Fungsi `verifikasi()` hanya memakai kunci publik `.pem` untuk memvalidasi keaslian dan keutuhan dokumen |
| **Bagian E** | Paket Dokumen | — | Fungsi `kirim_paket()` dan `buka_paket()` dengan urutan **Encrypt-then-Sign** dalam format `*.paket.json` |
| **Bagian F** | Ringkasan Hasil | Skenario 1–5 | Rekapitulasi hasil pengujian 5 skenario serangan dalam bentuk tabel |
| **Bagian G** | Kunci Publik untuk GitHub | — | Publikasi `uas_kid/kunci_publik_Kelompok_7.pem` sambil mengecualikan `kunci_privat.pem` dan `*.enc` di `.gitignore` |
| **Bagian H** | Kirim Laporan via OpenPGP | — | Panduan tanda tangan dan enkripsi laporan PDF menggunakan **Gpg4win / Kleopatra** untuk pengiriman email dosen |
| **Bagian I** | Challenge (Opsional) | — | **Challenge 1:** rantai blok versi dokumen (`laporan_v1.txt`–`laporan_v3.txt`); **Challenge 2:** tukar pesan Kleopatra; **Challenge 3:** benchmark **Ed25519** vs **ML-DSA-65** (*post-quantum*) |

---

## Hasil Uji Skenario Serangan (Bagian B, D, & F)

1. **Skenario 1 — Membaca file terenkripsi tanpa kunci:**
   Isi `surat.txt.enc` tampak sebagai byte acak; teks asli tidak terbaca.
2. **Skenario 2 — Mengubah 1 byte pada file terenkripsi (nonce, ciphertext, atau tag):**
   Dekripsi AES-GCM **gagal** dengan `InvalidTag` dan tidak mengeluarkan data rusak.
3. **Skenario 3 — Mengubah isi dokumen yang sudah ditandatangani (`surat_s3_ubah.txt`):**
   Verifikasi Ed25519 mengembalikan `valid = False` (`InvalidSignature`).
4. **Skenario 4 — Mengirim dokumen palsu atas nama kelompok (`surat_s4_penyerang.txt`):**
   Tanda tangan dari kunci penyerang ditolak oleh verifikator memakai kunci publik Kelompok 7 (`valid = False`, `InvalidSignature`).
5. **Skenario 5 — Mengubah dokumen lalu menghitung ulang hash (`nilai_s5.csv`):**
   Pemeriksaan hash SHA-256 biasa terkecoh (`True`), tetapi verifikasi tanda tangan Ed25519 tetap menolak (`False`).

### Uji Paket Dokumen (Bagian E)
- **Skema yang dipilih:** **Encrypt-then-Sign** (enkripsi AES-GCM terlebih dahulu pada plaintext, lalu tanda tangani `nonce + ciphertext + tag` dengan Ed25519).
- **Paket utuh (`surat.txt.paket.json`):** Terverifikasi sah, dekripsi berhasil, dan isi sama persis dengan file asli.
- **Paket diubah 1 byte (`surat_rusak.txt.paket.json`):** Ditolak sebelum dekripsi dengan `InvalidSignature`.

### Perbandingan Ed25519 vs ML-DSA-65 (Challenge 3)

| Algoritma | Ukuran Kunci Publik (Byte) | Ukuran Tanda Tangan (Byte) |
|---|---:|---:|
| **Ed25519** | 32 | 64 |
| **ML-DSA-65 (Post-Quantum)** | 1952 | 3309 |

*(Catatan: `dilithium-py` adalah implementasi Python murni untuk pembelajaran sehingga waktu eksekusinya lebih lambat dibanding implementasi C/native.)*

---

## Struktur Folder

```text
.
├── .gitignore
├── README.md
├── UAS_KID_Notebook_ID.ipynb
└── uas_kid/
    ├── dokumen.pdf
    ├── dokumen.pdf.sig
    ├── kunci_publik_Kelompok_7.pem
    ├── laporan_v1.txt
    ├── laporan_v2.txt
    ├── laporan_v3.txt
    ├── nilai.csv
    ├── nilai.csv.sha256
    ├── nilai.csv.sig
    ├── nilai_s5.csv
    ├── nilai_s5.csv.sha256
    ├── surat.txt
    ├── surat.txt.paket.json
    ├── surat.txt.sig
    ├── surat_rusak.txt.paket.json
    ├── surat_s3_ubah.txt
    ├── surat_s4_penyerang.txt
    ├── surat_s4_penyerang.txt.sig
    └── surat_ubah.txt
```

> **Catatan Keamanan:** File `uas_kid/kunci_privat.pem`, seluruh file terenkripsi `*.enc`, serta password kunci (`PASSWORD_KUNCI`) **tidak boleh** diunggah ke GitHub. File-file tersebut sudah dikecualikan melalui `.gitignore`.

---

## Cara Menjalankan

### Prasyarat
- Python 3.10+ (atau Google Colab)
- Pustaka Python yang digunakan di notebook:
  - `cryptography`
  - `dilithium-py`
  - `pandas`

### Menjalankan di Lokal
1. Buka `UAS_KID_Notebook_ID.ipynb` di Jupyter / VS Code (sel pertama akan menginstal `cryptography` dan `dilithium-py` secara otomatis melalui `%pip install -q cryptography dilithium-py`).
2. Jika ingin mengulang dari kondisi bersih agar `FILE_UJI` hanya berisi 3 file uji awal (`dokumen.pdf`, `nilai.csv`, `surat.txt`), hapus isi folder `uas_kid/` terlebih dahulu sebelum menjalankan seluruh sel secara berurutan dari atas ke bawah.

### Menjalankan di Google Colab
1. Unggah atau buka `UAS_KID_Notebook_ID.ipynb` di Google Colab.
2. Jalankan sel dari atas ke bawah secara berurutan; pada sel unggah PDF, unggah file PDF dokumen kelompok Anda.
3. Unduh `kunci_publik_Kelompok_7.pem` dari sel **Bagian G** untuk diunggah ke repositori GitHub kelompok.
