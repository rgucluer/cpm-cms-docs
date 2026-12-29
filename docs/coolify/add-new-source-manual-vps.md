## Add new source on VPS - Manual Installation

### Uninstall the app from GitHub user account if it is already installed
- If this is not your first time install, first delete the app from installed apps on your GitHub account.
  - Lists all applications in your account
    - https://github.com/settings/apps
    - Click Edit button on < github-app-name-vm >
      - https://github.com/settings/apps/< github-app-name-vm >
      - Click `Install App` on left menu
        - If app is not installed on the user account, it displays an `Install` button
        - If app is already installed on the user account, it displays a gear icon and a disabled `Installed` label
          - Click the gear icon
            - Click `Danger zone` -> `Uninstall`

### Add New Source manually to Coolify
- Coolify Web UI -> Integrations -> Sources
  - New Source -> GitHub App
    - New GitHub App Form
      - Name: < github-app-name-vm >
        - cpm-cms-for-vm
        - Uncheck `Pull request previews`
        - Continue
        - < github-app-name-vm > - Finish registering this GitHub App before using it as a source 
          - Coolify - Click `Continue Manually`
          - Coolify - This brings settings for the application
          - Open a new webpage
            - Open GitHub
            - Install `GitHub App` on `GitHub user` using GitHub web intarface
              - https://github.com/settings/apps
                - Click Edit of < github-app-name-vm >
              - https://github.com/settings/apps/< github-app-name-vm >
                - Click `Install App` on left menu
                - Click `Install` button next to your GitHub user account
                  - Install < github-app-name-vm > Form
                    - Title : Install on your personal account < Name Surname >
                      - Select `Only select repositories`
                        - Select your GitHub repository from the list
                          - < github-username >/< github-app-name-vm >
                        - Click Install
                        - It redirects to Coolify  Interface - https://coolify.< dev-domain-name >/sources
                        - Sources
                          - Click on < github-app-name-vm >
                            - Fill the form using information from GitHub
                              - Right click on `Repositories` button, and open in a new tab
                                - Click App settings
                              - App ID, Client ID, 
                                - https://github.com/settings/apps/< github-app-name-vm >
                                - Client Secret
                                  - Enter Client Secret from your safe archive
                                    - If you do not have the client secret, create a new one
                              - Installation ID
                                - ID is the last section of the hyperlink on the gear icon
                                  - https://github.com/settings/apps/< github-app-name-vm >/installations
                              - Webhook
                                - You must use the Webhook value stored in your safe archive
                                  - If you do not have the secret, you can create a new one.
                                    If you create a new secret, all related integrations must be renewed.
                              - Private key
                                - Private key must be added before, than selected here
                                - Use the previous one, or create a new one
                                  - How to create a new private key [coolify/create-private-key](./create-private-key.md)
                            - Save changes
                            - Click Sync Name

### Troubleshooting
- A JSON web token could not be decoded [troubleshoot/json-web-token](../troubleshoot/json-web-token.md)
