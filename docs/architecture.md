# Architecture - ju_mao_IoTGuard

## Core Positioning
- Display name: 橘猫看家 IoTGuard
- Technical id: ju_mao_IoTGuard
- Domain: Home IoT security assessment and verification

## Pipeline
1. Scope confirmation (authorized targets only)
2. Asset discovery
3. Risk detection
4. Vulnerability verification
5. Reporting (HTML + PDF)
6. Remediation verification

## Core Modules
- Fingerprint engine (device classification)
- Credential auditing module (Hydra)
- Risk scoring model
- Evidence collection
- Report rendering

## Planned Modules (v0.02+)
- Wireless auditing extension (Aircrack-ng)
- ARP risk validation (arpspoof)
- Nuclei template dispatch
- Controlled Metasploit check mode

## Safety Rails
- Authorization required
- Non-destructive defaults
- No persistence / no destructive actions
- Evidence-first and remediation-oriented output
