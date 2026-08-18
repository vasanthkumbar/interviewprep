# Ports (Why Needed, Well-Known, Ephemeral)

## Why Ports Exist
```
IP = which MACHINE (the building)
PORT = which SERVICE on that machine (the apartment)

One machine runs many services:
├── PostgreSQL: 5432
├── Redis: 6379
├── Web app: 8080
├── SSH: 22
└── All same IP. Port distinguishes them.

Without port: packet arrives, machine doesn't know which service it's for.
```

## Well-Known Ports (0-1023)
```
22:    SSH
25:    SMTP (email sending)
53:    DNS
80:    HTTP (unencrypted)
443:   HTTPS (encrypted)
1521:  Oracle DB
3306:  MySQL
5432:  PostgreSQL
6379:  Redis
8080:  App servers (Tomcat, custom)
8443:  Alternative HTTPS
9092:  Kafka
27017: MongoDB
```

## Ephemeral Ports (1024-65535)
```
CLIENT uses random high port as SOURCE:
├── Browser → google.com:443
├── Source: your-ip:52431 (random)
├── Destination: google-ip:443
├── Response comes back to your-ip:52431

WHY: so one machine can have thousands of simultaneous connections
(each gets own source port = unique connection ID)

NACL note: must allow ephemeral ports INBOUND for return traffic (stateless).
SG: stateful, handles this automatically.
```

## Security Groups + Ports
```
├── SG: "allow TCP 443 from ALB-SG" = only HTTPS from ALB
├── SG: "allow TCP 5432 from App-SG" = only app can reach DB
├── All other ports: implicitly DENIED
├── Minimum ports open = minimum attack surface
└── Specify ports in SG rules. Not just IPs.
```

## One-Liner
```
"IP gets to the machine. Port gets to the service.
SGs control which ports open from which sources.
Fewer open ports = smaller attack surface."
```
