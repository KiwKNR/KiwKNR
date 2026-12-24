<img src="assets/identity/axiom0x-banner.svg" alt="Axiom0x — Kanarat Kaeothong — red teamer, security researcher and CTF trainer" width="100%"/>

# Kanarat Kaeothong · Axiom0x

I break web apps and networks, audit source code for bugs, and run a small CTF team.
Currently doing red team work at **BMSP** and teaching cyber-warfare labs for the **Royal
Thai Navy** on the side.

<p><a href="#selected-work">Selected work</a> · <a href="#certifications">Certifications</a> · <a href="#disclosures">Disclosures</a> · <a href="#security-contact">Security contact</a></p>

## Selected work

<table>
<tr>
<td width="50%" valign="top"><a href="https://www.redopsdb.com"><img src="assets/project-sentinel7.svg" alt="SENTINEL-7 CyberRange" width="100%"/></a><br/>Red vs blue training range. Isolated Docker environments, operator toolsets, and a live mission scoreboard.<br/><br/><a href="https://www.redopsdb.com">Explore the range →</a></td>
<td width="50%" valign="top"><a href="https://elec-ctf-arena.vercel.app"><img src="assets/project-elec-ctf.svg" alt="ELEC CTF Arena" width="100%"/></a><br/>CTF platform for Navy training. Server-side flag checks, a live scoreboard, and new labs daily.<br/><br/><a href="https://elec-ctf-arena.vercel.app">Open the arena →</a></td>
</tr>
</table>

<details>
<summary>Project notes</summary>

