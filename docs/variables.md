## Variables
When you see these variables through the document , enter the values valid for your setup. Do not enter the angle brackets ( < > ).

- Host Machine (Developer PC, Controller PC)
  - local-user-name: System user name
  - workspace: workspace
    - The directory to store software source code.
  - workspace-full-path: /home/< local-user-name >/< workspace >
  - dev-pc-local-ip: Developer PC local IP
  - dev-pc-global-ip: Global IP address that Developer PC connects to internet.
    - Coolify UI -> Settings -> Configuration -> General -> Network addresses
      - Instance public IPv4 
      
- Domain information
  - domain-name: my-domain.com
    - The domain name registered to you. 
    - fqdn.tld
  - dev-domain-name: devserver1.my-domain.com
  - prod-domain-name: cpm-cms.my-domain.com
  - servername: 
      vm: devserver1
      vps: server1

- Payload App
  - payload-app-directory: cpm-cms
  - payload-app-full-path: < workspace-full-path >/< payload-app-directory >
    - example: /home/jack/workspace/cpm-cms

- Virtual Machine
  - vm-name: coolvm
  - vm-user-name: vmuser
  - vm-user-key: vmuser-ssh-key
    - SSH key for < vm-user-name >
  - vm-root-key: Virtual Machine ssh key for root user
  - vm-ssh-port: 22
  - virtual-m-ip: IP of Virtual Machine. Learn from the result of multipass list command.
  - vm-server-name: devserver1

- Virtual Private Server
  - vps-ip-address:
  - vps-server-name : server1 
  - vps-root-key: Virtual Private Server ssh key for root user
  - vps-ssh-port: 22
  - vps-user-name
  - vps-user-key: vps-user-ssh-key

- Coolify
  - coolify-project-name:
    - cpm-cms
    - payload-project
  - coolify-application-name
    - payload
  - coolify-server-name
    - < vm-server-name >
    - < vps-server-name >
    - Coolify Payload Service Name
      - Combine Payload Coolify docker compose service name , and Payload Coolify Resource UUID with a hyphen
        - Click Details button in Configuration -> General section
          - Get UUID
          - < coolify-application-name >-< UUID >
            - payload-some25charsuuidstring1234
  - Databases
    - database-name: mongodb-payload
  - Traefik ( Coolify Proxy )
    - traefik-user : traefikuser
    - traefik-password
    - traefik-encrypted-password
    - lego-email : E-mail registered for letsencrypt
    - lego-service-provider-api-token
      - Read your DNS Provider's documentation.
    - lego-service-provider-env-var : HETZNER_API_TOKEN
      - Look up for your DNS Provider's settings in https://go-acme.github.io/lego/dns/#dns-providers
    - lego-service-provider-dns : hetzner
      - Look up for your DNS Provider's settings in https://go-acme.github.io/lego/dns/#dns-providers
    - traefik-ping-address : https://traefik.my-server.com/ping
  - coolify-github-private-ssh-key-name
    - github-app-cpm-cms
  - Sources
    - Source ID
      - Coolify Web UI -> Sources
        - Click the related App Name (cpm-cms)
          - Source ID is the last section of the URL of this web page.
            - https://`< dev-domain-name >`/source/github/`< Source ID >`

- GitHub
  - github-username: githubuser
  - github-user-key: github-ssh-key
  - github-name-surname: John Doe
  - github-user-email
  - github-repo-name: cpm-cms
  - git-repo-url : https://github.com/< github-username >/cpm-cms
  - github-app-name-vm: 
    - cpm-cms ( Used in Virtual Machine)
  - github-app-name-vps: 
    - cpm-cms-vps ( Used in Virtual Private Server)
    - payload-app-vps ( Used in Virtual Private Server)

- General
  - timezone : Universal
    - Utc
    - Europe/Istanbul


Conventions:

If you see a `$` sign in terminal screen, it means content after `$` sign is a command you enter in a terminal and execute.

```bash
$ ls -la
```

Will use to seperate terminal result screens from command lines.





