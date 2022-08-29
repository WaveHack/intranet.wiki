# Installing the OS

Download & write Raspberry Pi OS Lite (64-bit) to Micro SD and boot it.

Optionally set keyboard layout.

Create your user ($USER) on first boot.

`sudo raspi-config`

* System Options
    * Set up wifi
    * Set hostname ($HOSTNAME)
    * Set login to 'B1 Console' (no autologin)
* Interface Options
    * Enable SSH server
* Localisation[sic] Options
    * Set locale (en_US.UTF-8)
    * Set timezone

Exit out of raspi-config.

Update system:

`sudo apt update && sudo apt upgrade`

Get Raspberry Pi's IP address ($IP) with `ip addr`.

Reboot.

# Connecting from your workstation

Set up ~/.ssh/config entry on your workstation:

```
HostName pi
    HostName: $IP
    User $USER
```

Run `ssh-copy-id pi` from workstation

Test SSH connection with `ssh pi`

Disconnect monitor and keyboard from Raspberry Pi and plug in ethernet if you haven't done so already.

# Installing software

System packages:

`sudo apt install git git-crypt python3-pip vim`

Docker & Docker Compose:

`curl --silent --show-error --location https://get.docker.com | sh`

`pip3 install docker-compose`

# Set up repository

Prerequisites: Valid GPG key to unlock git-crypt

On your workstation:

```
git-crypt export-key ./git-crypt.key
scp git-crypt.key pi:~/
```

On the Raspberry Pi:

```bash
cd # to /root
git clone https://github.com/WaveHack/intranet
cd intranet
git-crypt unlock ../git-crypt.key
cp .env.example .env
```

Update the .env file.

Start everything with: `docker-compose up -d`

# Enabling backups

Add a crontab entry with: `crontab -e`

Insert at the bottom:

```
0 */6 * * * /root/intranet/bin/backup-volume vaultwarden intranet_vaultwarden_data vaultwarden
```
