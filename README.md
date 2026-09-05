<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:090c12,100:00e0ff&height=220&section=header&text=Uday%20Sharma&fontSize=52&fontColor=e8ecf3&animation=fadeIn&fontAlignY=38&desc=Computer%20Science%20Student%20%7C%20Building%20real%20security%20tooling%2C%20not%20just%20studying%20it&descAlignY=58&descSize=18" width="100%"/>

<a href="https://github.com/AlainOwO">
  <img src="https://readme-typing-svg.demolab.com/?lines=Software+Developer+%F0%9F%92%BB;Cybersecurity+Enthusiast+%F0%9F%94%90;Building+CloudShield+%E2%80%94+a+DevSecOps+scanner+%F0%9F%9B%A1%EF%B8%8F;Still+debugging+at+midnight+%F0%9F%8C%99&font=JetBrains+Mono&size=20&pause=1200&color=00E0FF&center=true&width=650&height=45"/>
</a>

</div>

<br/>

## 🧠 About Me

- 🎓 Computer Science student, learning by **building real things**, not just tutorials
- 🚀 Passionate about **software development** and **cybersecurity**
- 🔐 Currently deep in **DevSecOps** — the intersection of building software and breaking it (safely)
- 🛠️ Just shipped **CloudShield**, a full security-scanning platform — see below
- ⭐ Always open to learning new tools and improving my problem-solving

<br/>

## 🛡️ Featured Project — CloudShield

> A DevSecOps orchestrator I built end-to-end: clones a repo, runs it through **4 real security tools**, and uses AI to draft calibrated remediation patches — not generic advice, patches that scale their tone to actual severity and confidence.

**What makes it more than a wrapper script:**

- 🔄 **Async architecture** — scans run on a background thread pool with **live progress streamed over Server-Sent Events**, not a spinner faking it
- 🧪 **Real multi-tool pipeline** — [gitleaks](https://github.com/gitleaks/gitleaks) (secrets), [semgrep](https://semgrep.dev/) (SAST), [trivy](https://aquasecurity.github.io/trivy/) (SCA), [checkov](https://www.checkov.io/) (IaC) — each finding tagged with the real tool that produced it
- 🎯 **Entropy-based false-positive detection** — decodes and scores matched secrets so `"some auth key"` in a test fixture doesn't trigger the same alarm as a real leaked key
- ⚖️ **Threat-weighted scoring** — a custom health-score algorithm with diminishing returns per severity tier, reduced weight for dependency noise vs. code you own, and a hard ceiling when a real critical is present — modeled after how real security scorecards reason, not flat point deduction
- 🤖 **Calibrated AI remediation** — prompts branch on severity and confidence so a missing `HEALTHCHECK` gets a two-line fix, not an incident-response essay

<div align="center">

[![Backend](https://img.shields.io/badge/cloudshield--backend-Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://github.com/AlainOwO/cloudshield-backend)
[![Frontend](https://img.shields.io/badge/cloudshield--frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://github.com/AlainOwO/-cloudshield-frontend)

</div>

<br/>

## 🧑‍💻 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,js,react,html,css,git,github,linux,vscode,docker,idea&theme=dark" />

</div>

<br/>

## 🔐 Cybersecurity Toolkit

<div align="center">

![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge&logo=nmap&logoColor=white)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge&logo=splunk&logoColor=white)
![SIEM](https://img.shields.io/badge/SIEM-FF5470?style=for-the-badge&logoColor=white)
![EDR](https://img.shields.io/badge/EDR-FFB454?style=for-the-badge&logoColor=black)
![SOAR](https://img.shields.io/badge/SOAR-4FD1C5?style=for-the-badge&logoColor=black)
![gitleaks](https://img.shields.io/badge/gitleaks-FFB454?style=for-the-badge&logoColor=black)
![semgrep](https://img.shields.io/badge/semgrep-B18BFF?style=for-the-badge&logoColor=black)
![trivy](https://img.shields.io/badge/trivy-00E0FF?style=for-the-badge&logoColor=black)
![checkov](https://img.shields.io/badge/checkov-4FD1C5?style=for-the-badge&logoColor=black)

</div>

<br/>

## 📊 Current Goals

- 🧩 Solve **DSA problems** daily
- ☕ Go deeper into **Spring Boot** backend architecture (async, security, testing)
- 🧪 Add real **test coverage + CI/CD** to CloudShield — the gap I know it has
- 🕵️ Practice **web security labs** and sharpen vulnerability-testing skills
- 📚 Keep improving problem-solving fundamentals

<br/>

## 📈 GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=AlainOwO&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00E0FF&icon_color=4FD1C5&text_color=c9d1d9" height="165"/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=AlainOwO&theme=tokyonight&hide_border=true&background=0d1117&stroke=00E0FF&ring=00E0FF&fire=FFB454&currStreakLabel=00E0FF" height="165"/>

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=AlainOwO&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117&title_color=00E0FF&text_color=c9d1d9" height="165"/>

</div>

<br/>

## 🐍 Contribution Snake

<div align="center">

<img src="https://raw.githubusercontent.com/AlainOwO/AlainOwO/output/github-contribution-grid-snake.svg" width="100%"/>

</div>

> 💡 The snake above needs a one-time setup: add [Platane/snk](https://github.com/Platane/snk) as a GitHub Action in this profile repo so it generates automatically on your contribution graph. Until then, this line just won't render — everything else on this page works with zero setup.

<br/>

<div align="center">

![Profile Views](https://komarev.com/ghpvc/?username=AlainOwO&color=00e0ff&style=flat-square&label=Profile+Views)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00e0ff,100:090c12&height=120&section=footer" width="100%"/>

</div>
