

### Windows - 

### Port scanning - 

```
Test-NetConecction -Port 445 ip
for each ($port in 1..1024) { if (( $ a- Test-NetConecction -Port $port $ warnings silntly continue ). tcpTestSUceeded -eq $true}{"TCP port $port is open"}

$ip = "<target-ip>"

foreach ($port in 1..1024) {
    $result = Test-NetConnection -ComputerName $ip -Port $port -WarningAction SilentlyContinue
    if ($result.TcpTestSucceeded) {
        Write-Output "TCP port $port is open on $ip"
    }
}

```

### 📘 **Table 1 – Windows SNMP MIB Values**

|**OID**|**Description**|
|---|---|
|`1.3.6.1.2.1.2.2.1.2`|Interface Names (`ifDescr`)|
|`1.3.6.1.2.1.25.1.6.0`|System Processes|
|`1.3.6.1.2.1.25.4.2.1.2`|Running Programs|
|`1.3.6.1.2.1.25.4.2.1.4`|Processes Path|
|`1.3.6.1.2.1.25.2.3.1.4`|Storage Units|
|`1.3.6.1.2.1.25.6.3.1.2`|Installed Software Name|
|`1.3.6.1.4.1.77.1.2.25`|User Accounts|
|`1.3.6.1.2.1.6.13.1.3`|TCP Local Ports|

---
## snmpwalk 

```
sudo nmap -sU --open -p 161 192.168.50.1-254 -oG open-snmp.txt
```
```
kali@kali:~$ echo public > community
kali@kali:~$ echo private >> community
kali@kali:~$ echo manager >> community

kali@kali:~$ for ip in $(seq 1 254); do echo 192.168.50.$ip; done > ips

kali@kali:~$ onesixtyone -c community -i ips
```

```
snmpwalk -c public -v1 -t 10 192.168.50.151

# enum users- win
snmpwalk -c public -v1 192.168.50.151 1.3.6.1.4.1.77.1.2.25

# running processes. 
snmpwalk -c public -v1 192.168.50.151 1.3.6.1.2.1.25.4.2.1.2

# interface names 
└─$ snmpwalk -c public -v1 -Oa 192.168.191.151 1.3.6.1.2.1.2.2.1.2

```

FOR WEB - Use dirsearch and wpscan if WP present. 

wpscan --url http://alvida-eatery.org --enumerate ap,u,t
exiftool -a -u ![[Screenshot 2025-06-14 at 4.41.34 PM.png]]