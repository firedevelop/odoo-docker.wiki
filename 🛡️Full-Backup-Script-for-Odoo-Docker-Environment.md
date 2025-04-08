# 🛡️Full Backup Script for Odoo Docker Environment

This script creates a complete backup of your Odoo setup, including:

- 📦 The PostgreSQL database volume (`odoo-docker_odoo-db-data`)
- 🧩 Odoo data files volume (`odoo-docker_odoo-web-data`)
- 🧠 Custom addons directory (`./addons`)

---

### 📄 `backup_odoo.sh`

Save this script in the root directory of your Docker project:

```bash
#!/bin/bash

# Backup filename with date and time
DATE=$(date +"%Y-%m-%d_%H-%M-%S")
BACKUP_DIR="./backups"
mkdir -p $BACKUP_DIR

echo "🔄 Backing up Docker volumes..."

# Backup PostgreSQL database volume
docker run --rm \
  -v odoo-docker_odoo-db-data:/volume \
  -v $(pwd)/$BACKUP_DIR:/backup \
  alpine tar czf /backup/db-data_$DATE.tar.gz -C /volume .

# Backup Odoo web data volume (attachments, filestore, etc.)
docker run --rm \
  -v odoo-docker_odoo-web-data:/volume \
  -v $(pwd)/$BACKUP_DIR:/backup \
  alpine tar czf /backup/web-data_$DATE.tar.gz -C /volume .

echo "📁 Backing up custom addons..."

# Backup custom addons directory
tar czf "$BACKUP_DIR/addons_$DATE.tar.gz" ./addons

echo "✅ Full backup saved in: $BACKUP_DIR"

<a id="4"></a>
## 🔁 Restore Script for Odoo Docker Backup

This script restores your full Odoo environment from backups, including:

- 📦 The PostgreSQL database volume (`odoo-docker_odoo-db-data`)
- 🧩 Odoo data volume (`odoo-docker_odoo-web-data`)
- 🧠 Your custom addons (`./addons`)

---

### 🛠️ Script: `restore_odoo.sh`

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
<a id="4"></a>