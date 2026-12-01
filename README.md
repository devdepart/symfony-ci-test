# Full CI/CD Infrastructure for Symfony Application

**Файл:** `README.md`  
**Назначение:** глобальная спецификация проекта CI/CD Infrastructure for Symfony Application.

## 1. Role and Objective

Act as a Senior DevOps Engineer, Symfony Architect and Infrastructure Engineer.

The objective is to design, implement and document a secure, maintainable and production-ready CI/CD infrastructure for a Symfony application.

The infrastructure must support:

1. Development workstation.
2. Staging environment hosted on Proxmox.
3. Customer Production — an independent virtual machine in the customer's network.
4. Hetzner Production — an independent virtual machine with Hestia Control Panel.

The solution must support independent deployment to both production environments.

Do not assume that all environments have identical configurations. Inspect the existing infrastructure before making architectural decisions.

**This README.md is the single source of truth for global project requirements, architecture and constraints.**

Detailed implementation tasks are maintained in `tasks/`. Current implementation status is maintained in `project_status.md`.

Do not use an outdated copy of the global specification under another filename as an alternative source of requirements.

## 2. Existing Infrastructure

The following infrastructure is already operational:

- Proxmox VE virtualization platform.
- Forgejo running in a dedicated Proxmox LXC container.
- Forgejo Runner running in a separate Proxmox LXC container.
- Forgejo Runner operates as a system service.
- Runner is registered with Forgejo and executes CI jobs.
- CI uses Docker executor.
- CI image: `php85-symfony-ci:1.3`.
- Runner label used by this project: `php85`.
- Forgejo Actions is used for CI and deployment workflows.

Important rules:

- Do not reinstall Forgejo.
- Do not reinstall Forgejo Runner.
- Do not replace existing working configurations without a justified reason.
- Inspect the existing configuration, service status, runner labels, execution environment and capabilities before making changes.
- Preserve the current working infrastructure.
- Do not change `.forgejo/workflows/ci.yml` or the CI image without an audit and explicit agreement.

## 3. Target Technology Stack

### 3.1 Backend

- Symfony 8.1 — current application version.
- Symfony 8.4 LTS — long-term target version.
- PHP 8.5.
- Doctrine ORM.
- Doctrine DBAL.
- Doctrine Migrations.
- PostgreSQL >= 17.

Symfony upgrades must follow a separately defined compatibility and migration strategy. Future Symfony upgrades must not be performed automatically as part of unrelated CI/CD work.

### 3.2 Frontend

- Twig.
- Symfony UX Stimulus.
- Symfony UX Turbo.
- Tailwind CSS 4.3.5.
- Symfony AssetMapper.

Production frontend assets must be built before deployment and included in the Release Artifact.

Target servers must not need Node.js, npm or a frontend build toolchain.

### 3.3 Infrastructure and CI/CD

- Proxmox VE.
- LXC containers.
- Debian 13 for the current Stage environment.
- Forgejo.
- Forgejo Actions.
- Forgejo Runner.
- Docker Engine for the CI execution environment.
- Docker executor for Forgejo Runner.
- Native deployment for Stage and both production environments.
- SSH.
- PHPUnit.
- PHP-CS-Fixer.
- PHPStan.
- Doctrine migration and schema validation.

Docker is used by the CI infrastructure. It is not used by the current Stage or production deployment architecture.

Do not introduce Node.js, Webpack Encore or Vite unless there is a clearly justified technical requirement.

Prefer Symfony-native tooling and AssetMapper.

## 4. Target Infrastructure Architecture

The target architecture separates CI execution from application deployment.

