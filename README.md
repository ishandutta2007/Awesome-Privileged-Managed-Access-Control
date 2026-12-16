# Awesome-Privileged-Managed-Access-Control

## Top Privileged & Managed Access Control Ecosystem

![Awesome Privileged & Managed Access Control Banner](assets/banner.svg)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Privileged-Managed-Access-Control?style=flat-square&logo=github&label=Stars" alt="Stars"/>
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Privileged-Managed-Access-Control?style=flat-square&logo=github&label=Forks" alt="Forks"/>
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Privileged-Managed-Access-Control?style=flat-square&logo=github&label=Issues" alt="Issues"/>
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Privileged-Managed-Access-Control?style=flat-square&logo=github&label=License" alt="License"/>
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Privileged-Managed-Access-Control?style=flat-square&logo=github&label=Last%20Commit" alt="Last Commit"/>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on PAM, Just-in-Time Access & Self-Hosted Infrastructure Access Platforms*  

**Last updated: December 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Privileged & Managed Access Control**. These tools secure the accounts that can change systems—admin logins, root, database owners, cloud administrator roles—by vaulting credentials, brokering sessions, and removing standing privileges so nobody holds powerful access all the time and every use leaves a record.

---

## 📊 Sector Overview & Market Dynamics

The **Privileged Access Management (PAM)** market is estimated at **$3.8–4.5B (2024)**, projected to reach **$8–10B by 2029** (CAGR ~18–20%). The sector is **moderately concentrated**—the top 3 vendors (CyberArk, BeyondTrust, Delinea) capture ~45–50% of enterprise spend, but a long tail of specialized players (StrongDM, Teleport, Boundary, Keeper, Okta, Saviynt) and a vibrant open-source ecosystem (JumpServer, Teleport CE, Boundary CE, Infisical) keep the market competitive. Cloud-native infrastructure access (K8s, databases, SSH) is the fastest-growing segment, driving both commercial innovation and open-source adoption.

---

## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)
- [Support](#support)

---

## 🏢 SaaS/Hosted Platforms

Sorted by **company valuation/revenue (descending)**. Pricing reflects **starting tier** for PAM capabilities (not base password manager tiers). Free tier limits reflect **permanent free plans** or **trial duration + limits**.

| # | Product | Company Size (Valuation/Revenue) | Starting Price (PAM Tier) | Free Tier / Trial Limits | Key Capabilities |
|---|---------|----------------------------------|---------------------------|--------------------------|------------------|
| 1 | **[CyberArk](https://www.cyberark.com/)** | $5.2B market cap (NASDAQ: CYBR); ~$650M ARR (2024) | **$15,000–25,000/year** (min 25 users, Password Safe + PRA) | **30-day trial** (full features, up to 10 users, 50 privileged accounts); No permanent free tier | Credential vaulting (Password Safe), session brokering (PRA), endpoint privilege management (EPM), JIT access, cloud PAM, identity security integration |
| 2 | **[BeyondTrust](https://www.beyondtrust.com/)** | ~$4.5B valuation (private, TA Associates); ~$500M+ ARR | **$12,000–18,000/year** (Password Safe + PRA, min 20 users) | **30-day trial** (full suite, 10 users, 25 endpoints); No permanent free tier | Password Safe, Privileged Remote Access, Endpoint Privilege Management (EPM), Cloud PAM, DevOps secrets, JIT elevation |
| 3 | **[Delinea](https://delinea.com/)** (formerly Thycotic+Centrify) | ~$2.8B valuation (private, TPG); ~$300M ARR | **$8,000–12,000/year** (Secret Server Premium, min 10 users) | **Free Edition**: Up to **5 users, 50 secrets, 10 privileged accounts** (no session recording, no JIT workflows) | Secret Server (vaulting), Privilege Manager (EPM), Cloud Suite, JIT access, session recording, DevOps secrets |
| 4 | **[Okta Privileged Access](https://www.okta.com/)** | $13.5B market cap (NASDAQ: OKTA); ~$2.3B ARR (FY2024) | **$12/user/month** (add-on to Okta Workforce Identity, min 50 users) | **30-day trial** (full PAM features); Requires Okta Workforce Identity base license | JIT elevation, session brokering, credential vaulting, integrated with Okta IGA/SSO/MFA, cloud infrastructure access |
| 5 | **[Saviynt](https://saviynt.com/)** | ~$1.3B valuation (private, 2023); ~$200M ARR | **$15,000–25,000/year** (PAM module, min 500 identities) | **30-day trial** (PAM + IGA); No permanent free tier | Identity governance (IGA) + PAM, cloud PAM, JIT access, entitlement visibility, access certification, risk-based governance |
| 6 | **[Keeper Security](https://www.keepersecurity.com/)** | ~$1.5B valuation (private, 2023); ~$150M ARR | **$3.75/user/month** (Business Plus, min 5 users) + **$2/user/mo PAM add-on** | **Free tier**: **1 user, unlimited passwords, 2FA, 1 GB vault** (no PAM, no sharing); **14-day trial** for Business | Password vaulting, Secrets Manager, PAM add-on (session recording, JIT, privileged connections), BreachWatch |
| 7 | **[StrongDM](https://www.strongdm.com/)** | ~$800M valuation (2023 Series B); ~$50M ARR | **$50/user/month** (min 10 users, annual) | **14-day trial** (full features, unlimited resources); No permanent free tier | Unified access to servers, DBs, K8s, cloud; JIT access, entitlement visibility, session replay, credential-less auth |
| 8 | **[Teleport Enterprise](https://goteleport.com/)** | ~$1.1B valuation (2023 Series C); ~$60M ARR | **$15/user/month** (Team, min 10 users) / **$30/user/month** (Enterprise) | **Community Edition** (AGPL): **Free forever**, unlimited users, SSH/K8s/DB/RDP/Web, RBAC, session recording, GitHub SSO only | Certificate-based access, JIT requests (CLI only in CE), SAML/OIDC (Ent), device trust (Ent), access reviews (Ent), session locks |
| 9 | **[HashiCorp Boundary (HCP)](https://www.hashicorp.com/)** | $5.2B market cap (NASDAQ: HCP); ~$600M ARR (2024) | **$0.03/hour/controller** (HCP Standard) + **$0.15/hour/worker**; ~$500/mo typical | **Community Edition (MPL-2.0)**: **Free forever**, self-hosted, JIT network/credential access, OIDC/LDAP, Terraform; **No session recording** | Identity-based proxy, JIT network access, credential brokering via Vault, SSO, Terraform, automated discovery; Session recording = HCP only |

---

## 💻 Open-Source GitHub Projects

Sorted by **GitHub_Stars (descending)**. Each badge links to the repo's stargazers page.

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[Infisical](https://github.com/Infisical/infisical)** | [![Infisical Stars](https://img.shields.io/github/stars/Infisical/infisical?style=social&label=Stars&color=white)](https://github.com/Infisical/infisical/stargazers) **34,095** | MIT (core) | Open-source platform for secrets, certificates, access, and AI Agents. Adds **Privileged Access** with access requests, approval workflows, session recording. Pro: $20/user/mo (50 resources, 30-day retention). Best for: lightweight PAM + secrets management. |
| **[JumpServer](https://github.com/jumpserver/jumpserver)** | [![JumpServer Stars](https://img.shields.io/github/stars/jumpserver/jumpserver?style=social&label=Stars&color=white)](https://github.com/jumpserver/jumpserver/stargazers) **32,134** | GPL-3.0 | Most complete fully open-source PAM platform (500K+ deployments). Covers **SSH, RDP, K8s, databases, websites, RemoteApp, VirtualApp** with credential vaulting, full session recording, audit. Docker deploy ~30 min. 100% self-hosted. Limitation: No endpoint privilege management. Best for: infrastructure PAM with full data sovereignty. |
| **[Teleport Community Edition](https://github.com/gravitational/teleport)** | [![Teleport Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&label=Stars&color=white)](https://github.com/gravitational/teleport/stargazers) **21,199** | AGPL-3.0 (core), Apache-2.0 (API) | Certificate-based access with auto-expiration to **SSH, K8s, databases, RDP, web apps, cloud APIs**. RBAC, per-session MFA, session recording/replay, agentless OpenSSH. CE limits: JIT via CLI only, GitHub SSO only, no device trust, no access reviews. Best for: cert-based infra access with audit trails. |
| **[Pomerium](https://github.com/pomerium/pomerium)** | [![Pomerium Stars](https://img.shields.io/github/stars/pomerium/pomerium?style=social&label=Stars&color=white)](https://github.com/pomerium/pomerium/stargazers) **5,142** | Apache-2.0 | Identity and context-aware access proxy (BeyondCorp/Zero Trust). Secures HTTP/gRPC/TCP services with identity-aware policies, mTLS, JWT/OIDC verification, device trust. Not a full PAM (no session recording/vaulting), but excellent for **application-layer access**. Best for: zero-trust app access, HTTP/grpc services. |
| **[HashiCorp Boundary Community](https://github.com/hashicorp/boundary)** | [![Boundary Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&label=Stars&color=white)](https://github.com/hashicorp/boundary/stargazers) **4,058** | MPL-2.0 | Identity-aware proxy for least-privileged host access without VPNs/bastions. CE features: JIT credential access via Vault, JIT network access (TCP/SSH/HTTPS/RDS/K8s/DBs), SSO (OIDC/LDAP), Terraform, credential brokering, audit logs. CE limits: No transparent sessions, multi-hop, credential injection, session recording, DR. Best for: identity-based host access with Vault integration. |
| **[k8s-breakglass](https://github.com/telekom/k8s-breakglass)** | [![k8s-breakglass Stars](https://img.shields.io/github/stars/telekom/k8s-breakglass?style=social&label=Stars&color=white)](https://github.com/telekom/k8s-breakglass/stargazers) **36** | Apache-2.0 | Kubernetes-specific privilege escalation with **request-approval workflow**, real-time authz webhook, time-bounded sessions, full audit trail (Kafka/webhook/log/K8s audit), OIDC/JWT, multi-cluster hub-spoke. Best for: K8s clusters needing auditable temporary privilege elevation. |

### Additional Strong Open-Source Options

- **HashiCorp Vault (Community)** — Credential vaulting with dynamic secrets, RBAC via policies, MFA. Not a session broker—pairs with Boundary/Teleport for brokered access. Best for: machine-to-machine secrets, dynamic credentials.
- **Keeper Secrets Manager** ([Keeper-Security/secrets-manager](https://github.com/Keeper-Security/secrets-manager)) ⭐ **121** — Cloud-based zero-knowledge secrets platform with auto-rotation, CI/CD integrations. MIT licensed.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing (SaaS), free tier/trial details, company size, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo ⭐ if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **PAM is three jobs that tools combine differently**: Vaulting credentials, brokering sessions, and removing standing privileges (JIT). Teleport and Boundary are primarily **session brokers** with certificate-based access; Vault is a **credential vault**; JumpServer combines vaulting, brokering, and session recording. Choose based on the job that hurts most.
- **Open-source PAM has significant gating**: Teleport Community supports only GitHub SSO and CLI-only role requests; SAML/OIDC, approval workflows, device trust, and access reviews are Enterprise-only. Boundary Community lacks session recording, multi-hop sessions, and credential injection—all commercial. JumpServer is the exception: it includes session recording and full protocol coverage in its open-source edition.
- **Endpoint privilege management is not covered by open-source PAM**: BeyondTrust's EPM enforces least-privilege on user workstations; JumpServer explicitly excludes this scope. Organizations needing workstation privilege control must look to commercial EPM or separate tooling.
- **Self-hosting requires operational ownership**: Server management, backups, security patching, and database maintenance are your responsibility. JumpServer deploys via Docker in ~30 minutes, but production operations still require attention.
- **Licensing varies**: JumpServer is GPL-3.0; Teleport core is AGPL-3.0 with Apache-2.0 API module; Boundary is MPL-2.0; Infisical core is MIT. AGPL may have implications for hosted service distribution.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Privileged-Managed-Access-Control&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Privileged-Managed-Access-Control&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Privileged-Managed-Access-Control&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Privileged-Managed-Access-Control&type=date&legend=top-left)

---

## ❤️ Support

Thank you for using **Awesome-Privileged-Managed-Access-Control**! If this list helped you evaluate PAM solutions, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your team and network
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this list current, honest, and useful for security engineers, platform teams, and IT administrators everywhere.

---

**Made for security engineers, platform teams, and IT administrators evaluating privileged access management infrastructure.**  

Let's make PAM choices more open, edition-aware, and honestly scoped.
