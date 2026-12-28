# My HomeLab / Media Server
This is just for me to document my progress as I set up my own Home Lab for IT server and cybersecurity testing, as well as a Media Server.


## Architeture
The host machine (server) will be running Proxmox VE as the OS.
It will initially consist of three SSD drives:
 - 1 x 250GB drive will have Proxmox VE OS, ISOs and Templates.
 - 1 x 250GB drive will store the Virtual Machines
 - 1 x 1TB drive will store media files for the media server, including a temporary space (folder) for temp storage of downloads


## The HomeLab
This will be used for two things: an on-prem Windows Server setup including Domain Controller(s), Active Directory, etc., but will have access to the internet for Windows updates, etc. The other use will be an isolated Cybersecurity test lab, using Kali Linux as the attacking machine OS, and various Metasploitable VMs to test attacks. The Cybersecurity lab will be totally isolated from the rest of the network and will have no internet access.


## The Media Server
This will act as a server for movies to be playable on my smart TV or other endpoint device. We will use Jellyfin as the media server, with various add-ons and extras so that a user can request a movie that isn't currently in the media library, and subtitles will also be downloaded for the movie. The aim is to have as much automation as possible to give the user as clean and trouble-free an experience as possible.
