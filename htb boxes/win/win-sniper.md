
──(prim30p㉿prim30p)-[~/Desktop]
└─$ nmap 10.129.229.6 -sC -sV 
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-01-24 23:15 PST
Nmap scan report for 10.129.229.6
Host is up (0.089s latency).
Not shown: 996 filtered tcp ports (no-response)
PORT    STATE SERVICE       VERSION
80/tcp  open  http          Microsoft IIS httpd 10.0
|_http-title: Sniper Co.
|_http-server-header: Microsoft-IIS/10.0
| http-methods: 
|_  Potentially risky methods: TRACE
135/tcp open  msrpc         Microsoft Windows RPC
139/tcp open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp open  microsoft-ds?

visit 80, burp around,