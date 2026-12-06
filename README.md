# GCC IAB Research

A look at the Initial Access Broker (IAB) market and what it could mean for organisations in the Gulf.

I started this project to understand how initial access is being obtained and sold, what public reporting tells us about activity affecting the wider Gulf, and which parts of an organisation's security posture deserve closer attention.

The research brings together public reporting from security vendors and regional threat research. It focuses on the evidence that is available, while being careful not to treat an underground forum advertisement as proof of a successful breach.

## What stood out

- IABs play a distinct role in the cybercrime ecosystem. They obtain access and sell it to other actors, who may use it for data theft, extortion or ransomware.
- Remote access remains a recurring part of the market. Rapid7's review of five forums found RDP, VPN and RDWeb among the most frequently advertised access types in its 2025 dataset.
- Public listings are only part of the picture. ZeroFox observed fewer public access listings in early 2026 than in the same period of 2025, but noted that activity may be moving into private channels.
- Regional reporting includes access-sale claims involving organisations in the wider Gulf. Those claims need to be treated carefully: a seller's advertisement does not independently prove that the access works or that a compromise took place.
- For defenders, identity security, remote access, exposed systems and early detection are practical places to focus.

These are research findings, not a claim that the public data gives us a complete picture of IAB activity across the GCC.

## The report

The main report looks at:

1. How the IAB model works.
2. What recent global marketplace research shows.
3. What public reporting says about the wider Gulf.
4. Common access methods and the ATT&CK techniques relevant to them.
5. Defensive priorities and example hunting queries.
6. Gaps in the available public evidence.

## Files

- `reports/gcc_iab_threat_landscape.md` — the main assessment.
- `docs/methodology_and_confidence.md` — how sources and confidence levels are handled.
- `docs/source_register.md` — sources used and notes on their limitations.

## Scope and limitations

The geographic focus is the six GCC countries: Bahrain, Kuwait, Oman, Qatar, Saudi Arabia and the UAE. Some regional sources also cover Iran and Iraq. When that happens, I refer to the wider Gulf rather than presenting the findings as GCC-only.

This is an open-source assessment based on published research. I did not access private criminal forums, buy or test access, scan victim systems, or verify credentials. Global marketplace figures are not presented as GCC statistics.

## Why publish this?

I want this to be a working research project rather than a one-off article. Future updates can add better regional case coverage, more detailed infrastructure analysis and detections that can be tested against suitable telemetry.

Feedback and corrections are welcome, especially where a source has been misinterpreted or a regional detail needs better evidence.

## Sources

The report includes links to Rapid7, ZeroFox, Positive Technologies and MITRE ATT&CK. Each source is listed with its scope and caveats in `docs/source_register.md`.

---

Independent threat intelligence research by [@ahhmedkhan](https://github.com/ahhmedkhan).
