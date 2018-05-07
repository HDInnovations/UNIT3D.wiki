1. Install OS

    `Ubuntu Server 17.10 "Artful Aardvark" (64bits)`

    or

    `Ubuntu Server 16.04.4 LTS "Xenial Xerus" (64bits)`
    
2. Get repositories for the latest software:

    ```
    sudo add-apt-repository -y ppa:nginx/development
    sudo add-apt-repository -y ppa:ondrej/php
    sudo apt-get update
    ```
    
3. Then we'll install the needed software:

    #### Tools
    ```
    sudo apt-get install -y git tmux vim curl wget zip unzip htop nano build-essential
    ```
    
    #### Supervisor
    ```
    sudo apt-get install supervisor
    ```

    #### Redis
    ```
    sudo apt-get install redis-server
    ```

    #### Nginx
    ```
    sudo apt-get install -y nginx
    ```

    #### PHP
    ```
    sudo apt-get install php-pear php7.2-curl php7.2-dev php7.2-gd php7.2-mbstring php7.2-zip php7.2-mysql php7.2-xml php7.2-fpm
    ```
    
    #### NodeJS and NPM
    ```
    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
    sudo apt-get install -y nodejs
    ```
    
4. Configure PHP:

    ```
    sudo nano /etc/php/7.2/fpm/php.ini
    ```

    FIND
    ```
    ;cgi.fix_pathinfo=1
    ```
    REPLACE WITH
    ```
    cgi.fix_pathinfo=0
    ```

    Save and close

	Now restart php-fpm
    ```
    sudo systemctl restart php7.2-fpm
    ```
    
 5. Install MySQL:

    ```
    sudo apt-get install mysql-server
    ```

    ```
    mysql_secure_installation
    ```
    
 6. Configure Nginx:

    ```
    sudo nano /etc/nginx/sites-available/default
    ```

    ```
    server {
    listen 80 default_server;

    root /var/www/html/public;

    index index.html index.htm index.php;

    server_name example.com;

    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
       include snippets/fastcgi-php.conf;
       fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
    }
    }
    ```
    Save and close.

	Now restart nginx
    ```
    sudo systemctl reload nginx
    ```
    
7. Secure Nginx with Let's Encrypt

    https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-16-04
    
8. Configure and start supervision to handle job processing

    ```
    nano /etc/supervisor/conf.d/unit3d.conf
    ```
    
    Example:
    
    ```
    [program:unit3d-queue]
    process_name=%(program_name)s_%(process_num)02d
    command=php /var/www/html/artisan queue:work --sleep=3 --tries=3
    autostart=true
    autorestart=true
    user=www-data
    numprocs=2
    ```
    
    Note: Change the command path to that of your particular app. User you will probably want to change to something like your web server be it apache or www-data. All of these things are up to you. Once this is done, save and close!
    
    Next lets load new config and start the process. 
    
    Run:
    ```
    supervisorctl reread && supervisorctl update
    ```
    
    Make sure there running and all is good!
    
    Run: 
    ```
    supervisorctl
    ```
    
    If you see something like following your good to go!
    ```
    unit3d-queue:unit3d-queue_00     RUNNING   pid 7946, uptime 0:00:12
    unit3d-queue:unit3d-queue_01     RUNNING   pid 7945, uptime 0:00:12
    ```
    