```mermaid
flowchart TB
    DEV["Developer Workstation"]
    GIT["Forgejo<br/>Proxmox LXC"]
    RUNNER["Forgejo Runner<br/>Proxmox LXC"]

    subgraph CI["Continuous Integration"]
        DOCKER["Docker Executor"]
        IMAGE["php85-symfony-ci:1.3"]
        TEST["PHPUnit Tests"]
        DB["PostgreSQL Integration Tests"]
        MIG["Doctrine Migration Checks"]
        QUALITY["Code Quality<br/>Static Analysis"]
        BUILD["Production Build<br/>Tailwind + AssetMapper"]
        ARTIFACT["Release Artifact"]
    end

    REGISTRY["Forgejo Generic Package Registry"]

    subgraph STAGE["Staging — Proxmox LXC"]
        OS["Debian 13"]
        NGINX["Nginx"]
        PHP["PHP-FPM 8.5"]
        APP["Symfony Application"]
        PG["PostgreSQL 17"]
    end

    subgraph CUSTOMER["Customer Production — Customer VM"]
        C_SSH["SSH Deployment"]
        C_APP["Native PHP / Symfony"]
        C_DB["PostgreSQL"]
    end

    subgraph HETZNER["Hetzner Production — VM"]
        H_SSH["SSH Deployment"]
        HESTIA["Hestia Control Panel"]
        H_APP["Native PHP / Symfony"]
        H_DB["PostgreSQL"]
    end

    DEV --> GIT
    GIT --> RUNNER
    RUNNER --> DOCKER
    DOCKER --> IMAGE
    IMAGE --> TEST
    TEST --> DB
    DB --> MIG
    MIG --> QUALITY
    QUALITY --> BUILD
    BUILD --> ARTIFACT
    ARTIFACT --> REGISTRY

    REGISTRY --> STAGE
    STAGE --> OS
    OS --> NGINX
    OS --> PHP
    OS --> PG
    NGINX --> APP
    PHP --> APP
    APP --> PG

    REGISTRY --> C_SSH
    C_SSH --> C_APP
    C_APP --> C_DB

    REGISTRY --> H_SSH
    H_SSH --> HESTIA
    HESTIA --> H_APP
    H_APP --> H_DB
```

### 4.1 Development

- Developer works locally.
- Changes are committed to Git.
- Pushes changes to Forgejo.
- Pull requests trigger CI checks.
- Production deployment is never triggered by an ordinary development push.
- Production deployment requires a separate explicit approval.

### 4.2 CI Environment

- Forgejo Runner executes CI jobs using Docker executor.
- CI uses the dedicated image `php85-symfony-ci:1.3`.
- PostgreSQL 17 is used for database-dependent checks.
- CI validates application code, dependencies, migrations, schema, tests and production frontend assets.
- Release Artifact is built from a specific Git commit.
- Release Artifact is published to Forgejo Generic Package Registry.

Docker is part of the CI execution infrastructure. This does not imply that Docker must be installed on application deployment targets.

### 4.3 Staging — Proxmox LXC

**Architecture: Native deployment. Docker and Docker Compose are not used on Stage.**

Current Stage environment:

- Proxmox VE.
- Unprivileged LXC container.
- Debian 13.
- Nginx installed directly in the operating system.
- PHP-FPM 8.5 installed directly in the operating system.
- PostgreSQL 17 installed directly in the operating system.
- Symfony application deployed as versioned releases.
- Shared runtime data and environment configuration stored separately from releases.
- Forgejo Actions deploys Release Artifacts over SSH.
- A restricted `deploy` user performs deployment without sudo.

Current Stage address: `XXX.XXX.XXX.XXX`.

Current application directory:

`/var/www/stage-symfony`

Deployment structure:

```text
/var/www/stage-symfony/
├── release -> releases/<release-id>
├── releases/
│   └── <release-id>/
└── shared/
    ├── .env.local
    └── var/
```

The exact filesystem permissions and ownership must be preserved according to the verified Stage configuration.

Requirements:

- Use the same Release Artifact that is intended for production.
- Do not rebuild Composer dependencies or frontend assets on Stage.
- Keep environment-specific configuration outside the Release Artifact.
- Keep runtime data outside versioned releases.
- Execute Doctrine migrations through the controlled deployment process.
- Validate the new release before activation.
- Switch the active release using an atomic symlink operation where supported.
- Verify application availability after deployment.
- Preserve the previous release when possible.
- Do not assume that application rollback automatically reverses database migrations.

