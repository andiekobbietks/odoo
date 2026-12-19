# Windows Community Installer, Environment Promotion and Offline Operations

**Repository:** `andiekobbietks/odoo`  
**Target branch:** `20.0`  
**Status:** Architecture and operational guidance; not an implementation claim.

## 1. Executive summary

The official Odoo Community Windows installer installs a real Odoo server environment. It is not a mock ERP or a desktop-only simulation. It can be used to create databases, install Community modules and custom addons, configure companies and users, and exercise genuine Odoo business workflows.

Odoo nevertheless discourages Windows for production deployment. The official Windows installation documentation describes the packaged installer as convenient for testing or single-user local instances and explains that production deployment is discouraged because of platform limitations and risks. In particular, Windows does not provide Odoo's preferred production multiprocessing deployment model. This is a deployment recommendation, not a statement that the application is artificially restricted or incapable of serving real records.

**Recommended use in this project:** retain the Windows installation as a local development / demonstration / integration-test environment. Deploy production on a supported Linux environment with an explicitly managed PostgreSQL database, reverse proxy/TLS, backups, monitoring, access controls and release process.

## 2. What the Windows installer is — and is not

### It is

- A packaged way to install and run a real Odoo server on Windows.
- A local environment backed by PostgreSQL (installed/configured as part of the setup flow, depending on installer options).
- A way to create real Odoo databases and configure companies, users, groups, access rights, products, partners, accounting settings, warehouses and workflows.
- A useful environment for installing and testing custom addons against the Odoo 20 source/API.
- Capable of being configured as a persistent Windows service and accessed locally or, with deliberate network/security configuration, by other devices on a trusted network.

### It is not

- A native offline desktop client that stores a complete independent copy of Odoo business logic on each workstation.
- A guarantee of production-grade high availability, horizontal scaling or resilience.
- A general-purpose offline mode for all Odoo applications and workflows.
- A substitute for source-controlled addon development, database migration discipline or production operations.

A browser opening `http://localhost:8069` is still using a client/server web application. The fact that the server runs on the same Windows machine does not turn the Odoo web client into a native desktop application.

## 3. Why Odoo discourages Windows production

Odoo's Windows installation documentation says Windows packaging is offered for testing or single-user local instances and discourages production deployment because of limitations and risks. The Windows server path uses a different serving model from the preferred production multiprocessing deployment. The Python Global Interpreter Lock and Windows server constraints make this a poor default for a growing, concurrent production ERP.

This is not equivalent to saying production on Windows is technically impossible. A hardened Windows deployment can be engineered, but it carries operational and scalability trade-offs and is not the recommended target for this project. Do not treat a successful local installation as evidence of production readiness.

