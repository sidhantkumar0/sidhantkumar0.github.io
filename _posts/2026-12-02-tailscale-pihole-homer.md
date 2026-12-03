---
layout: post
title: "Tailscale, Pi-hole, and Homer: Making My Homelab Reachable"
date: 2026-12-02
tags: [Tailscale, Pi-hole, Homelab]
feature-img: "/assets/homer-dashboard.png"
---

<img src="/assets/homer-dashboard.png" alt="Homer dashboard with Kubernetes, Services, and Servers sections" class="post-img-natural">

For a while, the only way into my homelab from outside the house was Tailscale on pi-server1. It worked, but it was annoying. I could SSH to pi-server1, and then I had to set up an SSH tunnel every time I wanted to open Headlamp or Grafana. It only worked from my laptop, and it was one more thing to set up before I could actually use the lab.

So I built a dedicated Tailscale subnet router on a spare Pi 4 with 1GB of RAM. It sits on the homelab network as pi-router at 192.168.20.100, and it advertises my two subnets to Tailscale, 192.168.10.0/24 and 192.168.20.0/24. Once the routes were approved, my phone and laptop just open the real LAN addresses and they load. No tunnel, no extra steps.

<img src="/assets/tailscale-subnets.png" alt="Tailscale subnets approved for pi-router" class="post-img-natural">

The ping test proves it. My laptop reaches pi-server1 and pi-server3 with no loss, straight through Tailscale.

<img src="/assets/tailscale-ping-test.png" alt="Ping test to pi-server1 and pi-server3 over Tailscale" class="post-img-natural">

That same Pi also runs Pi-hole. It does DNS for the house now, blocks ads and trackers, and gives every service a real name. Grafana is just grafana, Headlamp is just headlamp, Homer is just homer. No numbers to remember. I set it so my phone can query it over Tailscale too, so the names work when I am away from home as well.

<img src="/assets/pihole-local-dns.png" alt="Pi-hole Local DNS records" class="post-img-natural" style="max-width: 560px; margin-left: auto; margin-right: auto;">

Then there is Homer. It is one page with links to everything, Headlamp, Grafana, Trilium, Pi-hole, Immich, AI Chat, Proxmox, TrueNAS, and the Homelab-Controller. I open one address and I am where I need to be. It is quick and easy, and it uses almost nothing, so it costs the cluster nothing to run. That matters on four Raspberry Pis.

Small changes, but they change how the lab feels. Before, every service was a tunnel or an IP I had to remember. Now it is a page I open every day, from my phone or my laptop, anywhere.
