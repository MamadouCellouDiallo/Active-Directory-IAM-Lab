# Active Directory IAM Lab

## Project Overview

I am a cybersecurity student at LaGuardia Community College with a strong interest in Identity and Access Management (IAM).

I built this home lab to gain hands-on experience managing user identities, security groups, permissions, and access to organizational resources in a simulated business environment.

## Tools and Technologies

- Windows Server 2022
- Oracle VirtualBox
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers (ADUC)
- NTFS Permissions
- Windows Server Manager

## Lab Environment

- Domain: iamLab.test
- NetBIOS Name: IAMLAB
- Departments: IT, HR, and Finance

## Lab Architecture

```mermaid
graph TD
A[Windows Server 2022] --> B[Active Directory]
B --> C[IT Department]
B --> D[HR Department]
B --> E[Finance Department]
C --> F[David Smith]
D --> G[Sarah Johnson]
E --> H[Michael Brown]
F --> I[IT-users]
G --> J[HR-users]
H --> K[Finance-users]
I --> L[IT Folder]
J --> M[HR Folder]
K --> N[Finance Folder]
```

## Project Implementation

### 1. Active Directory Configuration

- Installed and configured Windows Server 2022.
- Configured Active Directory Domain Services.
- Created an Active Directory domain.
- Created organizational units for three departments.

### 2. User and Group Management

Created three simulated employee accounts and assigned them to departmental security groups.

| Employee | Department | Security Group |
|---|---|---|
| David Smith | IT | IT-users |
| Sarah Johnson | HR | HR-users |
| Michael Brown | Finance | Finance-users |

### 3. Access Management

Created departmental folders under C:\CompanyData.

Configured NTFS permissions to allow employees to modify resources within their own departments while restricting unauthorized cross-department access.

Applied group-based permissions instead of assigning permissions individually.

### 4. Access Verification

Used the Windows Effective Access feature to evaluate user permissions.

| User | Target Folder | Result |
|---|---|---|
| David Smith | IT | Allowed |
| David Smith | Finance | Denied |
| Sarah Johnson | HR | Allowed |
| Sarah Johnson | Finance | Denied |
| Michael Brown | Finance | Allowed |
| Michael Brown | HR | Denied |

Authorized users received Modify permissions without Full Control.

## Project Documentation

The lab is documented through 18 screenshots covering:

- Server configuration
- Active Directory structure
- User account creation
- Security group membership
- Departmental folder structure
- NTFS permissions
- Effective Access verification

[View Project Screenshots](./Screenshots/)

## Security Concepts Practiced

- Identity and Access Management (IAM)
- Role-Based Access Control (RBAC)
- Principle of Least Privilege (PoLP)
- Group-based access management
- Authorization
- Access verification

## Lessons Learned

This project helped me understand how organizations manage employee identities and control access to sensitive resources.

I learned how security groups simplify permission management and how the principle of least privilege helps reduce unauthorized access.

I also gained practical experience verifying permissions rather than assuming that access controls were configured correctly.

## Future Improvements

- Group Policy management
- Password policy configuration
- Employee onboarding and offboarding
- Account disabling and password resets
- PowerShell automation
- Microsoft Entra ID

## Author

Mamadou Cellou Diallo

Cybersecurity Student | LaGuardia Community College

Career Interest: Identity and Access Management (IAM)
