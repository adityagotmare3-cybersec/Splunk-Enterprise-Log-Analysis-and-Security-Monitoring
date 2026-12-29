
# Splunk-Enterprise-Log-Analysis-and-Security-Monitoring
## Project Overview 

This project focuses on analysing SSH authentication logs using Splunk Enterprise. It involves monitoring login activities, identifying failed and successful login attempts, analysing suspicious IP addresses, and detecting potential brute-force attack patterns.

The project demonstrates practical log analysis and security monitoring techniques used in SOC environments.

**For testing and educational purposes only, within a controlled lab environment.**

## Objectives

- To analyse SSH authentication logs using Splunk Enterprise.
- To monitor successful and failed login attempts.
- To identify suspicious IP addresses.
- To detect potential brute-force attack patterns.
- To perform log searching and filtering using SPL.
- To understand security monitoring in a SOC environment.

## Requirements

### Hardware Requirements
- Laptop/Desktop
- Minimum 8 GB RAM
- Stable internet connection

### Software Requirements
- Windows 11
- Splunk Enterprise
- Google Chrome
- SSH Log Dataset (JSON format For testing and educational purposes only, within a controlled lab environment.)

## Tools Used

| Tool / Component | Purpose |
|---|---|
| Splunk Enterprise | Log collection and analysis |
| SPL | Searching and filtering log events |
| SSH Authentication Logs | Source of security events |
| JSON | Log file format |
| Windows 11 | Operating system |
| GitHub | Project documentation |

## Lab Environment

- Operating System: Windows 11
- SIEM Tool: Splunk Enterprise
- Log Source: SSH Authentication Logs
- Dataset Format: JSON
- Analysis Environment: Localhost
- Browser: Google Chrome

**Note:** All testing and analysis were performed within a controlled lab environment.

## Practical Implementation

The following steps were performed to analyse SSH authentication logs using Splunk Enterprise.

## Step 1: Launching Splunk Enterprise

Splunk Enterprise was opened through the web browser using the localhost interface. The Search & Reporting application was accessed to begin the log analysis process.

<img width="1880" height="910" alt="Screenshot 2026-12-29 174343" src="https://github.com/user-attachments/assets/7762b5df-7e46-4f0a-970b-78bc73e2ffde" />

## Step 2: Uploading SSH Log Dataset

The SSH authentication log dataset (ssh_logs_new.json) was uploaded into Splunk Enterprise using the Add Data feature. This dataset was used as the source for analysing SSH login activities and security events.
1. Go to **Settings Icon**
2. Click on **Add Data**
3. Upload log file and click on **Submit**
4. After this click on **Review**
5. And click on **start searching** icon

<img width="1830" height="905" alt="Screenshot 2026-12-29 174917" src="https://github.com/user-attachments/assets/cfd7d303-6eef-43cc-8586-5190374087f8" />
<img width="1827" height="920" alt="Screenshot 2026-12-29 174844" src="https://github.com/user-attachments/assets/2003231d-b424-4cf1-9865-50dbacc4d7a9" />

## Step 3: Identifying SSH Event Types
SSH log events were analysed to identify and classify different types of authentication activities, including successful login attempts, failed login attempts, invalid user attempts, and connection events. This classification helps understand user authentication behaviour and identify potentially suspicious activities within the SSH logs.

<img width="1902" height="908" alt="Screenshot 2026-12-29 180046" src="https://github.com/user-attachments/assets/1e016bb3-47a6-4e5f-9604-98da666e2961" />

## Step 4: Successful Login Attempts Analysis
SSH authentication logs were analysed to identify successful login attempts. Using Splunk Search Processing Language (SPL), successful authentication events were filtered to examine legitimate user access activities, including source IP addresses and login details. This analysis helps monitor authorized access and understand SSH authentication behaviour.

<img width="1911" height="906" alt="Screenshot 2026-12-29 180423" src="https://github.com/user-attachments/assets/a9b4f5d9-83ee-44b7-abd1-7dc91acef71c" />

## Step 5: Identifying the Time of Successful SSH Login Attempts
SSH authentication logs were analysed to determine the exact timestamps of successful login attempts. Using Splunk Search Processing Language (SPL), successful SSH login events were filtered and their timestamps were examined to understand when users accessed the system. This helps monitor login activity and establish a timeline of authentication events.

<img width="1910" height="912" alt="Screenshot 2026-12-29 180933" src="https://github.com/user-attachments/assets/58e6aef6-6283-4d52-b8da-be137a84ec32" />

## Step 6: Failed SSH Login Attempts Analysis
SSH authentication logs were analysed to identify failed login attempts. Using Splunk Search Processing Language (SPL), unsuccessful authentication events were filtered to examine login failures, usernames, and source IP addresses. This analysis helps identify repeated login failures and potentially suspicious authentication activities.

