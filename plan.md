# AI-Powered Multi-Website Management & Automation Platform
## Detailed Software Implementation Plan

**Project Type:** Local-first, Multi-user, Multi-website AI management platform  
**Architecture:** Modular Monolith + Isolated Execution Workers  
**AI Runtime:** OpenCode SDK  
**Frontend:** Next.js + TypeScript  
**Backend:** NestJS + TypeScript  
**Database:** PostgreSQL  
**Queue:** Redis + BullMQ  

---

# 1. Project Vision and Objectives

The objective is to build a centralized platform that can manage multiple websites through a single dashboard and perform scheduled or manually requested operations using specialized AI agents.

The platform will support:

- Creating and managing multiple websites.
- Connecting remote hosting accounts through secure file-transfer protocols.
- Synchronizing remote website source code with local workspaces.
- Managing Git repositories and code versions.
- Connecting Google Search Console and Google Analytics.
- Performing automated SEO, performance, UI, and technical audits.
- Conducting web research for product information and price changes.
- Creating manual tasks using natural-language instructions.
- Executing specialized AI agents through OpenCode.
- Managing execution schedules and AI spending.
- Reviewing and approving proposed changes.
- Deploying approved changes to remote websites.
- Recording every operation in an auditable history.

The platform must not continuously call AI models. It must use scheduled execution, deterministic checks, conditional AI execution, and configurable budgets.

# 2. Core Architectural Principles

## 2.1 Local-first architecture

The entire application must run locally.

The default browser interface will be:

- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:8000`
- Backend API documentation: `http://localhost:8000/docs` (if a compatible documentation interface is provided)

Services will run using Docker Compose.

The system must not require a publicly accessible server for normal operation. External integrations will make outbound connections when required.

## 2.2 Modular architecture

The application should initially be a Modular Monolith, not a collection of independent microservices.

The codebase must be divided into independent modules with explicit interfaces and ownership.

Initial modules:

1. Authentication and User Management
2. Website Management
3. Remote Connection Manager
4. Synchronization Engine
5. Workspace Manager
6. Git Manager
7. Task Management
8. Automation Scheduler
9. Queue and Execution Manager
10. OpenCode Runtime Adapter
11. Agent and Prompt Manager
12. Google Integration
13. Website Audit Engine
14. Web Research Engine
15. Product and Price Manager
16. Cost and Usage Manager
17. Approval Manager
18. Deployment Manager
19. Notification Manager
20. Audit Log and Monitoring

Modules must communicate through defined internal service interfaces and events.

They must not access one another's database tables or filesystem paths without authorization.

## 2.3 Separation of responsibilities

The Backend is responsible for deciding what, when, and whether an operation can run.

OpenCode is responsible for executing the approved AI task.

Remote website modifications must only happen through the Deployment Manager.

Agents must never receive unrestricted access to the hosting account.

# 3. High-Level System Architecture

The system will contain the following components:

### Frontend Layer

Next.js Dashboard:
- Website Dashboard
- Website Details
- Automation Center
- Task Management
- Agent Management
- Google Integrations
- Research Dashboard
- AI Usage Dashboard
- Approval Center
- Deployment History
- System Settings

### Backend Layer

NestJS API:
- Authentication
- Business Logic
- Website Management
- Scheduling
- Permissions
- Cost Policies
- Integration Management
- Reports
- Approvals

### Background Processing Layer

Worker services:
- Scheduler Dispatcher
- Synchronization Worker
- Website Audit Worker
- Google Data Worker
- Research Worker
- OpenCode Execution Worker
- Deployment Worker

### Infrastructure Layer

- PostgreSQL
- Redis
- Local Workspace Storage
- Git Repositories
- Secret Storage
- OpenCode Runtime
- Playwright Browser Environment

# 4. Database Architecture

PostgreSQL will be the main database.

All business entities must have stable UUID identifiers.

## 4.1 Required database entities

### User and Access Management

**users**
- id
- name
- email
- password_hash
- status
- created_at

**roles**
- id
- name
- permissions

**user_memberships**
- id
- user_id
- tenant_id
- role_id

**tenants**
- id
- name
- status
- created_at

### Website Management

**websites**
- id
- tenant_id
- name
- domain
- website_type
- framework
- status
- default_branch
- workspace_path
- created_at
- updated_at

