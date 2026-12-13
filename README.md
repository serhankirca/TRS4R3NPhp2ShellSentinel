# TRS4R3N Php2ShellSentinel

Real-time detection agent for PHP webshells and PHP2Shell exploitation attempts, designed for SOC and Blue Team environments.

## Overview

Php2ShellSentinel continuously monitors PHP error logs and HTTP access logs. It evaluates incoming events using a field-aware Sigma engine and YARA rules, then writes structured evidence of suspicious activity.
========================================================

TRS4R3N PHP2Shell Sentinel (v1.1 - Production Agent)

Real-Time PHP Error + HTTP Log Ingestion

Field-Aware Sigma Engine + Evidence Store
[*] [Yara] 2 YAML files found.

-> Loaded: Generic PHP Web Shell Indicators (sig-webshell-local)

-> Loaded: Potential PHP2Shell Exploitation Attempt (sig-php2shell-local)

[+] [Yara] Total 2 rules loaded.

Access log : ...\logs\access.log

PHP err log: ...\logs\php_error.log

Threat hunting active. Press any key to stop...

## Architecture

![Architecture Diagram](https://github.com/user-attachments/assets/33045b74-3f02-429a-8ea4-33954cb1e9a0)

**Data Flow**
1. Collectors ingest PHP error logs and HTTP access logs
2. Detection Engine evaluates events against Sigma (YAML) and YARA rules
3. Matching events are enriched and stored in the Evidence Store

## Detection Examples

### Bridge Interface
![Bridge Interface](https://github.com/user-attachments/assets/4de52941-e830-4c80-9cf5-49eff3bea9c5)

### PHP2Shell Attack Detected
![PowerShell Attack Detection](https://github.com/user-attachments/assets/289bd5db-1dbf-4696-addb-9cae65190d09)

### Multiple Attack Variations
![Attack Variations](https://github.com/user-attachments/assets/09242b30-6882-4f99-9805-cbddce26c779)

### Burst Attack Detection
![Burst Attack](https://github.com/user-attachments/assets/865604f2-0734-4bd2-b283-be06b3dcfbeb)

### Live YARA Rule Update
![Live Rule Update](https://github.com/user-attachments/assets/33a791be-ab45-4588-af5c-0d14133108fc)

## Key Features
- Real-time ingestion of PHP error and HTTP access logs
- Field-aware Sigma rule engine
- YARA integration for webshell and exploitation indicators
- Structured evidence output (`alerts.jsonl`)
- CLI-based operation suitable for SOC environments

## Included Rules
- Generic PHP Web Shell Indicators
- Potential PHP2Shell Exploitation Attempt
- File upload anomalies
- RCE execution parameters
- Post-exploitation callbacks
- Eval/obfuscation patterns

## License
Apache License 2.0
