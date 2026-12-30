# My HomeLab / Media Server
This is just for me to document my progress as I set up my own Home Lab for IT server and cybersecurity testing, as well as a Media Server.


### Architeture
The host machine (server) will be running Proxmox VE as the OS.
It will initially consist of three SSD drives:
 - 1 x 250GB drive will have Proxmox VE OS, ISOs and Templates -- In this guide it is mounted in Proxmox/Limux as: sdb
 - 1 x 250GB drive will store the Virtual Machines -- In this guide it is mounted in Proxmox/Limux as: sdc
 - 1 x 1TB drive will store media files for the media server, including a temporary space (folder) for temp storage of downloads -- In this guide it is mounted in Proxmox/Limux as: sda


### The HomeLab
This will be used for two things: an on-prem Windows Server setup including Domain Controller(s), Active Directory, etc., but will have access to the internet for Windows updates, etc. The other use will be an isolated Cybersecurity test lab, using Kali Linux as the attacking machine OS, and various Metasploitable VMs to test attacks. The Cybersecurity lab will be totally isolated from the rest of the network and will have no internet access.


### The Media Server
This will act as a server for movies to be playable on my smart TV or other endpoint devices. We will use Jellyfin as the media server, with various add-ons and extras so that a user can request a movie that isn't currently in the media library, and subtitles will also be downloaded for the movie. The aim is to have as much automation as possible to give the user as clean and trouble-free an experience as possible.


# Initial Proxmox VE Install and Setup
## Installing Proxmox VE
 Download the latest version of Proxmox VE. It will come as an ISO file, so use something like Rufus to create a bootable USB installation stick
- Using the USB stick, boot from the USB stick to install Proxmox VE
   - Choose "Install Proxmox VE (Graphical)"
   - Target Harddisk: Select the sdb - 250GB SSD. Click Options and ensure the filesystem is set to ext4 (leave the defaults for hdsize, swapsize, etc.).
   - Location & Timezone: Set to United Kingdom / Europe/London.
   - Password & Email: Set a strong root password and enter an email address.
   Management Network Configuration:
    - Management Interface: Select the wired Ethernet adapter.
    - Hostname (FQDN): pve.homelab.local
    - IP Address (CIDR): 192.168.178.100/24 (Note: Check the router's DHCP range to ensure .100 isn't already assigned to another device, or pick a higher unused IP like 192.168.178.200/24).
    - Gateway: 192.168.178.1
    - DNS Server: 192.168.178.1
   - Verify Access: Once the installation finishes and the system reboots, unplug the USB drive. On another device, such as a laptop, open a browser and go to https://192.168.178.100:8006 (accept the self-signed certificate warning) and log in with username root and your password.


## Configure Free Update Repositories & Update
Before creating any VMs or containers, we need to switch Proxmox to the free, non-subscription update repositories (otherwise updates will fail).

 - In the Proxmox web interface, look at the left sidebar under "Datacenter" and click on the node (pve).
 - Go to Updates -> Repositories.
 - There will be a few entries enabled, two of which mention https://proxmox.com (one for pve-enterprise and one for ceph). Select each one and click Disable at the top.
 - Click Add at the top, select No-Subscription from the dropdown, and click Add.
 - Now go to Updates (just above Repositories) -> click Refresh, wait for it to finish, and then click Upgrade (this opens a terminal window; type Y and hit Enter when prompted to install updates).