**website_settings**
- id
- website_id
- timezone
- preferred_language
- default_model_profile_id
- automation_policy
- deployment_policy

**website_connections**
- id
- website_id
- protocol
- hostname
- port
- username
- secret_reference
- remote_root_path
- connection_status
- last_verified_at

Connection secrets must never be stored as plaintext.

### Workspace and Synchronization

**workspaces**
- id
- website_id
- local_path
- repository_id
- status

**sync_snapshots**
- id
- website_id
- snapshot_hash
- sync_direction
- total_files
- changed_files
- sync_status
- created_at

**sync_file_records**
- id
- snapshot_id
- relative_path
- remote_checksum
- local_checksum
- remote_modified_at
- sync_status

**git_repositories**
- id
- website_id
- repository_path
- current_branch
- last_commit_hash

### Integration Management

**integration_connections**
- id
- tenant_id
- provider
- account_reference
- encrypted_credentials_reference
- status
- created_at

**google_properties**
- id
- website_id
- integration_id
- search_console_property
- analytics_property_id
- verification_status

### Task and Automation Management

**task_templates**
- id
- name
- task_category
- description
- default_agent
- default_permissions
- default_execution_policy
- enabled

**automation_schedules**
- id
- website_id
- task_template_id
- schedule_type
- cron_expression
- timezone
- custom_prompt
- enabled
- next_run_at
- last_run_at

**task_runs**
- id
- tenant_id
- website_id
- schedule_id
- task_type
- trigger_type
- execution_status
- started_at
- completed_at
- input_snapshot
- result_summary

**task_findings**
- id
- task_run_id
- severity
- finding_type
- page_url
- description
- evidence_reference
- suggested_action
- status

### Agent Management

**agent_profiles**
- id
- name
- category
- system_prompt
- default_model
- permission_profile
- enabled

**agent_prompt_versions**
- id
- agent_profile_id
- version
- prompt_content
- created_at

**agent_sessions**
- id
- task_run_id
- opencode_session_id
- workspace_id
- agent_profile_id
- status

### Budget Management

**model_profiles**
- id
- provider
- model_id
- display_name
- input_price
- output_price
- enabled

**budget_policies**
- id
- tenant_id
- website_id
- daily_limit
- monthly_limit
- per_task_limit
- max_concurrency

**usage_records**
- id
- task_run_id
- model_profile_id
- input_tokens
- output_tokens
- estimated_cost
- actual_cost
- created_at

### Approval and Deployment

**approval_requests**
- id
- task_run_id
- change_type
- requested_by
- review_status
- reviewed_by
- reviewed_at

**deployment_records**
- id
- website_id
- task_run_id
- git_commit_hash
- deployment_status
- backup_reference
- rollback_reference
- deployed_at

### System Audit

**audit_events**
- id
- tenant_id
- user_id
- website_id
- action
- resource_type
- resource_id
- metadata
- created_at

All tenant-owned entities must be isolated using tenant-scoped authorization.

Database-level policies and application-level permission checks should both be used where appropriate.

# 5. Website Management Module

The admin or authorized user must be able to create a website from the dashboard.

Each website will have:

- Basic website information
- Domain and website type
- Framework and technology information
- Remote hosting information
- Workspace configuration
- Git settings
- Google integrations
- Automation schedules
- Agent configuration
- Budget policies
- Deployment settings

Website types should initially support:

1. General Website
2. WordPress
3. Blog / News
4. E-commerce
5. Product / Price Library
6. Static Website
7. Custom Website

Website types will determine which task templates and tools are available.

The system must support website-specific adapters so that different websites can use different content-management mechanisms.

# 6. Remote Connection and Website Synchronization

## 6.1 Connection protocols

Initial support:

1. SFTP
2. FTPS
3. cPanel integration where supported

Plain FTP must be disabled by default.

The user will provide:

- Hostname
- Port
- Username
- Authentication method
- Remote website root directory
- Private key or password
- Optional connection label

For cPanel accounts, SSH/SFTP access must be configured separately where necessary. An FTP account alone must not be assumed to provide SSH access.

## 6.2 Connection testing

Before saving a connection:

