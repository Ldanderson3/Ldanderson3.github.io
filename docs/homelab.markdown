---
layout: page
title: Homelab
permalink: /homelab/
---

## My homelab

I plan to use this page to document my homelab setup and the experiments I run with it. The current blog posts do not yet describe specific hardware or services, so I will add those details as I write about them.

## Network

The homelab is also where the Inteliwatches database and web application could be isolated from public-facing services. Recent planning has focused on keeping the database behind the application, exposing only the required API, and choosing encrypted protocols for application and package traffic.

HTTPS is the preferred protocol for internet-facing downloads because it supports authentication, firewalls, secure transfer, checksums, and resumable downloads. SFTP remains useful for controlled scheduled transfers, while shared storage is appropriate only for trusted computers on a managed local network.

- [Choosing a Protocol](/networking/2026/11/25/Choosing-A-Protocol.html)
- [Database Update](/networking/2026/11/22/Database-Update.html)

## Hardware and Services

As I document the setup, this section can list the hardware, operating systems, and services running in the homelab.

## Security and Backups

This section can describe how I protect the network and services, manage access, and back up important data.

Planned security measures include least-privilege database accounts, encrypted connections, firewall rules, regular updates, input validation, and restricted access to credentials and production data. Database backups should be tested as recoverable copies rather than assumed to work from configuration alone.

## Experiments and Updates

I can use this section to record changes, tests, lessons learned, and future improvements to the homelab.
