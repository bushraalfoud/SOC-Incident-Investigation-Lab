Final Incident Investigation Report



1\. Executive Summary



This project involved analyzing simulated security incident records using Splunk Cloud. The objective was to review suspicious login activity, identify patterns in failed login attempts, and examine relationships between source IP addresses and affected user accounts.



Four incident records were reviewed, focusing on repeated failed login attempts and shared source IP addresses.



2\. Incident Overview



INC-001



Incident Type: Multiple Failed Logins

Username: employee01

Source IP: 192.0.2.45

Failed Attempts: 15

Status: Under Investigation

INC-002



Incident Type: Suspicious Login

Username: admin

Source IP: 192.0.2.60

Failed Attempts: 8

Status: Under Investigation

INC-003



Incident Type: Possible Data Exfiltration

Username: employee02

Source IP: 192.0.2.80

Failed Attempts: 0

Status: Under Investigation

INC-004



Incident Type: Repeated Failed Logins

Username: employee03

Source IP: 192.0.2.45

Failed Attempts: 12

Status: Under Investigation

3\. Investigation and Analysis



The incident data was uploaded to Splunk Cloud and reviewed using Search \& Reporting.



The analysis included:



Reviewing the imported incident records.

Displaying incident results in incident ID order.

Identifying incidents with high numbers of failed login attempts.

Comparing source IP addresses across different user accounts.

Sorting users by failed login attempts in descending order.

4\. Key Findings



Finding 1: High Failed Login Attempts



INC-001 recorded 15 failed login attempts for employee01, while INC-004 recorded 12 failed login attempts for employee03.



These records indicate repeated failed login activity that requires further investigation.



Finding 2: Shared Source IP Address



INC-001 and INC-004 were associated with the same source IP address: 192.0.2.45.



This indicates that two different user accounts were associated with the same source IP address and warrants further investigation.



Finding 3: Other Incident Records



INC-002 recorded 8 failed login attempts for the admin account.

INC-003 was classified as Possible Data Exfiltration. Its incident record contained 0 failed login attempts.

Further investigation would be required to assess these incidents.



5\. Evidence and Splunk Screenshots



Five screenshots were captured to document the analysis performed in Splunk Cloud:



01\_Initial\_Incident\_Results: Displays the imported incident records.

02\_Sorted\_Incident\_Results: Displays incident records ordered by incident ID from INC-001 to INC-004.

03\_High\_Failed\_Login\_Attempts: Highlights INC-001 and INC-004, which recorded 15 and 12 failed login attempts, respectively.

04\_Source\_IP\_Analysis: Shows that employee01 and employee03 share the source IP address 192.0.2.45.

05\_Failed\_Attempts\_By\_User: Displays users ranked from the highest to the lowest number of failed login attempts.

Login Log Review



The available login logs for INC-001 contained:



4 failed login events.

1 successful login event.

All five events originated from the same source IP address: 192.0.2.45.

Data Limitation:



The available login logs represent a partial sample and do not contain all 15 failed login attempts recorded in the incident summary. Therefore, the four failed events shown in the available logs should not be interpreted as the total number of failed attempts.



6\. Recommended Response Actions



The following actions are recommended for further investigation:



Review the successful login to determine whether it was authorized.

Monitor affected accounts for additional suspicious activity.

Verify the activity associated with the shared source IP address.

Restrict affected accounts or block the source IP only if malicious activity is confirmed.

Reset account passwords if account compromise is confirmed.

Enable Multi-Factor Authentication (MFA).

Enforce strong password policies and regularly monitor login activity.

These actions are recommendations and were not performed as part of this analysis.



7\. Conclusion



The analysis identified repeated failed login attempts across multiple accounts and a shared source IP address associated with two incidents.



Splunk Cloud was used to organize and review incident records and identify these patterns.



The findings highlight the importance of monitoring authentication activity and investigating suspicious login patterns. However, the available information is insufficient to confirm unauthorized access or a security breach.



8\. Project Scope and Limitations



This project used simulated incident data for educational and practical purposes. It does not represent a real organizational security incident.



The analysis was limited to the provided incident records and available sample login logs. Additional log data and investigation would be required to reach definitive conclusions.



9\. Tools Used



WebVM

Splunk Cloud

CSV incident data

Project Focus: Basic security log analysis, failed login investigation, source IP comparison, and incident documentation.

