# Managing Multiple Apps

Once you have more than one app running on the same VPS, it's worth having a single set of scripts to start, stop, and restart all of them together rather than `cd`-ing into each app's directory by hand every time.

> [!NOTE]
> This is about orchestrating apps that already exist. To scaffold a *new* app's own `docker-compose.yml`, use `denlin services` → `create-docker-compose` instead of hand-writing one — see the app guides for the shape each stack expects.

## Create a Start Script

From your home directory on the VPS:

```sh
cd ~
touch start-all.sh
vi start-all.sh
```

Replace the paths below with the actual paths to each app's directory:

```sh
#!/bin/bash

echo "Starting centralized proxy..."
cd ~/nginx-proxy
docker compose up -d

echo "Starting {app-one}..."
cd ~/{app-one}
docker compose up -d

echo "Starting {app-two}..."
cd ~/{app-two}
docker compose up -d

echo "All services started!"
```

Make it executable and run it:

```sh
chmod +x start-all.sh
./start-all.sh
```

## Create a Stop Script

Same idea, in reverse order — apps down before the proxy:

```sh
cd ~
touch stop-all.sh
vi stop-all.sh
```

```sh
#!/bin/bash

echo "Stopping {app-two}..."
cd ~/{app-two}
docker compose down

echo "Stopping {app-one}..."
cd ~/{app-one}
docker compose down

echo "Stopping centralized proxy..."
cd ~/nginx-proxy
docker compose down

echo "All services stopped!"
```

```sh
chmod +x stop-all.sh
./stop-all.sh
```

## Create a Reboot Script

Restarts every app without touching the proxy:

```sh
cd ~
touch reboot-all.sh
vi reboot-all.sh
```

```sh
#!/bin/bash

cd ~/{app-one}
docker compose down && docker compose up -d

cd ~/{app-two}
docker compose down && docker compose up -d

# Add more apps as needed, following the same pattern

echo "All services have been restarted successfully."
```

```sh
chmod +x reboot-all.sh
./reboot-all.sh
```

## Optional: Run on Server Reboot

To bring everything back up automatically after the VPS itself reboots:

```sh
crontab -e
```

Add:

```sh
@reboot /home/{user}/start-all.sh
```

(use the full path — cron doesn't run with your usual shell's working directory or `PATH`).
