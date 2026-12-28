# Uninstall

[← Docs](README.md)

```bash
sudo hfog-tcp uninstall
```

This stops the services, removes tokens and settings, and closes the firewall ports Hfog TCP opened.

Then remove the program:

```bash
sudo apt remove hfog-tcp          # if installed from the .deb
sudo rm /usr/local/bin/hfog-tcp   # if installed as a plain binary
```

To disconnect a PC but keep Hfog TCP installed, use `sudo hfog-tcp logout` instead.