Official references:
- [Odoo 20 installation documentation](https://www.odoo.com/documentation/20.0/administration/on_premise/source.html)
- [Odoo Windows packaged installer documentation](https://www.odoo.com/documentation/19.0/administration/on_premise/windows.html) (versioned documentation; verify the corresponding Odoo 20 page when finalising deployment)
- [Odoo deployment documentation](https://www.odoo.com/documentation/20.0/administration/on_premise/deploy.html)
- [Odoo nightly builds](https://nightly.odoo.com/20.0/nightly/exe/)

## 4. Recommended environment topology

Use three distinct environments, with source code and database state treated separately:

| Environment | Runtime | Purpose | Data policy |
|---|---|---|---|
| Local development | Windows Community installer or source-based local Odoo 20 | Explore standard Odoo, develop/test addons, seed disposable demo data, test API clients | Synthetic or explicitly sanitised data |
| Staging | Linux, production-like Odoo 20 deployment | Validate releases, migrations, access rules, integrations, performance and operational workflows | Sanitised production copy or representative synthetic data |
| Production | Linux Odoo 20 deployment | Authoritative live ERP | Real business records; controlled backups and access |

Keep the Odoo major version, addon revisions, Python dependencies and database schema/migration expectations aligned across environments. Staging should be as close to production as practical.

## 5. What can be promoted from local to production?

Do not assume that copying the Windows installation directory promotes a working production system. Promote each category using the correct mechanism.

| Asset | Promotion mechanism | Important caveat |
|---|---|---|
| Custom addons and Python code | Git release/tag and deployment pipeline | Pin exact commit/release and dependencies |
| Module manifests and XML data | Shipped with the addon and installed/upgraded in target DB | Review whether data records are updateable or user-owned |
| Roles, groups, access rules and record rules | Prefer source-controlled module definitions | Avoid relying on undocumented manual edits |
| Company and accounting configuration | Configuration-as-code where practical, otherwise documented migration/import | Validate company-specific fiscal settings and journals |
| Products, partners and opening balances | Controlled import/migration | Map external IDs, relationships and company ownership |
| User accounts | Provision in target environment or migrate deliberately | Revalidate credentials, MFA, groups and access; never copy live secrets casually |
| Historical transactions | Formal database migration or supported import | Preserve audit trail, sequence, reconciliation and accounting integrity |
| Attachments and documents | Database plus matching filestore migration/restore | Database and filestore must correspond |
| Entire database | Supported Odoo backup/restore, including filestore | Restore into a compatible Odoo version and test before cutover |

### Database/filestore promotion

A database backup can be used to seed staging or migrate a system, but it is not a safe substitute for a release pipeline. A database restore can overwrite target data. Never restore a development database over a live production database.

For Odoo-managed database backups, preserve the database and its matching filestore. Test restore procedures regularly. For staging copies of production, sanitise personal/business-sensitive information and disable outbound email, payment capture, carrier dispatch, WhatsApp and other live side effects before allowing testers to operate.

## 6. Odoo's built-in browser offline mode

Odoo's browser offline capability is limited. It should not be described as a complete offline ERP or as a guarantee that every workflow can be completed without a server connection.

The documented model is based on previously available/cached records and a queue of supported changes that can be synchronised after connectivity returns. The documented operation set includes constrained record viewing and record-level changes, subject to prior access/cache conditions. Attachments are more restricted: viewing cached attachments is different from uploading or deleting them offline.

Do not infer that a particular business action is supported merely because its form can be opened offline. In particular, operations that require authoritative server-side business logic, stock reservation, accounting posting, payment processing, external integrations, computed values or cross-record validation must be tested individually. The standard offline documentation does not promise complete execution of every business process.

Official reference:
- [Odoo 20 documentation — Offline mode](https://www.odoo.com/documentation/20.0/applications/general/mobile.html) (confirm exact section and release applicability before relying on it as a specification).

**Project rule:** treat standard Odoo offline mode as a limited convenience feature. Do not make it the core offline guarantee for warehouse, rider or accounting operations.

## 7. Native Android offline architecture in the companion specifications

The accompanying Odoo Books specifications describe a separate native Android application architecture. These are design requirements, not evidence that every capability is already implemented in this Odoo server repository.

### UI and local persistence

- Kotlin and Jetpack Compose; no WebView-based end-user UI.
- Room / SQLite as the local persistence layer.
- Local company-scoped records and cached Odoo identifiers.
- Per-record sync state such as `local_only`, `synced`, `pending_push` and `error`.
- A durable `SyncOutboxEntity` for queued operations, retry/error tracking and remote record mapping.
- Cached `fields_get()` metadata for Odoo Studio `x_*` fields.

### Server integration

- Odoo JSON-2 as the primary API for supported versions, with JSON-RPC compatibility only where required by the target Odoo version.
- Pull/push synchronisation for explicitly supported models and actions.
- HTTPS for remote endpoints; API keys encrypted at rest using Android Keystore.
- Server-side validation remains authoritative when queued operations are submitted.

### Offline guarantees must be explicit

Define an operation matrix for each native application. For every operation, specify:

1. Required records and reference data that must be cached before going offline.
2. What the user can view/create/edit while offline.
3. What local validation can safely run.
4. Whether the action is merely a local draft or a committed business event.
5. The idempotency key and retry behaviour.
6. How concurrent edits and server-side rejection are resolved.
7. What the user sees when synchronisation fails.
8. Whether the operation has external side effects (payments, dispatch, messages, emails).

Never claim that an invoice is posted, a stock transfer is validated or a payment is registered merely because the device queued an action. Until the server accepts it, show it as pending.

## 8. Required offline operation design for Warehouse and Rider

For the Forwarder workflows, a future native app can support selected operations offline, but this must be implemented and tested rather than assumed from Odoo's standard browser mode.

Potential offline-capable actions, subject to product requirements and server validation:

- View preloaded assigned deliveries, pickings, products, addresses and route instructions.
- Record a local pick/scan observation against a cached picking.
- Capture delivery attempt details, timestamps and proof-of-delivery evidence locally.
- Record recipient outcome and exception reason.
- Queue a delivery event for later submission.
- Display pending, synchronised, rejected and conflict states.

Actions requiring particular care:

- Stock reservation and final validation.
- Confirming inventory quantities when multiple devices can act on the same stock.
- Payment capture or accounting posting.
- Carrier booking/label generation.
- WhatsApp or SMS delivery.
- Address/risk decisions that depend on fresh external data.

Use server-authoritative validation and explicit conflict handling for these actions. Define whether offline evidence is provisional until accepted by Odoo.

## 9. Release and promotion workflow

1. Develop custom addons against the Odoo 20 fork and keep all changes in Git.
2. Use the Windows instance for rapid local exploration and integration tests; use disposable databases for experiments.
3. Run automated tests and static checks against the exact target Odoo revision.
4. Deploy the same addon release to Linux staging.
5. Restore a sanitised, compatible production database copy when migration testing is needed.
6. Test migrations, permissions, company boundaries, accounting invariants, inventory invariants, offline sync and external integrations.
7. Back up production database and filestore before release.
8. Deploy the tagged addon release and run controlled module upgrades/migrations.
9. Verify health checks, logs, scheduled jobs, integrations and business-critical workflows.
10. Keep rollback and restore procedures documented and rehearsed.

## 10. Acceptance criteria before calling this production-ready

- [ ] Production runs on a supported Linux deployment topology.
- [ ] Exact Odoo 20 revision and addon commits are pinned.
- [ ] PostgreSQL backup and restore, including filestore, are tested.
- [ ] HTTPS, proxy headers, secrets, database access and admin access are hardened.
- [ ] Monitoring, log retention, alerting and resource limits are defined.
- [ ] Staging has no unintended live external side effects.
- [ ] Database migrations are repeatable and tested on a copy.
- [ ] User/group/record-rule tests cover company isolation.
- [ ] Native Android offline operation matrix is implemented and tested.
- [ ] Sync is idempotent, retryable, observable and conflict-aware.
- [ ] No queued operation is represented as server-committed before acknowledgement.

## 11. Scope and evidence boundary

This document records architectural findings and recommendations from the Windows installer / staging / production / offline-mode discussion and the two supplied Odoo Books specifications.

It does **not** assert that:
- The Windows installer has been inspected at binary/file-manifest level.
- Every listed bundled component is present in every installer build.
- The Android companion app is implemented in this Odoo repository.
- Odoo's browser offline mode supports every listed business workflow.
- The Forwarder native Warehouse/Rider applications or their sync engine already exist.
- A production deployment has been configured or tested.

Verify release-specific details against the exact Odoo 20 documentation, source revision, installer build and target deployment before treating them as implementation facts.
