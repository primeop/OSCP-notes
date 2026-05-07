explore file in :80
lfi
get ssh creds - user.txt
method 2 - poison logs - get shell
get secret.txt
netstat -an 
ps aux | grep root
we see vnc runnning
```
port forward -> ssh -L 5901:127.0.0.1:5901 charix@ip
```
```
$ vncviewer 127.0.0.1:5901 -passwd secret
```