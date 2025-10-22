# Research: Branch Member Management

## Platform Choice
- **Decision:** Blazor Hybrid (web, desktop, mobile)
- **.NET Version:** .NET 10 (latest)
- **Rationale:** Single codebase, .NET/C# ecosystem, native device integration, feature parity, latest LTS features and performance
- **Alternatives:** React Native, Flutter, separate native/web apps

## Authentication
- **Decision:** ASP.NET Core Identity
- **Rationale:** Simple, integrated with .NET, full control, easy RBAC, extensible
- **Alternatives:** Azure AD B2C (enterprise/federation), IdentityServer, Auth0, Firebase Auth

## Hosting
- **Decision:** Azure App Service
- **Rationale:** PaaS, easy deployment, scales for multi-tenant, integrates with Azure SQL/Blob
- **Alternatives:** Azure Static Web Apps, VM/container hosting, Kubernetes (overkill)

## Data Storage
- **Decision:** Azure SQL Database (multi-tenant schema)
- **Rationale:** Structured, auditable, easy isolation, scalable
- **Alternatives:** MongoDB, PostgreSQL, single-tenant DB

## File Storage
- **Decision:** Azure Blob Storage
- **Rationale:** Scalable, secure, supports photo/.eml attachments, integrates with .NET
- **Alternatives:** DB BLOBs (not scalable), server filesystem (not cloud-friendly)

## Multi-Tenancy
- **Decision:** Single DB, branch isolation via tenant ID and RBAC
- **Rationale:** Easier management, scalable, secure
- **Alternatives:** Separate DB per branch (harder to manage)

## API Design
- **Decision:** Minimal API endpoints for file upload, sync, and mobile integration
- **Rationale:** Blazor handles most logic internally, API for external/mobile access
- **Alternatives:** Full REST/GraphQL (not needed for current scope)

## Testing
- **Decision:** xUnit, bUnit, Playwright, Coverlet
- **Rationale:** .NET-native, supports unit/integration/e2e, coverage
- **Alternatives:** MSTest, Selenium

## Compliance & Security
- **Decision:** GDPR compliance, Azure Key Vault for secrets, audit logs
- **.NET 10 Impact:** Use latest .NET 10 privacy/security features, improved data protection APIs, and up-to-date libraries for compliance.
- **Rationale:** Data privacy, secure secrets, traceability
- **Alternatives:** Custom secrets management (not recommended)
