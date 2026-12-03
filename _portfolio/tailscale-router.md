---
layout: post
title: Tailscale Subnet Router
feature-img: "/assets/tailscale-ping-test.png"
img: "/assets/tailscale-ping-test.png"
date: 2 December 2026
tags: [Tailscale, Networking, Homelab]
---

- Dedicated Raspberry Pi 4 (1GB RAM) as a Tailscale subnet router, pi-router at 192.168.20.100
- Advertises 192.168.10.0/24 and 192.168.20.0/24 to Tailscale, routes approved
- Phone and laptop open real LAN addresses directly, no SSH tunnel
- Replaced Tailscale on pi-server1, which only allowed SSH and SSH tunneling
- [Docs](https://github.com/sidhantkumar0/Sidhants-Homelab/tree/main/Tailscale)
- [Blog post](https://sidhantkumar0.github.io/2026-12-02/tailscale-pihole-homer)
