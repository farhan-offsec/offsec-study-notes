# Metasploitable 2 Lab — Local TLS/SSL Certificate & Key Inspection

**Environment:** Local VirtualBox Lab (`msfadmin` user)  
**Date:** 2026-12-15

---

## 1. Objective
Inspect local `.pem` certificate and private key files in the `msfadmin` directory, check file permissions, and distinguish public certificates from sensitive private keys.

---

## 2. Commands & Observed Output

### 2.1 Directory Permissions (`ls -la`)
```text
total 40
drwx------  2 msfadmin msfadmin 4096 Jan 27  2010 .
drwxr-xr-x  3 msfadmin msfadmin 4096 Apr 28  2010 ..
-rw-------  1 msfadmin msfadmin 1480 Jan 26  2010 ca-cert.pem
-rw-------  1 msfadmin msfadmin 1675 Jan 26  2010 ca-key.pem
-rw-------  1 msfadmin msfadmin 1164 Jan 26  2010 client-cert.pem
-rw-------  1 msfadmin msfadmin 1679 Jan 26  2010 client-key.pem
-rw-------  1 msfadmin msfadmin  980 Jan 26  2010 client-req.pem
-rw-------  1 msfadmin msfadmin 1164 Jan 26  2010 server-cert.pem
-rw-------  1 msfadmin msfadmin 1679 Jan 26  2010 server-key.pem
-rw-------  1 msfadmin msfadmin  980 Jan 26  2010 server-req.pem
```

### 2.2 Inspecting `server-cert.pem`
```text
cat server-cert.pem
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
```

---

## 3. Key Technical Takeaways
- **`*-cert.pem`:** Public X.509 certificates (safe to share publicly, contain public key + identity metadata).
- **`*-key.pem`:** Private RSA/TLS keys (`ca-key.pem`, `server-key.pem`, `client-key.pem`). Here they are protected with `0600` (`-rw-------`) owned by `msfadmin`. In real audits, world-readable private keys (`0644`) are a critical security finding.
- **`*-req.pem`:** Certificate Signing Requests (CSRs) used when generating certificates.
- **Readable Metadata Command:** Instead of reading raw base64 via `cat`, parse the certificate details cleanly with:
  ```bash
  openssl x509 -in server-cert.pem -text -noout
  ```

---

## 4. Remediation (How to Fix / Harden)
- **Enforce Strict Key Permissions:** Keep private keys (`*-key.pem`) strictly `0600` (`root:root` or dedicated service user only) so non-privileged users cannot read or copy them.
- **Rotate Exposed Keys Immediately:** If a private key (`ca-key.pem` or `server-key.pem`) is ever exposed or shared across environments, revoke the certificate and generate a fresh keypair.
- **Use Modern TLS & Separate CA Storage:** Never store the root CA private key (`ca-key.pem`) on an internet-facing or application server; keep CA keys offline.
