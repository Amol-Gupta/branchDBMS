# Data Model: Branch Member Management

## Entities

### Branch
- BranchId (GUID)
- Name
- Location
- ContactInfo
- CreatedDate
- IsActive

### Member
- MemberId (GUID)
- BranchId (FK)
- Name
- DateOfBirth
- Gender
- Address
- Phone
- Email
- PhotographUrl (Blob Storage)
- Status (Active/Transferred/Inactive)
- CreatedDate
- ModifiedDate

### Transfer
- TransferId (GUID)
- MemberId (FK)
- FromBranchId (FK)
- ToBranchId (FK)
- TransferDate
- Reason
- ApprovedBy
- Status (Pending/Approved/Rejected)

### Attachment
- AttachmentId (GUID)
- MemberId (FK)
- FileUrl (Blob Storage)
- FileType (.eml, image, etc)
- UploadedDate

### User (for RBAC)
- UserId (GUID)
- Username
- Email
- PasswordHash
- Role (Admin/BranchManager/Viewer)
- BranchId (FK, nullable for Admin)

## Relationships
- Branch 1--* Member
- Member 1--* Attachment
- Member 1--* Transfer
- User *--1 Branch (for BranchManager/Viewer)

## Notes
- All file URLs point to Azure Blob Storage
- Multi-tenancy: BranchId used for isolation
- RBAC enforced via User.Role and BranchId
- Audit fields (CreatedDate, ModifiedDate) for traceability
- Status fields for workflow management
