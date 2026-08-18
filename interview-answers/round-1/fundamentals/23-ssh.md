# SSH (Secure Shell)

## What It Is
```
SSH = encrypted remote access to a machine. Port 22.
Replaced Telnet (unencrypted). All commands/output encrypted.
```

## How It Works (Simple)
```
1. Connect to server on port 22 (TCP)
2. Server proves its identity (host key)
3. Both agree on temporary encryption key (session key via DH)
4. You prove YOUR identity (private key or password)
5. Encrypted shell session starts
6. Exit → pipe destroyed. Gone.
```

## Two Keys
```
HOST KEY (server identity - permanent):
├── Proves "I am really this server"
├── Generated once. Stays forever.
├── First connect: "trust this fingerprint?" → saved in ~/.ssh/known_hosts
└── Changes unexpectedly = WARNING (possible MITM)

SESSION KEY (encryption - temporary):
├── Generated fresh every connection (Diffie-Hellman)
├── Encrypts all traffic for THIS session only
├── Dies when you disconnect
└── Never stored on disk. Memory only.
```

## Authentication Methods
```
KEY PAIR (standard):
├── You generated beforehand: private key (yours) + public key (on server)
├── Server challenges → client signs with private key → server verifies
├── No password sent. Unbrute-forceable.
└── Enterprise standard.

PASSWORD (weak):
├── Server asks → you type → server checks
├── Can be brute-forced. Disable in production.
└── PasswordAuthentication no in sshd_config
```

## SSH vs TLS
```
SAME: encrypted tunnel, Diffie-Hellman key exchange, AES encryption
DIFFERENT:
├── TLS: server identity via CA certificate (public trust)
├── SSH: server identity via host key (trust on first use, no CA)
├── TLS: client auth = app's job (JWT, cookie)
├── SSH: client auth = built-in (key pair or password)
```

## Top 5 SSH Issues
```
1. "Connection timed out": SG not allowing port 22 from your IP
2. "Connection refused": sshd not running on server
3. "Permission denied (publickey)": wrong key, wrong user, bad permissions
4. "Host key changed": server rebuilt, old fingerprint in known_hosts
5. Hangs after connecting: NACL blocking return traffic (ephemeral ports)

80% of issues: SG + wrong key + wrong username.
```

## AWS Context
```
├── EC2: provide key pair at launch. ssh -i key.pem ec2-user@IP
├── MODERN: SSM Session Manager (no port 22, no keys, IAM-based, audited)
├── Enterprise: Session Manager > SSH. Always.
└── If SSH: disable password auth, restrict port 22, rotate keys.
```
