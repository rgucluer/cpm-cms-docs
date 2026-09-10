
- If database is used by an older Payload App deployment it may contain inconsistent content.
  - Stop Payload App
    - Delete database
    - Recreate database
    - Copy Mongo URL (internal) value
      - Paste it to payload service Environment Variable DATABASE_URL
        - Update variable
    - Actions -> Deploy (without cache)
  - TODO: Find a more convenient and nondestructive way to solve this situation.

- Check ownership of files/directories in payload container

- Last resort: Wipe & start over Payload CMS [coolify/wipe-n-start-over-payload](../coolify/wipe-n-start-over-payload.md)

--- 

### Back to [Troubleshooting](../troubleshooting.md)

