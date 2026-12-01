# Agent instructions for NetApp Console local deployment documentation

## Repository overview

Product: NetApp Console local deployment

NetApp Console local deployment is the self-hosted option of NetApp Console, a platform that unifies storage management and protection across on-premises and cloud environments with integrated data services. It is the self-hosted deployment model of the NetApp Console control plane. This documentation covers how to deploy, configure, administer, and troubleshoot the version that you install in your own infrastructure, including IAM, storage management, monitoring, alerts, and related data services, using a web-based UI and APIs.

## Repository structure

- `_include/` - Shared content included in multiple topics
- `_whatsnew/` - Includes files containing dated release-note entries
- `media/` - Images used by topics
- `store-redirects/` - Redirect stubs that send legacy page URLs to other NetApp documentation sets, such as the NetApp Console documentation. They are not topic content.

## Product-specific context

- **Product variants:** "NetApp Console" is the SaaS product. "NetApp Console local deployment" is the self-hosted option. Do not use these names interchangeably.
- **Product name in headings:** Use "NetApp Console" without the article "the".
  - ✅ `= Learn about NetApp Console local deployment identity and access management`
  - ❌ `= Learn about the NetApp Console local deployment identity and access management`
- **Product name in body text:** On first reference in a file, use "NetApp Console local deployment". On every later reference in the same file, use "Console local deployment". Do not shorten it to "Console" by itself.
  - ✅ "NetApp Console local deployment provides a web-based console and APIs for managing your storage resources. Console local deployment provides access roles."
  - Exceptions: UI labels, role names (for example, Console operations admin), file names, and anchors.

## Repository-specific concepts

- **Self-hosted control plane and data boundaries:** Console local deployment runs in customer-managed infrastructure, giving administrators control over deployment, connectivity, operational boundaries, and management traffic.
- **Hierarchy and delegated administration:** Organizations, folders, fleets, and associated resources define how access, ownership, and governance are scoped across the environment.
- **Identity and access management (IAM):** Administrators manage users, roles, permissions, Active Directory integration, service accounts, MFA, and assignment to folders or fleets.
- **Storage classes and drift:** Storage classes define approved storage standards, and drift refers to workloads that no longer match the class because configuration or performance has changed. Console local deployment monitors and helps remediate drift.
- **Audit and compliance:** Administrative actions generate audit records that can be reviewed and exported for governance, investigation, and compliance reporting.
- **Workload and storage monitoring:** Dashboards, alerts, performance analysis, and compliance categories help administrators assess health, risk, and capacity across managed resources.
- **API automation and service accounts:** Console local deployment supports repeatable automation through scoped service accounts and role-based API access.
- **AI assistant guardrails:** LLM-assisted operations are limited by RBAC, storage policies, user scope, and confirmation requirements before sensitive actions are executed.

## Typical user workflows

- **Deployment:** Plan the local deployment -> install and configure the environment -> add systems -> configure users, roles, and access -> validate connectivity and monitoring.
- **Console administration:** Manage organizations, folders, and fleets -> assign users and permissions.
- **Storage administration:** Define and manage storage classes -> monitor storage usage and performance -> remediate drift or misconfigurations -> optimize storage resources.
- **Operations:** Monitor health and compliance -> review alerts and metrics -> remediate drift or performance issues -> verify system status.
