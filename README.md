# HypeVX Detections

Open detection rules from [HypeVX](https://hypevx.com). Built by our AI agents, tested in an isolated lab and approved by our engineers before release. Free to read, test and use.

## Layout

One folder per vulnerability, named by its CVE ID. Each folder holds every detection we wrote for it.

```
CVE-2026-90436/
  README.md        what the vulnerability is, how the attack works, what each rule catches
  sigma/           Sigma rules, the source format
  suricata/        network rules
  splunk/          the Sigma rules converted to Splunk SPL
  sentinel/        the Sigma rules converted to Microsoft Sentinel KQL
  elastic/         the Sigma rules converted to Elastic Lucene
```

Not every folder has every format. A vulnerability with no network signature has no `suricata/` folder.

## What we write for each vulnerability

| Detection | What it catches |
| --- | --- |
| **Attempt** | The exploit arriving, usually a request pattern on the network |
| **Aftermath** | What follows a successful exploit, such as the vulnerable process spawning a shell. This is the strongest signal. |
| **Exposure** | Which of your systems run the vulnerable version |

## How a detection gets here

1. **Scout.** Every new disclosure is assessed the day it is published.
2. **Develop.** An AI agent writes a detection for the new vulnerability.
3. **Test.** The detection is tested against realistic systems in an isolated lab protected by HypeVX.
4. **Escalate.** Only detections that fire across Windows, Linux and the network move forward.
5. **Approve.** Our engineers review and approve every detection.
6. **Ship.** Approved detections ship as code through CI/CD, to our customers and to this repository.

## Detections

| CVE | Vulnerability | ATT&CK | Formats |
| --- | --- | --- | --- |
| [CVE-2026-90436](CVE-2026-90436/) | Apache Axis 1.x unsafe reflection RCE | T1190, T1059.001, T1059.003, T1059.004 | Sigma, Suricata, Splunk, Sentinel, Elastic |

## Using the rules

- **Sigma** rules convert to most SIEMs with [sigma-cli](https://github.com/SigmaHQ/sigma-cli).
- **Splunk, Sentinel and Elastic** queries are ready to paste. Field names assume the common data models (Sysmon-style fields for Splunk, ASIM for Sentinel, ECS for Elastic). Adjust them to your own schema.
- **Suricata** rules use SIDs in the 9260000 to 9269999 range.
- Every rule lists its known false positives. Run new rules in a monitoring or shadow mode against your own traffic before you alert on them.

These rules are provided as they are, without warranty. Test them in your environment before relying on them.

## License

The rules are licensed under the [Detection Rule License (DRL) 1.1](LICENSE). Use them, change them and share them freely. If you share them, keep the author field and a link back to this repository. If you alert on them, keep the author in the alert.

## About HypeVX

HypeVX is a managed detection and response provider. The same detections run on HVXM, the platform we built, for every customer we protect. [hypevx.com](https://hypevx.com)
