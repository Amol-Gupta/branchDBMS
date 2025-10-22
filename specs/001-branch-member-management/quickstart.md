# Quickstart: Branch Member Management Platform

## Prerequisites
- .NET 10 SDK
- Azure subscription (for App Service, SQL, Blob Storage)
- Visual Studio 2022 or VS Code

## Setup Steps
1. **Clone the repository**
   ```powershell
   git clone <repo-url>
   cd branchDBMS
   ```
2. **Configure Azure resources**
   - Create Azure SQL Database
   - Create Azure Blob Storage
   - Create Azure App Service
   - Set up Azure Key Vault for secrets
3. **Update appsettings.json**
   - Add connection strings for SQL and Blob Storage
   - Add Key Vault secrets
4. **Run database migrations**
   ```powershell
   dotnet ef database update
   ```
5. **Build and run the app**
   ```powershell
   dotnet build
   dotnet run
   ```
6. **Access the app**
   - Web: https://<your-app-service>.azurewebsites.net
   - Desktop/Mobile: Run via .NET MAUI/Blazor Hybrid

## Testing
- Run unit/integration tests:
  ```powershell
  dotnet test
  ```
- Run Playwright E2E tests:
  ```powershell
  pwsh .\tests\run-playwright.ps1
  ```

## Useful Links
- [Azure Portal](https://portal.azure.com)
- [.NET Documentation](https://docs.microsoft.com/dotnet)
- [Blazor Hybrid](https://learn.microsoft.com/dotnet/maui/blazor/)

## Notes
- RBAC and multi-tenancy are enforced by ASP.NET Core Identity and DB schema
- All file uploads go to Azure Blob Storage
- Secrets are managed via Azure Key Vault