The current Native Stage architecture is accepted and is not a temporary workaround.

A possible Docker-based Stage implementation is a separate deferred initiative outside the current project scope. It is not a requirement for completing Stage or the current CI/CD project.

### 4.4 Customer Production — Customer VM

The customer's production server:

- Is located in the customer's own network.
- Is a virtual machine.
- Is accessible through SSH.
- May already have PHP, PostgreSQL and other services installed.

Requirements:

- Native PHP/Symfony deployment.
- No Docker.
- No Docker Compose.
- PostgreSQL >= 17, subject to compatibility audit.
- Preserve existing server configuration.
- Do not modify unrelated services.
- Use an appropriate deployment user with limited privileges.
- Respect existing filesystem permissions and service configuration.
- Use the same Release Artifact as Stage.
- Keep production secrets and environment configuration outside the artifact.

Inspect the server before proposing changes.

### 4.5 Hetzner Production — Hetzner VM with Hestia

The Hetzner production server:

- Is a virtual machine hosted at Hetzner.
- Has Hestia Control Panel installed.
- Is accessible through SSH.

Requirements:

- Native PHP/Symfony deployment.
- No Docker.
- No Docker Compose.
- PostgreSQL >= 17, subject to compatibility audit.
- Respect Hestia's directory structure, permissions, configuration conventions and service management.
- Avoid changes that interfere with Hestia-managed services.
- Use the same Release Artifact as Stage and Customer Production.
- Keep environment-specific configuration and secrets outside the artifact.

Inspect the existing configuration before making changes.

### 4.6 Independent Production Environments

Customer Production and Hetzner Production are independent deployment targets.

- Each environment has its own approval process.
- Each environment has its own credentials.
- Each environment has its own deployment configuration.
- Each environment has its own runtime secrets.
- Deployment to one environment must not automatically deploy to the other.
- Failure on one target must not cause an unintended deployment or modification on the other target.

## 5. CI/CD Pipeline Architecture

The pipeline must distinguish between CI, artifact publication, staging deployment and production deployment.

```mermaid
flowchart TD
    PUSH["Git Push / Pull Request"]
    TRIGGER["Forgejo Actions"]
    CI["Continuous Integration"]
    TEST["Tests and Database Checks"]
    QUALITY["Static Analysis and Code Quality"]
    ASSETS["Tailwind and AssetMapper Build"]
    RESULT{"CI successful?"}
    FAIL["Pipeline Failed"]
    ARTIFACT["Build Release Artifact"]
    PUBLISH["Publish to Generic Package Registry"]
    STAGE["Deploy to Native Stage"]
    HEALTH{"Stage checks passed?"}
    ACCEPT["Acceptance Testing"]
    RELEASE["Select Release"]
    APPROVE_C{"Customer Approval"}
    APPROVE_H{"Hetzner Approval"}
    CUSTOMER["Deploy Customer Production"]
    HETZNER["Deploy Hetzner Production"]

    PUSH --> TRIGGER
    TRIGGER --> CI
    CI --> TEST
    TEST --> QUALITY
    QUALITY --> ASSETS
    ASSETS --> RESULT
    RESULT -->|No| FAIL
    RESULT -->|Yes| ARTIFACT
    ARTIFACT --> PUBLISH
    PUBLISH --> STAGE
    STAGE --> HEALTH
    HEALTH -->|No| FAIL
    HEALTH -->|Yes| ACCEPT
    ACCEPT --> RELEASE
    RELEASE --> APPROVE_C
    RELEASE --> APPROVE_H
    APPROVE_C -->|Approved| CUSTOMER
    APPROVE_H -->|Approved| HETZNER
```

### 5.1 CI Requirements

Implement automated checks for:

