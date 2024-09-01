**Note:** This guide assumes you are using a `sudo` user named `ubuntu`.

## 1. Install and Configure Meilisearch

### 1.1 Install Meilisearch

1. Install the latest version of Meilisearch:

    ```sh
    curl -L https://install.meilisearch.com | sh
    sudo mv ./meilisearch /usr/local/bin/
    ```

### 1.2 Set Up Directories

1. Create the necessary directories:

    ```sh
    sudo mkdir -p /var/lib/meilisearch/data /var/lib/meilisearch/dumps /var/lib/meilisearch/snapshots
    sudo chown -R ubuntu:ubuntu /var/lib/meilisearch
    sudo chmod -R 750 /var/lib/meilisearch
    ```

### 1.3 Generate Master Key

1. Generate a 16-byte master key:

    ```sh
    openssl rand -hex 16
    ```

### 1.4 Configure Meilisearch

1. Download the default configuration file:

    ```sh
    sudo curl https://raw.githubusercontent.com/meilisearch/meilisearch/latest/config.toml -o /etc/meilisearch.toml
    ```

2. Update the following in `/etc/meilisearch.toml`:

    ```toml
    env = "production"
    master_key = "your_16_byte_master_key"
    db_path = "/var/lib/meilisearch/data"
    dump_dir = "/var/lib/meilisearch/dumps"
    snapshot_dir = "/var/lib/meilisearch/snapshots"
    ```

### 1.5 Create and Enable Service

1. Create the systemd service file:

    ```sh
    sudo nano /etc/systemd/system/meilisearch.service
    ```

    Add:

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

2. Enable and start the service:

    ```sh
    sudo systemctl enable meilisearch
    sudo systemctl start meilisearch
    sudo systemctl status meilisearch
    ```

## 2. Configure UNIT3D for Meilisearch

### 2.1 Update `.env`

1. Edit the UNIT3D `.env` file:

    ```sh
    sudo nano /var/www/html/.env
    ```

2. Add the following:

    ```env
    SCOUT_DRIVER=meilisearch
    MEILISEARCH_HOST=http://127.0.0.1:7700
    MEILISEARCH_KEY=your_16_byte_master_key
    ```

### 2.2 Clear Configuration and Restart Services

1. Clear the UNIT3D configuration cache and restart services:

    ```sh
    sudo php artisan set:all_cache
    sudo systemctl restart php8.3-fpm
    sudo php artisan queue:restart
    ```

## 3. Maintenance

### 3.1 Reloading Data and Syncing Indexes

1. **Reload Data:** Whenever Meilisearch is upgraded (e.g., from 1.9 to 1.10) or during the initial setup, the database must be reloaded:

    ```sh
    sudo php artisan scout:import "App\Models\Torrent"
    ```

2. **Sync Index Settings:** After UNIT3D updates, particularly when new columns are added to the index or filtering on additional fields is required, sync the index settings to ensure they are up to date:

    ```sh
    sudo php artisan scout:sync-index-settings
    ```

## See Also

For further details, refer to the [official Meilisearch documentation](https://www.meilisearch.com/docs/guides/deployment/running_production).