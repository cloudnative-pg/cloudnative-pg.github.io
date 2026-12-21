---
title: "CNPG Headlamp Plugin 1.0.0 Released!"
date: 2026-12-21
authors:
 - tnocentini
 - leonardoce
image:
    url: elephant-family-headlamp.png
tags:
 - release
 - headlamp
 - plugin
 - kubernetes
 - cloudnativepg
 - cnpg
 - postgresql
summary: "The first generally available release of the CNPG plugin for Headlamp lets you see and operate your PostgreSQL clusters from a Kubernetes UI."
---

The CloudNativePG Community announces **version 1.0.0** of the
[CNPG plugin for Headlamp](https://github.com/cloudnative-pg/cnpg-headlamp-plugin),
its first generally available release.

[Headlamp](https://headlamp.dev/) is an open source Kubernetes UI, developed
under Kubernetes SIG UI. The plugin adds CloudNativePG to it, so you can see
what your PostgreSQL clusters are doing and act on them from the same place
where you look at the rest of your Kubernetes resources. It works next to
`kubectl` and the [`cnpg` plugin](https://cloudnative-pg.io/docs/devel/kubectl-plugin),
and does not replace them.

## What you can do with it

- **Set up your environment**: install CloudNativePG, cert-manager, the backup
  plugins and the official PostgreSQL image catalogs, following the guide on the
  operator status page.
- **Operate clusters**: create them with a guided form, scale them, switch over
  the primary, fence instances, hibernate and resume them, edit the PostgreSQL
  configuration, and fork a running cluster into a new one.
- **Understand what is happening**: check live metrics, search the logs of all
  instances in one view, open a `psql` terminal or forward a port, follow the
  primary's heartbeat and the failover quorum state, and see your clusters on
  the Headlamp map.
- **Protect your data**: take on-demand and scheduled backups through the
  Barman Cloud plugin, Klio or volume snapshots, and recover into a new
  cluster from a Barman Cloud object store.
- **Manage related resources**: poolers, databases, roles, publications,
  subscriptions and image catalogs.

Actions follow your Kubernetes permissions: what you can do in the plugin is
what your role allows.

![The Logs tab of a cluster, with insight tiles, activity by instance and the log stream](cluster-logs.png)

## How we got here

The plugin started as a spare-time experiment by Tamara Nocentini and was
donated to the CloudNativePG community, as told in
[From a conversation to the CNPG Headlamp Plugin](/blog/headlamp-plugin/).
Since that article, the releases leading to 1.0.0 added hibernation and fencing,
scaling, a PostgreSQL configuration editor, a unified log view, port
forwarding, cluster forking, the map integration and
[Klio](https://klio.cloudnative-pg.io/) support, including retention based on a
recovery window.

![Two clusters on the Headlamp map, connected to their Pods and volumes](cluster-map.png)

## Get it

<!-- TODO: confirm the minimum Headlamp version, and add any other commitment
     the component owners agree comes with general availability. -->

You need Headlamp 0.42 or later, and CloudNativePG 1.30 or 1.31. The plugin
supports the CloudNativePG minor releases it has been tested with, for as long
as CloudNativePG
[supports them](https://cloudnative-pg.io/docs/devel/supported_releases/).

In Headlamp Desktop, open the Plugin Catalog, search for `cnpg` and click
**Install**. To run Headlamp inside your cluster, or to install the plugin by
hand, follow the
[installation instructions](https://github.com/cloudnative-pg/cnpg-headlamp-plugin#installation).

The latest release of the plugin receives security fixes. To report a
vulnerability, see the
[security policy](https://github.com/cloudnative-pg/cnpg-headlamp-plugin/blob/main/SECURITY.md).

## Thank you

Thank you to everyone who contributed code, ideas and feedback. If something
does not work as you expect, or you miss a feature, please
[open an issue](https://github.com/cloudnative-pg/cnpg-headlamp-plugin/issues),
or join us on the `#cloudnativepg-users` channel of the
[CNCF Slack](https://slack.cncf.io/).