- Test network connectivity.
- Verify authentication.
- Verify access to the configured directory.
- Test read permissions.
- Test write permissions only when explicitly requested.
- Verify available remote storage information where possible.

## 6.3 Initial synchronization

When connecting a website for the first time:

1. Read the configured remote directory.
2. Generate a file manifest.
3. Identify relevant source files.
4. Exclude sensitive and unnecessary files.
5. Download the required files.
6. Generate checksums.
7. Create a local Git repository.
8. Create the initial commit.
9. Store the initial synchronization snapshot.

Example exclusions:

- `.env`
- Private keys
- Database dumps
- Temporary files
- Cache directories
- Runtime logs
- Unnecessary backup archives
- User-uploaded content where it is not required for source analysis

The user must be able to configure additional exclusions.

## 6.4 Incremental synchronization

Subsequent synchronization should not download everything again.

The engine should:

1. Read the remote file manifest.
2. Compare it with the previous snapshot.
3. Identify added, modified, deleted, and unchanged files.
4. Verify file hashes when required.
5. Download only approved changes.
6. update synchronization metadata.
7. Record the result.

Modification time and file size may be used as preliminary signals, but checksums should be used to verify actual content differences.

## 6.5 Synchronization conflict policy

There must be separate synchronization modes:

**Remote-to-Local:** Retrieve remote source changes.

**Local-to-Remote:** Publish approved local changes through deployment.

The system must not perform unrestricted bidirectional synchronization.

If a file has changed both locally and remotely since the last common snapshot, mark it as a conflict. Do not silently overwrite either version.

# 7. Automation Scheduler

This is one of the most important modules.

The Scheduler must be independent of OpenCode.

The Database will be the source of truth for schedules.

## 7.1 Supported scheduling modes

- One-time execution
- Daily
- Weekly
- Monthly
- Custom cron
- Manual execution
- Event-triggered execution

Default timezone: `Asia/Dhaka`.

All timestamps should be stored in UTC, with the schedule's IANA timezone retained.

## 7.2 Schedule configuration

Every schedule should support:

- Website
- Task type
- Execution time
- Frequency
- Timezone
- Custom instructions
- Selected agent
- Model preference
- AI budget
- Retry policy
- Execution policy
- Enabled/disabled status

## 7.3 Example schedule

Website: MobilePriceBD

| Time | Operation |
|---|---|
| 06:00 | Product price monitoring |
| 07:00 | Technical SEO checks |
| 08:00 | Google Search performance analysis |
| 23:00 | Synchronization and backup verification |

Website: TechNews

| Time | Operation |
|---|---|
| 06:30 | Broken-link audit |
| 07:30 | Sitemap and indexing checks |
| Sunday 22:00 | Full website audit |

These schedules are examples and should be configurable from the UI.

## 7.4 Scheduler execution flow

1. Find due automation schedules.
2. Verify that the schedule is enabled.
3. Verify website and integration status.
4. Verify daily and monthly budget limits.
5. Check whether a duplicate run is already active.
6. Create an immutable task-run record.
7. Generate an idempotency key.
8. Add the task to BullMQ.
9. Let the appropriate worker execute it.
10. Store task results and update schedule metadata.

The Scheduler must survive application restarts without losing scheduled jobs.

## 7.5 Execution controls

The UI must support:

- Run now
- Pause
- Resume
- Disable
- Edit schedule
- Cancel execution
- Retry failed execution
- View execution history

One website should have configurable concurrency limits so that several AI jobs do not compete for the same workspace.

# 8. Manual Task System

Users must be able to write their own natural-language instructions.

Example:

"Check every product page on MobilePriceBD. Identify products whose listed prices are outdated. Use official manufacturer or authorized distributor sources. Do not change anything. Generate a report with evidence."

The Manual Task module should:

1. Receive the user instruction.
2. Identify the target website.
3. Classify the requested task.
4. Identify required integrations.
5. Check permissions.
6. Select the relevant agent profile.
7. Apply cost limits.
8. Create a task run.
9. Request approval where required.
10. Execute the task.

Manual instructions must not bypass security policies.

The task system must preserve the exact original instruction and the normalized execution specification.

# 9. OpenCode Integration

OpenCode will be the main AI Agent Runtime.

The platform should use the official `@opencode/sdk` through a dedicated OpenCode Adapter.

