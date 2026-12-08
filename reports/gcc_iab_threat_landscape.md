# What the IAB Market Means for GCC Defenders
## A review of public reporting on access brokers, Gulf exposure and defensive priorities

**First published:** 6 December 2026
**Last updated:** 8 December 2026
**Researcher:** [@ahhmedkhan](https://github.com/ahhmedkhan)
**Research period:** 2025 – November 2026
**Geographic focus:** GCC states; selected wider-Gulf context is explicitly identified
**Assessment type:** Open-source threat intelligence (OSINT)
**Version:** 0.2 — public-source assessment with claim-assessment methodology

---

## 1. Executive summary

Initial Access Brokers (IABs) are cybercriminal intermediaries that obtain unauthorised access to organisations and sell or otherwise transfer that access to other threat actors. Their role can separate the initial compromise from later activity such as data theft, extortion or ransomware deployment. This specialisation can reduce the effort required by downstream operators and make the intrusion chain harder for defenders to understand as one continuous operation.

Public reporting published during 2025 and 2026 indicates that the IAB market continues to rely on familiar enterprise exposure points, particularly remote-access services and compromised identities. Rapid7's analysis of five cybercrime forums covering H2 2025 identified Remote Desktop Protocol (RDP), virtual private network (VPN) access and RDWeb among the most frequently advertised access types. The data is global and forum-derived; it should not be interpreted as a measure of GCC-specific activity.

Regional reporting adds context. Positive Technologies' report on cyberthreats to the Gulf states in the first half of 2026 describes dark-web advertisements claiming root-level remote-code-execution and shell access to a Linux host belonging to a Saudi ministry, and super-administrator access to an industrial SCADA system associated with an Iranian organisation. These examples indicate that access-related claims involving Gulf entities appear in the underground ecosystem. However, an advertisement is not independent proof that the seller possessed valid access, that the named victim was accurately identified, or that a subsequent intrusion occurred.

The public evidence supports a cautious defensive conclusion: organisations in the GCC should treat remote-access infrastructure, identity systems, exposed edge devices and third-party access paths as priority control areas. They should also avoid relying solely on public forum monitoring. ZeroFox reported a decline in observed public access listings between Q1 2025 and Q1 2026, while assessing that law-enforcement pressure and migration to private channels may have reduced public visibility. The observed decline is therefore not evidence, by itself, that the underlying threat has diminished.

Finally, raw volume metrics can mislead. Brandefense's 2026 analysis showed that a large increase in posts labelled as initial access selling was largely explained by non-offer content and repeated advertisements. Analysts should separate underground labels, advertised offers, exposed credentials and confirmed compromises, and should assess each claim on its own evidence.

### Key judgements

| ID | Analytic judgement | Confidence |
|---|---|---|
| J1 | IABs remain an enabling part of the wider cybercrime ecosystem by separating access acquisition from downstream exploitation. | High |
| J2 | Remote-access services and compromised credentials are recurring access categories in publicly reported IAB activity. | High |
| J3 | Public reporting contains examples of IAB-style access-sale claims associated with Gulf entities, but the claims should not be treated as confirmed compromises without independent corroboration. | High |
| J4 | Public marketplace data provides an incomplete view of IAB activity because private channels, closed communities and law-enforcement disruption affect observability. | Moderate–High |
| J5 | Identity security, remote-access hardening, perimeter vulnerability management and early detection are defensible priorities for GCC organisations. | High |
| J6 | Post counts under an "initial access" label overstate genuine access offers; deduplication and content review are needed before drawing conclusions about market activity. | Moderate |

**Confidence definitions:** High = multiple credible sources, or direct and clearly scoped source reporting, support the judgement with no significant unresolved contradictions; Moderate = credible evidence exists but is incomplete, indirect or dependent on a single source; Low = limited, uncorroborated or ambiguous evidence. Intermediate ratings (for example Moderate–High) are used where the evidence sits between two levels.

---

## 2. Scope and terminology

### 2.1 Geographic scope

The primary focus is the six GCC member states:

- Bahrain
- Kuwait
- Oman
- Qatar
- Saudi Arabia
- United Arab Emirates

Some cited regional research uses the broader term *Gulf states* and includes Iran and Iraq. Where that broader geographic scope is used, it is identified as such and is not silently treated as GCC-only evidence.

### 2.2 Time scope

This assessment draws on publicly available reporting and research published between 2025 and November 2026. The core IAB market analysis focuses primarily on activity reported during 2025 and the first half of 2026. Later publications are included as supplementary evidence to provide more recent market and regional context.

Publication dates and the periods covered by individual sources are kept separate throughout the report. The inclusion of a later publication does not mean that its findings cover the entire research period or that its claims have been independently verified.

### 2.3 Definition

An IAB is an actor or service that obtains unauthorised access to systems, networks or accounts and makes that access available to another actor. The transfer may occur through a public forum, a private channel, a broker relationship or another criminal marketplace.

An IAB should not automatically be equated with:

- the actor that ultimately deploys ransomware;
- the operator of a leak site;
- the author of the malware used after access is sold; or
- the threat actor responsible for every later action in the victim environment.

Attribution requires evidence linking the distinct stages and actors.

---

## 3. IAB operating model

Public reporting describes a repeatable, service-based model:

1. **Acquire access:** obtain credentials, exploit exposed systems, abuse remote-access services, or leverage other compromised assets.
2. **Validate and characterise:** determine what access appears to provide, what privileges are available, and whether the access is sufficiently reliable to offer.
3. **Advertise or broker:** offer access through a forum, marketplace, private channel or trusted intermediary.
4. **Transfer access:** provide credentials, a session, a foothold or another access mechanism to a buyer.
5. **Downstream exploitation:** the buyer may conduct reconnaissance, privilege escalation, lateral movement, data theft, extortion or ransomware deployment.

This is a general operating model, not a claim that every broker follows every stage or that every sale leads to a successful intrusion.

### Why the division of labour matters

The IAB and the downstream operator may be different actors. This can complicate incident reconstruction: the initial access activity may precede the visible ransomware or data-theft event, and the organisation may encounter different tooling, infrastructure and operational patterns at each stage.

Defenders should therefore investigate suspicious access as a potential security incident even when there is no immediate evidence of ransomware deployment.

---

## 4. What public market reporting shows

### 4.1 Commonly advertised access types

Rapid7's March 2026 analysis examined listings from H2 2025 across five cybercrime forums: Exploit, XSS, BreachForums, DarkForums and RAMP.

| Advertised access type | Share of observed offers |
|---|---:|
| RDP | 21.2% |
| VPN | 12.8% |
| RDWeb | 11.2% |

Rapid7 also found that Domain User and Domain Admin were the most frequently advertised privilege levels in its dataset, at 42.9% and 32.1% respectively.

**Interpretation:** The figures reinforce the defensive importance of remote access and identity controls. They do not show the proportion of all intrusions that use these methods, and they do not establish that the same distribution applies to GCC victims. They represent offers observed by Rapid7 in selected forums and within its research methodology.

### 4.2 Market visibility and private channels

ZeroFox's 26 May 2026 report stated that it observed approximately 370 network-access listings in Q1 2026, compared with approximately 620 in Q1 2025. ZeroFox assessed that the decline likely reflected structural changes, including law-enforcement disruption and movement toward private channels, rather than necessarily indicating a comparable reduction in underlying access-broker activity.

ZeroFox also described an increase in listings referencing encrypted or private messaging tools between 2023 and 2025.

**Interpretation:** Public forum counts should be treated as a visibility measure, not a complete measure of the market. A fall in public listings may reflect changes in collection coverage, forum availability, broker tradecraft or channel selection. It cannot independently establish that fewer organisations are being compromised.

### 4.3 2026 initial access market developments

More recent reporting provides additional context on how initial-access activity was advertised during 2026.

#### Labelled posts versus genuine access offers

In its report published on 30 October 2026, Brandefense analysed posts labelled as *Initial Access Selling* between 1 January and 27 October 2026. The dataset contained 166,612 labelled posts. This figure should not be interpreted as the number of genuine access offers.

Brandefense found that the daily volume of labelled posts increased approximately 4.3 times on 12 September. Its review of sampled posts found that only 4.9% of posts from 12 September to 27 October were access offers, compared with 38.2% from January to August. After accounting for repeated advertisements, the researchers found no detectable increase in the daily volume of distinct access-offer posts.

In a separate follow-up article published on 9 November 2026, Brandefense reported a full-text review of 120 corporate network access listings. These included claims involving administrative or privileged access. The listings were not independently validated as working access (S11).

#### Regional context

Brandefense's UAE Cyber Threat Landscape Report, published on 21 November 2026, examined underground activity and exposure associated with 250 selected UAE organisations. It reported that 109 organisations had at least one credential listed for sale at the time of its check.

This is relevant to the initial-access threat landscape because exposed credentials can provide opportunities for account compromise and further intrusion. However, a credential listing does not establish that the credentials remain valid, that an account was compromised, or that the listing was associated with an Initial Access Broker.

#### Assessment

These findings highlight an important distinction for intelligence analysts: underground activity labels, advertised access offers, exposed credentials and confirmed compromises are different evidence categories.

Counting posts without examining their contents can produce misleading conclusions about market activity. Likewise, a seller's claim of privileged access should not be treated as proof of successful access without independent corroboration.

For GCC defenders, the practical value lies in validating relevant exposure claims, identifying affected identities and external services, and correlating credible findings with available defensive telemetry. This is a single-source finding set (Brandefense), so the associated judgement (J6) is rated Moderate.

### 4.4 What the global figures do, and do not, tell us about the GCC

The Rapid7 and ZeroFox datasets provide useful context about the global IAB operating environment. They do not, on their own, provide a GCC-specific prevalence estimate. This report uses them to identify recurring market mechanisms and defensive implications, not to claim that a particular percentage of GCC access sales involves RDP, VPN or RDWeb.

---

## 5. GCC and wider-Gulf context

### 5.1 Regional threat environment

Positive Technologies' *Cyberthreats to the Gulf states in H1 2026* covers Bahrain, Iraq, Iran, Kuwait, Oman, Qatar, Saudi Arabia and the UAE. The report describes the use of OSINT and dark-web information, including six underground forums and more than 20 Telegram channels, alongside aggregators tracking defacements, malware operations and DDoS activity.

The report states that vulnerability exploitation accounted for 38% of the cyberattacks in its dataset, malware deployment for 31%, and social engineering for 27%. These figures describe the report's broader Gulf cyberattack dataset; they are **not IAB-specific statistics** and should not be read as a GCC-only IAB breakdown.

### 5.2 Reported access-sale claims involving Gulf entities

Two examples from the report illustrate the kinds of claims that appear in the underground ecosystem. Both are treated here as *reported marketplace claims*, not confirmed compromises.

**Saudi Arabia (GCC member state).** Positive Technologies describes a dark-web advertisement claiming root-level remote-code-execution and shell access to a Linux host belonging to a Saudi ministry. The listing is relevant because it concerns a government entity within the GCC. It does not prove that the seller had working access, that the host was correctly attributed to the named organisation, or that a buyer used it.

**Iran (wider Gulf, not a GCC member state).** The report also describes a listing offering super-administrator access to a SCADA system associated with a major Iranian industrial and construction company, with a stated asking price of 2 BTC. This shows that sellers may advertise access to industrial environments, not just ordinary corporate networks. Iran is included in the source's wider Gulf coverage but is not part of the GCC, so this example is used as regional context only.

**Analytic treatment:** Each claim is assessed as an unverified seller assertion. The method used to evaluate claims of this kind is set out in Section 8.

### 5.3 Sector implications

Regional reporting identifies government and industrial organisations among the affected sectors in the wider Gulf threat landscape. Separately, global IAB research identifies government, retail and IT among sectors represented in observed access listings.

These datasets have different scopes and methodologies. They should not be merged into a single GCC IAB sector ranking.

The overlap nevertheless supports several defensive questions for GCC organisations:

- Are remote-access pathways into government-facing, industrial or business-critical environments strongly authenticated?
- Can an identity compromise in a supplier or managed service provider create downstream access?
- Are administrative interfaces exposed to the internet?
- Are IT and OT networks segmented, with tightly controlled remote maintenance pathways?
- Can the organisation detect suspicious use of valid credentials before the access is transferred or monetised?

---

## 6. Access methods and defensive exposure

The following methods are discussed in public IAB reporting. The ATT&CK mappings are behavioural references, not attribution to a specific Gulf incident.

| Access pattern | Relevant ATT&CK technique | Defensive concern |
|---|---|---|
| Exploitation of internet-facing applications or appliances | T1190: Exploit Public-Facing Application | Unpatched VPN gateways, web applications and edge devices |
| Use of stolen or compromised credentials | T1078: Valid Accounts | Legitimate authentication can conceal unauthorised access |
| Abuse of externally accessible remote services | T1133: External Remote Services | VPN, remote desktop and other remote-access pathways |
| Phishing to obtain credentials or establish a foothold | T1566: Phishing | Credential theft and session compromise |
| Use of PowerShell after access | T1059.001: PowerShell | Suspicious scripting activity and post-compromise execution |

### 6.1 Identity and authentication

Recommended defensive actions:

- Enforce phishing-resistant MFA for remote access and privileged accounts where supported.
- Remove legacy and unused accounts, credentials and remote-access permissions.
- Review anomalous authentication involving unfamiliar devices, unusual geographies, atypical hours or impossible travel signals.
- Monitor repeated authentication failures followed by a successful login.
- Revoke sessions and rotate credentials when compromise is suspected; do not rely on password changes alone if session tokens may be exposed.
- Apply conditional access and least privilege to remote-access pathways.

### 6.2 Remote-access and perimeter security

Recommended defensive actions:

- Maintain an accurate inventory of internet-facing VPN, RDP, RDWeb and administrative services.
- Remove direct internet exposure where it is not operationally necessary.
- Restrict remote access through approved gateways and trusted access paths.
- Prioritise remediation of actively exploited vulnerabilities affecting edge devices.
- Monitor configuration changes, new remote-access accounts, unusual session creation and unexpected administrative access.
- Review third-party and supplier remote-access arrangements.

### 6.3 Endpoint and identity telemetry

Correlate, rather than examine in isolation:

- identity-provider sign-in logs;
- VPN and remote-access gateway logs;
- Windows authentication events;
- endpoint process and network telemetry;
- privileged group membership changes;
- new services, scheduled tasks and persistence-related events;
- firewall and DNS telemetry.

A successful login is not inherently malicious. Analysts should assess the account, device, source network, timing, authentication method, subsequent activity and whether the activity matches the user's established pattern.

### 6.4 IT/OT and critical infrastructure

For industrial and critical-infrastructure environments:

- separate enterprise IT from OT and control networks;
- restrict vendor and engineer remote access to approved, time-bound pathways;
- require strong authentication and session accountability;
- monitor remote administration and changes to engineering workstations;
- maintain tested recovery procedures and offline or otherwise protected backups;
- validate that asset inventories include edge devices and remote maintenance systems.

---

## 7. Detection and hunting hypotheses

The following are **defensive hypotheses** for an organisation to validate against its own telemetry. They are not indicators of compromise and are not claims that these behaviours were observed in the cited Gulf listings.

| Hypothesis | Telemetry to review | Analyst questions |
|---|---|---|
| A compromised account is being used to access remote services | VPN, identity provider, Windows logon events | Is the device, source, time and authentication pattern consistent with the user? |
| A newly exploited edge device is being used as an entry point | VPN/firewall logs, appliance audit logs, vulnerability data | Was there suspicious access or a configuration change near a relevant vulnerability disclosure? |
| An account is being prepared for resale or downstream use | Identity logs, endpoint events, AD changes | Were there unusual privilege changes, new accounts or remote sessions? |
| A third-party account provides an unexpected path into the environment | Supplier access logs, VPN, PAM records | Is the supplier relationship current, approved and limited to the required systems? |
| An initial foothold is followed by reconnaissance | EDR, PowerShell, process and network telemetry | Are discovery commands or unusual administrative tools appearing after anomalous access? |

### Suggested Splunk investigation starting points

These are generic query patterns. Field names vary by data source and CIM mapping; validate them in the local environment before use.

**1. Repeated failed logons followed by a success (Windows Security Event ID 4624/4625)**

```spl
index=windows (EventCode=4624 OR EventCode=4625)
| stats
    count(eval(EventCode=4625)) as failed_logons
    count(eval(EventCode=4624)) as successful_logons
    values(src_ip) as source_ips
    min(_time) as first_seen
    max(_time) as last_seen
    by user
| where failed_logons >= 5 AND successful_logons >= 1
```

This is a triage lead, not a standalone maliciousness verdict. Correlate by source IP, host, logon type and time window; the example aggregation is intentionally simple and should be refined for production.

**2. Remote interactive logons for review**

```spl
index=windows EventCode=4624 Logon_Type=10
| stats count values(ComputerName) as endpoints
    values(src_ip) as source_ips
    by user
| sort - count
```

Confirm the actual field names and normal remote-administration patterns in your environment.

**3. PowerShell execution review**

```spl
index=windows (EventCode=4104 OR EventCode=4688)
| search (Process_Command_Line="*powershell*" OR ScriptBlockText="*")
| table _time ComputerName user EventCode Process_Command_Line ScriptBlockText
| sort - _time
```

This broad query is intended for exploration and requires tuning to avoid excessive noise. Do not treat PowerShell use alone as evidence of compromise.

---

## 8. IAB claim assessment and infrastructure investigation

Initial Access Broker listings rarely expose enough technical indicators to support conventional IOC pivoting. Sellers commonly conceal the victim's identity while advertising attributes such as country, sector, estimated revenue, access type, privilege level and asking price.

For this reason, an IAB investigation should begin with the credibility of the seller and the advertised claim. Technical infrastructure analysis becomes relevant when a listing, public disclosure or vendor report provides usable indicators.

### 8.1 Seller and listing analysis

The initial investigation should establish what the seller is claiming and whether the available evidence supports that claim.

**Evidence sources and collection boundary.** Seller history and listing context are drawn only from publicly accessible material: vendor and researcher reporting, publicly viewable forum content, public breach-tracking and leak-site references, and company statements. This methodology does not rely on private or closed criminal communities, purchased access, or interaction with sellers.

A structured review can include:

1. **Capture the listing details:** Record the seller handle, publication date, claimed victim country and sector, access type, privilege level, revenue claims and asking price.
2. **Review the seller's history:** Using the public sources above, examine previous listings, activity patterns, reputation indicators and whether earlier claims received credible public corroboration.
3. **Identify inconsistencies:** Look for repeated descriptions, recycled advertisements, conflicting victim details or claims that change between publications.
4. **Assess the commercial context:** Compare the advertised access type, privilege level and asking price with other publicly reported listings. Treat unusual pricing as an investigative lead, not proof of fraud.
5. **Corroborate the victim claim:** Search public breach disclosures, ransomware victim announcements, leak-site references, company statements and independent threat-intelligence reporting.
6. **Record unresolved questions:** Distinguish between information supported by independent evidence, seller-provided assertions and details that cannot be verified.

A seller's reputation or previous successful claims may increase confidence in their credibility, but it does not independently validate a new listing. Similarly, a public breach disclosure involving an organisation does not establish that the seller possesses the advertised access.

### 8.2 IOC pivoting and infrastructure investigation

Technical pivoting is appropriate when a vendor report, malware analysis, phishing investigation or public disclosure provides actual indicators such as domains, IP addresses, URLs, certificates or file hashes.

A passive investigation can follow this sequence:

1. **Extract the indicators:** Record the observable, its original source, publication date and reported context. Preserve the original value separately from any defanged version.
2. **Review domain registration:** Use RDAP or WHOIS information to examine registration dates, registrar details and available nameserver information. Treat privacy-protected registration data as an information gap, not evidence of malicious intent.
3. **Pivot through DNS:** Review current and historical DNS observations where available. Identify associated IP addresses, nameservers, MX records and changes in resolution.
4. **Examine hosting infrastructure:** Review IP ownership, ASN, hosting provider and whether the address belongs to shared hosting, a cloud provider, a CDN or dedicated infrastructure.
5. **Review certificate transparency:** Identify certificates associated with a domain and related hostnames. Treat certificate overlap as a lead rather than proof of common ownership.
6. **Search for related observations:** Compare findings against independent public threat-intelligence reporting and available URL or malware analysis records. Record whether each result is independently corroborated or simply repeats the original report.
7. **Assess the relationships:** Document which indicators have a direct technical relationship, which share infrastructure, and which remain unverified.

Infrastructure overlap must be interpreted carefully. Multiple domains resolving to the same IP address may simply share a hosting provider or CDN. Shared certificates, registrars and nameservers do not independently establish common ownership or threat-actor control.

### 8.3 OPSEC and collection boundaries

Investigation should prioritise passive collection and avoid unnecessary interaction with suspicious infrastructure.

- Defang indicators when documenting or sharing them, for example `hxxps://example[.]com`.
- Avoid active scanning, exploitation attempts or unauthorised interaction with third-party systems.
- Use isolated environments and reputable URL or malware analysis services where appropriate, rather than opening suspicious links from a personal or work machine.
- Do not submit confidential information, credentials or non-public investigation material to public analysis services without authorisation. Check submission visibility and retention conditions before uploading samples.

### 8.4 Analytical frameworks and confidence assessment

The Diamond Model can help organise an investigation around adversary, capability, infrastructure and victim relationships. For example, when two suspicious domains resolve to the same IP address, the infrastructure relationship can be recorded without automatically attributing both domains to the same adversary.

Analysis of Competing Hypotheses (ACH) can then be used to test alternative explanations. Two examples:

*Shared infrastructure.* Two domains resolve to the same IP address:

- The domains are controlled by the same operator.
- The domains belong to unrelated customers using shared hosting.
- The observed relationship is temporary or coincidental.

*Access-sale claim.* A seller claims access to a company in a GCC country:

- The seller has genuine, working access.
- The listing recycles data from an earlier breach or an unrelated incident.
- The claim is fabricated or exaggerated to attract buyers.

For each hypothesis, record the evidence that supports it and the evidence that contradicts it. Give particular weight to evidence that helps discriminate between hypotheses, rather than evidence that is consistent with all of them.

Confidence ratings follow the definitions in Section 1 (High, Moderate, Low, with intermediate ratings where the evidence sits between levels).

### 8.5 Investigation record

Each investigation should maintain a record that separates original claims, observed evidence and analytical judgement.

| Field | What to record |
|---|---|
| Investigation reference | Unique case identifier |
| Date of collection | Date and time each observation was made (DNS, certificate and listing data change over time) |
| Initial source | Original report, listing or public disclosure |
| Seller identity | Public handle and relevant historical activity, if available from public sources |
| Advertised claim | Country, sector, access type, privilege level and price |
| Victim corroboration | Independent reporting, disclosures or unresolved gaps |
| Initial indicators | Domains, IP addresses, URLs or file hashes, if provided (stored defanged) |
| Infrastructure observations | DNS, RDAP, ASN, hosting and certificate findings |
| Related indicators | Additional observables discovered through passive pivots |
| Alternative explanations | Competing hypotheses and contradictory evidence |
| Assessment | Supported, partially supported, unverified or contradicted |
| Confidence | High, Moderate or Low, with justification |
| Limitations | Missing data, shared infrastructure, source reliability and collection gaps |

**Scope limitation:** This section describes an investigation methodology using publicly available information. It does not claim direct access to private criminal forums, interaction with threat actors, or independent validation of advertised access. At the time of this version, the methodology has not yet been applied to a specific case; a worked example is planned for a future update.

---

## 9. Intelligence gaps and collection priorities

The available public evidence is not sufficient to establish:

- the total number of IAB listings involving GCC organisations;
- the proportion of advertised access that is valid;
- the rate at which advertised access results in successful downstream intrusions;
- a reliable country-by-country or sector-by-sector GCC IAB ranking;
- the extent of private-channel activity not visible to public reporting;
- direct attribution of a specific Gulf access listing to a named ransomware affiliate or APT group.

Future research should prioritise:

1. time-bounded collection of public reporting with consistent inclusion criteria;
2. corroboration of victim and access claims through independent sources, applying the Section 8 method to specific public cases;
3. clear separation of GCC states from wider Middle East or Gulf datasets;
4. tracking of access type, privilege claims, sector and country only where source evidence supports those fields;
5. comparison of public-market observations with incident-response reporting, while accounting for differing collection methods;
6. a worked, defanged investigation example using indicators from a public vendor report.

---

## 10. Conclusion

The public evidence reviewed here supports treating the IAB ecosystem as a relevant component of the threat environment facing GCC organisations, but it does not support a precise estimate of IAB activity across the region.

Global forum research identifies recurring demand for remote-access and identity-based entry points. Regional threat reporting documents marketplace claims involving access to government and industrial environments in the wider Gulf. At the same time, public listings provide an incomplete view of a market that may increasingly rely on private channels, and raw post counts can overstate genuine activity.

For defenders, the practical response is to reduce the value and usability of compromised access: strengthen identity controls, minimise exposed remote services, remediate vulnerable edge infrastructure, constrain privileged access, segment critical environments and correlate identity, network and endpoint telemetry.

The most important analytic distinction is between **an access claim, a validated compromise and a confirmed downstream intrusion**. Treating these as separate evidentiary states is essential to reliable threat intelligence.

---

## 11. Sources

1. Rapid7, **Initial Access Brokers Have Shifted to High-Value Targets and Premium Pricing**, 31 March 2026.
   https://www.rapid7.com/blog/post/tr-initial-access-broker-shift-high-value-targets-premium-pricing/
   Global forum analysis of H2 2025 listings across five forums. Used for global access-type and privilege-level observations.

2. ZeroFox Intelligence, **The Role of Initial Access Brokers in Ransomware Operations**, 26 May 2026.
   https://www.zerofox.com/intelligence/the-role-of-initial-access-brokers-in-ransomware-operations/
   Used for IAB operating model, observed public listing counts, visibility caveats and defensive considerations. ZeroFox explicitly notes that some intelligence cannot always be independently verified.

3. Positive Technologies, **Cyberthreats to the Gulf states in H1 2026**, 16 September 2026.
   https://positechglobal.com/en/research/analytics/cyberthreats-to-the-gulf-states-in-h1-2026/
   Used for regional context and examples of access-sale advertisements. Scope includes Bahrain, Iraq, Iran, Kuwait, Oman, Qatar, Saudi Arabia and the UAE; it is not GCC-only.

4. Brandefense, **Initial Access Offers: The Report** (Cybercrime Report 2026), 30 October 2026.
   https://brandefense.io/cybercrime-report-2026/initial-access/report/
   Analysis of posts labelled *Initial Access Selling*, 1 January – 27 October 2026. Used for the distinction between labelled posts and genuine access offers. Single-source findings.

5. Brandefense Research Team, **Corporate network access listings 2026**, 9 November 2026.  
   https://brandefense.io/blog/corporate-network-access-listings-2026/  
   Used for the review of 120 corporate network access listings. Seller claims were not independently validated as working access.

6. Brandefense Research Team, **Access sales spike, September 2026**, 9 November 2026.  
   https://brandefense.io/blog/access-sales-spike-september-2026/  
   Used to distinguish the increase in labelled posts from the number of de-duplicated access offers.

7. Caltagirone, S., Pendergast, A. and Betz, C., **The Diamond Model of Intrusion Analysis**, 2013.  
   https://www.activeresponse.org/wp-content/uploads/2013/07/diamond.pdf  
   Used as an organising framework in Section 8.4.

8. Heuer, R. J., **Psychology of Intelligence Analysis**, Center for the Study of Intelligence, CIA, 1999.  
   https://www.cia.gov/resources/csi/static/Pyschology-of-Intelligence-Analysis.pdf  
   Source of Analysis of Competing Hypotheses (ACH), used in Section 8.4.
   
9. MITRE ATT&CK, **T1190: Exploit Public-Facing Application**. https://attack.mitre.org/techniques/T1190/

10. MITRE ATT&CK, **T1078: Valid Accounts**. https://attack.mitre.org/techniques/T1078/

11. MITRE ATT&CK, **T1133: External Remote Services**. https://attack.mitre.org/techniques/T1133/

12. MITRE ATT&CK, **T1566: Phishing**. https://attack.mitre.org/techniques/T1566/

13. MITRE ATT&CK, **T1059.001: PowerShell**. https://attack.mitre.org/techniques/T1059/001/

---

## Disclaimer

This document is an independent educational OSINT assessment. It is not an endorsement of, or affiliation with, any vendor cited. All third-party findings remain attributed to their original publishers. Marketplace advertisements are treated as unverified claims unless corroborated by independent evidence. No access to victim systems or private criminal infrastructure was attempted. The report should not be used as the sole basis for operational, legal or risk decisions.
