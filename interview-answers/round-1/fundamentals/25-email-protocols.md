# Email Protocols (SMTP, IMAP, POP3)

## Three Protocols
```
SMTP: SENDING email (client→server, server→server)
IMAP: RECEIVING + sync (stays on server, multi-device)
POP3: RECEIVING + download (removes from server, one device, legacy)
```

## SMTP (Simple Mail Transfer Protocol)
```
Port: 25 (server-to-server), 587 (client submission, encrypted)
Purpose: move email from sender to recipient's server
AWS: SES (Simple Email Service) uses SMTP
```

## IMAP (Internet Message Access Protocol)
```
Port: 993 (encrypted)
Purpose: access email on server. Synced across all devices.
Email stays on server. Delete on phone → deleted on laptop.
Modern standard.
```

## POP3 (Post Office Protocol v3)
```
Port: 995 (encrypted)
Purpose: download email, delete from server.
One device only. Download → gone from server.
Legacy. Don't use.
```

## End-to-End Flow

```
You (vasanth@company.com) send email to john@gmail.com:

STEP 1 - SENDING (SMTP):
├── Your device → smtp.company.com:587 (TLS)
├── Authenticates, sends email
└── Your SMTP server takes over.

STEP 2 - RELAY (SMTP server-to-server):
├── Your server: DNS MX lookup for gmail.com → gmail-smtp-in.google.com
├── Connects: your SMTP → Gmail SMTP (port 25)
├── Delivers email
├── Gmail checks: SPF ✓ DKIM ✓ DMARC ✓ Spam ✓
└── Email lands in John's mailbox on Gmail server.

STEP 3 - READING (IMAP):
├── John opens Gmail app → connects imap.gmail.com:993
├── Syncs: "1 new email from vasanth"
├── Email stays on server. Phone + laptop both see it.
└── Delete on one → deleted everywhere (synced).

FLOW: You → SMTP → your server → SMTP → Gmail server → IMAP → John reads
```

## DNS Records for Email
```
MX: points to mail server (company.com → mail.company.com)
SPF (TXT): "only these IPs can send as @company.com"
DKIM (TXT): cryptographic signature (email not tampered)
DMARC (TXT): policy for failed SPF/DKIM (reject/quarantine)
All 4 needed for deliverability + anti-spoofing.
```
