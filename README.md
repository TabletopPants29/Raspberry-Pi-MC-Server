# Raspberry-Pi-MC-Server
Created a tailscale server to host a mc server for my friends

# Raspberry-Pi-MC-Server
Created a tailscale server to host a mc server for my friends

# All these commands were typed in the cmd of the raspberry pi

# Why this setup?
Zero Port Forwarding: Works on mobile hotspots and restricted university Wi-Fi.

Low Latency: Uses WireGuard-based P2P tunnels for LAN-like ping.

Stable Access: Provides a permanent private IP (100.x.x.x) for your server.

# Prerequisites
Hardware: Raspberry Pi (4 or 5 recommended) with 4GB+ RAM.

OS: Raspberry Pi OS (64-bit recommended).

Account: A free Tailscale Account.

# Server Installation (PaperMC)
sudo apt update && sudo apt install openjdk-17-jre-headless screen -y

mkdir ~/MinecraftServer && cd ~/MinecraftServer

wget https://api.papermc.io/v2/projects/paper/versions/1.20.1/builds/196/downloads/paper-1.20.1-196.jar -O paper.jar

echo "eula=true" > eula.txt

# Downloading and setting up Tailscale
curl -fsSL https://tailscale.com/install.sh | sh

sudo tailscale up

sudo tailscale set --accept-dns=false

tailscale ip -4

# Configurations for MC server
nano ~/MinecraftServer/server.properties

server-ip=100.x.x.x (Use your Tailscale IP)

online-mode=false (Required for VPN stability)

# Configure Tailscale for other machines to join
For a friend to join, they must be inside your Tailnet:

Invite them: In the Tailscale Admin Console, click "Share" on your Raspberry Pi machine and send the invite link to your friend.

Friend Setup:

They must install the Tailscale app on their PC/Mac.

They must log in and accept the shared machine.

Connect: In Minecraft, they go to Multiplayer > Direct Connection and enter your Pi's Tailscale IP (100.x.x.x).

# Automation & Management
#!/bin/bash (Creating Autostart)

cd /home/pi/MinecraftServer/

java -Xmx3072M -Xms3072M -Djava.net.preferIPv4Stack=true -jar paper.jar nogui

sudo nano /etc/systemd/system/minecraft.service (Automatically starts when Pi starts)

chmod +x start.sh

[Unit]

Description=Minecraft Server

After=network.target tailscaled.service

[Service]

User=pi

WorkingDirectory=/home/pi/MinecraftServer/

ExecStart=/usr/bin/screen -DmS mcserver /home/pi/MinecraftServer/start.sh

ExecStop=/usr/bin/screen -p 0 -S mcserver -X eval 'stuff "stop"\\015'

Restart=always

[Install]

WantedBy=multi-user.target

sudo systemctl daemon-reload

sudo systemctl enable minecraft.service

sudo systemctl start minecraft.service

# Troubleshooting
High Ping / Lag	Run tailscale status: If it says relay, you are not P2P. Check if your hotspot allows UDP. Restart Tailscale with sudo tailscale down then up.

Authentication Error:	Ensure online-mode=false is set in server.properties.

Connection Timed Out:	Ensure the friend's Tailscale app is Connected and they can see your machine in their list.

Can't see console?:      Use screen -r mcserver to attach. Press Ctrl+A then D to detach.
