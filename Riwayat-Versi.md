# Riwayat Versi
#### 1.2 (11 Agustus 2019)
 1. Perbaikan _bug_ saat _import script_ (error ``invalid default argument``)
 2. Pembaruan perintah pada hotspot:
   - Mengganti perintah ``/hotspot users`` menjadi ``/hotspot session count``
   - Mengganti perintah ``/hotspot showall`` menjadi ``/hotspot session showall``
   - Menambah perintah baru: ``/hotspot session deauth-by-mac``, ``/hotspot session deauth-by-ip``, dan ``/hotspot session deauth-by-user``
 3. Perbaikan perintah:
   - ``/reboot`` kini dapat digunakan untuk menghidupkan ulang _router_ (_delay_ 30 detik)
 4. Penambahan kondisi baru:
   - Setelah _reboot_, _Router_ akan mengirimkan laporan via Telegram bahwa dirinya telah melakukan _reboot_ dan mencatat semua kasus mengapa ia melakukan itu ke dalam "Critical Log" (jeda 30 detik setelah router selesai _reboot_).

#### 1.1 (8 Agustus 2019)
 1. Versi pertama