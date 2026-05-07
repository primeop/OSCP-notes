web
php shell upload but restrichted .php uplaods
```

echo "AddType application/x-httpd-php .dork" > .htaccess
mv shell.php shell.dork
```

use .htaccess and bypass
get foothold

# priv

no privs
cant get privs back 
since we see svc, -> kerberoast  -> john
winrm auth error, 
use runas


https://github.com/sailay1996/WerTrigger

https://github.com/CsEnox/SeManageVolumeExploit/releases/tag/public?source=post_page-----2ebc0077b961---------------------------------------

use this to further exploit writable C:/ - https://github.com/sailay1996/WerTrigger
or 
create a malicious tzres.dll at - C:\Windows\System32\wbem