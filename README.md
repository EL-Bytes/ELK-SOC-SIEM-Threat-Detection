# SOC / ELK SIEM Threat Investigation Dashboard & Kali Security Labs

> Multi-panel Kibana SIEM threat analysis investigating 118 confirmed multi-vector attacks on IP 138.68.9.83, paired with Nmap, Metasploit, SQLMap & IPTables labs.

## Project Overview
- **Author:** Muhammad Suhail Azman ([EL-Bytes](https://github.com/EL-Bytes))
- **Portfolio:** https://el-bytes.github.io/
- **Course:** ITT450 Information & Network Security
- **Year:** Jul 2025
- **Role:** SOC Analyst & Security Engineer
- **Tech Stack:** Elasticsearch, Logstash, Kibana (ELK Stack), VirusTotal, AlienVault OTX, Kali Linux, Nmap NSE, Metasploit, SQLMap, Wireshark, Linux IPTables

## SOC Investigation Summary

- **SIEM Telemetry Analytics:** Indexed CSV security telemetry (`datasets/`) into Elasticsearch and engineered Kibana visualizations (severity sunburst, hourly attack timeline, top source/destination tables).
- **Escalated Incident:** Confirmed 118 multi-vector attacks (Malware, DDoS, Ransomware, SQLi, Phishing, Brute Force) targeting destination `138.68.9.83`, enriched with VirusTotal & AlienVault OTX IOCs.
- **Offensive & Defensive Labs:** Verified `CVE-2011-2523` (`vsftpd_234_backdoor`) inside isolated Metasploitable2 lab and applied Linux `iptables` egress/ingress hardening.

## Screenshots

### Kibana SOC SIEM Dashboard — 118 Attacks Against 138.68.9.83
![Kibana SOC SIEM Dashboard — 118 Attacks Against 138.68.9.83](screenshots/elk_kibana.png)

### Kali Lab — Nmap NSE & Metasploit Controlled Assessment
![Kali Lab — Nmap NSE & Metasploit Controlled Assessment](screenshots/kali_nmap_vsftpd.jpg)

---
*Part of the engineering portfolio of Muhammad Suhail Azman — UiTM Arau (Netcentric Computing) & Politeknik Mersing (AKJ).* 