## 9.1 Runtime architecture

Create a separate internal package or module:

`opencode-runtime-adapter`

Its responsibilities:

- Initialize OpenCode hosts.
- Create sessions.
- Select agent profiles.
- Select configured model profiles.
- Provide task-specific workspace locations.
- Pass structured task instructions.
- Subscribe to execution events.
- Capture results.
- Capture errors.
- Cancel sessions when permitted.
- Record session identifiers.

The rest of the application must not directly depend on OpenCode-specific internal APIs.

## 9.2 Worker isolation

Each execution must receive:

- A dedicated workspace or Git worktree.
- A unique task identifier.
- A restricted agent profile.
- A limited set of tools.
- An execution budget.
- A timeout.
- A defined permission policy.

For the initial production architecture, OpenCode should run inside isolated worker processes or containers rather than giving all tasks unrestricted access to a shared application process.

## 9.3 Custom agents

Initial agent profiles:

### SEO Auditor
Read-only.

Checks:
- Metadata
- Canonical tags
- Heading structure
- Indexability
- Internal links
- Sitemap and robots
- SEO-related technical findings

### Analytics Analyst
Read-only.

Checks:
- Clicks
- Impressions
- CTR
- Average position
- Page traffic
- Query performance
- Device performance

### UI Auditor
Read-only.

Checks:
- Layout
- Responsiveness
- Broken visual components
- Navigation
- Visual differences
- Mobile and desktop presentation

### Product Researcher
Read-only.

Checks:
- Product model information
- Price changes
- Official sources
- Availability
- Discontinuation signals
- Product variants

### Coding Agent
Workspace write access only.

Can:
- Edit approved source files
- Create code changes
- Generate Git diffs
- Suggest fixes

Cannot:
- Upload directly to remote hosting
- Read stored connection secrets
- Access unrelated workspaces

### QA Reviewer
Read-only.

Checks:
- Syntax
- Build
- Tests
- Code changes
- Regression risks
- Security issues

### Deployment Manager
This should initially be a deterministic Backend service, not an unrestricted AI agent.

It deploys only approved changes.

## 9.4 Agent configuration

Agent instructions must be version-controlled.

Each website should have a project-specific instruction file, where appropriate:

`AGENTS.md`

Shared agent definitions should be stored in a controlled configuration directory.

Agent permissions must be explicit.

Read, edit, shell, web, browser, MCP, and subagent access must be separately governed.

No agent should automatically inherit unrestricted access merely because another agent launched it.

## 9.5 OpenCode version management

Pin a tested OpenCode SDK version.

Do not automatically update the production runtime to every new release.

Every update must pass:

- SDK initialization tests
- Session creation tests
- Prompt execution tests
- Event streaming tests
- Permission tests
- Workspace isolation tests
- Cancellation tests
- Regression tests

The OpenCode Adapter must make future runtime replacement possible.

# 10. Conditional AI Execution and Cost Management

The platform must minimize unnecessary LLM usage.

## 10.1 Deterministic-first processing

Perform simple checks without AI.

Examples:

| Operation | Method |
|---|---|
| HTTP status | Script |
| Broken links | Crawler |
| Sitemap availability | Script |
| Robots.txt | Script |
| Missing title tags | HTML parser |
| Canonical tag presence | HTML parser |
| File synchronization | Checksum |
| Basic performance metrics | Browser or API |
| SEO explanation | AI |
| Design evaluation | AI when needed |
| Product research | AI when needed |
| Source-code changes | AI |

## 10.2 Conditional execution

Example:

At 06:00, Product Price Monitoring starts.

1. Retrieve the product list.
2. Fetch known official product sources.
3. Extract available prices.
4. Compare them against the previous values.
5. If no relevant changes exist, finish without running an AI model.
6. If meaningful changes or ambiguous records exist, enqueue a Research Agent task.
7. Generate a verification report.
8. Request approval before publishing.

## 10.3 Budget policies

Support:

- Global monthly budget
- Tenant monthly budget
- Website daily budget
- Website monthly budget
- Per-task token budget
- Maximum model calls
- Maximum browser operations
- Maximum task duration
- Maximum concurrent executions

The system should maintain estimated and actual usage separately.

## 10.4 Model routing

Allow configurable model profiles.

