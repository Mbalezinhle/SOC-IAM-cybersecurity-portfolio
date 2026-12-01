# Windows Failed Login Investigation

## 1. Project Overview
This project investigates Windows authentication events using Windows Event Viewer.

The purpose is to understand how Windows records successful and failed login attempts and how a junior SOC analyst can use security logs to investigate authentication activity.

## 2. Objectives
- Access Windows Security logs.
- Understand Event ID 4624 (successful logon).
- Understand Event ID 4625 (failed logon).
- Identify logon types and account information.
- Interpret security events.
- Document investigation findings.

## 3. Tools Used
- Windows 10/11
- Windows Event Viewer
- Windows Security Event Logs

## 4. Investigation Process
1. Opened Event Viewer.
2. Navigated to Windows Logs.
3. Selected Security.
4. Reviewed Event ID 4624.
5. Filtered the Security log for Event ID 4625.

## 5. Evidence and Observations

### Event ID 4624 – Successful Logon

An event was identified with these details:

| Field | Observation |
|---|---|
| Event ID | 4624 |
| Logon Type | 5 – Service |
| Account | SYSTEM |
| Process | services.exe |
| Computer | DESKTOP-HCRGQEL |
| Result | Successful logon |

### Event ID 4625 – Failed Logon

A search was performed for Event ID 4625.

No matching events appeared in the filtered results during this investigation.

This does not prove that no failed logins have ever occurred. It means no matching events were found in the available filtered log.

## 6. Initial Analysis
The Event ID 4624 entry showed a service logon using the built-in SYSTEM account. Logon Type 5 is associated with service logons.

The event alone does not indicate malicious activity.

The Event ID 4625 search returned no matching results. Further investigation may be required to understand whether failed-logon auditing is enabled and whether relevant events exist.

## 7. Conclusion
This investigation provided practical experience navigating Windows Security logs, identifying authentication events and interpreting logon information.

## 8. Skills Demonstrated
- Windows Event Viewer
- Windows Security log analysis
- Authentication event investigation
- Event ID interpretation
- Basic SOC investigation
- Security documentation

## 9. Project Status
Initial investigation completed. Further testing and evidence collection are planned.
