Home SOC Lab – Testing Results

## 1. Project Overview
This document records the testing activities performed in my Home Security Operations Center (SOC) lab using Wazuh SIEM.

## 2. Testing Environment
SIEM: Wazuh 4.14.10
Server OS: Ubuntu Server
Virtualization: VMware Workstation
Endpoints: Windows 11, Ubuntu Desktop and Kali Linux

## 4. Testing Activities

Test 01 – Wazuh Dashboard

Objective: Verify access to the Wazuh Dashboard.
Evidence: 02-wazuh-dashboard.png
Result: Dashboard access verified.

Test 02 – Wazuh Server

Objective: Check Wazuh server service status.
Evidence: 03-wazuh-server-status-1.png
Result: Refer to the captured service status.

Test 03 – Agent Connectivity

Objective: Review registered endpoint agents.
Evidence: 04-wazuh-agent-list.png
Result: Refer to the captured agent status.

Test 04 – Windows File Integrity Monitoring

Objective: Test file monitoring in the Windows lab environment.
Evidence: 08-windows-fim-configuration.png, 09-windows-fim-testing.png
Result: Windows test file monitoring was tested.

Test 05 – FIM Alert Detection

Objective: Review the file integrity monitoring alert.
Evidence: 11-wazuh-fim-alert.png
Result: A FIM event was observed in the Wazuh Dashboard.

Test 06 – Security Event Monitoring

Objective: Review security events through Wazuh.
Evidence: 12-security-events.png
Result: Refer to the captured security events.

## 5. Conclusion

This Home SOC project provided practical experience in:

SIEM configuration
Endpoint monitoring
Security event monitoring
Log analysis
File Integrity Monitoring
Virtual lab management

6. Project Status
   
Completed – Personal Cybersecurity Lab Project.
Author: Sherin Silvester
GitHub: https://github.com/sherin712