Suggested routing policy:

- Simple classification: low-cost model
- Technical reasoning: medium-capability model
- Complex coding: high-capability model
- QA review: independent reviewer model where practical

Users must not be forced to use one provider.

Only explicitly configured providers and models may be selected.

# 11. Website Audit Engine

The Audit Engine should combine deterministic tools with OpenCode.

## 11.1 Technical SEO checks

- Missing title
- Duplicate title
- Missing meta description
- Duplicate meta description
- Canonical errors
- Missing H1
- Broken internal links
- Broken external links
- Robots.txt issues
- Sitemap problems
- Noindex issues
- Redirect chains
- HTTP errors
- Image alt-text issues
- Structured data validation

## 11.2 Performance checks

- Page loading performance
- Core Web Vitals where supported
- Large image resources
- Render-blocking resources
- Excessive JavaScript
- Unnecessary CSS
- Mobile page usability

## 11.3 Audit reporting

Every finding should contain:

- URL
- Finding category
- Severity
- Evidence
- Detection method
- Explanation
- Recommended solution
- Whether AI analysis was used
- Whether code modification is possible

# 12. UI and Design Audit Engine

Use Playwright for browser-based auditing.

The system should:

1. Visit configured website pages.
2. Render pages at selected viewport sizes.
3. Capture screenshots.
4. Store screenshot references.
5. Compare against previous snapshots when available.
6. Detect responsive layout issues.
7. Detect missing assets and visible UI failures.
8. Send selected evidence to the UI Agent when AI interpretation is necessary.

Initial viewport presets:

- Desktop
- Tablet
- Mobile

AI should not be invoked for every page on every schedule.

The system can first perform basic browser checks and only submit unusual or selected screenshots to the model.

# 13. Google Integration Module

## 13.1 Google Search Console

Use OAuth-based authorization.

Initial metrics:

- Clicks
- Impressions
- CTR
- Average position
- Search queries
- Landing pages
- Country
- Device
- Date-based performance

Support:

- Search Analytics API
- URL Inspection API
- Property discovery and verification

The system should request only authorized data.

## 13.2 Google Analytics 4

Use the Google Analytics Data API.

Retrieve:

- Sessions
- Active users
- Views
- Engagement
- Landing pages
- Country
- Device category
- Traffic source

Store aggregated historical data locally.

## 13.3 Quota and caching

- Cache repeated queries.
- Avoid unnecessary full-range queries.
- Respect API quota errors.
- Retry only when appropriate.
- Track API usage per integration.
- Spread calls across scheduled intervals.

# 14. Product Research and Price Monitoring

This module will initially target product-library websites.

## 14.1 Product data structure

Every product should contain:

- Product name
- Manufacturer
- Model
- Variant
- RAM
- Storage
- Region
- Currency
- Current price
- Availability
- Product status
- Source URL
- Last verification date

## 14.2 Research workflow

1. Load the product list.
2. Identify products due for verification.
3. Retrieve official manufacturer sources.
4. Search authorized distributor sources when relevant.
5. Match exact model and variant.
6. Extract price and availability.
7. Compare with stored product data.
8. Save evidence.
9. Calculate source confidence.
10. Create a proposed update.

## 14.3 Source priority

Priority order:

1. Official manufacturer website.
2. Official country-specific product page.
3. Official distributor or authorized retailer.
4. Other reputable sources, marked as non-official.

Do not treat unofficial marketplace prices as manufacturer official prices.

If no reliable official evidence exists, flag the product for review.

## 14.4 Price update approval

The research engine must never publish a price based only on an unverified model response.

The evidence record should include:

- Product
- Exact variant
- Old price
- Proposed new price
- Currency
- Source URL
- Source type
- Retrieved date
- Evidence excerpt or extracted data
- Confidence
- Approval status

Updates must initially require human approval.

## 14.5 Website-specific content adapters

Product updates must use the appropriate website adapter.

Examples:

- Structured JSON data adapter
- CMS API adapter
- WordPress REST adapter
- Product database import adapter
- Custom website API adapter

Direct source-code modification should only be used when the website's content architecture actually requires it.

# 15. Change Approval and Deployment

No AI agent should upload changes directly to the production website.

## Deployment pipeline