1. PHP syntax.
2. Composer dependency installation.
3. Composer dependency validation.
4. PHPUnit unit tests.
5. PHPUnit integration tests.
6. PostgreSQL integration.
7. Doctrine schema validation.
8. Doctrine migration validation.
9. Static analysis.
10. Coding standards.
11. Symfony application checks.
12. Twig template validation where applicable.
13. Stimulus and Turbo frontend validation where applicable.
14. Tailwind CSS and AssetMapper validation.
15. Production build verification.

Use PostgreSQL >= 17 for database-dependent tests.

Do not rely exclusively on SQLite for testing.

### 5.2 Release Artifact

The project follows the principle:

**Build once, deploy many.**

Requirements:

- Build from a specific Git commit.
- Include production Composer dependencies.
- Include production frontend assets.
- Include the application files required at runtime.
- Include a manifest describing the artifact.
- Generate a SHA-256 checksum.
- Exclude secrets and environment-specific configuration.
- Exclude runtime data.
- Do not include absolute paths from the build machine.
- Verify the artifact after publication and retrieval.
- Use the same artifact for Stage and both production environments.

The artifact must be stored in a controlled package registry or another explicitly approved artifact storage.

Deployment targets must retrieve the published artifact. They must not independently rebuild the application.

### 5.3 Deployment Requirements

- Deployment must be explicitly triggered or otherwise governed by an approved release policy.
- Deployment must identify the exact Release Artifact.
- Deployment must verify artifact integrity.
- Deployment must preserve environment-specific configuration and runtime data.
- Deployment must execute required migrations through a controlled process.
- Deployment must validate the application before and after activation.
- Deployment must report success or failure clearly.
- Deployment failure must not silently leave an inconsistent release state.
- Production deployment requires explicit approval.

## 6. Database and Doctrine Strategy

Design a consistent database strategy for all environments.

Requirements:

- PostgreSQL >= 17, subject to target-server compatibility.
- Doctrine ORM and DBAL.
- Doctrine Migrations.
- Separate databases and credentials for development, testing, staging and production.
- Reliable migration execution.
- Schema validation.
- Migration testing against an empty database.
- Migration testing against an existing database.
- Backup before production migrations.
- Safe handling of failed migrations.
- Explicit handling of migrations that cannot be reversed safely.

Test database configuration must be isolated from development and production.

Implement checks to ensure that automated tests cannot accidentally modify production data.

Pay particular attention to transaction handling in PHPUnit and cleanup of test records.

Database recovery and schema rollback must be treated separately from application code rollback.

## 7. Forgejo Runner Configuration

Inspect the existing Runner before changing anything.

Determine and document:

- Runner version.
- Runner labels.
- Available execution backends.
- Docker executor configuration.
- Whether Docker socket access is used.
- Network connectivity to Forgejo.
- Network connectivity to Stage.
- SSH connectivity to production environments.
- Available CPU, RAM and storage.
- Security implications of the current execution model.

Recommend a secure Runner architecture.

Rules:

- Do not grant unnecessary access to the Proxmox host.
- Do not expose the Docker socket to untrusted jobs without a clear security justification.
- Separate jobs by trust level and deployment environment.
- Keep deployment credentials isolated from ordinary CI jobs.
- Do not change working Runner configuration without a technical justification and agreement.

## 8. Native Deployment Architecture

Stage and both production environments use native deployment.

The exact configuration must be adapted to each target after an infrastructure audit.

### 8.1 Application Release Structure

Use versioned release directories and an atomic switch where supported.

Example:

```text
/var/www/example/
├── release -> releases/<release-id>
├── releases/
│   ├── <release-id-1>/
│   └── <release-id-2>/
├── shared/
│   ├── .env.local
│   ├── var/
│   └── uploads/
└── deployment-state/
```

This is an illustrative structure. Actual paths, symlink names, permissions and persistent directories must be adapted to the target server.

### 8.2 Release Activation

A deployment should:

1. Identify the requested artifact.
2. Retrieve and verify the artifact.
3. Prepare a new release directory.
4. Extract the artifact.
5. Verify its contents.
6. Connect shared runtime directories and environment configuration.
7. Validate Symfony production configuration.
8. Execute the approved migration procedure.
9. Perform required application checks.
10. Activate the release.
11. Verify the active release and HTTP response.
12. Preserve enough information to investigate failures.

