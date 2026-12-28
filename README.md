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
This will act as a server for movies to be playable on my smart TV or other endpoint device. We will use Jellyfin as the media server, with various add-ons and extras so that a user can request a movie that isn't currently in the media library, and subtitles will also be downloaded for the movie. The aim is to have as much automation as possible to give the user as clean and trouble-free an experience as possible.


## Initial Proxmox VE Install and Setup
### Installing Proxmox VE
- Download the latest version of Proxmox VE. It will come as an ISO file, so use something like Rufus to create a bootable USB installation stick
- Using the USB stick, boot from the USB stick to install Proxmox VE
   - Choose "Install Proxmox VE (Graphical)"
   - Target Harddisk: Select the sdb - 250GB SSD. Click Options and ensure the filesystem is set to ext4 (leave the defaults for hdsize, swapsize, etc.).
   - Location & Timezone: Set to United Kingdom / Europe/London.
   - Password & Email: Set a strong root password and enter an email address.
   Management Network Configuration:
    - Management Interface: Select your wired ethernet adapter.
    - Hostname (FQDN): pve.homelab.local
    - IP Address (CIDR): 192.168.178.100/24 (Note: Check the router's DHCP range to ensure .100 isn't already assigned to another device, or pick a higher unused IP like 192.168.178.200/24).
    - Gateway: 192.168.178.1
    - DNS Server: 192.168.178.1
   - Verify Access: Once the installation finishes and the system reboots, unplug the USB drive. On another device, such as a laptop, open a browser and go to https://192.168.178.100:8006 (accept the self-signed certificate warning) and log in with username root and your password.


### Proxmox VE Initial Setup
