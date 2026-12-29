# Cyberwings-OSINT-Agent
🦅 An automated, no-code OSINT Reconnaissance Agent that passively maps attack surfaces, tech stacks, and digital footprints. Built on Dify. A Cyberwings Security open-source project by Rahul Kumar.
# 🦅 Cyberwings OSINT Recon Agent

**An automated, AI-powered passive reconnaissance agent for ethical hackers, SOC analysts, and cybersecurity students.**
Built 100% no-code on [Dify](https://dify.ai) by **Rahul Kumar — Cyberwings Security**.

![Built on](https://img.shields.io/badge/Built%20on-Dify-2563EB)
![License](https://img.shields.io/badge/License-MIT-green)
![Focus](https://img.shields.io/badge/Focus-Passive%20OSINT-orange)

## 🎯 What does this agent do?
Give it any **domain, IP, or company name** and it autonomously:
- 🏗️ Maps infrastructure: hosting, ASN, tech stack, CMS
- 🌐 Hunts publicly exposed subdomains and assets
- 👥 Maps key personnel & email patterns from public directories
- 📄 Executes advanced Google Dorks to find exposed documents & GitHub leaks
- 🚨 Summarizes recent breach news and security posture
- 🧠 Outputs a structured **Cyberwings Intelligence Dossier** in clean markdown

All reconnaissance is **100% passive and legal** — it only reads publicly available information.

## 🧰 Agent Toolchain
| Tool | Purpose |
|---|---|
| Tavily | Live web search + Google Dork execution |
| WebScraper | Reads and extracts content from discovered pages |
| Qwen LLM | Reasoning brain + report generation |

## 📥 Import it yourself (5 minutes, free)
1. Create a free account at [dify.ai](https://dify.ai)
2. Go to **Studio → Import DSL** and upload the `.yml` file from this repo
3. Authorize the **Tavily** plugin with your own free API key (tavily.com, 1000 free searches/month)
4. Click **Publish**, open your Web App link
5. Type: `Perform deep recon on example.com` and watch it think

## ⚖️ Legal & Ethical Disclaimer
This tool performs **passive OSINT only**. It never scans, probes, or attacks any target. Users are fully responsible for lawful, ethical use. Built for education and defensive security.

## 📺 Watch it in action
YouTube: **Cyberwings Security**

---
Made with 🦅 by Rahul Kumar | Cyberwings Security 