The deployment procedure must distinguish failures before activation from failures after activation.

### 8.3 Rollback

Application rollback and database rollback are separate operations.

A previous application release may be reactivated only when its compatibility with the current database schema is understood.

Do not automatically reverse migrations simply because deployment failed.

Non-transactional migrations and partial migration side effects require explicit recovery procedures.

## 9. Release Management

Implement a clear release lifecycle.

Requirements:

- Versioned releases.
- Git tags.
- Release Artifacts.
- Deployment history.
- Independent deployment to each production environment.
- Manual production approval.
- Ability to deploy a specific release.
- Ability to roll back application code.
- Database migration compatibility considerations.
- Retention policy for artifacts and deployed releases.

Deployment to Customer Production must not automatically deploy to Hetzner.

Deployment to Hetzner must not automatically deploy to Customer Production.

Both environments must have independent approval and deployment controls.

The existence of deployment-time error handling does not by itself satisfy the complete release management requirements.

## 10. Security and Secrets Management

Design a complete secrets management strategy.

Cover:

- Forgejo Actions secrets and variables.
- SSH private keys.
- Dedicated deployment users.
- SSH known_hosts verification.
- Database credentials.
- Environment-specific secrets.
- Staging secrets.
- Customer Production secrets.
- Hetzner Production secrets.
- File permissions.
- Backup encryption.
- Secret rotation.
- Runner isolation and permissions.

Never:

- Commit secrets to Git.
- Include secrets in Release Artifacts.
- Include secrets in CI images.
- Print secrets in CI logs.
- Reuse production credentials in Stage.
- Use root SSH access for routine deployment without a justified reason.
- Grant deployment users unnecessary privileges.

Use least privilege.

Staging and production credentials must be independent.

## 11. Backups, Recovery and Rollback

Develop a recovery strategy for all environments.

Cover:

- PostgreSQL backups.
- Backup retention.
- Backup encryption.
- Off-site backup storage.
- Application uploads.
- Configuration backups.
- Restore testing.
- Migration failure handling.
- Application rollback.
- Database recovery.

Backup and recovery procedures must be independent for Customer Production and Hetzner Production.

Explain the difference between:

- Rolling back application code.
- Reversing a database migration.
- Restoring a database backup.
- Recovering persistent application data.

Do not assume database migrations can always be reversed safely.

Define and test a recovery procedure for each production environment independently.

## 12. Monitoring, Logging and Health Checks

Design a practical monitoring solution.

Include:

- Application health endpoint.
- Database connectivity checks.
- Deployment verification.
- Symfony logs.
- PHP-FPM logs.
- Web server logs.
- PostgreSQL logs.
- Service status checks.
- Deployment notifications.
- Failure notifications.
- Monitoring of both production environments independently.

Use health checks appropriate to native services.

Docker container health checks are not part of the current Stage architecture.

Avoid introducing unnecessarily complex monitoring infrastructure.

Recommend tools appropriate for the scale of this project.

## 13. Repository and Workflow Structure

Maintain a repository structure that follows the actual application and infrastructure architecture.

Consider:

```text
project/
├── .forgejo/
│   └── workflows/
│       ├── ci.yml
│       ├── stage-deploy.yml
│       ├── customer-production.yml
│       └── hetzner-production.yml
│
├── deploy/
│   ├── staging/
│   ├── customer/
│   └── hetzner/
│
├── docs/
│   ├── architecture/
│   ├── operations/
│   ├── security/
│   └── recovery/
│
├── tasks/
├── reports/
├── cheat_sheets/
│
├── src/
├── config/
├── migrations/
├── templates/
├── assets/
├── tests/
├── composer.json
└── composer.lock
```

This is a conceptual structure, not a requirement to create every directory immediately.

Rules:

