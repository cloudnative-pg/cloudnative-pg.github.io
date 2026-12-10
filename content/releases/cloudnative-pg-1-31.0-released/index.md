---
title: "CloudNativePG 1.31.0 and 1.30.3 Released!"
date: 2026-12-10
draft: true
authors:
 - gbartolini
image:
    url: 58364dde1adc4a0a8.37186404-2048x1445.jpg
    attribution: from <a href="https://wordpress.org/photos/photo/58364dde1a/">Saurabh</a>
tags:
 - release
 - postgresql
 - postgres
 - kubernetes
 - k8s
 - cloudnativepg
 - cnpg
 - PostgreSQL19
 - high-availability
 - failover
 - OpenTelemetry
 - DatabaseRole
 - security
 - supplychain
summary: "CloudNativePG 1.31 brings safer failover and switchover, native OpenTelemetry log export, improved declarative management of databases and roles, in-place Pod resizing and PostgreSQL 19 support. The maintenance release 1.30.3 is also available."
---

The CloudNativePG Community announces the release of
**CloudNativePG 1.31.0** and the maintenance release **1.30.3**.

CloudNativePG 1.31.0 brings safer failover and switchover, native OpenTelemetry
log export, improved declarative management of databases and roles, in-place
resource resizing of instance Pods and support for PostgreSQL 19. It is the
first minor release since CloudNativePG
[became a CNCF Incubating project](https://www.cncf.io/blog/2026/11/10/cloudnativepg-becomes-a-cncf-incubating-project/).

<!-- REFRESH the contributor and commit numbers from the final v1.31.0 tag before publishing (counted on main at the release notes commit, v1.30.0..0301ec0b6, bots excluded from the contributors). -->
This is one of the biggest releases in the history of the project. Since
1.30.0, **50 contributors** have made **479 commits**: **8 new features**,
**8 enhancements**, **4 security and supply chain improvements**, **13 fixes**
and **10 important changes** to read before upgrading. The project keeps
growing, and each minor release makes the operator safer, easier to observe and
more declarative. Thank you to everyone who contributed, and to everyone who
tested the release candidates.

CloudNativePG 1.30.x is supported until March 10, 2027, and 1.31.x until about
June 2027.

---

## Highlights in 1.31.0

### Safer failover and switchover

1.31 builds on the primary `Lease` introduced in 1.30:

- **Faster failover when the primary is partitioned**: the replicas start
  timing the primary `Lease` (`leaseDurationSeconds`) when the failover starts,
  not after the election.
- **Predictable isolation timing**: the time an isolated primary takes to stop
  follows the
  [`.spec.primaryLease`](https://cloudnative-pg.io/docs/1.31/failover/#tuning-the-primary-lease)
  timings, like the time a replica waits before it promotes.
- **Switchover without data loss**: a switchover waits until the new primary
  has all the data that the previous primary published on the `Lease`.
  `kubectl cnpg promote` also detects a switchover in progress.
- **Diverged replicas**: a replica that diverged from the timeline of the
  primary, for example when the promoted replica was not the most advanced one,
  is excluded from the read services, the election and the failover quorum.
  It is reported in the `Cluster` status, in a `ReplicaDiverged` event and in
  the `cnpg_collector_replicas_diverged` metric.

The switchover check matters most with asynchronous replication, where a
replica can lag behind the primary. In 1.31 the promotion is held back until
the replica has all the data, so data consistency takes precedence. You then
have three options: wait, promote anyway by removing the `cnpg.io/position`
annotation from the `Lease` (the replica promotes without the data that only
the previous primary has), or cancel the switchover with
`kubectl cnpg promote --force`. Failovers are never held back.

This release also strengthens the failover quorum logic.

### Export logs via OpenTelemetry, without a DaemonSet

The operator, the instance manager and the PgBouncer instance manager can now
send their logs via OTLP (gRPC or HTTP, with TLS and headers) directly to an
OpenTelemetry collector, with no DaemonSet or sidecar required. It is enabled
with the standard `OTEL_*` environment variables, so each `Cluster` can even use
its own collector. PostgreSQL and PGAudit records are exported as structured
attributes, and the export never slows PostgreSQL down.

### Improved declarative database and role support

New declarative options for databases and roles:

- **Generated passwords**: a `DatabaseRole` can now include a `password` stanza,
  so the operator generates and rotates the password, stored in a
  `kubernetes.io/basic-auth` `Secret`.
- **Database privileges**: the new `.spec.permissions` stanza of the `Database`
  resource grants and revokes `CONNECT`, `CREATE` and `TEMPORARY` on a database,
  with no SQL scripts after creation.
- **Schema privileges**: schemas in the `Database` resource accept a
  `permissions` field to grant and revoke `USAGE` and `CREATE`.
- **Per-role certificate lifetime**: `duration` and `renewBefore` in the
  `clientCertificate` stanza of a `DatabaseRole`.

### In-place resource resizing of instance Pods

With the new `.spec.resourcesUpdateStrategy: inPlace`, when the only difference
in a running Pod is its container resources, the operator resizes the Pod
through the `pods/resize` subresource: nothing restarts and no switchover is
needed. The Pod is recreated when the change cannot be applied in place. The
default is `recreate`, and `inPlace` requires Kubernetes 1.33 or later.

### Failure domain-aware synchronous replication

The new `podFailureDomainKeys` and `nodeFailureDomainKeys` options in
`.spec.postgresql.synchronous` restrict the choice of synchronous standbys to
instances in a different failure domain (such as an availability zone) from the
primary. The outage of a single zone can then no longer stop the primary and
all its synchronous replicas at once.

### PostgreSQL 19

CloudNativePG 1.31 supports PostgreSQL 19. New clusters that don't specify an
image now default to `19.0-system-trixie`. Existing clusters keep their current
image.

---

## Security advisory

Both releases fix
[`GHSA-725c-v6f3-3fwv`](https://github.com/cloudnative-pg/cloudnative-pg/security/advisories/GHSA-725c-v6f3-3fwv).
A `bootstrap.initdb.import` of type `monolith` with a non-empty `roles` list
wrote the password verifiers (SCRAM-SHA-256 or md5) of all the user-created
roles of the source database to the logs of the import. The import no longer
logs them, and the suppression of PostgreSQL statement logging used for
statements that carry a password now also covers duration, sampled and parse
tree logging. It applies to managed roles, `DatabaseRole` resources and
passwords sourced from `Secret`s too.

If you ran such an import on an affected version and retained its logs, change
the passwords of all the source roles that have one and of the imported roles
on the destination, and purge the logs. See the advisory for details.

---

## Other notable enhancements

- **`pg_basebackup` bootstrap**: `additionalArgs` passes custom arguments to
  `pg_basebackup`, and `tablespaceMapping` clones a source whose tablespaces
  are not in the CloudNativePG location.
- **Webhook warning** when a cluster with more than one instance has no
  synchronous replication configured, which explains the durability trade-off
  of asynchronous replication.
- **Editor and viewer RBAC roles** for automation and read-only DBA personas.
- **Cosign signatures** for each architecture-specific image manifest, in
  addition to the multi-architecture index.
- **`Pooler` hardening**: stricter handling of newlines and `NUL` bytes in
  `authQuery`, `auth_user` and parameter names when `pgbouncer.ini` is built.

This release also adds support for Kubernetes 1.37.

---

## Before you upgrade

Upgrading to 1.31.0 triggers a one-time rolling update of every cluster. Some
defaults and behaviors also change, so read the "Upgrading to 1.31.0" section
of the
[installation and upgrade documentation](https://cloudnative-pg.io/docs/1.31/installation_upgrade/)
first. The main points:

- `CONNECT` is revoked from `PUBLIC` on the databases the operator creates.
  Existing databases are not changed. Other roles need to own the database or
  be granted `CONNECT`.
- `automountServiceAccountToken` is disabled on instance Pods. Review any
  sidecar that relied on the automatic mount.
- Instances are bootstrapped by an init container instead of a `Job`. Update
  any tooling that watches the bootstrap `Job`s.
- Online volume snapshot backups no longer include the dedicated WAL volume, so
  restoring them needs a working WAL archive.
- The default `smartShutdownTimeout` is 0 seconds for new clusters.
- The legacy synchronous replication configuration (`minSyncReplicas`,
  `maxSyncReplicas` and `syncReplicaElectionConstraint`) is deprecated and will
  be removed in 1.33.0. Migrate to `.spec.postgresql.synchronous`.
- The `observed` value of the `cnpg_collector_sync_replicas` metric now counts
  all standbys attached as synchronous. Alerts must use `observed < expected`,
  not `!=`.
- New clusters generate their certificates with ECDSA P-384 keys, not P-256.
  Existing clusters keep P-256 and need no action. Moving one to P-384 replaces
  its CA, so plan for the impact on clients first. See the upgrade
  documentation for the steps.

> **Looking ahead:** CloudNativePG 1.31 is the last minor release that ships
> with native Barman Cloud support, which is removed starting from 1.32.0.
> Releases up to and including 1.31, and their patch releases, keep it for as
> long as they are supported. Migrate to the
> [Barman Cloud Plugin](https://cloudnative-pg.io/plugin-barman-cloud/docs/migration/)
> before upgrading to 1.32 or later.

The full list of changes is in the
[release notes for CloudNativePG 1.31](https://cloudnative-pg.io/docs/1.31/release_notes/v1.31/).

---

## Maintenance release: 1.30.3

**CloudNativePG 1.30.3** is released together with 1.31.0. It backports
PostgreSQL 19 support, the Cosign signing of each architecture-specific image
manifest, the `Pooler` hardening, `kubectl cnpg promote` and `status`
improvements, the fix for `GHSA-725c-v6f3-3fwv` and 14 other fixes. See the
[release notes for 1.30](https://cloudnative-pg.io/docs/1.30/release_notes/v1.30/#version-1303).

We recommend that all users upgrade. Follow the
[upgrade instructions](https://cloudnative-pg.io/docs/1.31/installation_upgrade/#upgrades).

---

## Get involved with the community

CloudNativePG is a **CNCF Incubating project**. Read the
[CNCF announcement](https://www.cncf.io/blog/2026/11/10/cloudnativepg-becomes-a-cncf-incubating-project/)
for details, and
[join the community](https://github.com/cloudnative-pg/cloudnative-pg?tab=readme-ov-file#communications).

If you're using CloudNativePG in production, consider
[adding your organization as an adopter](https://github.com/cloudnative-pg/cloudnative-pg/blob/main/ADOPTERS.md)
to support the project.

Thank you to everyone who contributed a pull request to this release, in
particular [@GellertBabel](https://github.com/GellertBabel),
[@BRGOVIND](https://github.com/BRGOVIND),
[@Vince-Chenal](https://github.com/Vince-Chenal),
[@ManasBhole](https://github.com/ManasBhole),
[@mbiagetti](https://github.com/mbiagetti),
[@jmealo](https://github.com/jmealo) and
[@Utkarsh-sharma47](https://github.com/Utkarsh-sharma47).

<!-- uncomment this section for postgresql.org announcement.
## About CloudNativePG

[CloudNativePG](https://cloudnative-pg.io) is an open-source Kubernetes
Operator specifically designed for PostgreSQL workloads. It manages the entire
lifecycle of a PostgreSQL cluster, including bootstrapping, configuration, high
availability, connection routing, and comprehensive backup and disaster
recovery mechanisms. By leveraging PostgreSQL's native streaming replication,
CloudNativePG efficiently distributes data across pods, nodes, and zones using
standard Kubernetes patterns, enabling seamless scaling of replicas in a
Kubernetes-native manner. Originally developed and supported by
[EDB](https://www.enterprisedb.com/), CloudNativePG is a CNCF Incubating
project.
-->
