# Scratch Pad

<!-- CREATE SHARED PROXY -->
## Create Shared Proxy

You can use a single, centralized nginx-proxy container to manage your applications. This container will act as a reverse proxy and route traffic based on the subdomain to the correct application.

### Create Docker Compose

From the root directory of your VPS create a folder called shared proxy.

```sh
mkdir shared-proxy
```

Enter the directory

```sh
cd shared-proxy
```

Make a file called `docker-compose.yml`

```sh
touch docker-compose.yml
```

Enter file with VIM or NANO and enter contents.

  ```sh
  vi docker.compose.yml
  ```

Enter contents

  ```sh
  services:
    nginx-proxy:
      container_name: nginx-proxy
      image: nginxproxy/nginx-proxy
      restart: unless-stopped
      ports:
        - "80:80"
        - "443:443"
      volumes:
        - /var/run/docker.sock:/tmp/docker.sock:ro
        - ./nginx/html:/usr/share/nginx/html
        - ./nginx/certs:/etc/nginx/certs
        - ./nginx/vhost:/etc/nginx/vhost.d
        - ./nginx/acme:/etc/acme.sh
      networks:
        - proxy-network

    letsencrypt-companion:
      container_name: letsencrypt-companion
      image: jrcs/letsencrypt-nginx-proxy-companion
      restart: unless-stopped
      volumes:
        - /var/run/docker.sock:/var/run/docker.sock:z
        - ./nginx/acme:/etc/acme.sh:rw
      networks:
        - proxy-network
      environment:
        DEFAULT_EMAIL: <yourEmail>

  networks:
    proxy-network:
      external: true
  ```


### Create Proxy Network

Create the proxy-network Docker network by running this bash command (only once):

  ```sh
  docker network create proxy-network
  ```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- VITE SVELTE DOCKER PROJECT -->
## Create Vite Svelte Docker Compose

This is an example of how you may set up your vite project locally. Here we are setting up this app: https://github.com/monatemedia/svelte-counter

### Create Docker Compose

From the root directory of your VPS create a folder called svelte-counter

```sh
mkdir svelte-counter
```

Enter the directory

```sh
cd svelte-counter
```

Make a file called `docker-compose.yml`

```sh
touch docker-compose.yml
```

Enter file with VIM or NANO and enter contents.

```sh
services:
  svelte-counter:
    container_name: svelte-counter
    image: ghcr.io/monatemedia/svelte-counter:latest
    environment:
      VIRTUAL_HOST: monatehub.monatemedia.com
      LETSENCRYPT_HOST: monatehub.monatemedia.com
    networks:
      - proxy-network

networks:
  proxy-network:
    external: true
```

Save and close the the file

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- PYTHON DJANGO DOCKER PROJECT -->
## Create Python Django Docker Project

This is an example of how you may set up your python django project locally. Here we are setting up this app: https://github.com/monatemedia/python-django-achievementhq

### Create Docker Compose

From the root directory of your VPS create a folder called python-django-achievementhq

```sh
mkdir python-django-achievementhq
```

Enter the directory

```sh
cd python-django-achievementhq
```

Make a file called `docker-compose.yml`

```sh
touch docker-compose.yml
```

Enter file with VIM or NANO and enter contents.

```sh
services:
  achievementhq_db:
    image: postgres:latest
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - proxy-network

  achievementhq_web:
    image: ghcr.io/monatemedia/python-django-achievementhq:latest
    restart: unless-stopped
    env_file:
      - .env
    environment:
      VIRTUAL_HOST: achievementhq.monatemedia.com
      LETSENCRYPT_HOST: achievementhq.monatemedia.com
    networks:
      - proxy-network

volumes:
  postgres_data:

networks:
  proxy-network:
    external: true
```

Save and close the file

### Start Centralized Proxy and Applications

Start the centralized `nginx-proxy` setup:

```sh
cd ~
cd shared-proxy
docker compose up
```

Start Each Application

```sh
cd /svelte-counter
docker compose up -d

cd /python-django-achievementhq
docker compose up -d
```

_For more examples, please refer to the [Documentation](https://example.com)_

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- Create Automation Scripts -->
## Create Automation Scripts

You can make management of your various application scripts easier by creating scripts.

### Create a Start Script

Navigate to your home directory

```sh
cd ~
```

Create a new shell script, `start-all.sh`

```sh
touch start-all.sh
```

Open the shell script

```sh
vi start-all.sh
```

Add the following lines to the start-all.sh file. Replace the paths with the actual paths to your docker-compose.yml files:

```sh
#!/bin/bash

echo "Starting centralized proxy..."
cd /shared-proxy
docker compose up -d

echo "Starting svelte-counter app..."
cd /svelte-counter
docker compose up -d

echo "Starting python-django-achievementhq app..."
cd /python-django-achievementhq
docker compose up -d

echo "All services started!"

```

Save and close the VIM editor

Make the script executable by running:

```sh
chmod +x start-all.sh

```

Run the script

```sh
start-all.sh

```

### Create a Stop Script

Navigate to your home directory

```sh
cd ~
```

Create a new shell script, `stop-all.sh`

```sh
touch stop-all.sh
```

Open the shell script

```sh
vi stop-all.sh
```

Add the following lines to the start-all.sh file. Replace the paths with the actual paths to your docker-compose.yml files:

```sh
#!/bin/bash

echo "Stopping python-django-achievementhq app..."
cd /python-django-achievementhq
docker compose down

echo "Stopping svelte-counter app..."
cd /svelte-counter
docker compose down

echo "Stopping centralized proxy..."
cd /shared-proxy
docker compose down

echo "All services stopped!"

```

Save and close the VIM editor

Make the script executable by running:

```sh
chmod +x stop-all.sh

```

Run the script

```sh
stop-all.sh

```

### Create a Reboot Script

Navigate to your home directory

```sh
cd ~
```

Create a new shell script, `reboot-all.sh`

```sh
touch reboot-all.sh
```

Open the shell script

```sh
vi reboot-all.sh
```

Add the following lines to the start-all.sh file. Replace the paths with the actual paths to your docker-compose.yml files:

```sh
#!/bin/bash

# Navigate to each project directory and restart the services
cd /path/to/svelte-counter
docker compose down && docker compose up -d

cd /path/to/python-django-achievementhq
docker compose down && docker compose up -d

# Add more directories as needed following the same pattern

echo "All services have been restarted successfully."

```

Save and close the VIM editor

Make the script executable by running:

```sh
chmod +x reboot-all.sh

```

Run the script

```sh
reboot-all.sh

```

### Optional: Run on Server Reboot

If you want this script to run automatically when the server reboots:

edit your crontab

```sh
crontab -e

```

Add the following line to run the script at startup:

```sh
@reboot reboot-all.sh

```