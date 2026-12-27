# Module 2: Attacks, Concepts, and Techniques

**Date:** 2026-12-24  
**Status:** Completed

## Core Concepts

### Types of Malware
- **Virus** — malicious code attached to a legitimate file that spreads when the host file is executed.
- **Worm** — self-replicating malware that spreads across networks automatically without user action.
- **Trojan** — malware disguised as legitimate software to trick the user into installing it.
- **Ransomware** — malware that encrypts files or systems and demands payment for decryption.
- **Spyware** — malware that secretly monitors activity and collects sensitive data like credentials.

### Threat Actors
- **Script kiddie** — low-skilled attacker using pre-made tools and scripts against known vulnerabilities.
- **Hacktivist** — attacker motivated by political or social causes.
- **Insider threat** — someone inside the organization who misuses legitimate access, intentionally or accidentally.
- **Cybercriminal** — attacker driven by financial gain.
- **Nation-state / APT** — well-funded, highly skilled state-sponsored group (Advanced Persistent Threat) targeting long-term espionage or disruption.

### Common Attack Techniques
- **Social engineering** — manipulating people into revealing information or performing unsafe actions.
- **Phishing** — fraudulent messages impersonating trusted sources to steal credentials or deliver malware.
- **Denial of Service (DoS)** — flooding a system or network so legitimate users cannot access it.
- **Man-in-the-Middle (MitM)** — attacker secretly intercepts communication between two parties.
- **SQL Injection** — inserting malicious database queries into input fields to access or damage data.
- **Zero-day** — exploiting a previously unknown vulnerability before a patch exists.

## What Surprised Me
- How effective social engineering is compared to technical hacking. A convincing email or phone call can bypass expensive security systems because it targets the human, not the machine — and humans are much harder to patch.
- That the biggest threat often comes from inside the organization. An employee with legitimate access can cause more damage than an outside attacker, which is why least privilege and monitoring matter.

## Questions I Still Have
- How does a SOC analyst actually detect a phishing email or malware infection in real time — what logs, alerts, or tools reveal it before damage is done?
- When ransomware encrypts files, what forensic evidence remains that could help identify the attacker or recover data?

## Connection to My Path
- **SOC Analyst:** Detecting malware, phishing, and DoS attacks requires monitoring logs and alerts, which is exactly what a SOC analyst does daily.
- **DFIR:** Investigating ransomware, insider threats, and intrusions means collecting evidence, analyzing systems, and reconstructing what happened.
