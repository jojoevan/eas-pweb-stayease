# Tamu memesan Tipe Kamar, nomor Kamar ditentukan saat Check-in

Tamu memesan sejumlah kamar per Tipe Kamar, bukan nomor kamar tertentu. Admin baru menempatkan nomor Kamar saat Check-in, sesuai kamar yang tersedia pada hari itu, seperti praktik hotel pada umumnya. Karena itu setiap kamar yang dipesan menjadi satu baris `reservasi_kamar` dengan `kamar_id` kosong sampai Check-in. Ketersediaan dihitung dari jumlah baris per tipe yang tanggalnya bertumpuk, bukan dari kamar fisik.

## Considered Options

- **Tamu memilih nomor kamar langsung**: ketersediaan lebih mudah dicek per kamar, tetapi tamu tidak peduli nomor kamar, dan admin tidak bisa memindahkan tamu jika kamar itu masuk Perbaikan.
- **Rincian "tipe × jumlah" ditambah tabel penempatan kamar terpisah**: lebih ringkas saat memesan, tetapi butuh 6 tabel dan query yang lebih rumit dibanding satu baris per kamar.

## Consequences

- Harga per malam disimpan di setiap baris `reservasi_kamar` saat memesan, sehingga perubahan harga Tipe Kamar tidak mengubah reservasi lama.
- Mengubah Kamar menjadi Perbaikan bisa membuat reservasi yang sudah ada kekurangan kamar. Admin menyelesaikannya secara manual saat Check-in.
