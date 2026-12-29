## Add Source to the Project

- Public Git Repository
  - Coolify Web UI -> Projects -> < coolify-project-name > ( production )
    - Click +New Resource
      - Applications 
        - Click `Public Git Repository`
        - Repository URL: https://github.com/< github-username >/< github-repo-name >
          - https://github.com/rgucluer/cpm-cms
          - Click `Check Repository`
          - Build configuration
            - Branch: Leave it as is, we will change it later
            - Build pack: Docker Compose
            - Docker Compose File: docker-compose.yml
            - Base directory: /
            - Compose file: /docker-compose.yml
            - Click `Continue`
              - This will create an application, and display it's settings
                - Set Name: < coolify-application-name >
                  - payload
              - Save changes

### Continue with : Configure the Payload Project [coolify/configure-payload-dev](../payload/publish-payload-app.md#configure-the-payload-project-coolifyconfigure-payload-dev)

---

- Private Git Repository - GitHub App
  - Coolify Web UI -> Projects -> < coolify-project-name > ( production )
    - Click +New Resource
      - Applications 
        - Click `Git Repository ( with GitHub App )`
          - Choose GitHub App: Click < github-app-name-vm > button
            - Choose repository: -> Repository: < github-username >/< github-repo-name >
            - Click Load Repository
              - Build configuration
                - Branch: dev
                - Build Pack: Docker Compose
                - Docker Compose file: docker-compose.yml
                  - Base: directory: /
                  - Compose file: /docker-compose.yml
                  - ATTENTION : File extension is .yml not .yaml. Please check & edit.
                - Continue
              - If successful, this loads docker-compose.yml, opens configuration menu.
                - Application details
                  - Set Name: < coolify-application-name >
                    - payload
                - Save changes

---

### Continue with : Configure the Payload Project [coolify/configure-payload-dev](../payload/publish-payload-app.md#configure-the-payload-project-coolifyconfigure-payload-dev)