- **SENTINEL-7 CyberRange** - red vs blue range I put together with the SENTINEL-7 team
  for Navy training. Each operator gets an isolated Docker container with a loaded
  toolset, spins up in a few seconds, live scoreboard for the missions. Live at
  [redopsdb.com](https://www.redopsdb.com).

- **ELEC CTF Arena** - CTF platform I run for the Navy Electronics Department where I
  teach. Server-side flag checking (SHA-256), live board, new labs daily. In production
  at [elec-ctf-arena.vercel.app](https://elec-ctf-arena.vercel.app).

</details>

## Certifications

<table>
<tr>
<td width="23%" align="center"><a href="https://certified.tcm-sec.com/56ac1bad-5e7d-4f26-a290-b4566c440989?key=6879dd424da20537c37ec74418b1dac2bbe1ee0588ee3a04ab3d89dd28bd8b41"><img src="assets/issuers/pjpt.webp" alt="TCM Security PJPT badge" width="140"/></a></td>
<td><img src="assets/issuers/tcm-banner.svg" alt="TCM Security" width="400"/><br/><strong>Practical Junior Penetration Tester (PJPT)</strong><br/>TCM Security · Issued 23 Dec 2026<br/><sub>Credential #205195761 · No expiration</sub><br/><br/><a href="https://certified.tcm-sec.com/56ac1bad-5e7d-4f26-a290-b4566c440989?key=6879dd424da20537c37ec74418b1dac2bbe1ee0588ee3a04ab3d89dd28bd8b41">Verify PJPT credential →</a></td>
</tr>
</table>

<table>
<tr><td width="38%"><img src="assets/issuers/secops-banner.svg" alt="The SecOps Group" width="100%"/></td><td><strong>CRTeamer · CNPen</strong><br/><sub>Passed with Merit</sub></td></tr>
<tr><td width="38%"><img src="assets/issuers/cwl-banner.svg" alt="CyberWarFare Labs" width="100%"/></td><td><strong>CRTA · WEB-RTA · API-RTA</strong></td></tr>
<tr><td width="38%"><img src="assets/issuers/knight-squad-banner.svg" alt="Knight Squad Academy" width="100%"/></td><td><strong>kWAPTA · kAPIPTA</strong></td></tr>
<tr><td width="38%"><img src="assets/issuers/ncsa-banner.svg" alt="NCSA" width="100%"/></td><td><strong>Penetration Testing · Cybersecurity · Cloud</strong></td></tr>
<tr><td width="38%"><img src="assets/issuers/futureskill-banner.svg" alt="FutureSkill" width="100%"/></td><td><strong>Ethical Hacking · Security Fundamentals</strong></td></tr>
</table>

<details>
<summary>All certifications, full names and details</summary>

| Cert | Issuer | Note |
|:--|:--|:--|
| [PJPT, Practical Junior Penetration Tester](https://certified.tcm-sec.com/56ac1bad-5e7d-4f26-a290-b4566c440989?key=6879dd424da20537c37ec74418b1dac2bbe1ee0588ee3a04ab3d89dd28bd8b41) | TCM Security | issued 23 Dec 2026 · Credential #205195761 |
| CRTeamer, Certified Red Teamer | The SecOps Group | passed with Merit (v1.01) |
| CNPen, Certified Network Pentester | The SecOps Group | passed with Merit |
| CRTA, Certified Red Team Analyst | CyberWarfare Labs | |
| WEB-RTA, Web Red Team Analyst | CyberWarfare Labs | |
| API-RTA, API Red Team Analyst | CyberWarfare Labs | |
| kWAPTA, Web App Pentest Apprentice | Knight Squad Academy | |
| kAPIPTA, API Pentest Apprentice | Knight Squad Academy | |
| Penetration Testing Specialist | NCSA (สกมช.) | 28 hrs |
| Cybersecurity Professional (Advanced) | NCSA (สกมช.) | |
| Cybersecurity Foundation | NCSA (สกมช.) | |
| Cloud Security Standard for Practitioner (TCSAP) | NCSA (สกมช.) | 11 hrs |
| Ethical Hacking & Penetration Testing | FutureSkill | |
| Cybersecurity Fundamentals | FutureSkill | |

</details>

## Disclosures

I audit open-source web apps on my own time. Rule I keep: no report goes out without
a working PoC first, and the fix gets coordinated with the maintainer through a GitHub
Security Advisory before anything is public.

| CWE | Class | Severity | Status |
|:--|:--|:-:|:--|
| CWE-22 | Unauthenticated path traversal | **High** | [CVE-2026-103978](https://github.com/KiwKNR/CVE-2026-103978), GHSA advisory |
| CWE-434 | Unauthenticated file upload to RCE | **Critical** | reported, fix in progress |
| CWE-22 | Path traversal in chunked upload, file write to RCE | **High** | [CVE-2026-104826](https://github.com/KiwKNR/CVE-2026-104826), GHSA advisory |

> Repo names stay private until a patch ships. CVE numbers go here once they're assigned.

## Competitions

**Navy Cyber Fair 2026** ("Ready to Defend, Ready to Dominate") - **1st runner-up** in the
Cyber Warrior track (naval personnel level), team CTF.

Hands-on cyber operations
contest hosted by the Royal Thai Navy Directorate of Communications and IT. Writeups for the
challenges I solved are in [NAVY-CYBER-FAIR-2026-Writeups](https://github.com/KiwKNR/NAVY-CYBER-FAIR-2026-Writeups).

<details>
<summary>How I work, testing scope and tools</summary>

Day to day I'm in Burp, reading PHP/Python source looking for the thing a dev assumed
no one would ever send, then writing it up with a PoC that actually runs.

### What I test

Web is home turf: SQLi, XSS, SSRF, IDOR, auth bypass, file upload, SSTI, deser. APIs
too (BOLA/IDOR, broken auth, mass assignment, JWT).

On internal work it's the usual
recon, pivoting, lateral movement, and AD stuff (kerberoasting, pass-the-hash,
BloodHound). Then privesc and post-ex once I'm in.

<details>
<summary>GitHub stats and contributions</summary>

![stats](https://github-readme-stats.vercel.app/api?username=KiwKNR&show_icons=true&theme=dark&hide_border=true&count_private=true)
![langs](https://github-readme-stats.vercel.app/api/top-langs/?username=KiwKNR&layout=compact&theme=dark&hide_border=true)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/KiwKNR/KiwKNR/output/github-snake-dark.svg">
  <img alt="contribution snake" src="https://raw.githubusercontent.com/KiwKNR/KiwKNR/output/github-snake-dark.svg">
</picture>

</details>

### Tools I live in

Burp Suite, nmap, Metasploit, Wireshark, Ghidra, sqlmap, ffuf, gobuster, httpx,
subfinder, katana, gitleaks, trufflehog, BloodHound, gdb (gef/pwndbg).

Mostly Kali,
some Parrot and Arch.

Scripting in Python and Bash, bit of C and Go, PowerShell when
the target's Windows.

</details>

## Security contact

Open a private vulnerability report on the relevant repo, or encrypt to my PGP key
([`pgp.asc`](pgp.asc)):

```
3703 5DDA 7B71 F8CC B1DB  5F2B 3B8F 3468 4648 460A
```
