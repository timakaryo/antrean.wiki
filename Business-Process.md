# This is the business prosess this application will tackle

## Simple business prosses 1 (normal flow):
1. Pemilik toko membuka tokonya.
2. Pemilik toko membuka antriannya.
3. User melihat antrian aktif untuk toko bersangkutan.
4. User melakukan pendaftaran antrian.
5. Pemilik toko memasukan antrian yang sudah ada ke status 'queueing'/'on progress'.
6. Jika sudah selesai, pemilik toko mengubah status menjadi 'done'/'finished'.
7. Sistem melakukan kalkulasi rata-rata waktu yang diperlukan untuk menyelesaikan antrian berdasarkan total antrian yang sudah masuk.
8. Sistem melakukan kalkulasi estimasi waktu kapan antrian setiap user akan dimasukkan ke dalam antrian.
9. Sistem menampilkan update antrian & estimasi waktu untuk setiap user.
10. Pemilik toko menutup antriannya.
11. User sudah tidak bisa mendaftar antrian.
12. Pemilik toko menutup tokonya.

## Simple business prosses 2 (cancel queue flow):
1. Pemilik toko membuka tokonya.
2. Pemilik toko membuka antriannya.
3. User melihat antrian aktif untuk toko bersangkutan.
4. User melakukan pendaftaran antrian.
5. User membatalkan antrian (jika dan hanya jika pemilik toko belum memasukkan antrian user yang sudah terdaftar pada antrian).
6. Jumlah antrian pemilik toko akan berkurang sejumlah user yang membatalkan antrian.