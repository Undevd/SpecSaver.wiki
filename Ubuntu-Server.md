These instructions have been tested against Ubuntu Server versions 14.04 LTS and 16.04 LTS.

# System

## Set proxy

_If you aren't using a proxy, skip this step._

Update the proxy placeholders below before executing the commands.

```bash
export http_proxy="PROTOCOL://URL:PORT"
export https_proxy="PROTOCOL://URL:PORT"
export ftp_proxy="PROTOCOL://URL:PORT"
```


# Apt

## Set proxy

_If you aren't using a proxy, skip this step._

```bash
nano /etc/apt/apt.conf
```

Update the proxy placeholders below, then replace the contents of the file with it.

```bash
Acquire::http::proxy "PROTOCOL://URL:PORT";
Acquire::https::proxy "PROTOCOL://URL:PORT";
Acquire::ftp::proxy "PROTOCOL://URL:PORT";
```

## Update packages

```bash
sudo apt-get update
sudo apt-get upgrade
```


# Node JS

## Set proxy

_If you aren't using a proxy, skip this step._

```bash
nano ~/.curlrc
```

Update the proxy placeholders below, then replace the contents of the file with it.

```bash
proxy = PROTOCOL://URL:PORT
```

## Set version

```bash
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
```

## Install

```bash
sudo apt-get install nodejs
```

## Set 'node' alias for 'nodejs'

```bash
sudo ln -s /usr/bin/nodejs /usr/bin/node
```


# NPM

## Set proxy

_If you aren't using a proxy, skip this step._

Update the proxy placeholders below before executing the commands.

```bash
npm config set proxy "PROTOCOL://URL:PORT"
npm config set https-proxy "PROTOCOL://URL:PORT"
```


# Git

## Install

```bash
sudo apt-get install git-all
```


# Mongo DB

## Install

If you aren't using a proxy, remove ```http-proxy="PROTOCOL://URL:PORT"``` from the first line. Otherwise, update it before executing the command.

```bash
sudo apt-key adv --keyserver-options http-proxy="PROTOCOL://URL:PORT" --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927
echo "deb http://repo.mongodb.org/apt/ubuntu "$(lsb_release -sc)"/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list
sudo apt-get install -y mongodb-org
```

## Create data directory

```bash
sudo mkdir -p /data/db/
sudo chown `id -u` /data/db
```

## Start the service

```bash
sudo systemctl start mongod
sudo systemctl enable mongod
```


# Nginx

## Stop the Apache service

```bash
sudo apachectl stop
```

## Install

```bash
sudo apt-get install nginx
```

## Configuration

```bash
sudo nano /etc/nginx/sites-available/default
```

Replace the file contents with the following, changing the ```EXTERNAL_URL``` as required:

```nginx
server {
    listen 80;

    server_name EXTERNAL_URL;

    location / {
        proxy_pass http://127.0.0.1:4450;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

## Restart the service

```bash
sudo service nginx restart
```


# SpecSaver

## Clone repository

Set "```CHECKOUT_FOLDER```" below. When you clone the repository, a new folder called "Specsaver" will be placed inside it with the source code.

```bash
cd "CHECKOUT_FOLDER"
git clone git://github.com/zeroish/specsaver
cd specsaver
```

## Install global NPM packages

```bash
sudo npm install -g gulp
sudo npm install -g bower
sudo npm install -g http-server
```

## Set Bower proxy

_If you aren't using a proxy, skip this step._

```bash
sudo nano .bowerrc
```

Replace the file contents with the following, changing the proxy placeholders as required:

```json
{
	"directory": "public/vendor",
	"proxy": "PROTOCOL://URL:PORT",
	"https-proxy": "PROTOCOL://URL:PORT"
}
```

## Install SpecSaver NPM packages

```bash
npm install
```


# Running the application

```bash
cd SPECSAVER_LOCATION
gulp
```