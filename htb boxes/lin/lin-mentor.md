do tcp and udp nmaps

ffuf -u http://10.10.11.193 -H 'Host: FUZZ.mentorquotes.htb' -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

ffuf -u http://10.10.11.193 -H 'Host: FUZZ.mentorquotes.htb' -mc 200,404 -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

snmpwalk -v2c -c public 10.10.11.193