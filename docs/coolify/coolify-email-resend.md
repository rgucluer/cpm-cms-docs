# Set e-mail with Resend

- Configure Resend to send emails
  - resend.com/emails
    - Domains  
      - Add domain
        - Name: < domain-name >
        - Region: Choose nearest to you
        - Add domain
          - Read from Resend page, then got to you DNS management page, and set your DNS records according to the document. It can change according to DNS provider.
            - DKIM
          - Enable Sending (Green Enabled)
            - SPF
            - DMARC
          - If you enable receiving, also set the mx record for it.

- Copy API Key from Resend
  - Resend -> API Keys:
    - Delete if any unused exiting API keys
    - Create API Key
      - Name: resendsend
      - Permission: Sending access
      - Domain: Select your domain ( < domain-name > )
      - Add
        - View API Key
          - Click copy icon, and store the API key in a safe place
          - After you store the API key to a safe place Click Done

- Coolify Settings -> Manage -> Transactional Email
  - From Name: John Doe
  - From Address: info@< domain-name >
  - Resend
    - API Key: Enter the API Key we created at the previous step
    - Resend delivery: Enabled
    - Click Send Test Email
      - Enter Recipient address and hit Send Email
        - Error: Undefined array key "name"

- Coolify UI -> Notifications -> Email
  - Check: Use system wide (transactional) email settings
  - Notification Settings:
    - Check notifications you want. 
      - (Don't forget!; Resend (free version) has limited resources.)
    - Make a change in Notification events
      - This triggers a save event
    - Click Send Test Email
      - Enter Recipient address and hit Send Email
        - Error: Undefined array key "name"

---

### Continue with : Create a snapshot of the virtual machine [coolify/create-snapshot.md](../install-cpm-cms-dev.md#create-a-snapshot-of-the-virtual-machine-coolifycreate-snapshot)

---

### References
- https://resend.com/docs/dashboard/domains/manage-domains
