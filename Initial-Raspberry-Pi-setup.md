# Install OS

Download & install Raspberry Pi OS Lite (64-bit).

Login with: pi/raspberry

Set up Wi-Fi & locale settings with  `sudo raspi-config`

# Set up user accounts

Set root password with `sudo passwd`

Login as root

Remove default pi user with `deluser --remove-home pi`

## Enable SSH as root

/etc/ssh/sshd_config: `PermitRootLogin Yes`

`systemctl reload ssh`

Optional: Connect the Raspberry Pi to ethernet at this point. Else you probably want to update the workstation ssh config later.

Get Raspberry Pi's IP address with `ip addr`

Set up ~/.ssh/config entry on workstation:

```
HostName pi
    HostName: $ip_addr
    User root
```

Run `ssh-copy-id pi` from workstation

Test SSH connection with `ssh pi`

Edit: /etc/ssh/sshd_config: `#PermitRootLogin: prohibit-password`

`systemctl reload ssh`

Disconnect monitor + keyboard from Raspberry Pi

# System packages

```
apt update
apt upgrade
apt install git git-crypt python3-pip vim
```

# Install Docker & Docker Compose

`curl --silent --show-error --location https://get.docker.com | sh`

`pip3 install docker-compose`

# Download & set up repository

Prerequisites: Valid GPG key to unlock git-crypt

Workstation:

```
git-crypt export-key ./git-crypt.key
scp git-crypt.key pi:~/
```

Raspberry Pi:

```bash
cd # to /root
git clone https://github.com/WaveHack/intranet
cd intranet
git-crypt unlock ../git-crypt.key
cp .env.example .env
```

Update the .env file.

# Start everything

`docker-compose up --build -d`

# Enable backups

`crontab -e`

Add:

```
0 */6 * * * /root/intranet/bin/backup-volume vaultwarden intranet_vaultwarden_data vaultwarden
```
