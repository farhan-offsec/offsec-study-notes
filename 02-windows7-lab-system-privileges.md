# Windows 7 Lab — Post-Exploitation & Privilege Verification

**Environment:** Local VirtualBox Lab (`Windows [Version 6.1.7601]`, Meterpreter session from Kali Linux)  
**Date:** 2026-12-15

---

## 1. Objective
Verify active user accounts, inspect Windows token privileges, and confirm whether the active Meterpreter session is already running at `NT AUTHORITY\SYSTEM` level.

---

## 2. Commands & Observed Output

### 2.1 Drop to Windows Shell & Enumerate Local Users
```text
meterpreter > shell
Process 3032 created.
Channel 4 created.
Microsoft Windows [Version 6.1.7601]
Copyright (c) 2009 Microsoft Corporation. All rights reserved.

C:\Windows\system32> net user
Administrator            farhan                   Guest
```

### 2.2 Inspect Token Privileges (`whoami /priv`)
```text
C:\Windows\system32> whoami /priv

PRIVILEGES INFORMATION
----------------------
Privilege Name                Description
============================= =========================================
SeAssignPrimaryTokenPrivilege Replace a process level token
SeTcbPrivilege                Act as part of the operating system
SeAuditPrivilege              Generate security audits
SeChangeNotifyPrivilege       Bypass traverse checking
SeImpersonatePrivilege        Impersonate a client after authentication
```

### 2.3 Verify Session Level in Meterpreter
```text
C:\Windows\system32> exit
meterpreter > getsystem
[-] Already running as SYSTEM
```

---

## 3. Key Technical Takeaways (OSCP Notes)
1. **`[-] Already running as SYSTEM` is a confirmation, not an error:** It means the initial session already had `NT AUTHORITY\SYSTEM` context, so `getsystem` had nothing left to elevate.
2. **Why `SeImpersonatePrivilege` & `SeAssignPrimaryTokenPrivilege` matter:** If a shell is obtained as a lower-privileged service account (e.g., IIS / SQL service) that holds these privileges, token impersonation techniques (such as Potato-family tools) can be used in OSCP labs to escalate to `SYSTEM` without relying on `getsystem`.
3. **`SeTcbPrivilege`:** Indicates trusted computing base level access, typically only present on `SYSTEM` / kernel-level contexts.

---

## 4. Next Lab Checklist (Manual OSCP Practice)
- [ ] Capture `systeminfo` and `ipconfig /all` during initial enumeration.
- [ ] Practice manual Windows privilege escalation (unquoted service paths, weak service permissions, or `SeImpersonatePrivilege` on a non-SYSTEM service account) without Meterpreter.

---

## 5. Remediation (How to Fix / Harden)
- **Apply Principle of Least Privilege:** Never run web, database, or third-party application services under `NT AUTHORITY\SYSTEM` or `Administrator`. Use dedicated low-privileged service accounts.
- **Restrict Token Privileges:** Remove `SeImpersonatePrivilege` and `SeAssignPrimaryTokenPrivilege` from standard or unnecessary service accounts via Local Security Policy (`secpol.msc` -> *User Rights Assignment*).
- **Patch & Retire Legacy OS:** Windows 7 (`6.1.7601`) is End-of-Life (EOL). Upgrade to a supported Windows release with up-to-date security patches and Credential Guard enabled.
