Here's a clean summary and structured notes for OSCP Lab Challenge 6 - AD Set C.## OSCP Lab C — Notes Summary

**Lab:** Active Directory exploitation chain across 3 machines (MS01 → MS02 → DC01)
![[Screenshot 2026-05-02 at 11.26.12 PM.png]]
---

### Phase 1 — Recon & Initial Access (MS01: 192.168.135.153)

- Port 8000 exposed an HTTP server. `feroxbuster` found `/partner/db` — a SQLite database file.
- Downloaded and parsed the DB: extracted 4 MD5 hashes for accounts `ecorp`, `support`, `bcorp`, `acorp`.
- Pre-given creds `Eric.Wallows / EricLikesRunning800` used to SSH in directly.

---

### Phase 2 — Privilege Escalation (MS01)

- Found `admintool.exe` in the user's home directory.
- Running it with a wrong password caused a **Rust panic** that leaked the expected MD5 hash: `05f8ba9f047f799adbea95a16de2ef5d`.
- Cracked at hashes.com → `December31`. SSHed in as `administrator`.
- Checked PowerShell history (`PSReadLine`) → found password `hghgib6vHT3bVWf` used in a prior `admintool.exe` call for the `support` account.

**All cracked hashes:**

|Hash|Plaintext|
|---|---|
|`05f8ba9f...`|`December31`|
|`26231162...`|`Freedom1`|
|`7007296...`|`ecorp`|
|`df5fb539...`|`Raid123!`|
|`e7966b31...`|`bcorp123!`|

---

### Phase 3 — Pivoting to Internal Network

- Ran `ligolo-proxy` on Kali, deployed `agent.exe` on MS01 as administrator.
- Added route for `10.10.68.0/24` via the ligolo tunnel — now reaching the internal AD network.

---

### Phase 4 — Lateral Movement (MS01 → MS02: 10.10.68.154)

- Password-sprayed WinRM with `nxc` using all discovered credentials.
- `administrator:hghgib6vHT3bVWf` worked (password reuse from PS history).
- Used `nxc`'s `lsassy` module to dump LSASS → extracted domain admin NTLM hash: `59b280ba707d22e3ef0aa587fc29ffe5`.

---

### Phase 5 — Domain Compromise (MS02 → DC01: 10.10.68.152)

- Passed the NTLM hash via `evil-winrm` to DC01 — authenticated as `oscp.exam\administrator`.
- Read `proof.txt` on Desktop: `1cfa2fd5d9f96abf7da31c2a724927a4`.

---

### Key Takeaways

- **MD5 hash leak via error message** — Rust panics can expose sensitive comparison values at runtime. A classic binary analysis / RTFM moment.
- **PSReadLine history** is a goldmine post-exploitation — always check `ConsoleHost_history.txt`.
- **Password reuse** across MS01 local admin → MS02 local admin enabled lateral movement without any further exploitation.
- **Pass-the-Hash** via WinRM (evil-winrm `-H`) is the finishing move once a domain admin NTLM hash is in hand.