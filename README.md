# Portal Pengumpulan RKA TA 2027 — Bappelitbangda Kabupaten Teluk Bintuni

Landing page statis resmi untuk pengumpulan dokumen Rencana Kerja dan Anggaran (RKA) Perangkat Daerah Tahun Anggaran 2027, pemantauan progres pengumpulan, serta unduhan plafon anggaran dan arah penyusunan RKA 2027.

## Struktur Folder
```text
.
├── .nojekyll                                       # Menonaktifkan Jekyll agar GitHub Pages langsung menyajikan file statis
├── index.html                                      # Halaman utama landing page
├── styles.css                                      # Styling responsif (Desktop, Tablet, Mobile)
├── assets/
│   ├── bg-canvas.jpg                               # Latar gelombang & watermark lambang daerah
│   ├── favicon.png                                 # Ikon tab browser
│   └── logo-bintuni.png                            # Lambang Kabupaten Teluk Bintuni (transparan)
└── dokumen/
    ├── arah-penyusunan-rka-2027.pdf                # Dokumen Arah Penyusunan RKA 2027
    └── plafon-anggaran-perangkat-daerah.pdf        # Dokumen Plafon Anggaran Perangkat Daerah
```

## Cara Deploy Gratis di GitHub Pages

### Opsi 1: Upload Langsung via Browser (Tanpa Terminal)
1. Login ke [github.com](https://github.com) lalu buat repository baru (**New repository**), misalnya `pengumpulan-rka-2027` dengan visibilitas **Public** (wajib **Public** untuk GitHub Pages versi gratis).
2. Pada halaman repository kosong tersebut, klik tautan **uploading an existing file**.
3. Buka folder `github-pages` ini di Finder, pilih **semua isi di dalamnya** (`index.html`, `styles.css`, folder `assets`, folder `dokumen`, dan `.nojekyll`), lalu *drag & drop* ke halaman GitHub.
4. Klik tombol hijau **Commit changes**.
5. Buka tab **Settings** → menu **Pages** (di sidebar kiri).
6. Pada bagian **Build and deployment**:
   - **Source**: Pilih `Deploy from a branch`
   - **Branch**: Pilih `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu sekitar 1–2 menit, website akan aktif di `https://<username-github-anda>.github.io/<nama-repo>/`.

### Opsi 2: Menggunakan Git di Terminal
Jalankan perintah berikut langsung dari dalam folder `github-pages` ini:
```bash
git init
git branch -M main
git add .
git commit -m "Deploy landing page Pengumpulan RKA 2027"
git remote add origin https://github.com/<USERNAME>/<NAMA-REPO>.git
git push -u origin main
```
Lalu aktifkan **Settings → Pages → Branch: `main` / `(root)` → Save**.
