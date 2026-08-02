# Toolkit
This repository houses my toolkit in an organized list, so I can easily reimage devices without going by memory.

# System & Remote Management

- COSMIC File Manager
    Purpose: File management designed for Linux/Unix, featuring auto-completing path search, file previews, and easy file sorting.
    Status: Built-in to Pop!_OS.

- Fastfetch
    Purpose: Terminal-based system information tool providing a clean overview of hardware and software specifications.
    Installation:
    `sudo add-apt-repository -y ppa:zhangsongcui3371/fastfetch && sudo apt update`
    `sudo apt install fastfetch`
    Tip: Place fastfetch at the very bottom of your ~/.bashrc file to have it automatically run every time you open a terminal.

- Xrdp
    Purpose: Remote desktop protocol server, used here for remote access over Tailscale.
    Configuration:
    `sudo systemctl enable --now xrdp`

- Openssh-Server
    Purpose: Enables secure remote command-line access via SSH.
    Configuration & Installation:
```
	sudo apt install openssh-server
    Configuration file located at /etc/ssh/sshd_config
    sudo systemctl enable --now ssh
```

- Qemu & KVM
    Purpose: Hardware-accelerated virtualization infrastructure for running virtual machines.
    Installation & Configuration:
```
    sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virt-manager
    sudo systemctl enable libvirtd.service
    sudo systemctl start libvirtd.service
```
# Storage, Synchronization & Security

- Syncthing
    Purpose: Securely syncs files and notebooks peer-to-peer between your laptop and desktop.
    Installation: Installed via Flatpak / COSMIC Store, or via apt:
    `sudo apt install syncthing`

- KeepassXC
    Purpose: Local, secure password manager. Databases have been successfully migrated and synced across both machines.
    Installation: Installed via COSMIC Store.

- Ntfs-3g
    Purpose: Provides support for reading and writing to Windows NTFS file systems, including basic disk repair capabilities.
    Tip: To repair a problematic drive, run:
    Bash
    `sudo ntfsfix /dev/xyz`

- Smartmontools
    Purpose: Disk monitoring tools to check drive health (SMART attributes) and run self-tests.
    Installation:
    `sudo apt update && sudo apt install smartmontools`

# Productivity, Media & AI Workflows
- Obsidian
 	Purpose: Local personal knowledge management, research, and note-taking platform.
    Backup: Backed up via your jack-notebook repository and synced via Syncthing.
    Installation: Installed via COSMIC Store.

- Vim
	Old School text editor that can be modified for blazing fast navigation and text manipulation, coding, and more

- Whisper-engine

    Purpose: Local audio transcription, note-taking, and organization engine for projects and tasks.

- Pandoc

    Purpose: Universal document converter, used here to convert website HTML into clean, parsable Markdown for AI operations.

- Audacity

    Purpose: Audio editor used to capture local voice recordings for subsequent transcription and educational content creation.
    Installation: Available via the COSMIC Store or via apt.

# Video & Graphics Production
- Open Broadcast Software (OBS Studio)
    Purpose: Open-source video recording, live streaming, and podcasting suite. Fully supports multitrack audio recording.

- Shotcut
    Purpose: Open-source, lightweight video editing software featuring native support for NVIDIA graphics cards on Linux. Highly streamlined compared to massive NLE suites.
    Installation: Installed via COSMIC Store.

- Pinta

    Purpose: A simple, easy-to-use image editing and drawing program.
    Installation:
    `flatpak install flathub com.github.PintaProject.Pinta`

- Yt-dlp
    Purpose: Advanced command-line utility used to download video and audio from YouTube and other platforms.
    `sudo apt install yt-dlp`

- ffmpeg
    Purpose: A massive suite of libraries and tools for handling, converting, and stitching multimedia files and streams (crucial backend companion for yt-dlp).

# Hardware Utilities & Web Tools
- Solaar
    Purpose: Device manager for Logitech receivers (Unifying and Bolt), allowing you to pair and manage wireless peripherals.
    `sudo apt-get install solaar`

- Eyedropper
    Purpose: A straightforward, clean desktop color picker utility.
    Installation: Installed locally via COSMIC Store or Flathub.

- Colorspicker
    Purpose: Web-based interface for picking HEX color codes for use with map makers, digital art, and palette creation.
    Status: No installation required (browser-based).

- nmap
    Purpose: Network exploration tool and security/port scanner.
    Installation:
    `sudo apt install nmap`