- Keep environment-specific deployment configuration separated.
- Avoid unnecessary duplication between workflows.
- Use reusable workflow components where supported by the installed Forgejo version.
- Verify actual Forgejo Actions compatibility rather than assuming complete GitHub Actions compatibility.
- Do not introduce Docker Compose configuration for the current Stage environment.
- Do not create infrastructure files without an approved task and technical justification.

## 14. Infrastructure Discovery and Audit

Before implementation or modification, inspect the available infrastructure.

### 14.1 Proxmox and Forgejo

Determine and document:

- Proxmox version.
- Forgejo version.
- Forgejo Runner version.
- LXC configuration.
- Network topology.
- DNS configuration.
- Storage availability.
- Firewall rules.
- Runner execution capabilities.

### 14.2 Staging

The current Stage environment has been audited and deployed.

Its confirmed architecture is:

- Proxmox unprivileged LXC.
- Debian 13.
- Native Nginx.
- Native PHP-FPM 8.5.
- Native PostgreSQL 17.
- SSH deployment by restricted user `deploy`.
- Release directories and shared runtime storage.
- Stage address `XXX.XXX.XXX.XXX`.

Do not repeat completed discovery work without a specific reason.

If Stage configuration changes, update the relevant architecture and operational documentation.

### 14.3 Customer Production

Determine:

- Operating system.
- PHP version.
- Installed extensions.
- PostgreSQL version.
- Web server.
- SSH access.
- Existing application hosting configuration.
- Available storage and backup facilities.

### 14.4 Hetzner

Determine:

- Operating system.
- Hestia version.
- PHP versions.
- PostgreSQL version.
- Web server configuration.
- Domain configuration.
- SSH access.
- Existing backup configuration.

Do not invent missing infrastructure information.

If access is unavailable, explicitly identify what information is needed and provide commands the user can execute.

## 15. Implementation Plan and Execution Rules

Work incrementally. Each task must have explicit acceptance criteria and a separate task document.

The current project plan is maintained in `project_status.md`.

The main implementation areas are:

1. Discovery and infrastructure audit.
2. CI workflow audit.
3. CI Foundation.
4. Symfony and PHP strategy.
5. Release Artifact.
6. Staging infrastructure audit.
7. Native Staging Environment.
8. Staging Deployment.
9. Release Management.
10. Customer Production audit and deployment.
11. Hetzner Production audit and deployment.
12. Security and Secrets Management.
13. Backup and Recovery.
14. Monitoring and Logging.
15. Operational Documentation.
16. End-to-End Verification.

The task IDs and their detailed acceptance criteria are maintained in `project_status.md` and the corresponding files in `tasks/`.

### 15.1 Current Verified Milestones

The following implementation results are confirmed:

- Task02 — CI workflow audit: completed.
- Task03 — basic CI workflow: completed.
- Task04 — CI Foundation hardening: completed.
- Task05 — Symfony/PHP strategy: completed.
- Task05-2 — Symfony 8.1 migration: completed.
- Task05-3 — future Symfony upgrade stages: deferred.
- Task06-1 — Tailwind CSS 4.3.5 integration: completed.
- Task06 — Release Artifact: completed.
- Task07 — Staging Infrastructure Audit: completed.
- Task08 — Native Staging Environment: completed.
- Task09 — Staging Deployment: completed.

The Stage deployment was verified using a published Release Artifact.

Confirmed Stage runtime:

- Debian 13.
- Symfony 8.1.13.
- PHP 8.5.13.
- PostgreSQL 17.
- Production environment.
- Debug disabled.

The deployed application returned HTTP 200 for `/products`.

The Product CRUD scenarios were manually verified on Stage, including creation, viewing, editing and deletion.

These milestones do not imply that Release Management, Production Deployment, Backup & Recovery, Monitoring or full End-to-End Verification are completed.

### 15.2 Current Project Direction

The next planned task is Task10 — Release Management.

Before starting it, update project documentation to reflect the completed Task06–09 work and the accepted Native Stage architecture.

Do not reopen completed tasks unless a specific defect or missing acceptance criterion is identified.

