# Architects War Room - OSI Troubleshooting Lab

## Project Overview
This repository contains the documentation and artifacts for Session 16 of the Cybersecurity Foundations Intensive course. The goal of this lab was to identify and resolve network anomalies across multiple layers of the OSI model.

## Resolved Anomalies

### Layer 7: Application (File Permissions)
* **Issue:** The diagnostic script `broken_script.sh` failed to run due to a "Permission Denied" error.
* **Resolution:** Applied execution permissions using `chmod 755`. Verified restoration with the "[+] Heartbeat Detected" message.

### Layer 4: Transport (Port Conflict)
* **Issue:** Port 8080 was occupied by a "ghost" container, preventing the launch of the required web server.
* **Resolution:** Identified the conflicting container using `sudo docker ps` and removed it using `sudo docker rm -f ghost_web`.

### Layer 3: Network (Connectivity)
* **Issue:** Verified outbound network pathing and ICMP traffic flow.
* **Resolution:** Successfully performed connectivity testing using `ping 8.8.8.8`.

## Artifacts
* `readiness_check.log`: Detailed inventory of lab completion and technical audit.
