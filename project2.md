---
title: "Project 2: Self-Hosted Voting App with Docker Compose on Proxmox"
---

# Project 2: Self-Hosted Voting App with Docker Compose on Proxmox


## 1. Snapshot the VM

Before making any changes, I took a snapshot so I could roll back if anything broke.

In Proxmox: select the VM → Snapshots → Take Snapshot.

![Proxmox Snapshots tab](screenshots/snapshots.png)

---

## 2. Install Docker Engine

Docker is installed from Docker's own apt repository, Source: [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/).

```bash
sudo apt update && sudo apt install -y ca-certificates curl
```
Updates the package list and installs tools needed to download Docker's signing key over HTTPS.

```bash
sudo install -m 0755 -d /etc/apt/keyrings
```
Creates the folder apt uses to store trusted repository keys.

```bash
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
```
Downloads Docker's GPG key so apt can verify Docker's packages are authentic.

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
| sudo tee /etc/apt/sources.list.d/docker.list
```
Adds Docker's repository that matches system specs to apt's sources.

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
Refreshes the package list to include Docker's repo, then installs Docker Engine, its CLI, the container runtime, and the Compose plugin.

### Post-install checks

```bash
sudo systemctl enable --now docker
```
Starts Docker now and at every boot, which is required for the app to come back after a reboot.

```bash
systemctl is-enabled docker
```
Confirms Docker is set to start at boot.

```bash
sudo docker run --rm hello-world
```
Runs a test container to prove Docker works, then removes it.

```bash
docker compose version
```
Confirms the Compose plugin is installed.

---

## 3. Deploy the Example Voting App

The [Example Voting App](https://github.com/dockersamples/example-voting-app) has five services:

 vote:  Python web page where users vote (port 8080)
 redis:  Queue that holds incoming votes
 worker:  .NET service that moves votes from Redis into Postgres
 db:  Postgres database that stores all results (the persistent data) 
 result:  Node.js page showing live results (port 8081)

```bash
mkdir -p ~/voting-app && cd ~/voting-app
```
Creates a project folder for the app and moves into it.

```bash
nano compose.yaml
```
Create the Compose file with the contents below.

```yaml
services:
  vote:
    image: dockersamples/examplevotingapp_vote
    restart: unless-stopped
    environment:
      - OPTION_A=Cats
      - OPTION_B=Dogs
    ports:
      - "8080:80"
    depends_on:
      redis:
        condition: service_healthy
    networks: [front-tier, back-tier]

  result:
    image: dockersamples/examplevotingapp_result
    restart: unless-stopped
    ports:
      - "8081:80"
    depends_on:
      db:
        condition: service_healthy
    networks: [front-tier, back-tier]

  worker:
    image: dockersamples/examplevotingapp_worker
    restart: unless-stopped
    depends_on:
      redis:
        condition: service_healthy
      db:
        condition: service_healthy
    networks: [back-tier]

  redis:
    image: redis:alpine
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      retries: 10
    networks: [back-tier]

  db:
    image: postgres:15-alpine
    restart: unless-stopped
    environment:
      - POSTGRES_USER=REDACTED
      - POSTGRES_PASSWORD=REDACTED
    volumes:
      - ./data/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
    networks: [back-tier]

networks:
  front-tier:
  back-tier:
```

```bash
docker compose up -d
```
Downloads the images and starts all five containers in the background.

```bash
docker compose ps
```
Lists the containers and their status. All five should be listed as up, with db and redis marked healthy.

![docker compose ps](screenshots/compose-ps.png)

The vote page at `http://<vm-ip>:8080`:

![Vote page](screenshots/vote-page.png)

### Reboot test

```bash
sudo reboot
```
Restarts the VM to prove the app comes back by itself.

```bash
cd ~/voting-app && docker compose ps
```
After reconnecting over SSH, confirms all five containers are running again.

---

## 4. Securing the VM

### SSH key-only login

My computer runs Windows, so the key is created and sent from PowerShell, which includes OpenSSH.

#### Create and send the key (PowerShell)

