JUDUL PROYEK: HARDENING WINDOWS SERVER 2022
STANDAR: CIS BENCHMARK V3.0.0
MAHASISWA: MUHAMMAD RIZKY AZWAN

DESKRIPSI PROYEK
Proyek ini berisi langkah-langkah pengamanan sistem operasi Windows Server 2022. 
Tujuannya adalah mengurangi celah keamanan dengan mengikuti panduan teknis dari Center for Internet Security (CIS).

DAFTAR IMPLEMENTASI KEAMANAN
1. KEBIJAKAN AKUN
   - Membatasi percobaan login salah maksimal 5 kali.
   - Mewajibkan panjang password minimal 14 karakter.
   - Menyimpan riwayat 24 password terakhir agar tidak dipakai ulang.

2. PENGAWASAN SISTEM (AUDIT LOG)
   - Mengaktifkan pemantauan penggunaan hak istimewa (Sensitive Privilege Use).
   - Mencatat setiap aktivitas login yang berhasil maupun yang gagal.

3. KEAMANAN JARINGAN DAN REGISTRY
   - Mematikan protokol lama SMBv1 untuk mencegah Ransomware.
   - Mengatur waktu kunci layar otomatis setelah 15 menit tidak ada aktivitas.

DAFTAR FILE DALAM REPOSITORI
- hardening.ps1 : Script otomatis untuk menjalankan semua settingan di atas.
- Report_Hardening.html : Laporan resmi hasil audit dari sistem Windows.
- screenshots/ : Kumpulan bukti foto konfigurasi dan log keamanan.

KESIMPULAN
Dengan menerapkan konfigurasi ini, server menjadi lebih aman dari serangan brute force dan akses tidak sah. 
Semua bukti audit dapat dilihat pada file laporan yang terlampir.