# SOC User Account Deletion Detection

## Objective

The objective of this project is to detect and analyze Windows user account deletion activities using Security Event ID 4726. This helps SOC analysts identify unauthorized account removals and potential malicious activities.

## Tools Used

- Windows 11 Virtual Machine
- Event Viewer
- Command Prompt
- Windows Security Logs

## Background

In a real-world environment, attackers may create or delete user accounts to maintain persistence or remove evidence after compromising a system. Monitoring account deletion events is an important task for Security Operations Center (SOC) analysts.

Windows records account deletion activities using Event ID 4726 in the Security log.

## Steps Performed

### Step 1: Open Command Prompt as Administrator

Opened Command Prompt with administrative privileges.

### Step 2: Delete User Account

Executed the following command:

```cmd
net user socuser /delete
```

### Step 3: Verify Successful Deletion

Windows returned:

```text
The command completed successfully.
```

### Step 4: Open Event Viewer

Navigated to:

Windows Logs → Security

### Step 5: Filter Event ID 4726

Filtered Security logs using:

```text
4726
```

### Step 6: Analyze the Event

Verified the following information:

- Event ID: 4726
- Event Type: User Account Deletion
- Deleted Account: socuser
- User Performing Action: Muppudathi

## Event Details

| Field | Value |
|---------|---------|
| Event ID | 4726 |
| Category | User Account Management |
| Action | User Account Deleted |
| Deleted User | socuser |
| Log Source | Windows Security Log |

## Findings

- Successfully deleted the user account named socuser.
- Windows generated Security Event ID 4726.
- Event Viewer recorded the deletion activity.
- Verified the deleted account details.
- Confirmed that Security logs can be used to monitor account deletion events.

## Screenshots

### User Account Deletion Command

![CMD](user-account-deleted-cmd.png)

### Event ID 4726 Detection

![4726](event-id-4726-user-deleted.png)

### Deleted Account Details

![Deleted User](deleted-account-details-socuser.png)

## SOC Analyst Perspective

A SOC analyst can use Event ID 4726 to:

- Detect unauthorized account deletions
- Investigate insider threats
- Monitor privilege abuse
- Track attacker cleanup activities
- Perform forensic investigations

## Conclusion

This project demonstrated how Windows Security logs record user account deletion activities. Event ID 4726 provides valuable evidence for SOC analysts when investigating suspicious account management actions and potential security incidents.