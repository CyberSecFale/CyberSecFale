<table>
<tr>
<td width="60%" valign="top">

<h1>Bobby Falero</h1>

<strong>Business Systems Development · IT Infrastructure · Cybersecurity · Local AI</strong><br>
Owner, FALE Network Solutions · English / Spanish

<p>I combine business systems development, computer repair, customer support, and business operations experience with hands-on Linux and Windows administration, networking, Docker, and local AI work. I am pursuing IT infrastructure, systems administration, technical support, NOC, and cybersecurity opportunities while continuing my technical education.</p>

<p><a href="https://github.com/CyberSecFale/cybersecurity-portfolio">Portfolio</a> · <a href="https://github.com/CyberSecFale/Lenny-AI-Workstation">Operation Lenny</a> · <a href="https://www.linkedin.com/in/bobbyfalero">LinkedIn</a></p>

</td>
<td width="40%" valign="top">

<img src="bobby-headshot.png" alt="Bobby Falero — FNS Daily Tech Rundown" width="100" align="left">
<sub>FALE NETWORK SOLUTIONS · DAILY BRIEFING</sub>
<h2>FNS Daily Tech Rundown</h2>
<br clear="all">

<p><strong>Good morning, FALE Geeks!</strong></p>
<p>I break down the daily technology, cybersecurity, AI and IT infrastructure news—what happened, why it matters, and how I see it connecting to my work at FALE Network Solutions. I include direct sources so you can read the original information and draw your own conclusions.</p>

<h3>Latest edition</h3>
<p><strong><a href="https://github.com/CyberSecFale/cybersecurity-portfolio/blob/main/fns-daily-tech-rundown/2026/2026-12-24.md">December 24, 2026 → Read the briefing</a></strong></p>
<p>My Christmas Eve reflection, plus MongoDB console security, Claude output validation, OpenZFS fixes and AWS's visual-editor transition.</p>

<h3>Recent editions</h3>
<p><a href="https://github.com/CyberSecFale/cybersecurity-portfolio/blob/main/fns-daily-tech-rundown/2026/2026-12-23.md">December 23, 2026</a> · <a href="https://github.com/CyberSecFale/cybersecurity-portfolio/blob/main/fns-daily-tech-rundown/2026/2026-12-22.md">December 22, 2026</a> · <a href="https://github.com/CyberSecFale/cybersecurity-portfolio/blob/main/fns-daily-tech-rundown/2026/2026-12-21.md">December 21, 2026</a></p>

<p><a href="https://github.com/CyberSecFale/cybersecurity-portfolio/blob/main/fns-daily-tech-rundown/README.md">Browse all editions</a></p>
<p><sub>Bobby Falero · Founder, FALE Network Solutions<br>Prepared with AI-JAKK (AI-assisted).</sub></p>

</td>
</tr>
</table>

---

## Featured work

