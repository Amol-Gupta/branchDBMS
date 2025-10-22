# Feature Specification: Branch Member Management

## Overview

This feature enables religious Satsang society branches to manage member information, including onboarding, editing, and transferring members. The system supports role-based access control (RBAC) for secretaries, data entry volunteers, and individual members. Each branch manages its own records independently.

## User Scenarios

- **Branch Secretary:**  
  - Logs in, views all members, manages volunteers, approves incoming members.
- **Data Entry Volunteer:**  
  - Logs in, adds/edits member records, processes incoming member details, migrates data.
- **Individual Member:**  
  - Logs in, views their own profile, updates address, phone, and email.
- **Member Transfer:**  
  - Member requests transfer; secretary receives approval letter externally; volunteer updates records.
- **Branch Opt-in:**  
  - Branch chooses to use the app; data is migrated.

## Functional Requirements

1. Login with RBAC for secretary, volunteer, and member roles.
2. Each branch manages its own member records.
3. Store and display member fields:  
   - GENDER, Br. Sr. No., Name, Date Of Birth, Date Of Initiation-I, Date Of Initiation-II, Father’s Name, Husband Name, Wife Name, Satsang UID Number, Mobile Number, Alt. Mobile Number, House/Flat Number, Home Address, Qualification, Occupation, Email ID, Photograph.
4. Data entry volunteers can add, edit, and view all member records for their branch.
5. Branch secretaries can view all records, approve incoming members, and manage volunteers.
6. Individual members can view their own profile and update address, phone, and email only.
7. Support migration of existing member data for a branch.
8. Support marking a member as transferred in/out, with a note referencing the external approval letter, and allow attaching the actual permission email as an .eml file.
9. Allow branches to opt in or out of using the application.
10. Log all actions for audit purposes.
11. The system must provide full feature parity between the web application and the mobile app. All core features (member management, transfer, photograph upload, .eml attachment, RBAC, data migration, etc.) must be available and usable on both platforms.

## Success Criteria

- All member records are accessible to authorized users.
- Only authorized roles can perform add/edit/delete actions as per RBAC.
- Members can update only their address, phone, and email fields.
- Data migration completes with 99%+ accuracy (validated by sample checks).
- Member transfer workflow records all necessary details and references external approval.
- No unauthorized access to member data across branches.
- Audit logs are available for all data changes.

## Key Entities

- Branch
- Member
- User (with Role)
- Transfer Record
- Audit Log

## Assumptions

- Transfer approval letters are not uploaded/stored in the app; only a note/reference is kept.
- Branches not using the app will not have their data in the system.
- Data migration will be handled via CSV or similar import.
- RBAC roles are fixed as described.
- Email notifications for transfer are out of scope for now.
