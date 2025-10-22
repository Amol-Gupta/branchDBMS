---
description: "Task list for branch/member management feature implementation"
---

# Tasks: Branch Member Management

**Input**: Design documents from `/specs/001-branch-member-management/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/

## Phase 1: Setup (Shared Infrastructure)

- [ ] T001 Create project structure per implementation plan (src/, tests/, contracts/, etc.)
- [ ] T002 Initialize .NET 10 Blazor Hybrid project in src/BranchMemberManagement/
- [ ] T003 [P] Configure linting, formatting, and static analysis tools (e.g., .editorconfig, analyzers)
- [ ] T004 [P] Add CI/CD pipeline for build, test, and deploy (GitHub Actions/Azure DevOps)

---

## Phase 2: Foundational (Blocking Prerequisites)

- [ ] T005 Setup Entity Framework Core with Azure SQL multi-tenant schema in src/BranchMemberManagement/Data/
- [ ] T006 [P] Implement ASP.NET Core Identity integration in src/BranchMemberManagement/Auth/
- [ ] T007 [P] Setup Azure Blob Storage integration in src/BranchMemberManagement/Services/
- [ ] T008 [P] Setup SignalR hub for real-time updates in src/BranchMemberManagement/Services/
- [ ] T009 Create base models/entities (Branch, Member, User, Transfer, Attachment) in src/BranchMemberManagement/Models/
- [ ] T010 Configure error handling, logging, and observability in src/BranchMemberManagement/
- [ ] T011 Setup environment configuration and secrets management (Azure Key Vault) in src/BranchMemberManagement/

---

## Phase 3: User Story 1 - Member Management (P1) 🎯 MVP

**Goal**: Enable branch secretaries and volunteers to add, edit, and view member records for their branch with RBAC.
**Independent Test**: Authorized users can CRUD members for their branch; unauthorized users cannot.

- [ ] T012 [P] [US1] Create Member CRUD endpoints in src/Api/MemberEndpoints.cs
- [ ] T013 [P] [US1] Implement MemberService in src/BranchMemberManagement/Services/MemberService.cs
- [ ] T014 [P] [US1] Add Member DTOs and validation in src/BranchMemberManagement/Models/MemberDto.cs
- [ ] T015 [US1] Implement RBAC checks for member actions in src/BranchMemberManagement/Auth/
- [ ] T016 [US1] Add Blazor pages/components for member management in src/BranchMemberManagement/Pages/Members/
- [ ] T017 [US1] Add unit/integration tests for member CRUD in tests/unit/ and tests/integration/

---

## Phase 4: User Story 2 - Member Transfer Workflow (P2)

**Goal**: Support marking members as transferred in/out, with note and .eml attachment, and approval workflow.
**Independent Test**: Transfers are recorded, notes and .eml files are attached, and only authorized users can perform transfers.

- [ ] T018 [P] [US2] Create Transfer endpoints in src/Api/TransferEndpoints.cs
- [ ] T019 [P] [US2] Implement TransferService in src/BranchMemberManagement/Services/TransferService.cs
- [ ] T020 [P] [US2] Add Transfer DTOs and validation in src/BranchMemberManagement/Models/TransferDto.cs
- [ ] T021 [US2] Add .eml file upload and storage in src/BranchMemberManagement/Services/AttachmentService.cs
- [ ] T022 [US2] Add Blazor pages/components for transfer workflow in src/BranchMemberManagement/Pages/Transfers/
- [ ] T023 [US2] Add unit/integration tests for transfer workflow in tests/unit/ and tests/integration/

---

## Phase 5: User Story 3 - Individual Member Self-Service (P3)

**Goal**: Allow individual members to view and update their own address, phone, and email.
**Independent Test**: Members can update only their own contact info; changes are logged.

- [ ] T024 [P] [US3] Create self-service endpoints in src/Api/SelfServiceEndpoints.cs
- [ ] T025 [P] [US3] Implement self-service logic in src/BranchMemberManagement/Services/SelfService.cs
- [ ] T026 [US3] Add Blazor pages/components for self-service in src/BranchMemberManagement/Pages/SelfService/
- [ ] T027 [US3] Add unit/integration tests for self-service in tests/unit/ and tests/integration/

---

## Phase 6: User Story 4 - Data Migration & Branch Opt-in (P4)

**Goal**: Support migration of existing member data and allow branches to opt in/out of the app.
**Independent Test**: Data migration completes with 99%+ accuracy; opt-in/out is tracked per branch.

- [ ] T028 [P] [US4] Implement CSV import for member data in src/BranchMemberManagement/Services/MigrationService.cs
- [ ] T029 [P] [US4] Add opt-in/out endpoints in src/Api/BranchEndpoints.cs
- [ ] T030 [US4] Add Blazor pages/components for migration and opt-in/out in src/BranchMemberManagement/Pages/Branches/
- [ ] T031 [US4] Add unit/integration tests for migration and opt-in/out in tests/unit/ and tests/integration/

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T032 Add audit logging for all data changes in src/BranchMemberManagement/Services/AuditService.cs
- [ ] T033 Add accessibility and responsive design improvements in src/BranchMemberManagement/Components/
- [ ] T034 Add GDPR compliance features (data export, deletion, consent) in src/BranchMemberManagement/Services/GdprService.cs
- [ ] T035 Add performance optimizations and offline support in src/BranchMemberManagement/
- [ ] T036 Finalize documentation in specs/001-branch-member-management/

---

## Dependencies

- Phase 1 and 2 must be complete before any user story work begins.
- User stories can be developed in parallel after foundational tasks, but must respect entity/service dependencies.
- Polish phase can begin after at least one user story is complete.

## Parallel Execution Examples

- T003, T004, T006, T007, T008 can run in parallel after T001/T002.
- Within each user story, DTOs, services, endpoints, and UI can be developed in parallel (e.g., T012, T013, T014).

## Implementation Strategy

- MVP: Complete Phase 1, 2, and User Story 1 (Member Management)
- Incremental delivery: Add transfer workflow, self-service, migration, and polish in subsequent releases
