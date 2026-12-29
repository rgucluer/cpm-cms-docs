## Coolify - Add a new Source

- For public git repository continue with `Add Source to the Project` [coolify/add-source-to-project](./add-source-to-project.md)
  - It will be easier if your git repository is public
- For private git repository continue reading

Following Coolify documentation https://coolify.io/docs/applications/ci-cd/github/setup-app

Visit `https://coolify.< dev-domain-name >`

- Coolify Web UI -> Integrations -> Sources 
  - New Source -> GitHub App
    - New GitHub App Form
      - Name: < github-app-name-vm >
        - cpm-cms-for-vm
      - Uncheck `Pull request previews`
      - Continue
      - < github-app-name-vm > - Finish registering ...
        - There are two options:
          - [Automated Installation](#automated-installation)
            - Use this for creating a new GitHub App for your source repository
          - [Manual Installation](./add-new-source-manual-vm.md)
            - Use this for connecting to an existing GitHub App for your source repository

- TODO: Implement with other git providers (GitLab, Gitea)

### Automated Installation

- Automated Installation
  - Webhook endpoint: Use an instance endpoint
  - Instance endpoint: Use https://coolify.< dev-domain-name >
  - Mandatory permissions
    - Contents: read 
    - Metadata: read 
    - Email: read
  - Preview deployment access:
    - Do not update pull requests
  - GitHub deployments
    - Do not create GitHub deployments
  - Click Register With GitHub
  - Confirm access
    - Authenticate
  - Create GitHub App: 
    - GitHub App name: < github-app-name-vm >
      - The name must be unique across GitHub.
      - If you can not create an app with this name, choose another name as you wish
    - Click `Create GitHub App` for `< github-username >`
    - Complete GitHub Installation
      -Warning: Repository access has not been installed yet. Complete this step before attaching the source to an application.
    - Click `Install Repositories`
      - Authorization Form - Install < github-app-name-vm >
        - Install on your personal account < github-username >:
        - Click: Only select repositories
          - Select from "Select repositories"
            - `< github-username >`/`< github-repo-name >`
        - Click Install
  - We are back in Coolify UI
    - Sources -> < github-app-name-vm >
      - Settings -> General
        - App Name: < github-app-name-vm >
      - Click `Sync Name`
        - GitHub App name and private key name synchronized successfully.
      - Click `Test Connection`
        - Connection successful! Authenticated as GitHub App: < github-app-name-vm >
      - Take a note of the values in this page, store in a safe archive for later use
---

#### Continue with : Add Source to the Project [coolify/add-source-to-project](../payload/publish-payload-app.md#add-source-to-the-project-coolifyadd-source-to-project)

---

On GitHub Web -> GitHub App
- https://github.com/settings/apps/`< github-app-name >`

On Coolify Web UI -> GitHub App
- Coolify Web UI -> Integrations -> Sources -> `< github-app-name >`
  - https://coolify.`< dev-domain-name >`/source/github/`< Source ID >`

---

## References

- https://coolify.io/docs/applications/ci-cd/github/setup-app