## Storage Setup
By default, Proxmox already puts ISO images and Container templates on the local storage (which sits on our first 250GB Proxmox OS SSD), so we don't even have to change anything for that! But now we need to set up the VM storage and Media storage drives.

 - Click on the node (pve) in the left sidebar -> go to Disks.
 - Identify the two unused drives, sdc and sda (one ~250GB, one ~1TB—their "Usage" column will say No or Unknown).
 - If either drive has old partitions on it from before, select it and click "Wipe Disk" at the top.
 - Set up the second 250GB SSD (for VMs):
    - In the left menu under pve -> Disks, click LVM-Thin.
    - Click Create: Thinpool at the top.
    - Select the unused 250GB SSD (sdc), name it vm-storage, leave "Add Storage" checked, and click Create.
 - Set up the 1TB SSD, sda (strictly for Media File Storage):
    - In the left menu under pve -> Disks, click Directory.
    - Click Create: Directory at the top.
    - Select your 1TB SSD, set Filesystem to ext4, name it media-storage, leave "Add Storage" checked, and click Create.
    - To ensure nothing else accidentally uses the media drive, go to Datacenter -> Storage, select media-storage, click Edit, and set Content strictly to only "Disk image" (which covers virtual hard drives/mount points for the media container).


# Media Server - Architecture & Container Setup
## Download Debian 12 Container Template
 - Click on local (under the pve node in the left sidebar).
 - Click CT Templates -> click the Templates button at the top.
 - In the search bar, type debian-12 and select debian-12-standard.

## Create CT 100 (media-server) -- our media server container
 - Click the "Create CT" button in the top-right corner of Proxmox.
 - General:
    - CT ID: 100
    - Hostname: media-server
    - Unprivileged container: Uncheck this box (Required for clean direct mounting of your 1TB SSD and Samba permissions).
    - Nesting: We do need "Nesting" but we will enable this later
    - Password: Enter a strong root password.
 - Template:
    - Storage: local
    - Template: debian-12-standard
 - Disks:
    - Storage: vm-storage (the /dev/sdc 250GB SSD)
    - Disk size (GiB): 32
 - CPU:
    - Cores: 4
 - Memory:
    - Memory (MiB): 4096
    - Swap (MiB): 1024
 - Network:
    - Bridge: vmbr0
    - IPv4: Static
    - IPv4/CIDR: `192.168.178.101/24`
    - Gateway (IPv4): `192.168.178.1`
 - DNS: Leave default (use host settings).
 - Confirm: Uncheck "Start after created" and click "Finish"
The task viewer window will pop-up as it sets up the container, and we will most likely get a warning message like:
 - WARN: Systemd 252 detected. You may need to enable nesting.
This is fine, as we will enable Nesting next.

## Enable Nesting (Required for Docker)
 - Click on 100 (media-server) in the left sidebar (under our pve node)
 - Go to Options.
 - Double-click Features, check Nesting, and click OK.

## Prepare & Mount the 1TB SSD media storage drive ( `/dev/sda` ) into CT 100
 - Click on our pve node in the left sidebar -> open Shell (top right).
 - Create the unified /data folder structure on your 1TB SSD (/mnt/pve/media-storage) and set full permissions so both root containers (Jellyfin/Radarr/Sonarr) and UID 1000 containers (Seerr) can read/write smoothly:
 ```
 mkdir -p /mnt/pve/media-storage/data/{torrents/{movies,tv},media/{movies,tv}}
 chmod -R 777 /mnt/pve/media-storage/data
 ```
 - Mount that folder into CT 100 at `/mnt/media`:
```
pct set 100 -mp0 /mnt/pve/media-storage/data,mp=/mnt/media
```
 - Verify the mount line (mp0: /mnt/pve/media-storage/data,mp=/mnt/media) appears in the config:
```
pct config 100
```

## Boot CT 100 & Set Up Samba File Sharing (ie., using a laptop)
 - Click 100 (media-server) -> click Start
 - Once it's started, click "Console" and log in as `root`.
 - Update packages and install Samba + prerequisites:
```
apt update && apt upgrade -y
apt install -y samba ca-certificates curl gnupg nano
```
 - Create the `mediauser` account (UID 1000) and set its Samba password for your laptop:
```
useradd -m -u 1000 -s /bin/bash mediauser
smbpasswd -a mediauser
```
 - Add the `[MediaDrive]` share to `/etc/samba/smb.conf` :
