# Domains and SSL

[← Docs](README.md)

## DNS records
At your domain registrar or DNS provider, point your domain at the **VPS IP**, not your home IP:

| Type | Name | Value |
|---|---|---|
| A | `@` | `203.0.113.10` |
| A | `www` | `203.0.113.10` |

If your DNS provider offers a proxy option, use **DNS only** so traffic goes straight to the VPS.

## Free SSL certificates
Issue certificates **on your PC**, in your control panel or with certbot, exactly as you would on a normal server. Port 80 is forwarded through the tunnel, so the Let's Encrypt HTTP check reaches your PC.

```bash
sudo certbot --nginx -d yoursite.com -d www.yoursite.com
```

Port 443 is forwarded as plain TCP, so the certificate on your PC is what visitors see.

## Several websites
All websites can share ports 80 and 443. Your web server on the PC picks the right site by domain name, as usual.
