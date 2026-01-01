# Jisti


Installation documentation
Phase 1: Create the LXC Container
Download Template: In the Proxmox UI, go to your storage (e.g., local), click CT Templates, and download the Ubuntu 22.04 standard template.
Create CT: Click "Create CT" (top right).
Hostname: jitsi
Password: Set a secure password.
Template: Select Ubuntu 22.04.
Disk: 20GB is usually plenty.
CPU: At least 2 Cores (4 recommended for better encoding).
Memory: 4GB RAM (Jitsi is Java-based and can be memory-heavy).
Network: Use a Static IP (e.g., 192.168.1.50/24) and set your Gateway.
Finish & Start: Do not start it yet.
Important LXC Tweak:
Select the Container -> Options -> Features.
Check Nesting (required for some internal Jitsi processes).
Click OK and Start the container.

Phase 2: Network & Firewall Setup
Jitsi requires specific ports to be open on your router/firewall to allow video and audio traffic:
80 TCP (HTTP - for Let's Encrypt verification)
443 TCP (HTTPS - for the web interface)
10000 UDP (Video/Audio stream - CRITICAL)
3478 UDP (STUN server)
Note: If you are behind a NAT (home router), you must forward these ports to the Static IP of your Jitsi LXC.


Install/Update GnuPG
If gpg isn't installed or is corrupted, it won't accept the data curl is sending.
Run this:
code
Bash
apt update
apt install gnupg -y


Use the "Split" Method
Instead of one long complex command, run them one by one. This makes it easier to see exactly where it fails and avoids "Failed writing body" pipe issues.
Step A: Download the key to a temporary file
code
Bash
curl -o /tmp/jitsi.key https://download.jitsi.org/jitsi-key.gpg.key


Step B: Convert and move the key
code
Bash
gpg --dearmor < /tmp/jitsi.key > /usr/share/keyrings/jitsi-keyring.gpg

Step C: Add the repository
code
Bash
echo 'deb [signed-by=/usr/share/keyrings/jitsi-keyring.gpg] https://download.jitsi.org stable/' | tee /etc/apt/sources.list.d/jitsi-stable.list > /dev/null


Step D: Update and Install
code
Bash
apt update
apt install jitsi-meet -y


1. The NAT Harvester Fix (Most Important)
Jitsi needs to be explicitly told its "Internal" and "External" IP addresses to bridge the video correctly.
Open the configuration file:
code
Bash
nano /etc/jitsi/videobridge/sip-communicator.properties


Add these lines to the very bottom (replace the IPs with yours):
code
Properties
org.ice4j.ice.harvest.NAT_HARVESTER_LOCAL_ADDRESS=192.168.1.XX  # (Your LXC Internal IP)
org.ice4j.ice.harvest.NAT_HARVESTER_PUBLIC_ADDRESS=XXX.XXX.XXX.XXX # (Your Home/Office Public IP)
Note: If you don't know your public IP, run curl ifconfig.me in the console.



5. Restart Jitsi Services
After making the changes above, restart the core components:
code
Bash
systemctl restart jicofo
systemctl restart jitsi-videobridge2
systemctl restart prosody
