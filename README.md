# SOC Investigations

Blue team investigation reports written as real SOC incident reports: what happened, how it was found, indicators of compromise, MITRE ATT&CK mapping, and how the attack could be detected and prevented.

**Author:** Yusuf Mert Ateş — aspiring SOC Analyst
[LinkedIn](https://linkedin.com/in/yusufmertates) · [GitHub](https://github.com/Kwadian)

---

## Reports

| Lab | Platform | Category | Key Techniques | Report |
|---|---|---|---|---|
| Tomcat Takeover | CyberDefenders | Network Forensics | Port scan, directory brute-force, default credentials, malicious WAR upload, reverse shell, cron persistence | [Read](cyberdefenders/tomcat-takeover/report.md) |

---

## Report Structure

Each report follows the same format:

1. **Executive Summary** — what happened, in plain language
2. **Timeline** — the attack step by step
3. **Investigation Steps** — the exact filters, tools and reasoning used
4. **Indicators of Compromise**
5. **MITRE ATT&CK Mapping**
6. **Detection Opportunities** — how a SOC could catch this earlier
7. **Recommendations** — containment and hardening
8. **Lessons Learned**

---

## Notes

- Only **retired** CyberDefenders labs are published here, in line with the [platform rules](https://cyberdefenders.org/rules).
- All analysis is performed in isolated environments. No samples are executed.