```
cat << 'EOF' >> /etc/samba/smb.conf

[MediaDrive]
   path = /mnt/media
   browseable = yes
   read only = no
   guest ok = no
   valid users = mediauser
   create mask = 0775
   directory mask = 0775
EOF
```
 - (Optional) If the above didn't work, or you just want to manually edit the `smb.conf` file:
```
nano /etc/samba/smb.conf
```
 - (Optional) Scroll all the way to the bottom of the file (use `Page Down` or arrow keys) and paste this block:
```
[MediaDrive]
   path = /mnt/media
   browseable = yes
   read only = no
   guest ok = no
   valid users = mediauser
   create mask = 0775
   directory mask = 0775
```
 - (Optional) Press `Ctrl + O`, then press `Enter` to save, and `Ctrl + X` to exit nano.
 - Restart Samba and verify the share works from a laptop (\\192.168.178.101\MediaDrive on Windows or smb://192.168.178.101/MediaDrive on macOS):
```
systemctl restart smbd
```

# Media Server - Install Docker & Deploy the Updated Media Stack
## Install Docker Engine & Docker Compose Plugin (Official Debian Method)
Inside the 100 (media-server) Console, run these commands to add Docker's official repository and install Docker:
```
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc

tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

apt update
apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
 - Verify Docker Compose is installed cleanly:
```
docker compose version
```


## Create Config Directories with Proper Ownership
Now we create the persistent configuration directories on 250GB VM SSD `(/opt/mediastack)` and assign ownership to `1000:1000 (mediauser)`, which satisfies both Seerr's mandatory non-root `1000:1000` requirement and keeps permissions consistent across all containers and our Samba share:
```
mkdir -p /opt/mediastack/{jellyfin,seerr,qbittorrent,prowlarr,radarr,sonarr,bazarr}/config
chown -R 1000:1000 /opt/mediastack
chown -R 1000:1000 /mnt/media
```


## Create the docker-compose.yml File
Open the compose file `docker-compose.yml` for editing:
```
nano /opt/mediastack/docker-compose.yml
```
Copy and paste this verified configuration (note `init: true` and `user: "1000:1000"` on `seerr`, and unified `/data` path mapping across the `*arr` apps so hardlinking/instant moves work without duplicating disk space):
```
services:
  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
      - JELLYFIN_PublishedServerUrl=http://192.168.178.101:8096
    volumes:
      - /opt/mediastack/jellyfin/config:/config
      - /mnt/media/media:/data/media
    ports:
      - 8096:8096
    restart: unless-stopped

  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    init: true
    user: "1000:1000"
    environment:
      - LOG_LEVEL=info
      - TZ=Europe/London
    volumes:
      - /opt/mediastack/seerr/config:/app/config
    ports:
      - 5055:5055
    restart: unless-stopped

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
      - WEBUI_PORT=8080
    volumes:
      - /opt/mediastack/qbittorrent/config:/config
      - /mnt/media/torrents:/data/torrents
    ports:
      - 8080:8080
      - 6881:6881
      - 6881:6881/udp
    restart: unless-stopped

  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /opt/mediastack/prowlarr/config:/config
    ports:
      - 9696:9696
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /opt/mediastack/radarr/config:/config
      - /mnt/media:/data
    ports:
      - 7878:7878
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /opt/mediastack/sonarr/config:/config
      - /mnt/media:/data
    ports:
      - 8989:8989
    restart: unless-stopped

  bazarr:
    image: lscr.io/linuxserver/bazarr:latest
    container_name: bazarr
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/London
    volumes:
      - /opt/mediastack/bazarr/config:/config
      - /mnt/media/media:/data/media
    ports:
      - 6767:6767
    restart: unless-stopped
```
 - Press `Ctrl + O`, then press `Enter` to save, and `Ctrl + X` to exit nano.


## Start the Containers & Grab qBittorrent's Initial Password
Launch all 7 containers:
```
cd /opt/mediastack
docker compose up -d
```
Check that all 7 containers `STATUS` show as being `Up...`:
```
docker ps
```
Grab `qBittorrent's` temporary password from its startup log (we will change this later):
```
docker logs qbittorrent
```

## Verify All 7 Web Interfaces on a Laptop
Open each link in a laptop's browser to confirm it loads cleanly (do NOT set any settings just yet; we do that next. We just need to make sure the web interfaces load first):
 - Jellyfin: `http://192.168.178.101:8096`
 - Seerr: `http://192.168.178.101:5055`
 - qBittorrent: `http://192.168.178.101:8080`
    - Change the password by going to Tools -> WebUI
    - Check `"Bypass authentication for clients on localhost"` and `"Bypass authentication for clients in whitelisted IP subnets"` with `192.168.178.0/24` if you ever want seamless local access without getting locked out
    - Make sure you scroll all the way down and click `Save`!
 - Prowlarr: `http://192.168.178.101:9696`
 - Radarr: `http://192.168.178.101:7878`
 - Sonarr: `http://192.168.178.101:8989`
 - Bazarr: `http://192.168.178.101:6767`


# Media Server - Wiring the Automation Pipeline & Jellyfin Setup
Since all 7 containers are on the same Docker network and mapped to 192.168.178.101, using 192.168.178.101 for all internal server addresses keeps things simple and consistent.
Now, we MUST make sure that we follow the next steps in the exact order that we have them here.

## Set Up Jellyfin (`http://192.168.178.101:8096`)
 - Give the server a name, ie. `Home Media Server`, then click `Next`
 - Language & Admin User: Select the preferred display language, click `Next`, and create an admin username and password, then click `Next`.
 - Add Media Libraries:
    - Click `Add Media Library` -> Content type: `Movies` -> click the `+` next to `Folders` -> select `/data/media/movies` -> click `OK` -> click `OK`.
    - Click `Add Media Library` -> Content type: `Shows` -> click the `+` next to `Folders` -> select `/data/media/tv` -> click `OK` -> click `OK`.
    - Click `Next`
 - Metadata & Remote Access: Set Metadata language as `English/UK`, click `Next`, keep remote connections `unchecked` for now, and click `Next` and then `Finish`.
 - Smart TV: Whenever you're ready, open our Smart TV's app store, install the Jellyfin app, and connect it to `http://192.168.178.101:8096` using the login details we just created.


## Configure qBittorrent (`http://192.168.178.101:8080`)
 - Click the Gear icon (Options) in the top toolbar -> go to Downloads in the left menu.
 - Change Default Save Path to: `/data/torrents`
 - Scroll to the very bottom and click `Save`.
 - In the left sidebar under `Categories`, right-click `All` (or empty space under `Categories`) -> click `Add Category` and create two categories (leave `Save Path` blank so qBittorrent automatically creates `/data/torrents/movies` and `/data/torrents/tv`):
    - `movies`
    - `tv`

## Set Up Radarr (`:7878`) & Sonarr (`:8989`)
When we first open Radarr (`http://192.168.178.101:7878`) and Sonarr (`http://192.168.178.101:8989`), both will ask to configure `Authentication`:
 - Set `Authentication Method` to `Forms (Login Page)`, `Authentication Required` to `Enabled`, and enter a username and password.

Once logged into both Radarr and Sonarr, complete these three items in each:
 - Add Root Folders:
    - In Radarr (`:7878`): Go to `Settings` -> `Media Management` -> scroll to the bottom -> click `Add Root Folder` -> select `/data/media/movies` -> click `OK`.
    - In Sonarr (`:8989`): Go to `Settings` -> `Media Management` -> scroll to the bottom -> click `Add Root Folder` -> select `/data/media/tv` -> click `OK`.
 - Connect qBittorrent as the Download Client (Do this in BOTH Radarr and Sonarr):
    - Go to `Settings` -> `Download Clients` -> click `+` -> select `qBittorrent`.
    - Name: `qBittorrent`
    - Host: `192.168.178.101`
    - Port: `8080`
    - Username / Password: Our qBittorrent WebUI credentials.
    - Category: Enter `movies` (in Radarr) or `tv` (in Sonarr).
    - Click `Test` (wait for the green checkmark) -> click `Save`.
 - Copy Both API Keys:
    - In Radarr, go to `Settings` -> `General` -> copy the API Key (save it in a notepad temporarily).
    - In Sonarr, go to `Settings` -> `General` -> copy its API Key.

##  Set up FlareSolverr!
It was at this stage that I realised that while setting up Indexers, a lot of them used Cloudflare for DDoS protection, and we need to use FlareSolverr to access them.
*(Note: Also keep in mind that UK ISPs block domains like 1337x.to at the DNS level—if FlareSolverr still hits a block page on 1337x.to, you can change the indexer's Base URL inside Prowlarr's dropdown to one of its official mirror domains like 1337x.st or x1337x.ws).*

### Add FlareSolverr to /opt/mediastack/docker-compose.yml**
In our 100 (media-server) Console, open the compose file:
```
nano /opt/mediastack/docker-compose.yml
```
Scroll to the very bottom and add the flaresolverr service (make sure its indentation matches the other services like bazarr:):
```
  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    environment:
      - LOG_LEVEL=info
      - TZ=Europe/London
    ports:
      - 8191:8191
    restart: unless-stopped
```
Save and exit (`Ctrl + O`, `Enter`, `Ctrl + X`).

### Start FlareSolverr
```
cd /opt/mediastack
docker compose up -d
```


## Set Up Prowlarr (`http://192.168.178.101:9696`) 
 - Complete the initial `Authentication` prompt (`Forms login` + username/password).
 - In Prowlarr, go to `Settings` -> `Indexers` -> click `+` under `Indexer Proxies` -> select `FlareSolverr`.
 - Fill in:
    - Name: `FlareSolverr`
    - Tags: Type `flaresolverr` and press `Enter` (**Important: Prowlarr uses tags to know which indexers should use the proxy**).
    - Host: `http://192.168.178.101:8191`
 - Click `Test` (wait for the green checkmark) -> click `Save`.

 - Add Torrent Indexers and Tag Your Cloudflare-Protected Indexers:
    - Go to `Indexers` -> click `Add Indexer`
    - Filter by `Protocol`: `Torrent` and `nzb` (Private): Public (e.g., 1337x, EZTV, YTS, The Pirate Bay). Click one, click Test, and click Save (add 2 or 3). *(Note: In the UK, some ISPs block public torrent domains at the DNS/router level—if Test fails on a site, try another indexer or maybe we should try to route through a VPN/custom DNS)*.
    - In the `Tags` field at the bottom, type `flaresolverr` and select it.
    - Click `Test` -> `Save`.
  
 - Connect Prowlarr to Radarr & Sonarr:
    - Go to `Settings` -> `Apps` -> Under Applications click `+` -> select `Radarr`:
       - Sync Level: `Full Sync`
       - Prowlarr Server: `http://192.168.178.101:9696`
       - Radarr Server: `http://192.168.178.101:7878`
       - API Key: Paste your Radarr API Key -> click `Test` -> `Save`.
    - Click `+` again -> select `Sonarr`:
       - Sync Level: `Full Sync`
       - Prowlarr Server: `http://192.168.178.101:9696`
       - Sonarr Server: `http://192.168.178.101:8989`
       - API Key: Paste your Sonarr API Key -> click `Test` -> `Save`.

## Set Up Bazarr (`http://192.168.178.101:6767`)
 - Go to `Settings` -> `Languages`:
    - Under `Languages Filter`, select `English` and click `Save` at the top-left.
    - Under `Languages` -> `Profiles`, click `Create Profile` -> Name: `English` -> click `Add Language` -> select `English` (if not already there) -> click `Apply` and then `Save`.
    - Scroll down to `Default Languages Profile` and set both `Series` and `Movies` to our new `English` profile, then click `Save` at the top-left of the page.
 - Go to `Settings` -> `Providers` -> click `+` and add subtitle sources (e.g., `OpenSubtitles.com` — requires a free account — plus `Podnapisi` or `Supersubtitles`). Click `Save` at the top-left.
 - Connect Radarr and Sonarr:
    - Go to `Settings` -> `Library` -> `Sonarr` -> toggle `Enabled ON` -> Address: `192.168.178.101`, Port: `8989`, paste your Sonarr API Key -> click `Test` -> click `Save` at the top-left.
    - Go to `Settings` -> `Library` -> `Radarr` -> toggle `Enabled ON` -> Address: `192.168.178.101`, Port: `7878`, paste your Radarr API Key -> click `Test` -> click `Save` at the top-left.

## Set Up Seerr (`http://192.168.178.101:5055`)
 - On the welcome screen, choose `Configure Jellyfin`:
    - Jellyfin URL: http:// `192.168.178.101` Port `8096`
    - - Email address: `admin@homelab.local` *(we NEED to set an email address here to create our local admin profile even though it isn't used by Jellyfin; leaving it blank or typing just a username keeps the Sign In button greyed out.)*
    - Sign in with the Jellyfin admin account we created
 - Click `Sync Libraries`, toggle `Movies` and `Shows` to `ON`, and click `Continue`.
 - Add Radarr & Sonarr:
    - Click `Add Radarr Server` -> check `Default Server` -> Server Name: `Radarr`, Hostname/IP: `192.168.178.101`, Port: `7878`, paste your Radarr API Key -> click `Test` -> set Quality Profile `(Any or HD-1080p)` and Root Folder (`/data/media/movies`) -> click `Save`.
    - Click Add `Sonarr Server` -> check `Default Server` -> Server Name: `Sonarr,` Hostname/IP: `192.168.178.101`, Port: `8989`, paste your Sonarr API Key -> click `Test` -> set Quality Profile `(Any or HD-1080p)` and Root Folder (`/data/media/tv`) -> click `Save`.
 - Click `Finish Setup`


# Starting and Stopping Proxmox and the Media Server
We can shut down the entire machine with one click in Proxmox, and later just press the physical power button on the desktop/server. Because we added `restart: unless-stopped` to all our Docker containers, we just need to enable one checkbox in Proxmox so `100 (media-server)` boots automatically when we turn the PC/server back on.

## One-Time Setup: Make the Media Server Auto-Start on Boot
Do this once right now so we never have to manually start `CT 100` when we power on the PC/server:
 - In the Proxmox web interface (`https://192.168.178.100:8006`), click on `100 (media-server)` in the left sidebar.
 - Click `Options` in the middle menu.
 - Double-click `Start` at boot.
 - Check the box for `Start at boot` and click `OK`.

## How to Shut Down (Safe Clean Shutdown)
Never just hold the physical power button to turn it off—always shut down through Proxmox so the databases and 1TB SSD flush all data safely:
 - Open `https://192.168.178.100:8006` on a laptop (or phone).
 - Click on the `pve` node in the left sidebar.
 - Click the `Shutdown` button in the top-right corner and confirm `Yes`.
    - What happens automatically: Proxmox sends a clean shutdown signal to `100 (media-server)` (which cleanly stops Docker and all 8 containers), unmounts the SSDs, and powers off the desktop/server completely.
(Alternative quick method: We can also briefly press—**not hold**—the physical power button on the desktop/server tower, which sends an ACPI shutdown signal that tells Proxmox to perform that exact same clean shutdown).

## How to Start Everything Back Up
 - Press the physical power button on the desktop PC/server.
 - Wait about 60–90 seconds for Proxmox to boot, start `100 (media-server)`, and it will launch all 8 Docker containers automatically.
 - Open the `Jellyfin app` on the Smart TV or visit `http://192.168.178.101:5055` (Seerr) on a phone/laptop — everything will be live and ready without having to log into Proxmox at all

# Useful notes
## Useful Commands
If, for some reason, the Docker containers do not auto-start:
 - Go to `100 (media-server)` -> `Console`:
```
cd /opt/mediastack
docker compose up -d
```
 - Check which containers are currently running:
```
docker ps
```
 - Restart all containers (useful if one ever glitches):
```
cd /opt/mediastack
docker compose restart
```
 - Stop all containers manually (without shutting down `CT 100`):
```
cd /opt/mediastack
docker compose stop
```
**As long as you checked Start at boot on 100 (media-server) in Proxmox, pressing the desktop's power button boots Proxmox -> boots CT 100 -> starts the Docker service -> automatically launches all 8 containers in about 60 seconds.**

## Files not downloading to the `torrent/movies` , `torrent/tv` folders.
This usually happens when the correct folder isn't set in qBittorrent for a category, or when Torrent Management Mode is set to Manual.
 - To set the correct Category settings:
    - On the left under `Categories` make sure you have both `tv` and `movies` categories.
    - Right-click `tv` or `movies` and click `Edit Category...`
    - In `Save path` set to `/data/torrents/movies` and `/data/torrents/tv`, respectively
    - Click `OK`
 - To set the correct management mode:
     - Click the gear icon -> `Downloads` tab -> In the `Save Management` section, set `Default Torrent Management Mode` to `Automatic`
 
## Copying files manually to the MediaDrive share to show up in Jellyfin correctly
If we copy movies/series files manually to the Media drive, Jellyfin will pick up the movie automatically, but Radarr will NOT automatically organize or rename loose files dropped directly into `media/movies`.

### Droping Files Straight into `media/movies` (NOT recommended)
 - `Jellyfin`: Watches `media/movies` in real time. As long as the filename is reasonably recognizable (e.g., `Inception (2010).mkv`), Jellyfin will scan it, fetch the poster/genres, and show it on the TV app within a minute — even if it isn't inside its own subfolder.
 - `Radarr`: Only auto-imports from the download folder (`torrents/movies`), not from its own root folder (`media/movies`). If we drop a loose `.mkv` file into `media/movies`, Radarr won't create a clean `Movie Title (Year)/Movie Title (Year).mkv` folder for it unless you trigger a manual import.

### The Best Way to Manually Add Movies/Series to the MediaDrive share
If we have movie files to copy that we want Radarr to cleanly rename, organize into proper subfolders, track in our library, and pass to Bazarr for subtitles:
 - Copy the movie files into `MediaDrive\torrents\movies` (instead of `media\movies`) using a laptop and the MediaDrive share.
 - Open Radarr (`http://192.168.178.101:7878`) -> go to `Wanted` -> `Manual Import` (or `Movies` -> `Library Import` if you already dropped them in `media/movies`).
 - Browse to `/data/torrents/movies` -> click `Interactive Import` (or `Move Automatically`).
 - Radarr should match the movie title, create the proper Movie Name (Year) folder inside `/data/media/movies`, rename the file cleanly, remove the file from `torrents/movies`, and immediately notify Jellyfin and Bazarr.
 - If Radarr doesn't find the movie data:
    - On the left go to `Movies` -> `Add New`
    - Search for the Movie we want to add to the library
    - Make sure to select the correct `Quality Profile` for the movie file
    - Untick `Start search for missing movie` so that it doesn't try to download the movie from our index sources
    - Click `Add Movie`
    - Now we go to `Wanted` -> `Manual Import`
    - Browse to `/data/torrents/movies` -> click `Interactive Import`
    - Click the movie file we want to add
    - Click the language to make sure we set it to `English`
    - Set `Import Mode` to `Move` and `Choose Movie` then choose the movie library entry we just added -> `Import`

For TV shows, the exact same workflow applies in Sonarr (:8989) using `MediaDrive\torrents\tv` -> `Wanted` -> `Manual Import`.

### Having multiple different editions of a movie (ie., Theatrical, Extended Editions).
Jellyfin natively supports keeping multiple editions (like Theatrical and Extended) inside the same movie folder and lets us pick which version to play right from a dropdown menu before hitting Play.
However, Radarr only tracks one file per movie—if we import a second copy through Radarr, Radarr will delete the first file as an "upgrade."

**To Keep Both Versions (Theatrical + Extended) Safely**
Let Radarr Import the Primary Copy First:
Import the primary version (say, the Theatrical cut) through Radarr as normal. Radarr will create the folder, ie:
`/data/media/movies/The Lord of the Rings The Fellowship of the Ring (2001)/`

Place the Second Copy Manually into That Same Folder:
Using a laptop's MediaDrive share (`\\media-server\MediaDrive\media\movies\<Movie Folder>`), copy the second file directly into that exact same movie folder and name both files using Jellyfin's official multi-version naming convention: `Movie Name (Year) - [Edition].ext` , ie:
   - `The Lord of the Rings The Fellowship of the Ring (2001) - Theatrical Edition.mkv`
   - `The Lord of the Rings The Fellowship of the Ring (2001) - Extended Edition.mkv`
*Important rule: The filename before the `-` must match the folder name exactly, followed by a space, a hyphen, a space: ` - `, and the edition label you want to see on the TV App.*

Now we MUST unmonitor the Movie in Radarr (Crucial Step!) in order o prevent Radarr from ever overwriting or deleting one of your versions if a new release pops up:
 - Open the movie's page in Radarr (`http://192.168.178.101:7878`).
 - Click the `Monitored` ribbon/bookmark icon at the top-left next to the movie title so it turns hollow/unmonitored.

Now we scan the library in Jellyfin & choose the version to watch:
 - In Jellyfin (`http://192.168.178.101:8096`), click the `...` menu on that movie -> `Refresh Metadata` (or run `Scan All Libraries` from `Dashboard`).
 - Open the movie's detail page in Jellyfin (on web or the Smart TV) — we will now see a Version dropdown menu right above the Play button letting us switch between, ie. Theatrical and Extended Editions.


# Media Server Quality of Life additions
## Jellyfin Plugins
### Adding Extra Plugin Repositories
Here are the exact steps to add extra plugin repositories, as an example for a recommended plugin:
 - Open Jellyfin (`http://192.168.178.101:8096`) -> click the menu icon (top-left) -> `Dashboard` -> `Plugins`.
 - Click `Manage Repositories` at the top -> click `+ New  Repository`.
 - Enter these exact details:
    - Repository Name: `Intro Skipper`
    - Repository URL: `https://intro-skipper.org/manifest.json` (Note: If that URL ever fails to load the catalog, use `https://manifest.intro-skipper.org/manifest.json` instead).
 - Click `Add`.
 - Now switch over to the Catalog tab by click the `<-` back arrow or click `Plugins` on the left -> scroll down to `Intro Skipper` -> click it and click `Install`.
 - Restart Jellyfin so the plugin loads: go to `Dashboard` (main screen) and click `Restart` (or run docker restart jellyfin in your container terminal).
 - After Jellyfin restarts, go back to `Dashboard` -> `Plugins` to verify `Intro Skipper` says `Active`, then go to `Dashboard` -> `Scheduled Tasks` and run `Detect Introductions` (or let it run automatically whenever new TV episodes are added).

### Add these Plugins
To browse and install plugins, open Jellyfin (`http://192.168.178.101:8096`) -> click the menu icon (top-left) -> `Dashboard` -> `Plugins` -> `ALL`:
 - `Intro Skipper` (via third-party plugin repo): Automatically analyzes TV episodes for identical audio fingerprints and puts a Netflix-style `"Skip Intro"` button right on your Smart TV screen.
 - `Fanart`: Pulls high-resolution clearlogos, banners, and background artwork so your TV dashboard looks polished.
 - `TMDb Box Sets`: Automatically groups movie franchises (like Star Wars, Harry Potter, or Marvel) into clean collections instead of scattering them alphabetically.
 - `Playback Reporting`: Gives you a dashboard showing what has been watched, which devices are streaming, and whether your Smart TV is Direct Playing or transcoding.
