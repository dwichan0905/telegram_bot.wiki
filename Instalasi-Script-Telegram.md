## Instalasi
Sebelum mulai instalasi, Anda harus memiliki _Access Token_ untuk Bot Telegram dan ChatID nya. Ikuti [link ini (labkom.co.id)](https://labkom.co.id/mikrotik/mikrotik-netwach-monitoring-status-access-point-hotspot-dengan-menggunakan-telegram) untuk paduan cara membuat bot telegram
Untuk cara menginstalnya, silahkan _clone_ atau _download repository_ ini, lalu:

 1. Ekstrak file ZIP yang sudah Anda _download_ (lewati jika anda _clone repository_ ini)
 2. _Upload_ file ``telegram_bot.rsc`` ke dalam MikroTik Anda (bisa lewat FileZilla FTP, bisa juga lewat WinBox) dan simpan ke folder utama (root atau /) di MikroTik Anda.
 3. Setelah itu, buka _Terminal_ MikroTik dan ketikkan perintah berikut:
 ``import file-name=telegram_bot.rsc``
 4. Konfigurasikan pengaturan _bot_ nya di ``System > Scripts > tg_config`` dengan mengubah perintah berikut:
 > Isi dengan Access Token Bot Telegram Anda:
   ``"botAPI"="xxxxxx:xxxxxxxx-xxxxxxx"`` 

 > Isi dengan Access Token Bot Telegram Anda:
    ``defaultChatID"="xxxxxxxxxx"``
    
> Isi dengan beberapa ChatID Anda, bisa personal, bisa grup. Pisahkan dengan tanda koma:
  ``"trusted"="xxxxxxxxxx, xxxxxxxxx, -xxxxxxxxx"``
  
  Lalu simpan konfigurasinya.
  
  5. Selesai!