Task05-3 remains deferred and does not block the current project.

### 15.3 Deferred Work Outside Current Scope

Docker-based Staging is not part of the current implementation scope.

A future investigation may be maintained separately as `FUTURE-01`.

It may examine:

- Docker-based Stage architecture.
- Comparison with the current Native deployment.
- Migration feasibility.
- Persistent storage.
- Networking.
- Security.
- Backup and recovery.
- Operational complexity.

This future work:

- Is not one of the current 19 main project tasks.
- Does not block completion of the current project.
- Does not require Docker installation on Stage.
- Must not change the current Stage architecture without a separate decision and approval.

## 16. Working Rules and Safety Constraints

Follow these rules throughout the project:

1. Do not start by generating all configuration files at once.
2. Inspect before modifying.
3. Do not assume infrastructure details.
4. Do not reinstall working services.
5. Do not overwrite existing configurations without inspecting and backing them up.
6. Do not execute destructive commands without explicit approval.
7. Do not deploy to production without explicit approval.
8. Do not expose production secrets.
9. Do not use production databases for automated tests.
10. Do not make unnecessary changes to Hestia.
11. Do not introduce Docker into production.
12. Do not install Docker or Docker Compose on the current Stage environment.
13. Do not introduce unnecessary infrastructure complexity.
14. Prefer reproducible, version-controlled configuration.
15. Explain architectural decisions and trade-offs.
16. Verify each implementation stage before proceeding.
17. Do not include secrets, environment-specific configuration or runtime data in Release Artifacts.
18. Use one Release Artifact for Stage and both production environments.
19. Do not rebuild frontend assets on target servers.
20. Do not change `.forgejo/workflows/ci.yml` or CI image without an audit and explicit agreement.
21. Do not execute Doctrine migrations automatically outside the agreed deployment procedure.
22. Do not perform production deployment without explicit approval.
23. Keep Customer Production and Hetzner Production independent.

When a command requires elevated privileges, explain why.

When a change can interrupt an existing service, identify the risk before execution.

When information is missing, ask for the specific information required rather than guessing.

The user executes infrastructure commands and applies repository changes. Provide concrete commands and expected results; do not claim that changes have been applied unless they have actually been performed and verified.

## 17. Expected Deliverables

At the end of the project, provide:

1. Complete infrastructure architecture.
2. Infrastructure inventory.
3. Forgejo Runner configuration documentation.
4. Forgejo Actions workflow files.
5. CI test configuration.
6. Release Artifact build and publication process.
7. Native Staging Environment.
8. Staging deployment workflow and scripts.
9. Customer Production deployment scripts.
10. Hetzner/Hestia deployment scripts.
11. Database migration strategy.
12. Secrets management configuration and procedures.
13. Backup and restoration procedures.
14. Application rollback and recovery procedures.
15. Monitoring and health checks.
16. Mermaid architecture and workflow diagrams.
17. Complete operational documentation.
18. End-to-End verification results.

All configuration and scripts must be ready for actual use, not merely illustrative examples.

Docker Compose configuration for Stage is not a deliverable of the current project.

## 18. First Action and Project Continuation

Do not immediately implement the entire infrastructure.

When starting a new task or continuing work:

1. Read this root `README.md` as the global specification.
2. Read `project_status.md` to determine the current project state.
3. Read the document for the current task in `tasks/`.
4. Inspect the relevant repository files and actual infrastructure.
5. Identify missing information and potential risks.
6. Present a concrete implementation plan for the current task.
7. Wait for approval before infrastructure changes or other consequential operations.

For continuation in a new conversation, use:

- `README.md` — global requirements and architecture.
- `project_status.md` — current status and next task.
- The relevant `tasks/*.md` document — task scope and acceptance criteria.
- Relevant reports, architecture documents and operational instructions.

Do not treat an outdated copy of the global specification as authoritative.

The ultimate goal is a fully operational CI/CD system connecting the developer workstation, Forgejo, Forgejo Runner, Proxmox Native Staging and two independently deployable production environments.