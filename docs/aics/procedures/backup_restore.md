# Backup & Restore procedure

## PostgreSQL

### Backup

Backups of the AICS PostgreSQL database are taken every day at 14:23 (default time). The backup process is fully automated and does not require any manual intervention.
The backup files are stored in the Aiven backup storage for 3 days.

### Restore

To restore a backup of the AICS PostgreSQL database, you can use the Aiven UI.

1. Go to the following page: https://console.aiven.io/account/a2bc6bb0a25f/project/fras-p-upa/services/pg-upload-assistant-pg/backups
2. Click on the Fork button
3. Select the backup you want to restore (Latest or point in time)
4. Ensure the other parameters are correct (it should be the same as the current configuration) and click on the Create Fork button to start the fork process
5. Once the fork process is complete, you will have a new PostgreSQL service with the restored data.
6. You can then update your application configuration to point to the new service.

## Valkey

### Backup

Backups of the AICS Valkey database are taken every 12 hours. The backup process is fully automated and does not require any manual intervention.
The backup files are stored in the Aiven backup storage for 1 day.

### Restore

1. Go to the following page: https://console.aiven.io/account/a2bc6bb0a25f/project/fras-p-upa/services/valkey-valkey-aics-prod/backups
2. Click on the Fork button
3. Select the backup you want to restore (Latest or point in time)
4. Ensure the other parameters are correct (it should be the same as the current configuration) and click on the Create Fork button to start the fork process
5. Once the fork process is complete, you will have a new Valkey service with the restored data.
6. You can then update your application configuration to point to the new service.
