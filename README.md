# Laporan Iklan

Alat sederhana untuk mengubah file CSV dari Meta, TikTok, Google Ads, Shopee Ads, atau Tokopedia menjadi laporan klien.

## Fitur
- Unggah banyak CSV dari banyak platform, digabung jadi satu laporan
- Biaya per hasil, ROAS, CTR, peringkat kampanye, catatan otomatis
- Target biaya per hasil per klien (kampanye di atas target ditandai)
- Margin produk: hitung untung bersih dan break-even ROAS
- Perbandingan dengan periode sebelumnya dan tren antar periode
- Ringkasan WhatsApp dalam gaya formal, santai, atau English, plus tombol kirim ke WhatsApp
- Nama agensi dan catatan di laporan, unduh PDF atau gambar
- Login, daftar klien, riwayat laporan
- Tautan laporan untuk klien dengan masa berlaku (7, 30, 90 hari, atau tanpa batas), bisa dicabut

## Privasi
CSV diproses di browser. Data baru dikirim ke Supabase hanya jika pengguna masuk dan menekan "Simpan laporan".

## Pemasangan
1. Buat project Supabase, lalu jalankan `supabase-setup.sql` di SQL Editor (aman dijalankan ulang untuk memperbarui).
2. Isi `SB_URL` dan `SB_KEY` (anon atau publishable key, bukan service_role) di `index.html`.
3. Upload `index.html` ke GitHub Pages, Cloudflare Pages, atau Netlify.
4. Di Supabase: Authentication > URL Configuration, isi Site URL dengan alamat hosting.

## Rencana berikutnya
- Tarik data otomatis lewat Meta Marketing API
