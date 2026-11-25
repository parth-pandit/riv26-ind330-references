# re:Invent 2026 - IND330-Patterns for mitigating AI-powered security threats in financial services
This repository contains take away references for the session attendees.

## Useful references

* ["Dear CEO" letter from European Central Bank (ECB)](https://www.bankingsupervision.europa.eu/press/letterstobanks/shared/pdf/2026/ssm.2026_letter_on_AI_enabled_cybersecurity_threats.en.pdf)
* [AWS Security Services Best Practices](https://aws.github.io/aws-security-services-best-practices/)
* [AWS Network Security Fundamentals](https://aws.github.io/aws-security-services-best-practices/guides/firewall-overview/)
* [AWS Security Health Improvement Program](https://aws.amazon.com/security/security-health-improvement-program/)
* [Amazon Threat Intelligence observations on how threat actors running cybercrime campaigns with ARTEX AI agents](https://aws.amazon.com/blogs/security/amazon-threat-intelligence-observes-threat-actors-running-cybercrime-campaigns-with-artex-ai-agents/)

## AWS services and recent announcements by mitigation pattern

### Outside-in

| Pattern | Service or announcement | Description |
|---|---|---|
| **Attack surface reduction** | [AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) | Inspects web requests to your applications and APIs, and blocks common exploits and bots before they reach your code. |
| | [AWS Network Firewall (active threat defense)](https://docs.aws.amazon.com/network-firewall/latest/developerguide/aws-managed-rule-groups-atd.html) | Blocks traffic to and from known attacker infrastructure, using rules that AWS updates from Amazon threat intelligence. |
| | [AWS Verified Access](https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html) | Replaces the VPN. It checks the user and device on every request to every app, which makes it hard for an attacker to move from one app to the next. |
| | [AWS Network Firewall explicit proxy and NAT Gateway association](https://aws.amazon.com/about-aws/whats-new/2026/11/network-firewall-proxy-nat-gateway/) (Announcement) | **New:** Network Firewall can now attach to a NAT Gateway and act as an explicit proxy and a transparent firewall under one central policy. This helps block data exfiltration and malware downloads from any VPC, including VPCs with overlapping IP ranges. |
| | [AWS Transform builds new networks and modernizes security groups](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-transform-new-networks/) (Announcement) | **New:** AWS Transform can now build a new AWS network from scratch, or convert your on-premises access rules into security groups for existing VPCs. It flags stale rules and recommends tighter ones along the way, so you don't carry years of old openings into AWS. |
| | [Simplified onboarding for AWS WAF Bot Control at the targeted inspection level](https://aws.amazon.com/blogs/security/introducing-simplified-onboarding-for-aws-waf-bot-control-at-the-targeted-inspection-level/) (Announcement) | **New:** You can now turn on targeted bot control, which uses machine learning to detect sophisticated and AI-powered bots, with a single setting. AWS WAF sets an action for each bot confidence level and keeps you on the latest detections. For CloudFront apps, it often adds the JavaScript SDK without code changes. |
| **Third-party software supply chain** | [Amazon Inspector SBOM export](https://docs.aws.amazon.com/inspector/latest/user/sbom-export.html) | Builds an inventory of every open-source and third-party component you run, so you can find affected apps quickly when a new CVE is published. |
| | [AWS CodeArtifact](https://docs.aws.amazon.com/codeartifact/latest/ug/package-version-age-gating.html) | Controls which packages enter your builds. It can hold back brand-new versions for a few days and stop public packages from replacing your internal ones. |
| | [AWS Artifact](https://docs.aws.amazon.com/artifact/latest/ug/what-is-aws-artifact.html) | Gives on-demand security and compliance reports for AWS and for software vendors on AWS Marketplace, so you can check a supplier before you rely on it. |
| | [AWS Security Hub SBOM inventory](https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-sbom-inventory/) (Announcement) | **New:** Security Hub now shows an organization-wide list of every software package installed on EC2, ECR images, and Lambda, built from Amazon Inspector SBOMs. When a new CVE lands, you can see which resources run the affected package. |

### Inside-out

| Pattern | Service or announcement | Description |
|---|---|---|
| **Modernization & tech-debt reduction** | [AWS Transform](https://docs.aws.amazon.com/transform/latest/launchguide/aws-transform.html) | Uses AI agents to migrate and modernize legacy workloads, such as VMware, mainframe, and .NET, which removes end-of-life software that attackers target. |
| | [Kiro](https://kiro.dev/docs/) | Reads and explains old code, then rewrites it from specs, with your security standards enforced through steering rules. |
| | [AWS serverless services](https://aws.amazon.com/serverless/) | Moves capacity planning and patching to AWS, so a whole layer of legacy maintenance is no longer yours to manage. |
| **AppSec in the AI-DLC** | [Kiro + AWS Continuum](https://docs.aws.amazon.com/securityagent/latest/userguide/code-review-ide-integration.html) | Runs STRIDE threat model reviews on your specs before code is written, scans changed code as you build, and applies fixes from inside the IDE. |
| | [AWS Continuum](https://aws.amazon.com/continuum/) | Proves in an isolated sandbox which code findings can actually be exploited, ranks them by business impact, and sends patches to developers. |
| | [Amazon Inspector code security](https://docs.aws.amazon.com/inspector/latest/user/code-security-assessments.html) | Scans your own source code, third-party dependencies, and Infrastructure as Code for vulnerabilities. |
| **Secrets management & credential hygiene** | [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html) | Removes hard-coded secrets from code and rotates them on a schedule, replacing long-lived secrets with short-lived ones. |
| | [IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html) | Manages workforce access to all your AWS accounts and apps from one place, with one point of federation to your identity provider. |
| | [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html) | Finds resources shared outside your organization, checks policies against your standards, and generates least-privilege policies from real activity. |

### Outside-in and Inside-out

| Pattern | Service or announcement | Description |
|---|---|---|
| **VulnOps program** | [Amazon Inspector](https://aws.amazon.com/inspector/features/) | Continuously scans EC2, container images, Lambda, and code repos for known CVEs, and scores each one by network reachability and exploitability. |
| | [AWS Continuum](https://aws.amazon.com/continuum/) | Takes findings from across your environment, proves which ones are exploitable, prioritizes them by business impact, and drives the fix. |
| | [AWS Systems Manager Patch Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/patch-manager.html) | Applies OS and application patches across your fleet, using one patch policy for every account and Region in your organization. |
| | [AWS Security Hub resource criticality from installed software and usage](https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-resource-criticality/) (Announcement) | **New:** Security Hub now judges how important a resource is from the software it runs and how much it is used, not only from tags and names. More exposure findings get ranked by business impact without any tagging work. |
| | [AWS Security Hub CSPM with AWS Organizations declarative policies](https://aws.amazon.com/about-aws/whats-new/2026/11/security-hub-cspm-org-policies/) (Announcement) | **New:** You can now turn on Security Hub CSPM and choose its standards and controls for every account and Region from one policy. New accounts get the baseline as soon as they are created, and accounts can't drift away from it. |
| **AI-assisted defense** | [AWS Continuum (penetration testing)](https://docs.aws.amazon.com/securityagent/latest/userguide/perform-penetration-test.html) | Runs on-demand penetration tests in hours instead of weeks, and returns proven vulnerabilities with ready-to-use fixes. |
| | [Amazon GuardDuty](https://docs.aws.amazon.com/guardduty/latest/ug/guardduty_finding-types-iam.html) | Uses machine learning to learn normal behavior for each identity and flags API activity that matches attacker techniques. |
| | [Amazon Bedrock Guardrails](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html) | Checks prompts and responses in your GenAI apps, blocks prompt attacks, and masks sensitive data such as PII. |
| **All patterns** | [Updates to the AWS Well-Architected Framework](https://aws.amazon.com/blogs/architecture/announcing-updates-to-the-aws-well-architected-framework-3/) (Announcement) | **New:** The Framework now separates organization-wide guardrails from workload practices and adds new best practices for secure coding and cyber resilience of backup data. Each best practice is now a technical check that a person or an AI agent can review. |


## References used

* [GitGuardian report for the state of secret sprawl](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026-pr)
* [herodevs.com blog on open-source vulnerabilities](https://www.herodevs.com/blog-posts/eol-package-versions-unpatchable-cve-open-source)
* [2026 Unit 42 Global Incident Response Report by Palo Alto Networks](https://www.paloaltonetworks.com/resources/research/unit-42-incident-response-report)
* [How AWS uses active defense to help protect customers from security threats](https://aws.amazon.com/blogs/security/how-aws-uses-active-defense-to-help-protect-customers-from-security-threats/)
