# Task – Firewall Rule Testing (Telnet Port 23)

## Objective
To demonstrate how Windows Defender Firewall controls inbound connections by testing access to the Telnet service (Port 23) and verifying that the connection is blocked.

---

## Environment
- Operating System: Windows 11
- Firewall: Windows Defender Firewall with Advanced Security
- Tool Used: Command Prompt (telnet)

---

## Procedure

1. Opened **Windows Defender Firewall with Advanced Security**.
2. Checked **Inbound Rules** to verify firewall rules.
3. Attempted to connect to Telnet using the command:
4. Observed that the Telnet connection failed.
5. Confirmed that Port 23 is blocked by the firewall.
6. Disabled the Telnet rule after verification to maintain security.

---

## Result

- Telnet (Port 23) connection was **not successful**.
- Firewall successfully blocked the insecure Telnet service.
- This confirms that the firewall is correctly enforcing inbound security rules.

---

## Conclusion

Telnet uses an unencrypted protocol and is considered insecure.  
Blocking Port 23 using Windows Defender Firewall helps prevent unauthorized or insecure remote access.  
This task demonstrates effective firewall configuration and verification.

---

## Screenshots Included
- Firewall inbound rules
- Connection failure message

---

