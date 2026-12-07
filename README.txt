IBAN PORTFOLIO XYZ
==================

MENJALANKAN DI GOOGLE COLAB
1. Upload ZIP ini ke Google Colab.
2. Ekstrak ZIP ke /content.
3. Jalankan:
   %cd /content/iban_portfolio_xyz
   !pip install -r requirements.txt
4. Jalankan Flask dan buat public preview menggunakan Colab proxy atau tunnel.

MENJALANKAN LOKAL DI WINDOWS
1. Install Python 3.
2. Buka terminal di folder ini.
3. Jalankan: py -m pip install -r requirements.txt
4. Jalankan: py app.py
5. Buka http://127.0.0.1:5000

FOTO PROFIL
Foto yang disertakan berada di static/images/profile.webp.
Untuk menggantinya, unggah foto baru dengan nama profile.webp pada folder yang sama.

INSTAGRAM
Tautan profil saat ini: https://www.instagram.com/iban_a6fr/

DOMAIN & 24/7
Domain ibanportoflioxyz.com harus didaftarkan terpisah jika tersedia.
Google Colab bukan hosting 24/7. Untuk selalu online, deploy project ini ke layanan hosting web yang mendukung Flask (misalnya Render, Railway, atau layanan VPS), lalu hubungkan domain melalui pengaturan DNS. Paket gratis dapat memiliki batas tidur/kuota; periksa ketentuan terbaru provider.
