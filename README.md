# 🛡️ wazuh-ssh-purple-team-lab

A complete Purple Team lab simulating the attack-detection-mitigation cycle. Deployed a centralized Wazuh SIEM to monitor network telemetry and log security events, executed an automated SSH brute-force attack via Kali Linux (Hydra), performed blue team log triage, and implemented host-based automated defense using Fail2Ban.

---

## 📝 Executive Summary
This project details the end-to-end execution of a Purple Team laboratory exercise. It simulates the transition from external network reconnaissance and automated SSH brute-force attacks to defensive log analysis, host-based intrusion prevention (Fail2Ban), and centralized threat hunting within a Wazuh SOC environment.

---

## 🏗️ Lab Architecture & Environment
* **Hypervisor:** Oracle VM VirtualBox
* **SIEM / Defender Node:** Wazuh Server (Ubuntu)
* **Target / Victim Node:** Ubuntu Workstation (`192.168.56.105`)
* **Offensive / Attacker Node:** Kali Linux (`192.168.56.102`)

---

## ⚙️ Phase 1: Infrastructure & Agent Deployment
To establish the monitoring pipeline, the official Wazuh repository was configured, and the endpoint agent was pointed directly to the centralized SIEM manager.

```bash
# Installing and registering the agent on the Ubuntu victim node
sudo WAZUH_MANAGER='192.168.56.103' apt-get install wazuh-agent -y

# Enable and start the agent service

sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent

# Run on Victim to check connection status
sudo grep status /var/ossec/var/run/wazuh-agentd.state

sudo nmap -sV -Pn 192.168.56.105
hydra -l gama -P pass.txt 192.168.56.105 ssh -t 4 -V

# Install and enable the IPS engine
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
sudo systemctl daemon-reload

sudo fail2ban-client status sshd
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
