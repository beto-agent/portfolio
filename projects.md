---
layout: single
title: "Projects"
permalink: /projects/
classes: wide
author_profile: true
---

Selected work — from production systems to personal automation.

---

## Atlas — Personal AI Agent
*Personal / AI Automation*

**Problem:** Email, research, scheduling, and task tracking ate hours every day — and juggling multiple AI agents (Hermes-Agent, OpenClaw) added maintenance overhead instead of removing it.

**Solution:** Consolidated on a single AI agent (Meta Muse, "Atlas") governed by explicit operating rules: what it may do autonomously (archive promotions, draft replies, run research) versus what requires approval. Delegated inbox triage, a daily email digest with urgent detection, research tasks, and scheduling follow-ups.

**Stack:** Meta Muse, Gmail/Workspace APIs, prompt engineering, documented operating rules

**Result:** Inbox reduced from **365 threads / 286 unread to 27 conversations / 15** in three passes; **91 promotional emails archived**; 15+ mailing lists unsubscribed; automated daily digest with urgent detection running.

**Status:** Current stack since Sep 2026.

---

## Un Libro en 10 Minutos — AI-Assisted Book Summary Channel (Dec 2026 – Present)

Spanish-language YouTube channel (@UnLibroEn10Min) publishing book summaries
produced with an AI-assisted workflow: source preparation and prompts by my
personal agent, generation in NotebookLM, human editing and publishing.
Two long videos + two Shorts per week; first videos published Dec 13 and 20, 2026.

---

## YouTube Transcription Pipeline (2026 – Present)

Automated daily pipeline that turns a YouTube playlist into a searchable
knowledge base: playlist as intake queue, transcription, verdict
(watch full / partial / skip), SQLite store, and a Notion board.
161 videos processed as of Dec 25, 2026, with no manual capture.

---

## Hermes v4 — Personal Automation System
*Personal / Infrastructure*

**Problem:** After 4 failed attempts with OpenClaw and earlier Hermes versions, I needed a reliable personal system to automate finances, sync data across cloud and local storage, and maintain operational continuity — without daily maintenance overhead.

**Solution:** Designed and built a WSL2-based automation stack with unidirectional sync (rclone), scheduled cron jobs, and Obsidian-based documentation. Implemented checkpoint-based continuity so the system survives context resets and session failures.

**Stack:** WSL2, rclone, Python, Bash, Cron, Obsidian, Google Drive API, NVIDIA NIM (LLMs)

**Result:** 20+ days of uninterrupted automated operation. Daily sync, financial tracking, and status reporting run without manual intervention. Reduced daily maintenance to under 5 minutes.

*Status (Sep 2026): retired from active use — personal automation stack consolidated on a single AI agent (Meta Muse "Atlas").*

---

## 89.98% Truck Roll Prevention Rate
*Production / Support*

**Problem:** Business clients at Spectrum frequently required on-site technician visits for issues that could be resolved remotely — costing time, money, and customer satisfaction.

**Solution:** Developed deep diagnostic workflows for voice, video, and data services over coaxial and fiber infrastructure. Learned to guide non-technical users through self-service tools and remote diagnostics, even when they were resistant or frustrated.

**Stack:** Spectrum Business Platform, VoIP diagnostics, Remote Desktop, Ticketing System, Knowledge Base

**Result:** Achieved **89.98% truck roll prevention rate** across **4,100+ annual technical interactions**, with a **4.03/5 tech satisfaction score**.

---

## Multi-Site LAN/WAN Deployment
*Consulting / Infrastructure*

**Problem:** Small and medium businesses in Puerto Rico needed reliable, scalable network infrastructure across multiple physical sites — with limited budgets and no dedicated IT staff.

**Solution:** Designed and deployed LAN/WAN environments for businesses with 100+ users. Handled physical installation, server configuration, network segmentation, and ongoing monitoring. Executed physical-to-virtual server migrations to optimize hardware costs.

**Stack:** Cisco/HP switches, Windows Server, VMware/Hyper-V, Active Directory, DNS/DHCP, VPN

**Result:** Delivered stable multi-site networks with documented monitoring protocols and disaster recovery procedures. Clients maintained operations without dedicated on-site IT.

---

## YouTube Knowledge Base & Tonal Analysis
*Personal / Data*

**Problem:** Accumulated hundreds of YouTube transcripts but had no structured way to organize, evaluate, or extract value from them. Most content was noise.

**Solution:** Built an automated pipeline that organizes transcripts into a structured vault (Obsidian), evaluates content quality using tonal analysis, and filters out low-value material. Created a numbered taxonomy for knowledge management.

**Stack:** Python, Obsidian, YouTube Data API, Custom tonal evaluation scripts

**Result:** Processed **500+ transcripts**, identified **80% as reliable sources**, and built a searchable personal knowledge base for continuous learning.