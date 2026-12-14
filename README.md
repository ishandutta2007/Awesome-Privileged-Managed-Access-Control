# Awesome-Privileged-Managed-Access-Control

# Top Privileged & Managed Access Control Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on PAM, Just-in-Time Access & Self-Hosted Infrastructure Access Platforms*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Privileged & Managed Access Control**. These tools secure the accounts that can change systems—admin logins, root, database owners, cloud administrator roles—by vaulting credentials, brokering sessions, and removing standing privileges so nobody holds powerful access all the time and every use leaves a record.

**Examples** include CyberArk, BeyondTrust, Delinea, StrongDM, Teleport, HashiCorp Boundary, Keeper Security, Okta Privileged Access, Saviynt, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine and mature open-source presence**, though coverage varies by PAM job. **Teleport Community Edition** provides certificate-based access to SSH, Kubernetes, databases, RDP, and web apps with session recording and RBAC—but advanced JIT approvals and SAML/OIDC beyond GitHub SSO are enterprise-gated. **HashiCorp Boundary Community** offers identity-based access to hosts and databases without bastions or VPNs, with JIT network access and credential brokering through Vault. **JumpServer** is the standout fully open-source PAM platform (GPL-3.0) covering SSH, RDP, Kubernetes, databases, and network devices with credential vaulting and full session recording. **k8s-breakglass** addresses Kubernetes-specific privilege escalation with approval workflows and time-bounded sessions. The gap versus commercial suites is endpoint privilege management (BeyondTrust's EPM) and advanced identity governance workflows—open-source PAM covers infrastructure access well, but not workstation least-privilege enforcement.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[CyberArk](https://www.cyberark.com/)**  
  The enterprise PAM benchmark, covering credential vaulting (Password Safe), session brokering (Privileged Remote Access), and endpoint privilege management. Deep identity security integration; quote-based enterprise licensing.

- **[BeyondTrust](https://www.beyondtrust.com/)**  
  Broad commercial security suite spanning Password Safe (vaulting), Privileged Remote Access (session brokering), and Endpoint Privilege Management (least-privilege enforcement on user workstations). Powerful but large; licensing is per-module and quote-based.

- **[Delinea](https://delinea.com/)**  
  PAM platform with Secret Server for credential vaulting and session management. Free Edition offers basic credential vaulting and RDP/SSH session launching without full PAM features.

- **[StrongDM](https://www.strongdm.com/)**  
  Identity-aware access platform providing unified control over servers, databases, Kubernetes, and cloud services, with entitlement visibility and just-in-time access.

- **[Teleport (Enterprise)](https://goteleport.com/)**  
  Commercial tiers add SAML/OIDC beyond GitHub SSO, JIT Access Requests & Reviews, Access Lists, Session & Identity Locks, and Okta integration—features absent from Community Edition. Self-hosted Enterprise or Teleport Cloud available.

- **[HashiCorp Boundary (HCP)](https://www.hashicorp.com/)**  
  Managed Boundary control plane with commercial features. Adds transparent sessions, multi-hop sessions, credential injection, session recording, and disaster recovery beyond Community Edition.

- **[Keeper Security](https://www.keepersecurity.com/)**  
  Password management and privileged access platform; combines credential vaulting with session recording and access controls.

- **[Okta Privileged Access](https://www.okta.com/)**  
  Privileged access management integrated into Okta's identity platform; leverages existing identity policies for just-in-time elevation and session brokering.

- **[Saviynt](https://saviynt.com/)**  
  Identity governance and administration platform with privileged access management capabilities; focuses on entitlement visibility and access certification.

## Open-Source GitHub Projects

- **[JumpServer](https://github.com/jumpserver/jumpserver)**  
  The most complete fully open-source PAM platform (GPL-3.0, 30,000+ GitHub stars, 500,000+ deployments). Covers **SSH, RDP, Kubernetes, databases, websites, RemoteApp, and VirtualApp** with credential vaulting, full session recording, and audit in a single self-hosted platform. Docker deployment in ~30 minutes; 100% self-hosted so credentials, recordings, and audit logs stay on your infrastructure. **Limitation**: Endpoint privilege management on user laptops is outside JumpServer's scope. **Best for**: organizations wanting infrastructure PAM (servers, databases, K8s, network devices) with full data sovereignty.

- **[Teleport Community Edition](https://github.com/gravitational/teleport)**  
  Open-source (AGPL-3.0 for core, Apache-2.0 for API module) infrastructure access platform. Provides **certificate-based access with automatic expiration** to SSH, Kubernetes, databases, RDP, web apps, and cloud APIs—replacing static keys and shared passwords. Includes **RBAC, per-session MFA, session recording and replay**, and agentless OpenSSH integration. **Community limitations**: JIT access requests only via CLI (no approval workflows), GitHub SSO only (no SAML/OIDC), no device trust, no session sharing/moderation, no access reviews. **Best for**: teams wanting certificate-based infrastructure access with audit trails, accepting enterprise gating for governance features.

- **[HashiCorp Boundary Community Edition](https://github.com/hashicorp/boundary)**  
  Open-source (MPL-2.0) identity-aware proxy for least-privileged access to hosts and critical systems without distributing credentials, configuring firewalls, or exposing private networks. **Community features**: JIT credential access via Vault, JIT network access for TCP/SSH/HTTPS/RDS/K8s/databases, SSO via OIDC and LDAP, identity provider managed groups, Terraform support, credential brokering, automated target discovery, and audit logs/streaming. **Community limitations**: No transparent sessions, multi-hop sessions, credential injection, session recording, or disaster recovery—all require HCP Standard/Plus or Enterprise. **Best for**: teams wanting identity-based host access with Vault integration, accepting that session recording is commercial-only.

- **[k8s-breakglass](https://github.com/telekom/k8s-breakglass)**  
  Kubernetes-specific privilege escalation system (v0.1.0-beta.29) with **request-approval workflow** and real-time authorization webhook for immediate RBAC enforcement. Features **time-bounded access** (sessions expire automatically), full audit trail, audit sinks (Kafka/webhook/log/K8s audit), OIDC/JWT authentication, and multi-cluster hub-and-spoke management. Custom resources define escalations, sessions, deny policies, and identity providers. **Best for**: Kubernetes clusters needing auditable temporary privilege elevation without standing admin access.

### Additional Strong Open-Source Options

- **Infisical Privileged Access** — Core platform is MIT licensed and free to self-host; adds access requests, approval workflows, and session recording. Pro tier at $20/user/month (up to 50 resources, 30-day session retention). **Best for**: teams wanting a lightweight PAM layer alongside secrets management.
- **HashiCorp Vault (Community)** — Credential vaulting with dynamic secrets, RBAC via policy engines, and MFA. Not a session broker itself—pairs with Boundary or Teleport for brokered access. **Best for**: machine-to-machine secret management and dynamic credential generation.

**Frameworks for building custom systems**: For **full infrastructure PAM with session recording**, **JumpServer** is the most complete open-source option—SSH, RDP, K8s, databases, and network devices in one self-hosted platform. For **certificate-based access with audit trails**, **Teleport Community** replaces static keys with short-lived certificates across SSH, Kubernetes, and databases, accepting enterprise gating for JIT approvals and SAML. For **identity-based host access with Vault integration**, **Boundary Community** provides JIT network access and credential brokering, with session recording requiring commercial tiers. For **Kubernetes-specific breakglass access**, **k8s-breakglass** enforces approval workflows and time-bounded RBAC elevation. None of these provide endpoint privilege management (BeyondTrust EPM) or the full identity governance workflows of Saviynt/Okta Privileged Access.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **PAM is three jobs that tools combine differently**: Vaulting credentials, brokering sessions, and removing standing privileges (JIT). Teleport and Boundary are primarily **session brokers** with certificate-based access; Vault is a **credential vault**; JumpServer combines vaulting, brokering, and session recording. Choose based on the job that hurts most.
- **Open-source PAM has significant gating**: Teleport Community supports only GitHub SSO and CLI-only role requests; SAML/OIDC, approval workflows, device trust, and access reviews are Enterprise-only. Boundary Community lacks session recording, multi-hop sessions, and credential injection—all commercial. JumpServer is the exception: it includes session recording and full protocol coverage in its open-source edition.
- **Endpoint privilege management is not covered by open-source PAM**: BeyondTrust's EPM enforces least-privilege on user workstations; JumpServer explicitly excludes this scope. Organizations needing workstation privilege control must look to commercial EPM or separate tooling.
- **Self-hosting requires operational ownership**: Server management, backups, security patching, and database maintenance are your responsibility. JumpServer deploys via Docker in ~30 minutes, but production operations still require attention.
- **Licensing varies**: JumpServer is GPL-3.0; Teleport core is AGPL-3.0 with Apache-2.0 API module; Boundary is MPL-2.0; Infisical core is MIT. AGPL may have implications for hosted service distribution.

---

**Made for security engineers, platform teams, and IT administrators evaluating privileged access management infrastructure.**  
Let's make PAM choices more open, edition-aware, and honestly scoped.