1. Agent identifies a problem.
2. Create an isolated Git branch or worktree.
3. Apply changes in the local workspace.
4. Generate Git diff.
5. Run tests and validation.
6. Generate a preview or change report.
7. Request user approval.
8. Create a remote backup or deploy snapshot.
9. Upload approved files.
10. Validate the live website.
11. Record deployment result.
12. Roll back if required.

## Deployment policies

Initial policies:

- Report only
- Propose changes
- Require approval
- Auto-deploy only approved safe operation categories

Never allow an agent to bypass approval by changing its own permission policy.

The Deployment Manager must independently verify the approval record before making remote changes.

# 16. Dashboard and UI Structure

Main navigation:

1. Overview
2. Websites
3. Automations
4. Tasks
5. AI Agents
6. Research
7. SEO & Analytics
8. Approvals
9. Deployments
10. AI Usage
11. Integrations
12. Settings

## Overview Dashboard

Display:

- Total websites
- Connected websites
- Active tasks
- Failed tasks
- Pending approvals
- Upcoming schedules
- Recent audit findings
- AI usage
- Estimated cost

## Website Details

Every website should have separate tabs:

- Overview
- Source Code
- Synchronization
- SEO
- Analytics
- UI Audit
- Products
- Automations
- Tasks
- Agents
- Deployment
- Settings

## Automation Builder

Users must be able to create automation using:

- Website selector
- Task selector
- Schedule
- Timezone
- Agent selector
- Model selector
- Budget limit
- Execution policy
- Custom instructions

## Manual Task Interface

Provide:

- Website selector
- Natural-language task input
- Optional task type
- Model preference
- Run now button
- Execution history

# 17. API Architecture

The API must be versioned.

Initial API structure:

`/api/v1/auth`

`/api/v1/users`

`/api/v1/websites`

`/api/v1/websites/:id/connections`

`/api/v1/websites/:id/sync`

`/api/v1/websites/:id/workspace`

`/api/v1/websites/:id/analytics`

`/api/v1/websites/:id/seo`

`/api/v1/automations`

`/api/v1/tasks`

`/api/v1/tasks/:id/runs`

`/api/v1/agents`

`/api/v1/integrations/google`

`/api/v1/research`

`/api/v1/products`

`/api/v1/approvals`

`/api/v1/deployments`

`/api/v1/usage`

`/api/v1/audit-logs`

Support pagination, validation, permission checks, structured errors, and request tracing.

# 18. Security Architecture

Security is a core requirement, not a later enhancement.

## User and tenant security

- Password hashing
- Secure authentication sessions
- Role-based access
- Tenant-scoped authorization
- Website-level permission checks
- Audit history
- CSRF protection where applicable

## Agent isolation

- Separate workspace per website.
- Separate execution workspace per task.
- Explicit filesystem access rules.
- Restricted shell tools.
- Network access policies.
- No direct access to connection secrets.
- No unrestricted root or hosting-server access.

## Prompt injection protection

Remote websites, HTML pages, source code, and web research results must be treated as untrusted input.

Content discovered on the internet must never be allowed to modify system instructions or permission policies.

## Secret protection

- Encrypt credentials at rest.
- Keep secrets outside agent workspaces.
- Never insert secrets into prompts.
- Redact credentials from logs.
- Use least-privilege hosting accounts.
- Prefer SSH key authentication where supported.

## Network security

- Block unintended private-network access from browser workers.
- Protect against SSRF.
- Restrict outbound traffic where practical.
- Prevent agents from accessing unrelated local services.

## Backup security

- Database backup
- Git repository backup
- Workspace backup
- Configuration backup
- Secret encryption-key backup procedure

# 19. Testing Strategy

Every module must include tests.

## Unit Tests

- Schedule calculations
- Permission decisions
- Cost calculations
- Task-state transitions
- Source prioritization
- Sync conflict detection

## Integration Tests

- Database
- Redis
- SFTP
- OpenCode SDK
- Google APIs
- Website adapters
- Deployment pipeline

## End-to-End Tests

Example scenarios:

1. Create website.
2. Connect SFTP.
3. Import source code.
4. Create Git repository.
5. Configure scheduled SEO audit.
6. Trigger the scheduled task.
7. Execute the OpenCode agent.
8. Store findings.
9. Review findings.
10. Approve a proposed source-code change.
11. Deploy the change.
12. Verify the live website.
13. Perform rollback.

