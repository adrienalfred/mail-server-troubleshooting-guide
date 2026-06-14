# Mail Server Troubleshooting Guide

![Postfix](https://img.shields.io/badge/Postfix-Mail_Server-blue?style=flat)
![DNS](https://img.shields.io/badge/DNS-SPF_DKIM_DMARC-green?style=flat)
![Lab Tested](https://img.shields.io/badge/Lab_Tested-Multipass_VM-blueviolet?style=flat)

A practical reference for diagnosing email delivery issues on Linux mail servers (Postfix, Exim/cPanel-based hosting).

> Tested in a lab environment on Ubuntu 24.04 LTS via Multipass VM, using Postfix.

---

## How email delivery works (simplified)

```
Sender → Local MTA (Postfix/Exim) → DNS lookup (MX record)
       → Remote MTA → Delivered or Bounced (DSN code)
```

---

## DSN Codes — What They Mean

| Code | Type | Meaning | Typical Cause |
|---|---|---|---|
| `2.0.0` | Success | Delivered | — |
| `4.4.x` | Temporary | Connection timeout | Remote server temporarily unreachable |
| `4.7.0` | Temporary | Deferred (policy) | Greylisting, rate limiting |
| `5.1.1` | Permanent | Unknown recipient | Typo or invalid address |
| `5.7.1` | Permanent | Rejected (policy) | SPF/DKIM failure, blacklisted IP, missing reverse DNS |
| `5.4.x` | Permanent | DNS error | MX record misconfigured |

**Rule of thumb:** `4.x.x` = retry later (server-side issue), `5.x.x` = won't be retried (needs a fix).

---

## Diagnostic Workflow

### 1. Check the mail queue
```bash
mailq
```
A stuck queue usually means a relay or DNS problem.

### 2. Check delivery logs
```bash
# Ubuntu 24.04+ (journald)
sudo journalctl -u postfix --no-pager | tail -50

# Traditional syslog-based systems
sudo tail -f /var/log/mail.log
```

### 3. Check current configuration
```bash
sudo postconf -n
```

### 4. Verify DNS records
```bash
dig TXT yourdomain.com           # SPF
dig TXT default._domainkey.yourdomain.com  # DKIM
dig TXT _dmarc.yourdomain.com    # DMARC
dig MX yourdomain.com            # Mail routing
```

### 5. Send a test email
```bash
echo "Test body" | mail -s "Test Subject" external@example.com
```

---

## Real Bounce Example (Lab)

```
postfix/smtp: to=<test@gmail.com>, relay=gmail-smtp-in.l.google.com[...]:25,
status=bounced (host said: 550-5.1.1 The email account that you tried
to reach does not exist...)
```

**Analysis:**
- `dsn=5.1.1` → permanent failure, recipient side
- `relay=gmail-smtp-in...` → our server successfully connected to Gmail
- Conclusion → **not a server configuration issue** — the recipient address was invalid

This is the kind of analysis a client needs when they report "emails are bouncing."

---

## Common cPanel / Bluehost Equivalents

| Postfix / CLI | cPanel Interface |
|---|---|
| `mailq` | Track Delivery → Queue |
| `journalctl -u postfix` | Track Delivery → Logs |
| `postconf -n` | Email Deliverability settings |
| DNS records (`dig`) | Zone Editor → SPF/DKIM/DMARC |
| `/etc/postfix/main.cf` | WHM → Exim Configuration |

---

## Quick Checklist for "Emails Not Sending/Receiving"

- [ ] Check `mailq` for stuck messages
- [ ] Check logs for DSN codes (4.x.x vs 5.x.x)
- [ ] Verify SPF/DKIM/DMARC records via `dig`
- [ ] Verify MX records point to the correct server
- [ ] Check mailbox quota (full mailbox = bounces)
- [ ] Check server reverse DNS / blacklist status (mxtoolbox.com)
- [ ] Confirm port 25/587 not blocked by firewall or ISP

---

## Author

**Adrien Alfred EBOI** — Linux Systems Administrator
- GitHub : [adrienalfred](https://github.com/adrienalfred)

---

## License

MIT
