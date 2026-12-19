# AL-AMEEN-AKOREDE-THE-IMPORTANCE-OF-PATCH-MANAGEMENT-RESEARCH-REPORT
# The Importance of Patch Management

> A research report on why timely, well-governed patching is a core part of cybersecurity risk management.
> Statements labeled **Analysis** are the author's interpretation, not facts from the cited sources. Numbered links such as [[1]](#references) point to the [References](#references) section. Statistics describe the specific dataset named and are not universal.

## Table of Contents

- [Introduction](#introduction)
- [Why Patches Matter](#why-patches-matter)
- [Consequences of Not Patching](#consequences-of-not-patching)
- [Patch Management Lifecycle](#patch-management-lifecycle)
- [Prioritized Best Practices](#prioritized-best-practices)
- [Challenges and How to Address Them](#challenges-and-how-to-address-them)
- [Conclusion](#conclusion)
- [References](#references)

## Introduction

A **patch** is a software update that fixes a defect, most importantly a security **vulnerability** (a weakness an attacker could use to compromise a system). NIST defines enterprise patch management as the process of identifying, prioritizing, acquiring, installing, and verifying the installation of patches, updates, and upgrades throughout an organization [[1]](#references). NIST frames patching as preventive maintenance: a cost of doing business and a necessary part of achieving an organization's mission [[1]](#references).

Patch management sits in the middle of the **vulnerability lifecycle**, which runs from discovery of a flaw, to public disclosure, to a vendor fix, to deployment by each organization. A fix existing does not protect anyone until it is applied. The patch management process turns a published fix into reduced risk by helping an organization:

- **Identify affected assets:** know which systems and software versions exist and which are exposed to a given flaw.
- **Assess risk:** decide how urgent each patch is for the organization.
- **Obtain and test fixes:** get the update from the vendor and check that it does not break important functions.
- **Deploy:** install the fix across the affected systems.
- **Confirm remediation:** verify that the fix is installed and the weakness is closed.

## Why Patches Matter

### How vulnerabilities are discovered, disclosed, and identified

Vulnerabilities are found by vendors, independent researchers, customers, and attackers. The **CVE (Common Vulnerabilities and Exposures) Program** gives publicly disclosed vulnerabilities a common identifier. Its mission is to identify, define, and catalog publicly disclosed cybersecurity vulnerabilities, with one CVE Record for each vulnerability [[2]](#references). A reported vulnerability goes through a process in which a CVE Program partner assigns a CVE ID. The ID starts out reserved while the issue is coordinated privately, and the record is later published for the public [[3]](#references). Security professionals use these records to be sure they are discussing the same issue and to coordinate prioritization [[2]](#references).

A CVE identifier is only a label for a recorded vulnerability. **It does not, by itself, mean the flaw has been exploited, and it does not mean a particular system is affected.** An organization must still determine whether it runs the affected product and version.

### Exploitation before and after a patch

Attackers may exploit a flaw at different points:

- **Before a patch exists:** a "zero-day" is a vulnerability exploited before the vendor has a fix. Only mitigations or workarounds are available.
- **After a patch exists:** publication of a fix and the related details can show attackers where to look. Organizations that have not yet deployed the update remain exposed.

CISA tracks vulnerabilities with reliable evidence of active exploitation in its Known Exploited Vulnerabilities (KEV) catalog. A vulnerability is listed when it has a CVE ID, there is reliable evidence of active exploitation, and there is a clear remediation action such as a vendor update. CISA strongly recommends that all organizations monitor the catalog and prioritize remediation of the listed vulnerabilities [[4]](#references). BOD 26-04, issued June 10, 2026, requires federal civilian agencies to remediate KEV vulnerabilities within prescribed timeframes [[4]](#references).

### Incident 1: WannaCry and the SMBv1 vulnerabilities (May 2017)

**System and vulnerability.** On March 14, 2017, Microsoft published security bulletin MS17-010. It resolved vulnerabilities in Windows that could allow remote code execution if an attacker sent specially crafted messages to a Server Message Block 1.0 (SMBv1) server, a file-sharing component. The bulletin covers CVE-2017-0143 through CVE-2017-0148 [[11]](#references). WannaCry is widely reported to have spread using an exploit nicknamed EternalBlue that targets this SMBv1 weakness. The primary sources used here do not use that name, so this report relies on the Microsoft bulletin and the National Audit Office (NAO) for the facts that follow.

**Patch availability.** The fix was published on March 14, 2017, and the attack began on Friday May 12, 2017 [[5]](#references)[[11]](#references), which is 59 days later. NHS Digital issued critical alerts in March and April 2017 warning organizations to patch their systems to prevent WannaCry [[5]](#references).

**What happened and the reported impact (UK National Health Service).** The NAO investigated the impact on the NHS in England [[5]](#references):
- At least 81 of 236 trusts across England were affected, and a further 603 primary care and other NHS organizations, including 595 GP practices, were infected.
- NHS England identified 6,912 cancelled appointments and estimated that over 19,000 would have been cancelled in total. In five areas, patients had to travel further to accident and emergency departments.
- No NHS organization paid the ransom, but the Department of Health and Social Care did not know how much the disruption cost.
- NHS Digital believed no patient data were compromised or stolen.

**What it shows.**
- NHS Digital told the NAO that all infected organizations shared the same vulnerability, with unpatched or unsupported Windows operating systems, and could have taken relatively simple action to protect themselves [[5]](#references).
- Patching was not the only defense. The NAO noted that managing internet-facing firewalls would have guarded organizations against infection whether or not they had patched [[5]](#references).
- Before the attack, the Department had no formal mechanism to check whether local NHS organizations had complied with the alerts [[5]](#references). **Analysis:** issuing patch advice is not the same as confirming it was applied. This is a verification and accountability gap, not only a technical one.

### Incident 2: Equifax breach (2017)

**System and vulnerability.** The breach involved a vulnerability in Apache Struts, a widely used web application framework, affecting Equifax's online dispute portal. It allowed an attacker to execute commands on affected systems [[6]](#references). It is tracked as CVE-2017-5638. A House Oversight Committee staff report states the vulnerability was publicly disclosed on March 7, 2017 [[7]](#references). The U.S. Computer Emergency Readiness Team (US-CERT) notified organizations on March 8, 2017 [[6]](#references)[[7]](#references). I did not find the exact release date of the Apache fix in the primary sources used here.

**What happened.** According to GAO, Equifax stated that on March 10, 2017, unidentified individuals scanned its systems for the vulnerability. Data extraction began on May 13, 2017, and security staff detected the intrusion on July 29, 2017, after about 76 days [[6]](#references).

**Reported impact.**
- At least 145.5 million U.S. individuals had personal information accessed, according to GAO [[6]](#references).
- The FTC described the breach as affecting approximately 147 million people [[8]](#references).
- In July 2019, Equifax agreed to pay at least $575 million, and potentially up to $700 million, in a global settlement with the FTC, the Consumer Financial Protection Bureau, and 50 U.S. states and territories. The settlement resolved allegations that the company failed to take reasonable steps to secure its network [[8]](#references).

**What it shows, and why patching was not the only cause.** GAO identified four major factors from Equifax's own investigation, so the breach should not be attributed to a single missed patch [[6]](#references):

| Factor | What GAO reported |
|---|---|
| Identification | The vulnerability was not properly identified on the dispute portal when patches were being installed. The US-CERT notice went to an out-of-date recipient list, and a scan a week later did not detect the flaw. |
| Detection | An expired digital certificate, expired about 10 months before the breach, stopped a traffic inspection tool from working. |
| Segmentation | Databases were not isolated, so attackers reached additional databases. |
| Data governance | A database held unencrypted credentials, and no limits on query frequency allowed roughly 9,000 queries. |

**Analysis:** the patching failure was mainly an *asset and process* failure. Patching depends on knowing which systems run the vulnerable software and on a reliable chain of notification. The other three factors show why defense in depth matters. Patching reduces the chance of initial access, but segmentation, monitoring, and data controls limit the damage if something is missed.

## Consequences of Not Patching

### Statistics in context

| Statistic | Source, year, and what was measured |
|---|---|
| Exploitation of vulnerabilities was the initial access step in 20% of breaches, up 34% from the prior report | Verizon 2025 Data Breach Investigations Report (DBIR), which decoded 12,195 data breaches across 139 countries; measures the initial access vector in that dataset [[9]](#references) |
| Edge devices and VPNs were 22% of vulnerability exploitation targets, up from 3% in the prior report | Verizon 2025 DBIR; the share of exploitation actions in that dataset [[9]](#references) |
| About 54% of edge device and VPN vulnerabilities were fully remediated, with a median of 32 days to do so | Verizon 2025 DBIR; applies to perimeter device vulnerabilities in the dataset, not to all systems [[9]](#references) |
| At least 81 of 236 NHS trusts in England were affected by WannaCry | UK National Audit Office, 2017; one incident in one health system [[5]](#references) |

These figures describe particular datasets and incidents and should not be read as universal rates.

### How unpatched systems contribute to harm

- **Data breaches and exposure of sensitive information.** Equifax shows how an unidentified vulnerable system can become a path to personal data of at least 145.5 million people [[6]](#references). Verizon's data shows vulnerability exploitation is a common initial access route in its dataset [[9]](#references).
- **Ransomware and other malware.** WannaCry is a ransomware worm that infected organizations with unpatched or unsupported Windows systems [[5]](#references). Ransomware is malware that encrypts data and demands payment.
- **Service disruption and recovery costs.** In the NHS, appointments and operations were cancelled and some patients were diverted from emergency departments. Costs included cancelled appointments, extra IT support, and restoring data and systems, although the total was never established [[5]](#references).
- **Compliance issues and financial penalties.** The Equifax settlement of at least $575 million followed allegations that the company failed to take reasonable steps to secure its network [[8]](#references). **Analysis:** regulators and courts often judge whether an organization acted reasonably, and well-documented patching is part of that case. Patching is not the only factor in such a judgment.
- **Reputational damage and loss of customer trust.** **Analysis:** public breaches affect trust, and the Equifax settlement included credit monitoring for consumers, which shows the scale of remediation expected [[8]](#references). I did not find a reliable source quantifying customer loss from patching failures, so no figure is given.

Patching alone does not prevent every breach. Attackers also use stolen credentials, phishing, and misconfigurations. Verizon's data shows credential abuse and vulnerability exploitation as two leading initial access vectors, at 22% and 20% respectively [[9]](#references).

## Patch Management Lifecycle

NIST describes patching as a repeating, planned process in which an organization groups assets, assigns risk responses, and plans for emergency situations [[1]](#references). The five phases below follow that order.

### 1. Discovery

- **Purpose:** know what you have, so you can tell which assets a vulnerability affects.
- **Key activities:** inventory hardware, software and versions, owners, and which assets are exposed to the internet. Record which team is accountable for each asset.
- **Why an accurate inventory matters:** you cannot patch what you do not know exists. At Equifax, the vulnerable component was not identified on the dispute portal, and the notice went to an out-of-date recipient list [[6]](#references).
- **Common failure to avoid:** treating the inventory as a one-time project that goes stale, leaving shadow IT, forgotten servers, and third-party systems out.

### 2. Assessment

- **Purpose:** decide which systems are affected and which patches come first.
- **Key activities:** match vulnerabilities to your inventory, then prioritize using:
  - severity;
  - whether an exploit exists, and whether the vulnerability is listed as actively exploited, as in the KEV catalog [[4]](#references);
  - how critical the asset is;
  - whether it is exposed to the internet;
  - business impact.
- **Severity scores alone are not enough.** A score such as CVSS (the Common Vulnerability Scoring System) describes technical severity in general. It does not know whether you run the product, whether it is reachable, or whether attackers are using it. **Analysis:** a medium-severity flaw on an exposed server that is under active exploitation may deserve action before a higher-scored flaw on an isolated system.
- **Common failure to avoid:** patching in order of score alone, or treating every patch as equally urgent so nothing is prioritized.

### 3. Testing

- **Purpose:** make sure the update works and does not break business-critical functions.
- **Key activities:** test in a representative environment, check compatibility with key applications, and prepare a rollback plan. Group similar systems so one group can receive a patch first.
- **Handling urgent updates when full testing is not practical:** **Analysis:** when exploitation is active, use a shortened test on a small sample of representative systems, deploy in stages, and watch closely. Where a patch cannot be applied quickly, apply vendor workarounds as a stopgap [[4]](#references). NIST SP 800-40r4 addresses emergency mitigation and canary-style rollouts as part of planning [[1]](#references).
- **Common failure to avoid:** testing so slowly that known-exploited flaws remain open, or skipping testing entirely and causing outages.

### 4. Deployment

- **Purpose:** install approved patches across affected systems.
- **Key activities:** use staged rollouts, scheduled maintenance windows, automation where appropriate, and emergency procedures for urgent fixes. Communicate with system owners beforehand.
- **Common failure to avoid:** relying on manual processes that miss systems, or deploying everywhere at once with no way to stop if something goes wrong.

### 5. Verification

- **Purpose:** confirm the work is done and the weakness is closed.
- **Key activities:**
  - Confirm that updates installed successfully.
  - Rescan to check that affected systems are no longer vulnerable.
  - Record exceptions with an owner, a reason, a compensating control, and a deadline.
  - Report results.
- **Common failure to avoid:** assuming a deployment succeeded because the tool reported it was sent. The NAO found that before WannaCry, there was no formal mechanism to check whether local organizations had complied with patch advice [[5]](#references).

## Prioritized Best Practices

Deadlines should reflect risk, exposure, and operational needs. The steps below are ordered by priority; this ordering is the author's analysis informed by the cited guidance.

1. **Build and maintain an asset and software inventory.** List devices, operating systems, applications, versions, owners, and whether each is internet-facing. *Why:* every other step depends on it, and Equifax's failure to identify the vulnerable system shows the cost of gaps [[6]](#references).
2. **Prioritize actively exploited and internet-facing vulnerabilities.** Monitor the CISA KEV catalog and treat listed vulnerabilities as the first priority [[4]](#references). Give extra attention to VPNs, firewalls, and other edge devices. *Why:* in Verizon's 2025 dataset, edge devices and VPNs made up 22% of exploitation targets, and only about 54% of their vulnerabilities were fully remediated, with a median of 32 days [[9]](#references).
3. **Define patch deadlines based on risk.** Set target timeframes by tier, for example faster for actively exploited or internet-exposed systems and longer for isolated, low-risk ones. *Why:* NIST recommends sorting assets into maintenance groups with plans suited to their risk [[1]](#references). Federal agencies follow timeframes set under BOD 26-04 [[4]](#references). Private organizations should set their own, adjusted for operational constraints.
4. **Automate updates where appropriate.** Use patch management tooling and automatic updates for workstations and standard software. *Why:* automation reduces delay and missed systems. Keep manual review for critical servers and systems with complex dependencies.
5. **Test and use staged rollouts.** Deploy to a pilot group first, then widen. *Why:* it catches compatibility problems early and limits the blast radius of a bad update.
6. **Verify installation and track exceptions.** Rescan after deployment, and record every exception with an owner, a compensating control, and an expiry date. *Why:* verification closes the gap seen in the NHS case, where compliance was not checked [[5]](#references).
7. **Assign accountable owners and report patch status to leadership.** Name an owner for each asset group and report measures such as time to remediate for critical flaws and the number of overdue exceptions. *Why:* NIST recommends that leadership, business owners, and security and technology teams jointly create an enterprise patching strategy [[10]](#references).

## Challenges and How to Address Them

| Challenge | Why it delays patching | Ways to reduce delay or manage remaining risk |
|---|---|---|
| Legacy or unsupported systems | The vendor no longer issues fixes, or updates may break old applications | Isolate on a separate network segment, restrict access to the minimum, monitor closely, and create a funded replacement plan. CISA's KEV guidance says to remove from networks products that are end-of-life or cannot be updated [[4]](#references) |
| Downtime and availability concerns | Patching may require restarts that interrupt critical services | Use maintenance windows, redundancy or clustering so nodes can be patched one at a time, and staged rollouts |
| Testing and compatibility | Updates may break dependent applications, and test environments may not match production | Keep a representative test environment, group similar systems, test critical applications first, and keep a rollback plan [[1]](#references) |
| Limited staffing, tools, or maintenance windows | Teams cannot patch everything at once | Prioritize by exploitation and exposure, automate routine updates, and agree on standing maintenance windows with business owners |
| Systems hard to inventory or managed by third parties | Unknown or outsourced assets are not on anyone's patching list | Include patching duties and reporting in contracts, require vendors to report patch status, and use scanning to discover unknown assets |

### Compensating controls

When a system cannot be patched right away, **compensating controls** reduce the risk in the meantime. Examples include:

- network isolation or segmentation;
- restricting access to only the people and systems that need it;
- disabling unneeded services;
- extra monitoring;
- vendor-provided workarounds, which CISA describes as manual changes that protect a vulnerable system until a formal patch is released [[4]](#references).

The NAO noted that managing internet-facing firewalls would have guarded organizations against WannaCry infection [[5]](#references). That shows the value of such controls. **Analysis:** compensating controls do not replace patching indefinitely. They are temporary risk reduction and should have an owner, an expiry date, and a plan to patch or replace the system. They can also fail or be bypassed.

## Conclusion

Patch management is an ongoing risk reduction process, not a one-time task. Leaders and administrators need an accurate inventory, risk-based prioritization that puts actively exploited and internet-facing flaws first, controlled deployment, verification that fixes actually worked, and named owners who report status to leadership. WannaCry showed the cost of unapplied updates and unchecked compliance, and Equifax showed that missed identification of a vulnerable system, along with weak monitoring and segmentation, can turn a known flaw into a major breach. Patching reduces risk but does not eliminate it, so it should be combined with other controls.

## References

1. Souppaya, M. and Scarfone, K., National Institute of Standards and Technology (NIST). "Guide to Enterprise Patch Management Planning: Preventive Maintenance for Technology" (SP 800-40 Rev. 4). April 6, 2022. https://csrc.nist.gov/pubs/sp/800/40/r4/final
2. CVE Program. "Overview About the CVE Program." Undated web page. https://www.cve.org/about/overview
3. CVE Program. "CVE Process." Undated web page. https://www.cve.org/about/Process
4. Cybersecurity and Infrastructure Security Agency (CISA). "Reducing the Significant Risk of Known Exploited Vulnerabilities" (Known Exploited Vulnerabilities Catalog; updated to reference BOD 26-04, issued June 10, 2026). https://www.cisa.gov/known-exploited-vulnerabilities-catalog/reducing-significant-risk-known-exploited-vulnerabilities
5. National Audit Office (UK). "Investigation: WannaCry cyber attack and the NHS." October 27, 2017. https://www.nao.org.uk/reports/investigation-wannacry-cyber-attack-and-the-nhs/
6. U.S. Government Accountability Office. "Data Protection: Actions Taken by Equifax and Federal Agencies in Response to the 2017 Breach" (GAO-18-559). August 2018. https://www.gao.gov/assets/gao-18-559.pdf
7. U.S. House of Representatives Committee on Oversight and Government Reform, Majority Staff. "The Equifax Data Breach." December 2018. https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf
8. Federal Trade Commission. "Equifax to Pay $575 Million as Part of Settlement with FTC, CFPB, and States Related to 2017 Data Breach." July 22, 2019. https://www.ftc.gov/news-events/news/press-releases/2019/07/equifax-pay-575-million-part-settlement-ftc-cfpb-states-related-2017-data-breach
9. Verizon. "2025 Data Breach Investigations Report" (infographic of key findings). April 2025. https://www.verizon.com/business/resources/infographics/2025-dbir-infographic.pdf
10. NIST. "Final Publications on Enterprise Patch Management Released." April 6, 2022. https://www.nist.gov/news-events/news/2022/04/final-publications-enterprise-patch-management-released
11. Microsoft. "Microsoft Security Bulletin MS17-010 - Critical: Security Update for Microsoft Windows SMB Server (4013389)." March 14, 2017. https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010
