# PT Borneo Island — Website Statis (GitHub Pages Ready)

Versi statis 100% dari website resmi **PT Borneo Island** (tampilan desktop & HP, animasi, carousel 3D, marquee, kalkulator dosis, pelacakan pesanan, form WhatsApp, dan Asisten AI demo) tanpa database & tanpa PHP server.

## Cara Upload ke GitHub Pages (Gratis & Bisa Langsung Dibagikan Linknya)

1. Buat repository baru di GitHub (misal `pt-borneo-island`, pilih **Public**).
2. Upload seluruh isi folder `PTBORNEOISLAND-STATIC` ini ke repository tersebut (bisa lewat GitHub Web **Add file → Upload files** atau via Git):
   ```bash
   cd D:\laragon_www\PTBORNEOISLAND-STATIC
   git init
   git add .
   git commit -m "Deploy static PT Borneo Island"
   git branch -M main
   git remote add origin https://github.com/USERNAME/pt-borneo-island.git
   git push -u origin main
   ```
3. Buka tab **Settings → Pages** di repository GitHub:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)` → klik **Save**
4. Tunggu 1–2 menit, link website akan aktif di:
   `https://USERNAME.github.io/pt-borneo-island/`