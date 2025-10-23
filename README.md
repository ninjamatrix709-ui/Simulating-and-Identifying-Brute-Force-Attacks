⚙️ Step-by-Step Overview

Set Up the Environment

Start two virtual machines:

Attacker: Kali Linux

Target: Linux with SSH service enabled

Confirm SSH is active:

sudo systemctl status ssh


Create Username and Password Lists

In Kali, create two files:

nano users.txt      # List of potential usernames  
nano passwords.txt  # List of potential passwords


Simulate the Brute-Force Attack

Run Hydra against the target’s SSH service:

hydra -L users.txt -P passwords.txt ssh://[Target_IP]


Observe Hydra attempting each username-password combination.

Identify the Attack via Logs (on Target VM)

Open the authentication log and filter failed login attempts:

sudo cat /var/log/auth.log | grep "Failed password"


Notice repeated SSH login failures originating from the attacker IP.

Automated Detection with Fail2Ban (Optional)

Install and enable Fail2Ban:

sudo apt update && sudo apt install fail2ban -y
sudo systemctl status fail2ban


Check banned IPs after running another attack:

sudo fail2ban-client status sshd


Observe that the attacker IP (e.g., Kali VM) becomes blocked.

Test Blocking

Try launching Hydra again and note that SSH access is now refused.

Reflect and Analyze

Understand risks and mitigations:

Enforce strong passwords

Configure account lockout or rate limiting

Use Fail2Ban or IDS tools for detection

Cleanup

Stop Fail2Ban (optional):

sudo systemctl stop fail2ban


Shut down both virtual machines.

🧩 Key Learning Points

Understand how brute-force attacks are executed using Hydra.

Learn how to identify attack patterns through log files.

Implement automatic detection and response using Fail2Ban.

Strengthen security through preventive configurations and monitoring.
