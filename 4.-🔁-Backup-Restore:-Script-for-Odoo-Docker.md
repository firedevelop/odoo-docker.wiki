
This script restores your full Odoo environment from backups, including:

- 📦 The PostgreSQL database volume (`odoo-docker_odoo-db-data`)
- 🧩 Odoo data volume (`odoo-docker_odoo-web-data`)
- 🧠 Your custom addons (`./addons`)

Save this script alongside the backup script in `~/odoo-docker/`:

```bash
#!/bin/bash

# Ask for the backup base name (without .tar.gz)
echo "🔍 Enter the base name of the backup (e.g., db-data_2025-04-07_20-45-00):"
read BACKUP_NAME

BACKUP_DIR="./backups"

# Check if backup files exist
if [ ! -f "$BACKUP_DIR/db-data_$BACKUP_NAME.tar.gz" ]; then
  echo "❌ $BACKUP_DIR/db-data_$BACKUP_NAME.tar.gz not found"
  exit 1
fi

if [ ! -f "$BACKUP_DIR/web-data_$BACKUP_NAME.tar.gz" ]; then
  echo "❌ $BACKUP_DIR/web-data_$BACKUP_NAME.tar.gz not found"
  exit 1
fi

if [ ! -f "$BACKUP_DIR/addons_$BACKUP_NAME.tar.gz" ]; then
  echo "❌ $BACKUP_DIR/addons_$BACKUP_NAME.tar.gz not found"
  exit 1
fi

echo "🛑 Stopping current containers..."
docker-compose down

echo "🧹 Removing existing volumes..."
docker volume rm odoo-docker_odoo-db-data
docker volume rm odoo-docker_odoo-web-data

echo "♻️ Restoring database volume..."
docker volume create odoo-docker_odoo-db-data
docker run --rm \
  -v odoo-docker_odoo-db-data:/volume \
  -v $(pwd)/$BACKUP_DIR:/backup \
  alpine sh -c "cd /volume && tar xzf /backup/db-data_$BACKUP_NAME.tar.gz"

echo "♻️ Restoring Odoo data volume..."
docker volume create odoo-docker_odoo-web-data
docker run --rm \
  -v odoo-docker_odoo-web-data:/volume \
  -v $(pwd)/$BACKUP_DIR:/backup \
  alpine sh -c "cd /volume && tar xzf /backup/web-data_$BACKUP_NAME.tar.gz"

echo "♻️ Restoring custom addons..."
rm -rf ./addons/*
tar xzf "$BACKUP_DIR/addons_$BACKUP_NAME.tar.gz" -C .

echo "🚀 Starting containers..."
docker-compose up -d

echo "✅ Restore completed successfully."
```