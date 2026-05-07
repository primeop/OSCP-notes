On port 8080 (HTTP), accessing it reveals the Argus Surveillance DVR
cve, dir traversal
get .ssh keys
/home/viewer/.ssh/id_rsa
/home/viewer/.ssh/authorized_keys
# priv

**Unquoted Service Path** - user does **not have write permissions**, making this exploit path unusable
**Service DLL Hijacking** - the Viewer user does **not** have the necessary permissions to perform this attack either
final exploit listed on ExploitDB: **Weak Password Encryption**.

python3 CVE-2022-25012.py E1B0BD8F4D7B73573F7EF539A935735753D190839083C165BD8FCA79418DB398F7DF