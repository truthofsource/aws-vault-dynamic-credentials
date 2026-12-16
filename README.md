# Dynamic Database Credentials and Lease Revocation with HashiCorp Vault

[![Dynamic Database Credentials and Lease Revocation with HashiCorp Vault](docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

[View SVG](docs/diagrams/architecture.svg) · [Download PNG](docs/diagrams/architecture.png) · [Edit in draw.io](docs/diagrams/architecture.drawio)

## The Business Problem

An operator needs to withdraw a workload's database access and understand what happens to existing sessions.

## What Was Built

EC2 instance identity → HashiCorp Vault → PostgreSQL → Vault audit device. The diagram follows the implementation and verification sequence.

## Tools Used and What They Do

| Component | Responsibility |
| --- | --- |
| EC2 instance identity | Authenticate the application. |
| HashiCorp Vault | Issue a scoped database lease. |
| PostgreSQL | Test real database connections. |
| Vault audit device | Correlate issue and revoke actions. |

## Step by Step

### Step 1 — Prepare the test

Configure Vault AWS authentication for a dedicated workload identity. Test the allowed identity and a separate untrusted principal.

### Step 2 — Implement the control

Configure the database role and request a short-lived lease using fictional records. Keep credentials in memory and use verified TLS for the test connection.

### Step 3 — Verify the outcome

Revoke the lease and test a fresh login separately from an existing connection. Correlate both observations with the audit events.

## Verification Command

Target your own Vault endpoint. This checks initialization and seal status; the PostgreSQL session and fresh-login tests establish the effect of revocation.

```bash
vault status
```

## Proof It Works

The workload obtained a 600-second database lease and the operator revoked it during the test. A separate principal failed the Vault login check.

After revocation, the already-open PostgreSQL connection lost permission to run the protected query (SQLSTATE 42501). A new connection with the old credentials was rejected. A replacement lease restored the protected read, and its subsequent revocation also blocked fresh authentication.

## Troubleshooting Lessons

An expired lease is different from a terminated database session. Record both observations before declaring the access withdrawn.

## Scope and Closeout

The dedicated stacks were deleted. An EC2 readback of the shared API instance established its power state only.

## Scaling and Tradeoffs

Short leases limit reuse of old credentials but increase dependence on the credential broker and database during renewal. Choose lease duration with the application's connection-pool behavior in mind.

Measure issuance, renewal and revocation under concurrent clients. Stagger refreshes and verify recovery when multiple pools need replacement credentials at once.

## Before Production

Rehearse broker unavailability and database failover. Verify existing connections, fresh logins, replacement credentials and audit records separately before setting a recovery target.

## Cost and Cleanup

Revoke test leases before removing database and broker resources. The recorded cleanup removed three dedicated stacks.
