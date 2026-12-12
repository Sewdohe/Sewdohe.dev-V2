---
title: 'Self-Hosted Homelab & VPS Reverse Proxy'
description: 'Production Linux homelab running on a mini PC, securely exposed over a Contabo VPS tunnel with Pangolin and Newt.'
pubDate: 'Dec 12 2026'
slug: 'homelab-reverse-proxy'
tags: ['Linux', 'Networking', 'Pangolin', 'Reverse Proxy', 'Self-Hosting']
---

## Overview

Instead of paying monthly cloud bills for every staging app, analytics server, or internal tool, I run a dedicated Linux homelab on a local mini PC and expose selected services safely through a rented Contabo VPS.

## Architecture

- **Edge VPS (Contabo):** Runs **Pangolin** to handle public ingress, TLS termination, domain routing, and access control without ever exposing my home IP address.
- **Encrypted Tunnel (Newt):** Runs on the local mini PC to maintain an outbound encrypted tunnel to the VPS — zero inbound ports opened on the home router.
- **Zero-Overhead Staging & Demos:** Allows me to spin up live web previews, self-hosted analytics (`analytics.sewdohe.dev`), and client prototypes on hardware I own and control.

## Skills Demonstrated

- Linux server administration and service hardening
- DNS routing, TLS/SSL automation, and reverse-proxy configuration
- NAT-traversal tunneling without exposing residential networks
- Cost-effective infrastructure design for small teams and independent projects
