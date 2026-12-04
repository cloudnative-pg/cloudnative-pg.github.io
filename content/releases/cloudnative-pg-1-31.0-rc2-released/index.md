---
title: "CloudNativePG 1.31.0 RC2 Released!"
date: 2026-12-04
draft: false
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
 - preview
 - cnpg
 - high-availability
 - failover
 - security
summary: "CloudNativePG 1.31.0 RC2 is out! This second release candidate switches the default certificates to ECDSA P-384, tightens failover and fixes several bugs. The final release is now planned for December 10."
---

We are happy to announce the second release candidate of CloudNativePG 1.31!
RC2 builds on [RC1](/releases/cloudnative-pg-1-31.0-rc1-released/) with a
number of fixes and refinements, mostly around failover and switchover, thanks
to the feedback we received from the community.

## Release Timeline

We are now planning to release CloudNativePG 1.31.0 on **December 10**.

We postponed the final release because of the Go security release announced on
the [golang-announce mailing list](https://groups.google.com/g/golang-announce/c/ax3cn9uKFxM),
so that the final 1.31.0 images and binaries are built with the patched Go
toolchain.

## What's new in RC2

- **Default certificates use ECDSA P-384**: new clusters get their
  certificates generated with ECDSA keys on the NIST P-384 curve, signed with
  SHA-384, instead of P-256. Existing clusters are not rotated.
- **The liveness probe has a 5 second termination grace period by default**,
  so a stuck instance manager can no longer keep running while a new primary
  is promoted. Clusters go through a one-time rolling update.
- **Safer failover quorum**: the failover quorum is now published only once
  enough synchronous standbys have flushed the current WAL position, and a new
  `NoPromotableInstance` condition reports when no primary can be elected.

For everything else, including the other fixes and enhancements, see the
[release notes for 1.31 RC2](https://cloudnative-pg.io/docs/1.31/release_notes/v1.31/)
and the
[installation and upgrade instructions](https://cloudnative-pg.io/docs/1.31/installation_upgrade/).
The features introduced by RC1 are covered in its
[announcement](/releases/cloudnative-pg-1-31.0-rc1-released/).

## Please help us test!

There is still time to try this release candidate with your own workloads, in a
non-production environment, before the final release:

- View the [open issues for the 1.31 release](https://github.com/cloudnative-pg/cloudnative-pg/issues?q=is%3Aissue+state%3Aopen+milestone%3A1.31.0).
- Report bugs directly on [GitHub](https://github.com/cloudnative-pg/cloudnative-pg/issues/new/choose).

## Join the Community

[Connect with our community on your preferred platform](https://github.com/cloudnative-pg#getting-in-touch)!

Thank you for your continued support of CloudNativePG. Your contributions help
us advance the Kubernetes-native PostgreSQL experience.
