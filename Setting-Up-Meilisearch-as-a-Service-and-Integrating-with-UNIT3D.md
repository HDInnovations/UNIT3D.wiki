**Note:** This guide assumes you are using a `sudo` user named `ubuntu`.

## 1. Install and Configure Meilisearch

### 1.1 Install Meilisearch

```bash
curl -L https://install.meilisearch.com | sh
sudo mv ./meilisearch /usr/local/bin/
```

### 1.2 Set Up Directories

```bash
sudo mkdir -p /var/lib/meilisearch/data /var/lib/meilisearch/dumps /var/lib/meilisearch/snapshots
sudo chown -R ubuntu:ubuntu /var/lib/meilisearch
sudo chmod -R 750 /var/lib/meilisearch
```

### 1.3 Generate Master Key

```bash
openssl rand -hex 16
```

### 1.4 Configure Meilisearch

```bash
sudo curl https://raw.githubusercontent.com/meilisearch/meilisearch/latest/config.toml -o /etc/meilisearch.toml
sudo nano /etc/meilisearch.toml
```

Update the following:

```toml
env = "production"
master_key = "your_16_byte_master_key"
db_path = "/var/lib/meilisearch/data"
dump_dir = "/var/lib/meilisearch/dumps"
snapshot_dir = "/var/lib/meilisearch/snapshots"
```

### 1.5 Create and Enable Service

```bash
sudo nano /etc/systemd/system/meilisearch.service
```

Service file content:

```ini
[Unit]
Description=Meilisearch
After=systemd-user-sessions.service

[Service]
Type=simple
WorkingDirectory=/var/lib/meilisearch
ExecStart=/usr/local/bin/meilisearch --config-file-path /etc/meilisearch.toml
User=ubuntu
Group=ubuntu
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable meilisearch
sudo systemctl start meilisearch
sudo systemctl status meilisearch
```

---

## 2. Configure Laravel for Meilisearch

### 2.1 Update `.env`

```bash
sudo nano /var/www/html/.env
```

Add:

```plaintext
SCOUT_DRIVER=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=your_16_byte_master_key
```

### 2.2 Clear Configuration and Restart Services

```bash
sudo php artisan set:all_cache
sudo systemctl restart php8.3-fpm
sudo php artisan queue:restart
```

---

## 3. Configure Meilisearch Indexes

### 3.1 Sync Index Settings

```bash
sudo php artisan scout:sync-index-settings
```

---

## 4. Import Data into Meilisearch

### 4.1 Import Models

```bash
sudo php artisan scout:import "App\Models\Torrent"
```

---

## See Also

For further details, refer to the [official Meilisearch documentation](https://www.meilisearch.com/docs/guides/deployment/running_production).