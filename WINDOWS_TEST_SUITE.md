# Windows Test Suite

## Automated Run (Recommended)
Run from the extracted `wazuh-agent-windows.tar.gz` bundle in an **elevated PowerShell** prompt:
```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\scripts\test-windows-detections.ps1 -KaliIp <KALI_IP>
```
- Enables required Windows `auditpol` subcategories (`Logon`, `Credential Validation`, `Other Object Access Events`, `Audit Policy Change`, `Filtering Platform Policy Change`) and PowerShell ScriptBlock Logging (`4104`), runs safe local detection tests (`101001`–`101003`, `101008`, `101012`, `101015`–`101021`, `101023`–`101025`, `101028`–`101032`, `101037`, `101039`, `101041`–`101043`), and cleans up all temporary files, registry values, WMI filters, tasks, and test users.
- Includes interactive prompts (with `'skip'` / opt-in) for **Kali** `nxc smb` (`101004`/`101005`), **Kali** `xfreerdp` (`101009`/`101010`), Defender RTP toggle (`101007`), safe LSASS `OpenProcess` (`101014`), WinRM (`101034`), System log clear (`101011`), AD/DC `impacket` tests (`101026`, `101027`, `101036`, `101038`), and manual lab checks (`101022`, `101033`, `101035`, `101040`).

---

## Manual / Additional Tests (Outside Script)
- **Defender Threat / Tamper (`101006`, `101007`):** Trigger EICAR test string or toggle Real-Time Protection briefly and re-enable.
- **Credential Dumping (`101008`, `101014`, `101025`):** Run `procdump` / `comsvcs.dll MiniDump` against a test process or `lsass.exe` in a lab VM.
- **RDP Logon / Reconnect (`101009`, `101010`):** Connect/disconnect via RDP (`xfreerdp` from Kali).
- **Event Log Cleared (`101011`):** `wevtutil cl Application` (note: clears Application log).
- **Process Injection / Hollowing / Unmanaged CLR (`101013`, `101018`, `101022`):** Test with authorized C2/injection lab tools.
- **WMI Persistence & Named Pipes (`101020`, `101021`):** Create/delete a test WMI `__EventFilter` or `psexec` from Kali.
- **AD Attacks (`101026`, `101027`, `101029`, `101031`):** Kerberoast (`GetUserSPNs.py`), DCSync (`secretsdump.py`), `Enter-PSSession -ComputerName`, or `netsh advfirewall set allprofiles state off` (re-enable immediately).
