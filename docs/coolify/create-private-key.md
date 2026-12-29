## Coolify - Create Private Key

- Create Private key in GitHub interface
  - GitHub -> Settings -> Developer Settings -> GitHub Apps -> < github-app-name-vm >
    - Credentials
      - Click `New key`
        - Save file to a safe place

- Add the Private Key to Coolify
  - Coolify Web User Interface:
    - Keys & Tokens
      - Private Keys
        - Click `New Private Key` -> Add manually
          - Name: < coolify-github-private-ssh-key-name-vm >
            - Change name as you want
          - Add an existing key
            - Paste private key file content into Private Key input
            - Continue
            - Save

- Bind the Private Key to the Payload Application
  - Coolify Web User Interface:
    - Integrations -> Sources -> < github-app-name-vm >
      - Private key -> < coolify-github-private-ssh-key-name-vm >
      - Check other values 
        - App ID, Installation ID, Client ID, Client secret
      - Click `Sync Name`
        - GitHub App name and private key name synchronized successfully.
      - Click `Test Connection`
        - Connection successful! Authenticated as GitHub App: < github-app-name-vm >