<img width="1905" height="912" alt="Screenshot 2026-12-29 181333" src="https://github.com/user-attachments/assets/39cbe426-b375-4b83-9e35-8d224d64eafb" />

## Step 7: Top 10 Failed SSH Login Attempts Analysis
SSH authentication logs were analysed to identify the top 10 source IP addresses associated with failed login attempts. Using Splunk Search Processing Language (SPL), failed authentication events were filtered and grouped by source IP address to determine which IP addresses generated the highest number of login failures. This analysis helps identify potentially suspicious sources and possible brute-force attack patterns.

<img width="1903" height="856" alt="Screenshot 2026-12-29 181640" src="https://github.com/user-attachments/assets/76ba957c-4449-471d-9d86-9886b5a475c0" />

## Step 8: Identifying Possible Brute-Force Attack Patterns Through MFA Attempts
SSH authentication logs were analysed to identify repeated Multi-Factor Authentication (MFA) attempts and unusual authentication patterns. Using Splunk Search Processing Language (SPL), repeated failed MFA attempts were examined to identify potentially suspicious login behaviour that could indicate a possible brute-force attack. This analysis helps understand authentication security and detect abnormal access patterns.

<img width="1910" height="930" alt="Screenshot 2026-12-29 182051" src="https://github.com/user-attachments/assets/9bf01eab-c252-4eb0-9413-d5003f2012d6" />

## Step 9: IP Reputation Analysis Using VirusTotal and AbuseIPDB
Suspicious IP addresses identified through Splunk Enterprise were further investigated using external threat intelligence platforms such as VirusTotal and AbuseIPDB. These tools were used to check IP reputation, malicious activity reports, and abuse confidence scores to determine whether an IP address was potentially associated with suspicious or malicious activities.

This investigation helps validate suspicious IP addresses and supports threat intelligence-based security analysis.

<img width="1682" height="912" alt="Screenshot 2026-12-29 182940" src="https://github.com/user-attachments/assets/6c045845-8c2f-4fda-a8de-45d1938d0a00" />
<img width="1912" height="906" alt="Screenshot 2026-12-29 182644" src="https://github.com/user-attachments/assets/fdfb5117-4cc8-4c62-a6b5-45480042faee" />

## Step 10: Identifying Targeted Usernames
SSH authentication logs were analysed to identify usernames targeted during repeated login attempts. Using Splunk Search Processing Language (SPL), failed authentication events were grouped by username to determine which accounts received the highest number of unsuccessful login attempts. This analysis helps identify potentially targeted accounts and suspicious authentication behaviour.

<img width="1905" height="916" alt="Screenshot 2026-12-29 183327" src="https://github.com/user-attachments/assets/14f13b18-9fb3-4a34-b3ae-2770ea14a352" />

## Step 11: Identifying SSH Connections Without Authentication
SSH logs were analysed to identify connection attempts where no successful authentication event was recorded. Using Splunk Search Processing Language (SPL), connection-related events were examined to identify sessions that were closed, disconnected, or terminated before authentication was completed. This analysis helps monitor incomplete connection attempts and understand unusual SSH connection behaviour.

<img width="1897" height="915" alt="Screenshot 2026-12-29 183958" src="https://github.com/user-attachments/assets/810e36d5-99a9-4ecf-9b3d-8cb2e7239581" />

## Summary of Analysis

The SSH authentication logs were analysed using Splunk Enterprise to investigate login activities and identify potentially suspicious behaviour.

The analysis covered:
- SSH event identification and classification.
- Successful login attempts.
- Failed login attempts.
- Login timestamps.
- Top 10 failed login attempts.
- MFA attempts and possible brute-force patterns.
- Suspicious and normal IP address investigation.
- IP reputation checks using VirusTotal and AbuseIPDB.
- Targeted username identification.
- SSH connections without successful authentication.

## Key Findings

- Identified successful and failed SSH authentication events.
- Analysed login timestamps and source IP addresses.
- Identified IP addresses with repeated login failures.
- Investigated potentially suspicious IP addresses using threat intelligence platforms.
- Identified usernames targeted by repeated login attempts.
- Examined SSH connections without successful authentication.

## Conclusion

This project provided practical experience in SSH log analysis and security monitoring using Splunk Enterprise. Various authentication events were investigated using SPL queries to identify suspicious login patterns and potential security threats.

External threat intelligence platforms such as VirusTotal and AbuseIPDB were also used to investigate IP reputation.

Overall, this project helped develop practical knowledge of SIEM operations, log analysis, threat detection, and SOC L1 investigation techniques.

## Disclaimer

This project was conducted strictly for educational and learning purposes within a controlled lab environment.

No unauthorized access was attempted, no real systems were targeted, and no IP addresses were harmed during this project.

Regards, Aditya Gotmare Cyber Security Student 
