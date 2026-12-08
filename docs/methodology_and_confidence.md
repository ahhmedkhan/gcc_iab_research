# Methodology and confidence framework

**Version:** 0.2 · **Last updated:** 8 December 2026

## Purpose

This document records how the accompanying GCC IAB assessment handles public-source evidence and uncertainty. It should be read alongside `reports/gcc_iab_threat_landscape.md`; the confidence definitions here match Section 1 of that report.

## Scope

- Primary geography: Bahrain, Kuwait, Oman, Qatar, Saudi Arabia and the UAE.
- Wider-Gulf sources may include Iran and Iraq. These are explicitly labelled and are not treated as GCC member states.
- Research period: 2025 to November 2026. The core IAB market analysis focuses on activity reported during 2025 and H1 2026; later publications are included as supplementary context.
- Source publication date and source observation period are recorded separately. A later publication does not mean its findings cover the whole research period.

## Source hierarchy

1. Primary research from established security vendors and incident-response teams, where methods and scope are described.
2. Official advisories and government publications.
3. Reputable incident reporting that identifies its evidence and limitations.
4. Secondary commentary, used only to locate or contextualise primary reporting.

A source's reputation does not remove the need to assess its collection method, sample, time period and potential visibility bias. Vendor platform data reflects what that vendor collects, not the whole market.

## Evidence states

- **Confirmed event:** corroborated by authoritative incident reporting or multiple independent sources with sufficient detail.
- **Reported observation:** a source states it observed an event, listing or indicator within its collection.
- **Marketplace claim:** an advertisement or seller claim about access, victim identity, privilege or impact. Not proof of validity.
- **Analytic assessment:** an inference drawn from one or more observations. Must be labelled and assigned confidence.
- **Unknown:** available sources do not support a reliable conclusion.

Underground labels, advertised offers, exposed credentials and confirmed compromises are different evidence categories and are not interchanged.

## Confidence language

- **High:** multiple credible sources, or direct and clearly scoped source reporting, support the judgement with no significant unresolved contradictions.
- **Moderate:** credible evidence exists but is incomplete, indirect or dependent on a single source.
- **Low:** evidence is limited, uncorroborated or ambiguous.

Intermediate ratings (for example Moderate–High) are used where the evidence sits between two levels.

Confidence describes the strength of the analytic judgement, not the severity of the threat.

## Handling statistics

- Preserve the source's stated population, collection window and units.
- Do not combine counts from sources with different collection methods.
- Do not convert global marketplace observations into GCC prevalence estimates.
- Do not infer that a reduction in public listings means a reduction in actual compromises.
- Do not treat asking prices, seller-reported revenue or claimed privileges as independently verified facts.
- Distinguish posts from offers, offers from sellers, and offers from working access. A count of labelled posts is not a count of access offers, and an exposed-credential listing is not evidence of a valid or compromised account.
- Where a source's sampling or labelling used automated or AI-assisted methods, record that as a limitation.

## Geographic handling

The Positive Technologies H1 2026 report covers eight Gulf states, including Iran and Iraq. Its regional percentages are not GCC-only.

Two access-sale listings from that report are used as examples. The Saudi ministry Linux host listing concerns a GCC state. The Iranian SCADA access offer concerns a state outside the GCC and is used as wider-Gulf context only. Both are treated as marketplace claims observed by the publisher; the underlying access is not independently validated in this assessment.

## Claim assessment

Section 8 of the report sets out how access claims are assessed: seller and listing analysis, passive IOC and infrastructure pivoting, OPSEC boundaries, and structured analysis using the Diamond Model and Analysis of Competing Hypotheses.

Seller history and listing context are drawn only from publicly accessible sources. At this version the method has not yet been applied to a specific case; a worked, defanged example is planned for a future update.

## Limitations

This project does not conduct direct dark-web collection, purchase access, interact with brokers, scan victim infrastructure or validate credentials. It relies on publicly accessible reports. Private channels and undisclosed incidents are outside the collection scope.

## Reproducibility

Each substantive factual claim in the report should be traceable to the source register. On future updates, record:

- source URL and publisher;
- publication date;
- observation period;
- geography and population;
- direct observation versus third-party claim;
- corroboration status;
- analytic confidence;
- date accessed and reviewer notes;
- collection date for any technical observation (DNS, certificates, listings), with indicators stored defanged.
