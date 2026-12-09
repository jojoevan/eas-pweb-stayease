# Reservasi Hotel

Sistem reservasi untuk satu hotel fiktif: tamu memesan tipe kamar secara online, admin hotel menempatkan kamar dan mencatat check-in/check-out.

## Pengguna

**Tamu**:
Orang yang punya akun dan membuat reservasi untuk dirinya sendiri.
_Avoid_: User, pelanggan, customer

**Admin**:
Petugas hotel yang mengelola tipe kamar, kamar, dan reservasi, serta mencatat check-in/check-out.
_Avoid_: Resepsionis, operator, staf

## Kamar

**Tipe Kamar**:
Kelompok kamar dengan harga per malam dan fasilitas yang sama (mis. Standard, Deluxe). Yang dipesan tamu.
_Avoid_: Kategori kamar, kelas kamar

**Kamar**:
Satu unit kamar fisik bernomor (mis. 203) yang termasuk satu Tipe Kamar.
_Avoid_: Room, unit

**Perbaikan**:
Keadaan Kamar yang sementara tidak bisa ditempati dan tidak dihitung dalam ketersediaan.
_Avoid_: Maintenance, nonaktif, rusak

**Ketersediaan**:
Jumlah kamar suatu Tipe Kamar yang masih bisa dipesan pada rentang tanggal tertentu. Tanggal check-out tidak termasuk dalam rentang menginap.
_Avoid_: Stok, kuota, sisa kamar

## Reservasi

**Reservasi**:
Pesanan satu tamu untuk satu atau lebih kamar dari satu atau lebih Tipe Kamar pada rentang tanggal tertentu.
_Avoid_: Booking, pesanan, order

**Check-in**:
Saat tamu tiba dan admin menempatkan nomor Kamar yang tersedia untuk setiap kamar yang dipesan dalam Reservasi.
_Avoid_: Kedatangan

**Check-out**:
Saat tamu meninggalkan hotel dan kamar-kamarnya kembali bisa ditempati.
_Avoid_: Keberangkatan

### Status Reservasi

**Dipesan**:
Reservasi sudah dibuat tamu dan belum check-in. Satu-satunya status yang masih bisa dibatalkan.
_Avoid_: Pending, menunggu, booked

**Check-in** (status):
Tamu sedang menginap dan setiap kamar yang dipesan sudah punya nomor Kamar.
_Avoid_: Aktif, menginap

**Selesai**:
Tamu sudah check-out.
_Avoid_: Checked-out, complete

**Dibatalkan**:
Reservasi dibatalkan oleh tamu atau admin sebelum check-in dan tidak lagi mengurangi Ketersediaan.
_Avoid_: Batal, cancel