```powershell
ssh-keygen -t ed25519
```
Generates an Ed25519 key pair in `C:\Users\<you>\.ssh\` I accepted all of the default options

```powershell
scp "$env:USERPROFILE\.ssh\id_ed25519.pub" username@<vm-ip>:~/mykey.pub
```
Copies the public key to my home folder on the VM (asks for the VM password). scp copies the file 

```powershell
ssh username@<vm-ip> 'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat ~/mykey.pub >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys && rm ~/mykey.pub'
```
Runs commands on the VM over SSH: creates `~/.ssh`, adds the key to `authorized_keys`, sets the permissions SSH requires (700 on the folder, 600 on the file), and deletes the temporary copy.

#### Verify the key

On the VM:

```bash
ssh-keygen -lf ~/.ssh/authorized_keys
```
Prints the fingerprint of each key in the file. It should match the fingerprint of the key on Windows.

In PowerShell:

```powershell
ssh -o PasswordAuthentication=no username@<vm-ip>
```
Attempts to log in with key while disabling password login.

I kept the original terminal open before disabling passwords to make sure it worked.

#### Disable password login

On the VM:

```bash
sudo nano /etc/ssh/sshd_config
```
Opens the SSH server config. Change this line:

```
PasswordAuthentication no
```

```bash
grep -r PasswordAuthentication /etc/ssh/sshd_config.d/
```
Checks for files that override the previous change. On Ubuntu, `50-cloud-init.conf` sets `PasswordAuthentication yes` which can prevent the previous change from working

```bash
sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf
```

Opens the file that can override the password settings. Change this line as well:

```
PasswordAuthentication no
```

```bash
sudo sshd -T | grep -i passwordauthentication
```
Verifies the changes. It should print `passwordauthentication no`.

```bash
sudo sshd -t && sudo systemctl restart ssh
```
Checks the config for errors, then restarts SSH to apply it.

From a second PowerShell window, I tested that password login is disabled:

```powershell
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password username@<vm-ip>
```
Forces a password-only login attempt.

```
username@<vm-ip>: Permission denied (publickey).
```

### Firewall Settings

```bash
sudo ufw allow OpenSSH
```
Allows SSH so I don't lock myself out of the VM.

```bash
sudo ufw allow 8080/tcp
sudo ufw allow 8081/tcp
```
Opens the vote and result pages. This app has two web front ends so it needs two ports.

```bash
sudo ufw enable
```
Turns the firewall on. Everything else is denied by default.

```bash
sudo ufw status verbose
```
Shows the active rules in the firewall.

```
22/tcp (OpenSSH)           ALLOW IN    Anywhere
8080/tcp                   ALLOW IN    Anywhere
8081/tcp                   ALLOW IN    Anywhere
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)
8080/tcp (v6)              ALLOW IN    Anywhere (v6)
8081/tcp (v6)              ALLOW IN    Anywhere (v6)

```

### Automatic security updates

```bash
sudo apt install -y unattended-upgrades
```
Installs the automatic update service.

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```
Turns automatic updates on.

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```
Verifies updates are on. It should show the following:

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

---

## 5. Backups

### Backup script

```bash
nano ~/backup.sh
```
Create the backup script with the contents below.

```bash
#!/usr/bin/env bash
set -euo pipefail
APP_DIR=/home/username/voting-app
BACKUP_DIR=/home/username/backups
mkdir -p "$BACKUP_DIR"
cd "$APP_DIR"

docker compose stop
trap 'docker compose start' EXIT
tar -czf "$BACKUP_DIR/voting-$(date +%Y%m%d-%H%M%S).tar.gz" -C "$APP_DIR" data

ls -1t "$BACKUP_DIR"/voting-*.tar.gz | tail -n +8 | xargs -r rm --
```

What each part does:

- `set -euo pipefail` stops the script at the first error.
- `APP_DIR` and `BACKUP_DIR` are the paths to the voting app and the backup directory.
- `docker compose stop` stops the app so Postgres isn't writing while the files are copied.
- `trap 'docker compose start' EXIT` restarts the app.
- `tar -czf ...` compresses the `data` folder into a timestamped archive.
- `ls -1t | tail -n +8 | xargs -r rm --` sorts archives newest first and only keeps the most recent 7 archives

```bash
chmod +x ~/backup.sh
```
Makes the script executable.

```bash
sudo ~/backup.sh
sudo ~/backup.sh
```
Runs the backup twice.

```bash
ls -lh ~/backups
```
Lists the archives.

```
-rw-r--r-- 1 root root 4.6M Dec  7 08:27 voting-20261207-082718.tar.gz
-rw-r--r-- 1 root root 4.5M Dec  7 08:27 voting-20261207-082744.tar.gz
```

### Proxmox VM backup

In Proxmox: select the VM → **Backup** → **Backup now** → mode **Snapshot**. This backs up the whole VM, as opposed to just the app data.
![Proxmox Backup tab](screenshots/proxmox-backup.png)

---

## 6. Restore Drill

I cast votes from several browsers at `http://<vm-ip>:8080`, then checked the results.

![Results before](screenshots/results-before.png)

```bash
cd ~/voting-app
docker compose exec db psql -U postgres -c "SELECT vote, count(*) FROM votes GROUP BY vote;"
```
Queries Postgres directly to show the stored vote counts.

```
 vote | count
------+-------
 b    |     3
 a    |     2
(2 rows)
```

```bash
sudo ~/backup.sh
```
Takes a backup that includes these votes.

### Delete the data

```bash
docker compose down
```
Stops and removes the containers.

```bash
sudo rm -rf data
```
Deletes all of the app's persistent data.

```bash
docker compose up -d
```
Starts the app with an empty database to prove the data is gone.

![Results after delete](screenshots/results-empty.png)

### Restore

```bash
docker compose down
```
Stops the app before restoring.

```bash
LATEST=$(ls -1t ~/backups/voting-*.tar.gz | head -n 1)
echo "$LATEST"
```
Finds the newest archive and prints its name to verify.

```bash
sudo tar -xzf "$LATEST" -C ~/voting-app
```
Extracts the archive, recreating ~/voting-app/data.

```bash
docker compose up -d
```
Starts the app on the restored data.

### After: data is back

![Results after restore](screenshots/results-after.png)

```bash
docker compose exec db psql -U postgres -c "SELECT vote, count(*) FROM votes GROUP BY vote;"
```
Confirms the counts match the "before" query.


```
 vote | count
------+-------
 b    |     3
 a    |     2
(2 rows)
```

---

