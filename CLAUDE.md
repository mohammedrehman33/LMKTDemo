# CLAUDE.md — AI Assistant Guide for LMKTDemo

## Project Overview

LMKTDemo is a starter/template repository scaffolded for .NET/Visual Studio development with Azure DevOps CI/CD integration. The repository currently contains project scaffolding and configuration only — no application source code has been added yet.

## Repository Structure

```
LMKTDemo/
├── .gitignore             # Visual Studio .gitignore template (covers .NET, NuGet, Node.js, IDE files)
├── README.md              # Project readme (minimal)
├── azure-pipelines.yml    # Azure DevOps CI/CD pipeline configuration
└── CLAUDE.md              # This file
```

## Technology Stack

| Layer         | Technology                     |
|---------------|--------------------------------|
| Language      | Expected: C# / .NET (based on .gitignore template) |
| IDE           | Visual Studio (Windows) or JetBrains Rider |
| CI/CD         | Azure Pipelines (`azure-pipelines.yml`) |
| Package Mgr   | NuGet (for .NET dependencies)  |
| Source Control | Git, hosted with Azure DevOps / GitHub |

## CI/CD Pipeline

**File:** `azure-pipelines.yml`

- **Trigger:** Changes to the `master` branch
- **Agent pool:** `ubuntu-latest`
- **Current state:** Placeholder steps only (echo scripts). No build, test, or deploy tasks are configured yet.

When adding real pipeline steps, follow the Azure Pipelines YAML schema: https://aka.ms/yaml

## Git Configuration

### Branch Strategy

- Primary branch: `master`
- Feature branches should follow the pattern: `claude/<description>-<session-id>`

### .gitignore Coverage

The `.gitignore` is a comprehensive Visual Studio template that covers:
- Build outputs (`bin/`, `obj/`, `Debug/`, `Release/`)
- Visual Studio temporary and cache files (`.vs/`, `*.suo`, `*.user`)
- NuGet packages (`*.nupkg`, `packages/`)
- .NET Core artifacts (`project.lock.json`, `artifacts/`)
- Node.js (`node_modules/`)
- IDE-specific directories (`.idea/`, `.cr/`)
- Test results (`TestResult*/`)
- Python cache (`__pycache__/`, `*.pyc`)

## Development Guidelines

### When Adding Source Code

Since this is a starter repository, the following conventions should be applied when building out the project:

1. **Solution structure:** Place the `.sln` file at the repository root. Organize projects in subdirectories (e.g., `src/`, `tests/`).
2. **Naming conventions:** Follow standard C#/.NET naming conventions — PascalCase for public members, camelCase for local variables, prefix interfaces with `I`.
3. **Testing:** Place test projects in a `tests/` directory. Use a naming convention like `ProjectName.Tests`.
4. **Configuration:** Use `appsettings.json` for app configuration. Never commit secrets or connection strings — use environment variables or Azure Key Vault.
5. **NuGet packages:** Use `PackageReference` format in `.csproj` files rather than `packages.config`.

### Pipeline Enhancement

When extending `azure-pipelines.yml`, add steps for:
1. `dotnet restore` — restore NuGet dependencies
2. `dotnet build` — compile the solution
3. `dotnet test` — run unit tests
4. `dotnet publish` — create deployment artifacts

### Security

- The `.gitignore` already excludes `.pfx`, `.publishsettings`, and strong name key files
- Do not commit `.env` files, credentials, connection strings, or API keys
- Use Azure Key Vault or pipeline variables for secrets

## Commands Reference

No build/test commands are configured yet. When a .NET project is added, standard commands will be:

```bash
# Restore dependencies
dotnet restore

# Build the solution
dotnet build

# Run tests
dotnet test

# Run the application
dotnet run --project src/<ProjectName>

# Publish for deployment
dotnet publish -c Release
```

## Notes for AI Assistants

- This repository has minimal content — treat it as a greenfield project when adding features.
- The `.gitignore` signals a .NET/Visual Studio project. Respect this when suggesting tooling or project structure.
- The Azure Pipelines config is a starter template. Any CI/CD changes should follow Azure Pipelines YAML syntax.
- Always verify the current branch before committing. The primary branch is `master`.
- When creating new files, ensure they conform to the patterns already established by the `.gitignore`.
