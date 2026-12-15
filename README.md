<div align="center">

# Bruno Santos

**DevOps & Platform Engineering · Cloud Infrastructure · SRE**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=18&pause=1200&color=22C55E&center=true&vCenter=true&width=640&lines=→+DevOps+%26+Platform+Engineering;→+60%2B+apps+%C2%B7+100%2B+containers+%C2%B7+OCI;→+GitOps+platform+%C2%B7+2k%2B+deploys%2Fyear;→+SSO%2FOIDC+%C2%B7+Observability+%C2%B7+PKI+%C2%B7+AIOps)](https://git.io/typing-svg)

<br/>

[![GitHub](https://img.shields.io/badge/-%40Brunovski3-22C55E?style=flat-square&logo=github&logoColor=white&labelColor=0d1117)](https://github.com/Brunovski3)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-in%2Fbruno--ferreira--s-22C55E?style=flat-square&logo=linkedin&logoColor=white&labelColor=0d1117)](https://www.linkedin.com/in/bruno-ferreira-s/)
[![Portfolio](https://img.shields.io/badge/Portfolio-bsantos.is--a.dev-22C55E?style=flat-square&logo=googlechrome&logoColor=white&labelColor=0d1117)](https://bsantos.is-a.dev)

<br/>

<sub>🎓 Google Student Ambassador (Gemini) · ☁️ Oracle Cloud Certified · 🏆 2× Quarter Highlight 2026 · 🤖 AWS GenAI</sub>

</div>

---

```yaml
bruno:
  role: "DevOps & Cloud Intern @ CCM Tecnologia (Internal Ops / GRC)"
  since: "Aug 2025"
  location: "Ribeirão Preto, SP — Brazil"
  degree: "B.Sc. Computer Science (in progress)"
  recognition: "2x Quarter Highlight (2026)"

  scale:
    apps: "60+ in production"
    containers: "100+ on OCI"
    deploys: "2k+/year (~300/month via GitOps)"
    automations: "50+ n8n workflows"

  focus: [Platform Engineering, IaC, Security/GRC, Observability, AIOps]
  currently: "fine-tuning local LLMs for incident triage (Gemma 4 + MCP)"

  how_i_work: >
    Most of my work starts without a spec. I design the plan,
    align it with leadership and ship it end to end.
```

---

## ─ experience

**DevOps & Cloud Intern · CCM Tecnologia** — *Aug 2025 → present*

- 🚀 **Built the internal deploy & GitOps platform from scratch** (Komodo + Traefik + GitHub Actions) — **2k+ deploys/year (~300/month)** across **20+ repos**, with self-service dev environments and automatic HTTPS: devs ship without opening tickets.
- ☁️ **Operate 60+ production apps and 100+ containers on OCI** — internal/external routing via Traefik, edge protection via Cloudflare WAF, high availability by design.
- ⚙️ **Automate infrastructure & incident response** with Terraform and Ansible/AWX — provisioning, Docker rollout, host firewall rules and per-server contingency plans.
- 🔐 **SSO/OIDC on Authentik** across internal apps; infrastructure hardening alongside the GRC team — isolation, certificates and internal **PKI**.
- 📊 **Own full-stack observability** — Prometheus, Grafana, Loki, Alertmanager and Zabbix — from node metrics and logs to chat alerts.
- 🏛️ **Restructured 4 GitHub Organizations** (standards, teams, least-privilege access) and delivered internal training on GitOps, CI/CD and AI.
- 🤖 **50+ n8n workflows** automating internal ops and data flows with PostgreSQL, Redis, Shell and Deluge (Zoho) — inventory, licensing, onboarding and API integrations.

## ─ featured project

### 🧠 AI Incident Triage Agent — Gemma 4 E2B

Local-first SRE agent: turns noisy Kubernetes, Traefik and PostgreSQL logs into strict JSON — root cause, severity and the exact mitigation runbook. No API costs, logs never leave the machine.

- **Pipeline:** raw logs → strict JSON → deterministic guardrail → MCP server → runbook `.md` — built to cut MTTR.
- **Engineering:** QLoRA 4-bit via Unsloth on a single **RTX 4060 (8 GB VRAM)** — embedding offload + text-only loading, 87 min training, only 0.52% trainable params.
- **Safety:** runbook validated against the real catalog (**34 incident classes / 7 subsystems**) before reaching MCP; fallback path for complex incidents. 100% valid JSON output.
- **Eval:** fully held-out — 300 synthetic cases + 32 real chaos-lab log windows, never seen in training.

| real chaos-lab logs (n=32) | base (zero-shot) | v6 |
|:--|:-:|:-:|
| correct runbook | 0% | **88%** |
| severity accuracy | 28% | **94%** |
| hallucinated runbooks | 100% | **12%** |

[![GitHub](https://img.shields.io/badge/GitHub-Source_Code-22C55E?style=flat-square&logo=github&logoColor=white&labelColor=0d1117)](https://github.com/Brunovski3/gemma4-incident-triage)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-Model_Card-22C55E?style=flat-square&logo=huggingface&logoColor=white&labelColor=0d1117)](https://huggingface.co/Brunovski/gemma4-e2b-incident-triage)

## ─ stack

### cloud & infrastructure

![OCI](https://img.shields.io/badge/Oracle_Cloud-F80000?style=flat-square&logo=oracle&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik_Proxy-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible%2FAWX-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Komo.do](https://img.shields.io/badge/Komo.do-22C55E?style=flat-square&logo=serverfault&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

### identity & security

![Authentik](https://img.shields.io/badge/Authentik-FD4B2D?style=flat-square&logo=authentik&logoColor=white)
![OpenID](https://img.shields.io/badge/OIDC-F78C40?style=flat-square&logo=openid&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare_WAF-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white)

### devops & automation

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)

### languages & frameworks

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

### data & observability

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Loki](https://img.shields.io/badge/Grafana_Loki-F46800?style=flat-square&logo=grafana&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat-square&logo=zabbix&logoColor=white)

### systems

![Oracle Linux](https://img.shields.io/badge/Oracle_Linux-F80000?style=flat-square&logo=oracle&logoColor=white)
![Fedora](https://img.shields.io/badge/Fedora-294172?style=flat-square&logo=fedora&logoColor=white)

## ─ certifications

![OCI Foundations](https://img.shields.io/badge/Oracle_Cloud-Foundations_2025-F80000?style=flat-square&logo=oracle&logoColor=white&labelColor=0d1117)
![OCI AI Foundations](https://img.shields.io/badge/Oracle_Cloud-AI_Foundations_2026-F80000?style=flat-square&logo=oracle&logoColor=white&labelColor=0d1117)
![GitHub Foundations](https://img.shields.io/badge/GitHub-Foundations-181717?style=flat-square&logo=github&logoColor=white&labelColor=0d1117)
![GitHub Copilot](https://img.shields.io/badge/GitHub-Copilot-181717?style=flat-square&logo=githubcopilot&logoColor=white&labelColor=0d1117)
![AWS GenAI](https://img.shields.io/badge/AWS-GenAI-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white&labelColor=0d1117)

<details>
<summary><b>📚 coursework & continuous learning</b> — 15+ courses across cloud, AI, security & ops</summary>
<br/>

**cloud & IaC**

![Terraform](https://img.shields.io/badge/Terraform-Básico_ao_Avançado-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-Implementando_Infraestrutura-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Criando_e_Gerenciando-2496ED?style=flat-square&logo=docker&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-Skills_Boost-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Udemy-Kubernetes_Orchestration-A435F0?style=flat-square&logo=kubernetes&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Udemy-DBA_PostgreSQL-A435F0?style=flat-square&logo=postgresql&logoColor=white)

**AI & data**

![AWS AI sem Limites](https://img.shields.io/badge/AWS-AI_sem_Limites-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![AWS Agentes de IA](https://img.shields.io/badge/AWS-A_Era_dos_Agentes_de_IA-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)

**observability & automation**

![Prometheus](https://img.shields.io/badge/Prometheus_%26_Grafana-Monitoramento-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Pipelines-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**security, compliance & GRC**

![Cisco](https://img.shields.io/badge/Cisco-Intro_to_Cybersecurity-1BA0D7?style=flat-square&logo=cisco&logoColor=white)
![FIAP](https://img.shields.io/badge/FIAP-Cybersecurity-ED1C24?style=flat-square)
![LGPD](https://img.shields.io/badge/Fundação_Bradesco-LGPD-CC092F?style=flat-square)

**agile & fundamentals**

![Alura ITIL](https://img.shields.io/badge/Alura-ITIL_V4-ED1C24?style=flat-square)
![Alura Scrum](https://img.shields.io/badge/Alura-Scrum_%26_Kanban-ED1C24?style=flat-square)
![CC50](https://img.shields.io/badge/Fundação_Estudar-CC50_Harvard-1A1A2E?style=flat-square&logo=edx&logoColor=white)
![Linux](https://img.shields.io/badge/Alura-Linux_LPI_Essentials-ED1C24?style=flat-square&logo=linux&logoColor=white)

</details>

## ─ activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=Brunovski3&mode=weekly&theme=tokyonight&hide_border=true&border_radius=4&background=0D1117&ring=22C55E&fire=22C55E&currStreakLabel=22C55E" height="165px" alt="GitHub streak stats" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Brunovski3&theme=tokyo-night&hide_border=true&area=true&area_color=22C55E&color=22C55E&line=22C55E&point=ffffff" width="95%" alt="Contribution activity graph" />

</div>
