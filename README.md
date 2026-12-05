# Wazuh SOC Home Lab
My internal SOC home-lab.
The aim is to establish an environment with multiple active Virtual Machines which have their own purpose in the infrastructure. Will add more features in near future. 

## Architecture at start

- Wazuh server - an Ubuntu server working as a SIEM.
- Host machine - operate with the Wazuh GUI.
- Ubuntu VM — Ubuntu server endpoint with a Wazuh agent.
- Windows 11 VM - an endpoint with a Wazuh agent.
- Kali VM — from which I generate a controlled test events to trigger the detection rules.

