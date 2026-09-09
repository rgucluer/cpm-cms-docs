### Manual Installation

#### How to get GitHub App information

- Open your GitHub Account
  - Open your git repository
  - Settings
    - Integrations -> GitHub Apps (Bottom of Left Menu)
      - `< my-github-app >` -> Configure ( Hover over button and get the link)
        - Right most of the link is Installation ID
        - https://github.com/settings/installations/< installation_id >
      - Click `< my-github-app >` -> Configure 
        - Confirm access: Authenticate, and continue
      - Click App Settings (Right of `< my-github-app >` title )
        - This is application settings page (GitHub Web - GitHub App Settings), We can get/set information in this page, and fill the Coolify form.

- On GitHub Web - GitHub App Settings
  - Permissions & Events
    - Repository permissions
      - Administration: Read-only
      - Contents: Read-only
      - Metadata: (Mandatory) Read-only
      - Pull requests: Read & Write
    - Account permissions
      - Email addresses: Read-only
  - Subscribe to events
    - Checked: Pull request
    - Checked: Push
  - Save changes

- On GitHub Web - GitHub App Settings - General
  - Client secrets
    - If you have the current Client secret at hand, ready it for later use
    - If not , Click Generate a new client secret and save the secret for later use.

- On GitHub Web - GitHub App Settings - General
  - Private Keys
    - If you have the current Private Key at hand, ready it for later use
    - If not , Click Generate a private and save the secret for later use.

- Coolify Web UI - https://coolify.`< domain-name >`
  - Do not close GitHub App page, open a new webpage of Coolify and continue
  - Add the related private key to Coolify Keys & Tokens
  - Keys & Tokens
    - Private Keys -> +Add
      - New Private Key Form
        - Name: github-app-`< my-github-app >`
        - Private Key: Copy content of the private key(.pem file) on previous step and paste it here.
        - Form will fill the Public Key value itself. 
        - Save

- Coolify Web UI -> Sources -> Add+
  - New GitHub App
    - Name: `< my-github-app >`
    - Continue
    - Manual Installation
      - Continue

- Coolify Web UI -> Sources -> GitHub App :
  - Take note of Source ID
    - Step 6 of Manual Installation: 
      - https://coolify.io/docs/applications/ci-cd/github/setup-app#manual-installation
      - The last section of the Coolify GitHub App Page URL
        - https://coolify.`< domain-name >`/source/github/`< Source ID >`

- On GitHub Web - GitHub App Settings - General
  - Set Post installation Setup URL
    - Edit URL, paste Source ID as last part of the URL
    - https://`< domain-name >`/webhooks/source/github/install?source=`< Source ID >`

- Coolify Web UI -> Sources -> GitHub App Page
  - App Name: payload-app-123456
  - HTML Url: https://github.com
  - API Url: https://api.github.com
  - User: git
  - Port: 22
  - App Id: `< Get information from GitHub App Page >`  
  - Installation Id: 
    - Installation Id: It is the right most part of GitHub App configure button link
      - https://github.com/settings/installations
      - Hoover over configure button, Installation Id is the last section of the link
  - Client Id: `< Get information from GitHub App Page >`
  - Client Secret: `< Enter GitHub Client Secret here >`
    - You must save Client Secret while creating it. If you do not know the Client Secret, you can create a new one(On GitHub), and enter the new Client Secret to Coolify.
  - Webhook Secret: `< Enter GitHub Webhook Secret here >`
    - If you do not know the Webhook Secret, you can change the secret. But in that case you must update existing integrations.
  - Save
  - Set Private Key
    - You must add the private key created on GitHub to Coolify Keys && Tokens section first, then select this key . 
    - Private Key: Select from list: `< coolify-github-private-ssh-key-name >`
      - github-app-`< my-github-app >`
      - If you can not see the key in select box, save page then refresh the page
  - Save
  - Click Sync Name
    - "GitHub App name and SSH key name synchronized successfully."

---

### Continue with [Add Source to the Project](../payload/publish-payload-cms-vps.md#add-source-to-the-project-vps-coolifyadd-source-to-project-vps)

