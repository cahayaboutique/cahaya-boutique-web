# Cahaya Boutique — website publik
Situs ini hanya menampilkan katalog ilustrasi, bukan stok asli. Tidak memiliki checkout, pembayaran, akun atau penyimpanan data pengguna.
## Pratinjau
Buka public/index.html atau jalankan python -m http.server 8080 --directory public.
## GitHub dan Cloudflare Workers Static Assets
1. Buat repository GitHub baru bernama cahaya-boutique-web (Private juga dapat digunakan).
2. Upload isi folder ini, termasuk public/, wrangler.jsonc, dan README.md, ke root repository. Jangan upload folder pos-private.
3. Buat akun Cloudflare. Di Workers & Pages pilih Create application, lalu GitHub. Hubungkan hanya repository website publik.
4. Pilih main, root directory repository, nama Worker cahaya-boutique-web, build command kosong, deploy command npx wrangler deploy.
5. Save and Deploy. Gunakan alamat workers.dev yang benar-benar ditampilkan Cloudflare. Nama harus sesuai wrangler.jsonc.
6. Domain khusus opsional. Jangan membeli domain sebelum memilih nama yang diinginkan.
Rujukan: https://developers.cloudflare.com/workers/ci-cd/builds/
https://developers.cloudflare.com/workers/static-assets/get-started/
## Sebelum terbit sungguhan
Ganti kategori produk contoh dan bagian kontak dengan data toko yang benar. Hero adalah ilustrasi AI, bukan foto toko asli. Jangan masukkan password/token/data pelanggan.
