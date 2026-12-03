---
layout: post
title: Local AI on Proxmox
feature-img: "/assets/openwebui-icon.png"
img: "/assets/openwebui-icon.png"
date: 3 December 2026
tags: [Local AI, Ollama, Proxmox]
---

- A local LLM on a CPU only VM in Proxmox, answering questions from my own notes
- VM 105 ai-test: Debian 13, 12 GB RAM, 50 GB disk, Ollama CPU only and Open WebUI
- Notes live in TriliumNext, read through RAG, synced every hour by a script
- The fix that made it work was cleaning the Trilium export into plain sentences, not a better model
- Qwen2.5:3b is the fast daily retriever, Qwen2.5:4b is best for complex questions
- [Docs](https://github.com/sidhantkumar0/Sidhants-Homelab/tree/main/Local-AI)
- [Blog post](https://sidhantkumar0.github.io/2026-12-03/why-my-homelab-ai-kept-getting-ips-wrong)
