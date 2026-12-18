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
- [Database Update](/networking/2026/11/22/Making-A-Databse.html)