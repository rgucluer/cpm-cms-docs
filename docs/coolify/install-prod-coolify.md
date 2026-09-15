# Install & run Coolify on a Virtual Private Server

### Ports should be opened for self hosting Coolify
Open the following inbound ports in VPS firewall

```bash
ICMP    ICMP  Any IPv4, Any IPv6
22      TCP   Any IPv4, Any IPv6  (or custom SSH port)
80      TCP   Any IPv4, Any IPv6  ( http )
80      UDP   Any IPv4, Any IPv6  ( http )
443     TCP   Any IPv4, Any IPv6  ( https )
443     UDP   Any IPv4, Any IPv6  ( https )
3000    TCP   Any IPv4, Any IPv6  ( Node )
3000    UDP   Any IPv4, Any IPv6  ( Node )
6001    TCP   Any IPv4, Any IPv6  ( Coolify )
6002    TCP   Any IPv4, Any IPv6  ( Coolify )
8000    TCP   Any IPv4, Any IPv6  ( Coolify )
8000    UDP   Any IPv4, Any IPv6  ( Coolify )
8080    TCP   Any IPv4, Any IPv6  ( Traefik )
8080    UDP   Any IPv4, Any IPv6  ( Traefik )
```

Set your ssh connection to VPS establish without entering a password. 
Check references at the end of this document.

ssh to the Virtual Private Server

```bash
$ ssh root@< domain-name > -p < ssh-port >
```

```bash
$ nano /etc/ssh/sshd_config
```

Ensure these settings are present:
```bash
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no
```
Save & Exit

Restart SSH Service
```bash
$ systemctl restart ssh
```

Update system packages, and restart if necassary.

Run Installation Command

```bash
$ cd ~
```

```bash
$ curl -fsSL https://cdn.coollabs.io/coolify/install.sh | bash
```

Wait the install process . 

Result:

```bash
 - Coolify is ready!

   ____                            _         _       _   _                 _
  / ___|___  _ __   __ _ _ __ __ _| |_ _   _| | __ _| |_(_) ___  _ __  ___| |
 | |   / _ \| '_ \ / _` | '__/ _` | __| | | | |/ _` | __| |/ _ \| '_ \/ __| |
 | |__| (_) | | | | (_| | | | (_| | |_| |_| | | (_| | |_| | (_) | | | \__ \_|
  \____\___/|_| |_|\__, |_|  \__,_|\__|\__,_|_|\__,_|\__|_|\___/|_| |_|___(_)
                   |___/


Your instance is ready to use!

You can access Coolify through your Public IPV4: http://< your-public-ip >:8000
You can access Coolify through your Public IPv6: http://< your-public-ipv6 >:8000


If your Public IP is not accessible, you can use the following Private IPs:

http://10.0.0.1:8000
http://10.0.1.1:8000
< another-ip-here >

WARNING: It is highly recommended to backup your Environment variables file (/data/coolify/source/.env) to a safe location, outside of this server (e.g. into a Password Manager).


============================================================
[< Date     Time   >] Installation Complete
============================================================
[< Date     Time   >] Coolify installation completed successfully
[< Date     Time   >] Version: 4.3.17
[< Date     Time   >] Log file: /data/coolify/source/installation-< date >-< time >.log
```

- Backup your /data/coolify/source/.env file on the VPS to a safe place
- Open port 8000 on firewall
- Open a web browser, and browse to `http://< vps-ip-address >:8000`
  - If a warning appears, Choose to continue to http site.
  - If address starts with 'https', change it to 'http', and try again
  - Fill in the Coolify "Create an account" form, and create your Coolify root user.

- After registration we see
  - Welcome to Coolify - Connect your first server and start deploying in minutes
  - Click "Continue"
  - Choose Server Type
    - Click This Machine
      - Wait a few seconds
  - Project Setup
    - Click Skip Setup ( Bottom of page, small letters. )
  - Close pop up forms

---

### Continue with: Configure Coolify - Set Hetzner API Key if you use Hetzner [coolify/set_hetzner_api_key](../install-cpm-cms-prod.md#configure-coolify---set-hetzner-api-key-if-you-use-hetzner-coolifyset_hetzner_api_key)  

---

### References:
- https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys

- https://superuser.com/questions/8077/how-do-i-set-up-ssh-so-i-dont-have-to-type-my-password

- https://askubuntu.com/questions/46930/how-can-i-set-up-password-less-ssh-login

- Following [self hosted installation instructions](https://coolify.io/self-hosted/) for [Coolify](https://coolify.io/)

- https://coolify.io/docs/get-started/installation#quick-installation-recommended
