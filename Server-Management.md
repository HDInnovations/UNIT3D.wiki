> [!IMPORTANT]
> The following assumptions are made:
>
> - You have one `root` user and one regular user with sudo privileges on the dedicated server.
> - The regular user with sudo privileges is assumed to have the username `ubuntu`.
> - The project root directory is located at `/var/www/html`.
> - All commands are ran from the project root directory.

### Elevated shell

All SSH and SFTP must be done with the non-root user and use `sudo` on any commands run. Do not use the `root` user.

### File permissions

Everything in `/var/www/html` must be `www-data:www-data` besides `node_modules` which must be `root:root`.

This is achieved and setup with:

```sh
sudo usermod -a -G www-data ubuntu
sudo chown -R www-data:www-data /var/www/html
sudo find /var/www/html -type f -exec chmod 664 {} \;
sudo find /var/www/html -type d -exec chmod 775 {} \;
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
sudo rm -rf node_modules && sudo npm cache clean --force && sudo npm install && sudo npx mix -p
```

### When code is changed

#### PHP

If PHP changes are made, all that's needed is:

```sh
sudo php artisan set:all_cache && sudo systemctl restart php8.3-fpm && sudo php artisan queue:restart
```

#### Static Assets (SCSS, JS)

If SCSS or JS changes are made, all that's needed is:

```sh
sudo npx mix -p
```

### When the domain is changed

```sh
# Update the domain in environment variables: `APP_URL` and `MIX_ECHO_ADDRESS`
sudo nano ./.env

# Refresh the TLS certificate:
certbot --redirect --nginx -n --agree-tos --email=sysop@yourdomain.tld -d yourdomain.tld -d www.yourdomain.tld --rsa-key-size 2048

# Update all the domains listed in the websocket configuration to the new domain
sudo nano ./laravel-echo-server.json

# Restart the chatbox server
sudo supervisorctl reload

# Compile static assets
sudo npx mix -p
```