## Security Tests

- Cross-tenant access attempts
- Credential leakage
- Workspace traversal
- Malicious web content
- Unauthorized deployment
- Prompt injection
- Duplicate task execution

# 20. Implementation Phases

## Phase 0 — Technical Specification and Repository Foundation

Objectives:

- Finalize system boundaries.
- Define module ownership.
- Define database relationships.
- Define API conventions.
- Define execution states.
- Define task permissions.
- Establish repository conventions.
- Set up development and testing environments.

Deliverables:

- Architecture document
- Database ERD
- API specification
- Security design
- Repository structure
- Development conventions
- Initial CI checks

Completion criteria:

The project has a documented architecture, stable interfaces, and a working development environment.

## Phase 1 — Core Application

Build:

- Next.js frontend
- NestJS backend
- PostgreSQL connection
- Redis connection
- Authentication
- Tenant management
- Role management
- Admin dashboard
- User dashboard

Completion criteria:

Users can sign in, create and manage authorized resources, and communicate with the backend.

## Phase 2 — Website Management

Build:

- Website creation
- Website types
- Website settings
- Website permissions
- Website detail pages
- Workspace records

Completion criteria:

An authorized user can create multiple websites and manage each separately.

## Phase 3 — Remote Connection and Synchronization

Build:

- SFTP connector
- FTPS connector
- Connection testing
- File manifest
- Initial source-code import
- Incremental synchronization
- Git initialization
- Conflict detection
- Synchronization history

Completion criteria:

A connected website can be synchronized into an isolated local workspace without overwriting existing remote files.

## Phase 4 — Task and Automation Engine

Build:

- Task templates
- Manual task input
- Automation Builder
- Cron-based scheduling
- Timezone support
- BullMQ task queue
- Worker lifecycle
- Task history
- Retry logic
- Duplicate execution protection
- Task cancellation

Completion criteria:

Tasks can be scheduled, queued, executed, paused, cancelled, retried, and inspected independently from OpenCode.

## Phase 5 — OpenCode SDK Integration

Build:

- OpenCode Adapter
- Runtime initialization
- Session creation
- Prompt execution
- Event streaming
- Agent profile configuration
- Model profiles
- Workspace mapping
- Permission profiles
- Session cancellation
- Execution reporting

Completion criteria:

A scheduled or manually created task can execute using OpenCode inside an isolated workspace and return structured results.

## Phase 6 — Basic Website Audit Engine

Build:

- HTTP checks
- Sitemap checks
- Robots checks
- Metadata checks
- Canonical checks
- Broken-link checks
- Basic performance checks
- Finding storage
- SEO reporting
- Read-only SEO Agent

Completion criteria:

The system can detect common website issues without unnecessary AI calls and produce useful AI-assisted explanations.

## Phase 7 — Google Integrations

Build:

- Google OAuth
- Search Console integration
- Property mapping
- Analytics Data API integration
- Historical metric storage
- Quota tracking
- Cache management
- Analytics Dashboard

Completion criteria:

Authorized websites can retrieve and display Search Console and Analytics information.

## Phase 8 — UI and Design Audit

Build:

- Playwright integration
- Browser profiles
- Viewport configuration
- Screenshot capture
- Screenshot history
- Visual comparison
- UI Agent
- Audit reports

Completion criteria:

Users can configure UI audits and review screenshot-based findings.

## Phase 9 — Product Research and Price Monitoring

Build:

- Product data models
- Product management interface
- Web research tools
- Source verification
- Official-source priority
- Price extraction
- Variant matching
- Historical price records
- Price change proposals
- Manual approval workflow

Completion criteria:

The system can detect a product price difference and create an evidence-backed proposal without publishing unapproved updates.

## Phase 10 — Change Management and Deployment

Build:

- Git worktrees
- Code-editing agent
- Git diff viewer
- Automated tests
- Approval manager
- Backup creation
- Deployment manager
- Post-deployment health checks
- Rollback

Completion criteria:

An approved code change can be deployed safely and rolled back when necessary.

## Phase 11 — Cost Management and Production Hardening

Build:

