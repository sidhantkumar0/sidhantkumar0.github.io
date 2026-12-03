---
layout: post
title: "My Photos Live at Home Now: TrueNAS and Immich"
date: 2026-12-03
tags: [TrueNAS, Immich, NAS, Homelab, Proxmox]
feature-img: "/assets/immich-timeline.png"
---

I kept my photos in Google Photos for years. It worked, but I wanted them at home, on my own hardware, where I control the copies. So I built a NAS on my Proxmox server with TrueNAS and Immich.

<img src="/assets/immich-timeline.png" alt="Immich photo timeline with blurred photos" class="post-img-natural">

## The hardware

My Proxmox host is a repurposed desktop PC. It has an i9-9900K, 31 GB of RAM, a 500 GB NVMe drive for the VMs, and a 2 TB WD Red hard drive. That 2 TB drive is the NAS.

I passed the whole WD Red drive through to a TrueNAS VM, so TrueNAS sees the real disk, not a virtual one.

## TrueNAS

TrueNAS runs as VM 107 on Proxmox. It has 2 cores, 8 GB of RAM, and a 32 GB boot disk. The 2 TB drive is passed through as a second disk.

The storage pool is called photos. It is 1.82 TiB, with 1.76 TiB usable. It is a single disk stripe, which means no redundancy. If that drive dies, the pool dies with it. I am fine with that, because the photos live in three places, and the backup is a plain copy I can read anywhere.

Inside the pool there is one dataset, photos/immich, at /mnt/photos/immich. That is where Immich stores everything.

<img src="/assets/truenas-storage.png" alt="TrueNAS Storage Dashboard showing the photos pool at 1.82 TiB" class="post-img-natural">

## Immich

Immich runs as an app inside TrueNAS. It is version 3.4.2, on port 30041, at http://192.168.20.108:30041. It uses Postgres for the database and machine learning for face and object recognition.

I am the only account for now, admin. Two family members will get their own accounts later, each with a separate library. No merging. Shared albums only when I choose to share one.

<img src="/assets/truenas-immich-app.png" alt="TrueNAS Apps showing Immich running version 3.4.2" class="post-img-natural">

## Moving the photos in

I only wanted the photos I picked, not everything Google ever backed up. I used Google Takeout to download the ones I wanted, about 105 GB, then uploaded them to Immich by hand.

Web upload does not bring the Google Photos albums with it. The albums do not transfer. So I rebuilt them by hand in Immich, photo by photo.

Family Photos, 517 photos. India Bhakti Trip from February 2025, 177 photos. USA Trip from December, Los Angeles and San Francisco, 263 photos. New York 2025, 250 photos, untouched.

That was the slow part. It took an evening of clicking. But now the albums are mine, in my own system, and they are exactly the ones I wanted.

<img src="/assets/immich-albums.png" alt="Immich Albums page grouped by year" class="post-img-natural">

## The backup, and why it is plain files

A NAS with one disk is not a backup. So the photos also live on a Seagate 1.8 TB USB drive, plugged into the TrueNAS VM.

The backup is a plain rsync copy, run by a script every night at midnight. It copies the photo files as they are, JPG and MP4, into the same folder layout. No proprietary format, no ZFS replication, no RAID. If the WD Red dies, I can plug the Seagate into any laptop and open the photos directly.

The first run copied 108 GB. The Seagate shows 113 GB, a little larger, probably from how the exFAT drive counts space. The script has no delete flag, so nothing is ever removed from the backup by accident.

The backup log is empty on a good run. That is not a failure. Rsync is quiet when everything copies fine.

<img src="/assets/truenas-backup-cron.png" alt="TrueNAS Cron Jobs showing the Immich photos backup to Seagate at midnight" class="post-img-natural">

## Three copies

Right now the photos live in three places. The Takeout zips on an SSD. The live copy on TrueNAS. And the Seagate backup, updated every night.

That is the point where I can delete them from Google Photos. I have not done it yet, but that is the plan. Three copies, all mine, none in the cloud.

## The phone

Immich has a mobile app. It is logged in, and it backs up new photos automatically, but only on WiFi. It needs Tailscale to reach the server, because Immich only lives on my home network.

<img src="/assets/immich-phone.png" alt="Immich app on phone showing the photo timeline with blurred photos" class="post-img-natural" style="max-width: 560px; margin-left: auto; margin-right: auto;">

## What did not work

I tried turning an old Acer tablet into a photo frame with Immich Kiosk. The tablet is an Iconia One 10 on Android 7, and it runs an old sideloaded Tailscale that I cannot update. Immich loads, but the old Chrome on the tablet throws a red error. It was not worth fighting. The tablet is going to be a Home Assistant dashboard instead, and the photo frame idea is parked.

## What I banked from this

A single disk NAS is fine when the backup is a plain copy you can read anywhere. Rebuilding albums by hand is slow, but it means you only keep what you actually want. And three copies, in three places, is what lets you walk away from the cloud.


## Links

- Project: [TrueNAS and Immich](https://sidhantkumar0.github.io/portfolio/truenas)
- GitHub: [TrueNAS docs](https://github.com/sidhantkumar0/Sidhants-Homelab/tree/main/TrueNAS)

<div class="lightbox-overlay" id="lightbox"><img id="lightbox-img" src="" alt=""></div>

<script>
(function() {
  var overlay = document.getElementById('lightbox');
  var overlayImg = document.getElementById('lightbox-img');
  function openLightbox(src, alt) {
    overlayImg.src = src;
    overlayImg.alt = alt || '';
    overlay.classList.add('open');
    document.body.style.overflow = 'hidden';
  }
  function closeLightbox() {
    overlay.classList.remove('open');
    overlayImg.src = '';
    document.body.style.overflow = '';
  }
  document.querySelectorAll('.post-content img.post-img-natural').forEach(function(img) {
    img.addEventListener('click', function() {
      openLightbox(img.currentSrc || img.src, img.alt);
    });
  });
  overlay.addEventListener('click', closeLightbox);
  document.addEventListener('keydown', function(e) {
    if (e.key === 'Escape') closeLightbox();
  });
})();
</script>
