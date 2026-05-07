echo "10.129.76.146 sea.htb" | sudo tee -a /etc/hosts
ffuf -w /usr/share/wordlists/dirbuster/directory-list-2.3-small.txt -u "http://sea.htb/FUZZ" -c -v

└─$ ffuf -c -w /usr/share/wordlists/seclists/Discovery/Web-Content/quickhits.txt -u "http://sea.htb/themes/bike/FUZZ" -t 200 -fc 403

┌──(prim30p㉿kali)-[~/Desktop/sea]
└─$ # quick probe common directory names
for d in revshell-main violet main revshell revshel rev; do
  echo "Checking: /themes/$d/rev.php"
  curl -s -I "http://sea.htb/themes/$d/rev.php" | sed -n '1p'
done

