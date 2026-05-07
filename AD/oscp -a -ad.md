## OSCP Lab A — Notes Summary

**Lab:** Active Directory chain across 3 machines. Notably simpler pivot path than Labs B and C — no MSSQL or Kerberoasting required.
![[Screenshot 2026-05-03 at 12.10.40 AM.png]]
---

### Phase 1 — Initial Access (MS01: 192.168.202.141)

- WinRM login using provided creds `Eric.Wallows / EricLikesRunning800` via evil-winrm. Immediate shell.
- `whoami /priv` confirmed `SeImpersonatePrivilege` enabled.
- Uploaded `PrintSpoofer64.exe` and `nc64.exe`, ran PrintSpoofer → reverse shell as `NT AUTHORITY\SYSTEM`.
- Added `eric.wallows` to local Administrators for stable access.

---

### Phase 2 — Credential Harvesting (MS01)

- Ran `nxc smb` with `lsassy` module (while eric.wallows was already admin-level) → two NTLM hashes dumped from LSASS:

|Account|NTLM Hash|
|---|---|
|`celia.almeda`|`e728ecbadfb02f51ce8eed753f3ff3fd`|
|`Mary.Williams`|`9a3121977ee93af56ebd0ef4f527a35e`|

---

### Phase 3 — Pivoting

- Ran `ligolo-proxy` on Kali, deployed `agent.exe` on MS01 as SYSTEM.
- Added route for `10.10.162.0/24` → internal network now reachable from Kali.

---

### Phase 4 — Lateral Movement to MS02 (10.10.162.142)

- Sprayed both NTLM hashes against MS02 and DC01 via `nxc winrm`.
- `celia.almeda` authenticated to MS02 (`Pwn3d!`).
- Connected via `evil-winrm -H` (Pass-the-Hash).

---

### Phase 5 — Privilege Escalation on MS02

- Found SAM and SYSTEM files left in `C:\windows.old\Windows\System32\` — a common misconfiguration.
- Downloaded both files using evil-winrm's `download` command.
- Ran `impacket-secretsdump -sam SAM -system SYSTEM LOCAL` → extracted local account hashes:

|Account|NTLM Hash|
|---|---|
|`tom_admin`|`4979d69d4ca66955c075c41cf45f24dc`|
|`Cheyanne.Adams`|`b3930e99899cb55b4aefef9a7021ffd0`|
|`David.Rhys`|`9ac088de348444c71dba2dca92127c11`|
|`Mark.Chetty`|`92903f280e5c5f3cab018bd91b94c771`|

- Sprayed all new hashes against MS02 → `tom_admin` also authenticated to MS02 (Pwn3d!).

---

### Phase 6 — Domain Compromise (MS02 → DC01: 10.10.162.140)

- Tried `tom_admin` NTLM hash directly against DC01 via `evil-winrm` → worked immediately.
- `tom_admin` appears to be a domain-level account with DC access.
- Read `proof.txt`: `a728672bb26239bb2587cc98b930bb55`.

---

### Key Takeaways

- `windows.old` is a goldmine — old SAM/SYSTEM files persist after OS upgrades and are rarely cleaned up. Always check `C:\windows.old\Windows\System32\`.
- No Kerberoasting or MSSQL abuse needed here — the `windows.old` SAM dump led directly to a domain-privileged account (`tom_admin`).
- `tom_admin` worked on both MS02 and DC01, suggesting it's a shared local admin account that also has domain rights — classic password reuse across tiers.
- Same PrintSpoofer + `SeImpersonatePrivilege` pattern as Lab B on MS01. This is a reliable OSCP technique to memorise.