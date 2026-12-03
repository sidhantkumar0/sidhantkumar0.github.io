---
layout: post
title: "I Trusted AI With My Network. Here's What Went Wrong"
date: 2026-12-03
tags: [Local AI, Ollama, Proxmox, Homelab]
feature-img: "/assets/openwebui-chat.png"
---

I built a local LLM on my Proxmox server to answer questions from my own notes. No cloud, no GPU, just Ollama on a CPU only VM.

It worked, but it was bad at first. The fix was not a better model. It was cleaner notes.

<img src="/assets/openwebui-chat.png" alt="Open WebUI chat with Qwen2.5:3b answering from the Trilium Notes knowledge base" class="post-img-natural">

## The setup

My Proxmox host is a repurposed desktop PC, an i9-9900K with 8 physical cores and 16 threads, 31 GB of RAM, a 500 GB NVMe drive for the VMs, and a 2 TB WD Red hard drive that now runs my TrueNAS photo pool.

The AI VM is called ai-test. It is Debian 13, 12 GB of RAM, a 50 GB disk, and it runs Ollama CPU only and Open WebUI. Open WebUI is at http://192.168.20.106:8080. There is no discrete GPU in the box, only the integrated GPU on the i9, so CPU only was the only real option.

<img src="/assets/proxmox-ai-vm.png" alt="Proxmox VM 105 ai-test summary showing 12 GB RAM and 50 GB disk" class="post-img-natural">

My notes live in TriliumNext, on my K3s cluster. Open WebUI reads them through RAG. RAG means the model does not learn my notes by training. It looks them up when I ask a question, then it writes an answer from what it found.

## The problem was my notes, not the model

Trilium exports look like markdown files. Inside, they are not clean markdown. Tables come out as HTML, with figure tags, span tags, colours, and styles still in there.

Open WebUI can read that, but RAG creates large chunks. It does not keep the rows and columns together. So the model could find the right table and still get the IP wrong.

My IP Addresses note was a good example. It had a table with device, VLAN, IP, and role. The model would retrieve that table and then write the wrong VLAN in plain English.

## Cleaning the markdown

I did some more searching and people online felt that using markdown would increase the accuracy of the notes retrieval. I wrote a small Python script, trilium-clean.py, to fix the export before it goes into Open WebUI.

It turns HTML tables into plain sentences, one fact per line. Like this:

Pi-Server2 is on VLAN 20 and has the IP address 192.168.20.102.

It strips figure tags, span tags, styles, and other inline HTML, and it keeps headings, lists, and plain paragraphs. If I had already written the same sentence by hand under a table, it drops the duplicate instead of repeating it.

The clean copy goes to a separate folder. The original export is untouched.

<img src="/assets/openwebui-kb-ip-addresses.png" alt="IP Addresses note in Open WebUI knowledge base showing cleaned plain sentences" class="post-img-natural">

## What changed, in real numbers

I tested three models, before and after clean markdown, on the same basic questions.

<img src="/assets/ollama-list.png" alt="Terminal showing ollama list with llama3.2:3b, qwen2.5:3b and qwen3.5:4b" class="post-img-natural">

Qwen2.5:3b was the best for basic retrieval. It took 10 to 15 seconds per question, before and after clean markdown. No real time change. It grabs basic info quick, but only if the words are plain and simple. One question at a time. It cannot do two questions at once unless you make them very clear, and it still cannot handle complex questions.

Qwen3.5:4b was about 5 minutes per basic question before clean markdown, and about 3 minutes after. Definitely better, but still too slow overall.

Llama3.2:3b improved the most. Before clean markdown, it failed every question or took too long. After clean markdown, it answered in about 30 seconds.

Qwen2.5:4b was the best overall for complex questions, from an earlier test. It is slower than the 3b model, but it is the one I would pick if the question is not simple.

The lesson is simple. For a small local model, how you write your notes matters more than which model you pick.

## More cores did not help much

I also raised ai-test from 8 cores to 12 cores, to see if that would speed it up. It did not do much.

That makes sense now. The host only has 8 physical cores. Giving the VM 12 vCPUs uses hyperthreading for the extra ones, and Ollama on CPU is limited more by RAM bandwidth than by core count once the model already fits in RAM. More cores past that point would just starve Proxmox and my other VMs, so 12 is the sensible ceiling on this box.

Clean notes helped a lot. More cores did not.

## Making it automatic

I did not want to export, clean, and upload by hand every time I edited a note. So I automated it.

A script called sync-trilium.sh runs every hour on ai-test. It exports Trilium through the ETAPI, unzips it, runs the cleaner, then uploads only the files that changed to the Trilium Notes Knowledge Base in Open WebUI.

<img src="/assets/openwebui-knowledge.png" alt="Open WebUI Knowledge Bases showing Trilium Notes with 3 files" class="post-img-natural"> It removes the old version first, so there are no duplicates, and it polls until the new file says completed.

It took two runs to get it right. The first run failed because Open WebUI returns files as null when you ask for a Knowledge Base by id, even though the files are in there. The fix was to list all files through the files endpoint instead, and filter by the Knowledge Base id. After that fix, the second run passed. IP Addresses and Website Links both uploaded and completed, and the old files were removed.

Now, when I edit a note in Trilium, it shows up in the AI within the hour, with no manual upload.

## What it is good for, and what it is not

It is good for simple lookups from my own notes. What IP is Pi-Server2. How do I SSH to Proxmox. Give me the Grafana link. One plain question, one short answer, with a citation to the note it came from.

<img src="/assets/openwebui-chat-line-by-line.png" alt="Open WebUI reading the IP Addresses page line by line from the cleaned note" class="post-img-natural">

It is not good for complex questions, and it is not fast. It is not ChatGPT, and I am not pretending it is. It is a local, private experiment, and the notes never leave my house.

It also does not know live status. It knows what should be running, from my notes. It does not know what is running right now, unless I give it fresh output from kubectl or a report. If I ask it if everything is running properly, with no fresh data, it will answer from notes and it may guess. That is a limit I have to work around, not a feature.

## What I banked from this

RAG works, on CPU only, with no cloud. Clean markdown matters more than model choice at this size. Qwen2.5:3b is the fast daily retriever, Qwen2.5:4b is best for complex questions, and more cores did not fix the speed problem.

I will keep using it for simple lookups. And I will keep my notes clean, because that is what actually made it answer.


## Links

- Project: [Local AI on Proxmox](https://sidhantkumar0.github.io/portfolio/ai-vm-local-llm)
- GitHub: [Local AI docs](https://github.com/sidhantkumar0/Sidhants-Homelab/tree/main/Local-AI)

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
