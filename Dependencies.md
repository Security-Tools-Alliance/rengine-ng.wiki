# 📦 Dependencies

reNgine-ng uses **Secator** for scan orchestration. The tools listed below are the **Secator tasks** available in `secator/tasks/` (see the [Secator repository](https://github.com/freelabz/secator)). They are used by workflows, scans, and subscans. This page is aligned with the task set in Secator; tools not present in Secator are obsolete and have been removed from this list.

---

## Subdomain & DNS discovery

| Tool | Description | GitHub |
|------|-------------|--------|
| **Subfinder** | Fast passive subdomain enumeration tool. | [projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder) |
| **dnsx** | Fast multi-purpose DNS toolkit (resolve, recon). | [projectdiscovery/dnsx](https://github.com/projectdiscovery/dnsx) |
| **BBOT** | Modular reconnaissance framework (subdomains, DNS, HTTP, and many modules). | [blacklanternsecurity/bbot](https://github.com/blacklanternsecurity/bbot) (pip: `bbot`) |

---

## Port scanning & network

| Tool | Description | GitHub |
|------|-------------|--------|
| **naabu** | Port scanner written in Go. | [projectdiscovery/naabu](https://github.com/projectdiscovery/naabu) |
| **nmap** | Network discovery and security auditing. | [nmap/nmap](https://github.com/nmap/nmap) |
| **fping** | Ping multiple hosts (alive check). | [schweikert/fping](https://github.com/schweikert/fping) |
| **arp** | System ARP cache (built-in / net-tools). | — |
| **arpscan** | ARP scan for local network discovery. | [royhills/arp-scan](https://github.com/royhills/arp-scan) |
| **mapcidr** | CIDR and IP range utilities. | [projectdiscovery/mapcidr](https://github.com/projectdiscovery/mapcidr) |
| **netdetect** | Detect local network CIDR ranges (Python/ifaddr). | — (Secator built-in) |

---

## HTTP & URL probing

| Tool | Description | GitHub |
|------|-------------|--------|
| **httpx** | Fast multi-purpose HTTP toolkit (probe, tech, titles). | [projectdiscovery/httpx](https://github.com/projectdiscovery/httpx) |

---

## Web crawling & URL discovery

| Tool | Description | GitHub |
|------|-------------|--------|
| **katana** | Next-generation crawling and spidering framework. | [projectdiscovery/katana](https://github.com/projectdiscovery/katana) |
| **gospider** | Fast web spider written in Go. | [jaeles-project/gospider](https://github.com/jaeles-project/gospider) |
| **gau** | Fetch known URLs from OTX, Wayback, Common Crawl, URLScan. | [lc/gau](https://github.com/lc/gau) |
| **cariddi** | Crawl endpoints, secrets, API keys, extensions, tokens. | [edoardottt/cariddi](https://github.com/edoardottt/cariddi) |
| **urlfinder** | Find URLs in text. | [projectdiscovery/urlfinder](https://github.com/projectdiscovery/urlfinder) |
| **xurlfind3r** | Discover URLs for a domain (passive). | [hueristiq/xurlfind3r](https://github.com/hueristiq/xurlfind3r) |

---

## Directory & file fuzzing

| Tool | Description | GitHub |
|------|-------------|--------|
| **ffuf** | Fast web fuzzer written in Go. | [ffuf/ffuf](https://github.com/ffuf/ffuf) |
| **feroxbuster** | Simple, fast, recursive content discovery (Rust). | [epi052/feroxbuster](https://github.com/epi052/feroxbuster) |
| **dirsearch** | Advanced web path brute-forcer. | [maurosoria/dirsearch](https://github.com/maurosoria/dirsearch) |
| **x8** | Hidden HTTP parameter discovery (Rust). | [freelabz/x8](https://github.com/freelabz/x8) |

---

## Parameter discovery & XSS

| Tool | Description | GitHub |
|------|-------------|--------|
| **arjun** | HTTP parameter discovery suite. | [s0md3v/Arjun](https://github.com/s0md3v/Arjun) |
| **dalfox** | Parameter analysis and XSS scanning. | [hahwul/dalfox](https://github.com/hahwul/dalfox) |

---

## Vulnerability scanning

| Tool | Description | GitHub |
|------|-------------|--------|
| **nuclei** | Fast, customizable vulnerability scanner (YAML templates). | [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) |
| **trivy** | Comprehensive security scanner (containers, SBOM, vulns). | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) |
| **grype** | Vulnerability scanner for container images and filesystems. | [anchore/grype](https://github.com/anchore/grype) |
| **wpscan** | WordPress security scanner. | [wpscanteam/wpscan](https://github.com/wpscanteam/wpscan) |
| **wpprobe** | Fast WordPress plugin enumeration. | [Chocapikk/wpprobe](https://github.com/Chocapikk/wpprobe) |
| **testssl** | SSL/TLS security scanner (ciphers, protocols, flaws). | [drwetter/testssl.sh](https://github.com/drwetter/testssl.sh) |
| **ssh-audit** | SSH server and client security auditing. | [jtesta/ssh-audit](https://github.com/jtesta/ssh-audit) |
| **search_vulns** | CVE/vulnerability search (pip). | [ra1nb0rn/search_vulns](https://github.com/ra1nb0rn/search_vulns) |

---

## OSINT & recon

| Tool | Description | GitHub |
|------|-------------|--------|
| **maigret** | Collect a dossier on a person by username. | [soxoj/maigret](https://github.com/soxoj/maigret) (pip) |
| **h8mail** | Email information and password lookup. | [khast3x/h8mail](https://github.com/khast3x/h8mail) (pip) |
| **whois** | Domain registration information in JSON (whois-go). | [freelabz/whois](https://github.com/freelabz/whois) |
| **jswhois** | WHOIS in JSON format. | [freelabz/jswhois](https://github.com/freelabz/jswhois) |
| **whoisdomain** | WHOIS for domain names and IP addresses (Python). | [mboot-github/WhoisDomain](https://github.com/mboot-github/WhoisDomain) (pip) |
| **getasn** | Get ASN information from IP address. | [freelabz/getasn](https://github.com/freelabz/getasn) |

---

## Secrets & code scanning

| Tool | Description | GitHub |
|------|-------------|--------|
| **gitleaks** | Detect secrets (passwords, API keys, tokens) in git and files. | [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) |
| **trufflehog** | Find secrets in git repos and filesystems. | [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) |

---

## WAF & utilities

| Tool | Description | GitHub |
|------|-------------|--------|
| **wafw00f** | Web Application Firewall fingerprinting. | [EnableSecurity/wafw00f](https://github.com/EnableSecurity/wafw00f) |
| **gf** | Grep-like wrapper for pattern matching (e.g. URL patterns). | [tomnomnom/gf](https://github.com/tomnomnom/gf) |
| **bup** | Bypass URL parser (pip: `bypass-url-parser`). | — |
| **urlparser** | Extract query string parameters from URLs (Secator built-in). | — |

---

## Exploits & other

| Tool | Description | GitHub / source |
|------|-------------|------------------|
| **searchsploit** | Exploit search based on Exploit-DB. | [offensive-security/exploitdb](https://github.com/offensive-security/exploitdb) |
| **msfconsole** | Metasploit Framework console. | [rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework) |
| **prompt** | LLM prompt-based task (Secator). | — |
| **ai** | AI-powered penetration testing assistant (attack or chat). | — (Secator) |

---

For the exact task definitions, install commands, and versions, see the [Secator tasks](https://github.com/freelabz/secator/tree/master/secator/tasks) directory. reNgine-ng does not install these tools directly; they are installed and run by Secator (locally or on workers).