| Project | Focus | Record |
|---|---|---|
| **[Operation Lenny](https://github.com/CyberSecFale/Lenny-AI-Workstation)** | Linux workstation transition, Docker recovery, local GPU inference, and access-policy troubleshooting | **Nov. 24–Dec. 2, 2026 · six workdays**. Core recovery milestone December 2. |
| [FALE Home Unified Lab](https://github.com/CyberSecFale/FALE-Home_Unified_Lab) | Lab infrastructure, Zabbix monitoring, remote administration, and automation | CPU/GPU/NVMe readings, post-reboot SSH, desktop startup, problem/recovery emails and isolated Zabbix database restoration verified. |
| [Cybersecurity portfolio](https://github.com/CyberSecFale/cybersecurity-portfolio) | Security analysis, Linux permissions, SQL, and incident-response exercises | Training projects and practical case studies. |

### Operation Lenny | December 2 recovery milestone

A six-workday transition from my previous workspace to my home lab, beginning November 24. Preparation, shutdown, physical relocation, and service recovery happened in stages.

During the December 2 recovery session, I verified a 2.5 Gbps negotiated workstation link, restored selected Docker services, confirmed local GPU inference, and investigated an SSH restriction through service checks, packet capture, and Tailscale policy review. Backup archive checks passed. Restoration of those workstation-migration archives remains pending; the separate Zabbix database restore is documented below.

[Read the case study](https://github.com/CyberSecFale/Lenny-AI-Workstation/blob/main/docs/case-studies/2026-12-02-operation-lenny.md) · [View dates and recorded times](https://github.com/CyberSecFale/Lenny-AI-Workstation/blob/main/docs/operation-lenny-timeline.md)

### Infrastructure follow-up | December 3–5

- Documented link negotiation, network-path correction, and SSH access troubleshooting. [Flint 2 network integration](https://github.com/CyberSecFale/Lenny-AI-Workstation/blob/main/docs/case-studies/2026-12-02-flint2-network-integration.md)
- Documented the physical lab layout, Chromebook Linux inventory, and portable administration workflow. [Home lab deployment and portable administration](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/case-studies/2026-12-04-home-lab-deployment.md)
- Deployed Zabbix and verified CPU, GPU, and NVMe temperature readings, automatic problem/recovery emails, and isolated database restoration. [Centralized hardware monitoring roadmap](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/plans/centralized-hardware-monitoring.md)

### Beelink monitoring | December 5, 2026

I deployed Zabbix on the Beelink and verified CPU, GPU, and NVMe temperature readings in Latest data. I tested SSH recovery from a separate Windows workstation over both LAN and Tailscale after a controlled reboot.

I also configured and tested automatic startup of the portrait monitoring layout, with a terminal above the browser and Zabbix and ChatGPT available as tabs. I reviewed and acknowledged a package-change alert following the installation of the window-positioning tool.

I verified automatic problem and recovery emails using a temporary test trigger, then removed it. I backed up the Zabbix database and configuration, verified a separate copy on LENNY, and successfully restored the database and roles in an isolated PostgreSQL container.

[Read the monitoring, alert, and database recovery case study](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/case-studies/2026-12-05-beelink-alerts-backup-recovery.md)

Investigation of earlier power interruptions, recurring backup scheduling, and a complete Zabbix service rebuild remain open. Dashboard refinement is deferred.

### December 10, 2026 | Live incident response and recovery

Zabbix swap warning and operator-reported latency prompted Linux and Firefox diagnostics. Sequential memory optimization recovered 13.9 GiB of reported used RAM; residual lag led to a confirmed NVIDIA driver/library mismatch. A controlled kernel restart restored matching drivers, container services and normal responsiveness, verified by the operator and independent monitoring. No hardware purchase required.

[Browser resource optimization](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/case-studies/2026-12-10-browser-memory-optimization.md) · [NVIDIA remediation and recovery](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/case-studies/2026-12-10-nvidia-driver-recovery.md) · [Daily engineering log](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/daily-logs/2026-12-10.md)

## Practical capabilities

| Area | Tools and activities |
|---|---|
| Systems support | Linux, Windows, hardware diagnostics, service troubleshooting |
| Networking | DHCP, link negotiation, ping, SSH, Tailscale |
| Monitoring | Zabbix, Agent 2, temperature sensors, SMART data, alert review |
| Applications | Docker, Open WebUI, LM Studio, local language models |
| Business systems | ERPNext and Frappe development environments |
| Version control | Git, GitHub, technical documentation |
| Security practice | UFW review, packet capture, access-policy analysis |
| Documentation | Diagnostic evidence, project records, backup procedures |

## Education and continued learning

| Credential or study | Status |
|---|---|
| Google Cybersecurity Certificate | Completed |
| CompTIA A+ Core 1 | Passed February 6, 2026 |
| CompTIA A+ Core 2 | In progress toward full A+ certification |
| Network+ and Security+ | Continuing study |

[Certificates and training records](https://github.com/CyberSecFale/Cybersecurity-Certifications)

## Working approach

I document the problem, the evidence, the decision, and the result. AI supports learning and documentation. I evaluate its suggestions and retain responsibility for the work.

My LinkedIn profile features this GitHub portfolio alongside my résumé and provides additional professional experience, skills, and training context. [LinkedIn](https://www.linkedin.com/in/bobbyfalero)

*Profile updated December 10, 2026. Project timelines use Central Time where times are recorded.*