- Token usage tracking
- Model cost calculation
- Per-website budgets
- Per-task budgets
- Conditional AI execution
- Usage dashboards
- Queue monitoring
- Worker recovery
- Backup restoration tests
- Security hardening
- Performance optimization

Completion criteria:

The system can run multiple websites and scheduled operations without losing task history, exceeding configured budgets silently, or allowing unauthorized website changes.

# 21. MVP Definition

The MVP should be completed before attempting full autonomous website management.

The MVP must contain:

1. User authentication
2. Website management
3. SFTP connection
4. Source-code synchronization
5. Local workspace
6. Git version control
7. Manual task creation
8. Database-backed scheduler
9. OpenCode SDK integration
10. Read-only SEO audit
11. Basic task reports
12. Execution history
13. Basic AI usage tracking

The MVP does not need automatic product price publishing or unrestricted code deployment.

Those should be added after the core execution and security architecture is proven.

# 22. Repository Structure

Suggested project structure:

```text
website-ai-manager/
|
├── apps/
│   ├── frontend/
│   ├── backend/
│   └── worker/
|
├── packages/
│   ├── shared/
│   ├── database/
│   ├── opencode-adapter/
│   ├── remote-connectors/
│   ├── website-adapters/
│   ├── agent-profiles/
│   ├── task-engine/
│   └── security/
|
├── infrastructure/
│   ├── docker/
│   ├── scripts/
│   └── backups/
|
├── docs/
│   ├── architecture/
│   ├── database/
│   ├── api/
│   ├── security/
│   ├── modules/
│   └── deployment/
|
├── tests/
│   ├── integration/
│   ├── e2e/
│   └── security/
|
├── docker-compose.yml
├── package.json
└── README.md
```

The exact structure may evolve, but module boundaries and ownership must remain clear.

# 23. Project Engineering Rules

The development process must follow strict engineering rules.

1. Do not build multiple unrelated modules in one large implementation step.
2. Every module must have documented interfaces.
3. Do not create duplicate implementations of shared features.
4. Do not access another module's internal database implementation directly.
5. Keep database migrations version-controlled.
6. All background tasks must have persistent execution records.
7. All asynchronous jobs must be retry-safe and idempotent where appropriate.
8. Every website operation must validate tenant and website authorization.
9. Every AI agent must have a declared permission profile.
10. Every code modification must have a Git diff.
11. Every deployment must have an approval or explicit policy authorization.
12. All secrets must remain outside model context and workspace files.
13. Every bug fix must include a regression test where applicable.
14. Do not silently change public APIs or module interfaces.
15. Maintain architecture and dependency documentation.
16. Use feature branches and focused pull requests.
17. Pin and test external runtime versions.
18. Never allow an agent to modify its own security policies.
19. Keep deterministic operations outside the LLM whenever practical.
20. Update project documentation when architecture changes.

# 24. Final Acceptance Criteria

The complete platform will be considered ready for its first stable release when:

- Multiple websites can be managed independently.
- Multiple users can access their authorized websites.
- Secure remote connections work.
- Remote source code can be synchronized safely.
- Git history is maintained.
- Schedules survive application restarts.
- Manual instructions create executable tasks.
- OpenCode can execute isolated tasks.
- Agent permissions are enforced.
- Google data can be retrieved.
- Website audits generate evidence-backed reports.
- UI audits can inspect desktop and mobile layouts.
- Product research identifies official-source evidence.
- AI budgets can be configured and enforced.
- Changes require approval according to policy.
- Approved changes can be deployed.
- Deployment failures can be rolled back.
- Cross-tenant access and secret leakage tests pass.
- All important operations are recorded in audit logs.

---

# Final Engineering Direction

Build the platform around three independent systems:

**1. Management Engine**

Owns websites, users, integrations, workspaces, synchronization, and deployment.

**2. Automation Engine**

Owns schedules, manual tasks, queues, execution policies, retries, and cost control.

**3. AI Execution Engine**

Uses OpenCode SDK to run specialized agents with constrained tools, prompts, models, and permissions.

The Management and Automation Engines must remain fully functional even if OpenCode is unavailable.

OpenCode should be replaceable through the Runtime Adapter without redesigning the entire application.

The initial priority is to build a secure, reliable, inexpensive-to-operate foundation before introducing unrestricted automation.
