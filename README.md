<h1 align="center">Adrian Ego-Aguirre</h1>

<p align="center">
  <strong>Identity and Access Management (IAM) | Active Directory · PowerShell · RBAC</strong><br>
  CompTIA Security+ · New York
</p>

<p align="center">
  <a href="https://linkedin.com/in/adrian-ego-aguirre"><img src="https://img.shields.io/badge/LinkedIn-adrian--ego--aguirre-0A66C2?style=flat-square" alt="LinkedIn: adrian-ego-aguirre"></a>
  <a href="https://github.com/adrian-ego-aguirre/iam-portfolio"><img src="https://img.shields.io/badge/GitHub-IAM_portfolio-24292F?style=flat-square" alt="GitHub: IAM portfolio"></a>
</p>

---

> **About this portfolio**
>
> The right people should have the right access, only for as long as they need it. When that breaks down, former employees keep working accounts, and people collect access they no longer need.
>
> I build and test solutions to those problems: automated onboarding and offboarding, role-based access control, least privilege and audit-ready reporting. Every completed project includes the design decisions, the test results and the evidence behind them.
>
> *All projects are independent labs built around a fictional healthcare organization, with fictional identities.*

## Identity and Access Management projects

### Completed

| Project | What it does | Stack | Proof | Status |
| --- | --- | --- | --- | --- |
| [**1. Identity lifecycle automation**](https://github.com/adrian-ego-aguirre/iam-portfolio/tree/main/01-jml-lifecycle-automation) | Reads an HR file, then creates, changes and disables Active Directory accounts to match. Each job role gets only the access it needs, and every change is logged. | Active Directory · PowerShell · Windows Server 2025 | [18 of 18 tests passed](https://github.com/adrian-ego-aguirre/iam-portfolio/blob/main/01-jml-lifecycle-automation/docs/test-plan.md), with [screenshots](https://github.com/adrian-ego-aguirre/iam-portfolio/tree/main/01-jml-lifecycle-automation/screenshots) | ![Complete](https://img.shields.io/badge/Complete-2ea44f?style=flat-square) |

**Project 1 results**

- **Joiners:** 31 accounts created from two HR files, each with one role group
- **Movers:** 3 job or title changes processed. The two people who changed roles lost their old role's access
- **Leavers:** 2 accounts disabled with all group access removed, and a sign-in attempt refused
- **Bug found and fixed:** testing showed that new hires set up before their start date were not being asked to change their password. I applied a fix to the script and retested it.

<a href="https://github.com/adrian-ego-aguirre/iam-portfolio/tree/main/01-jml-lifecycle-automation"><img src="https://raw.githubusercontent.com/adrian-ego-aguirre/iam-portfolio/main/01-jml-lifecycle-automation/screenshots/05-day2-sync.png" alt="PowerShell output from the second HR file: one joiner, three movers, two leavers, one rejected record and one account flagged for review"></a>

*The second HR file being processed: 1 joiner, 3 movers, 2 leavers, 1 invalid record rejected and 1 unknown account flagged for review.*

### Planned next

| Project | Goal | Stack | Status |
| --- | --- | --- | --- |
| **2. Entra ID access security baseline** | Will require MFA, control sign-ins with Conditional Access, limit admin roles and set up emergency access accounts. | Entra ID · Conditional Access · MFA | ![Planned](https://img.shields.io/badge/Planned-6e7781?style=flat-square) |
| **3. Privileged access and access reviews** | Will grant admin roles only when needed, for a limited time, and review who still needs access. | Entra ID · Privileged Identity Management · Access reviews | ![Planned](https://img.shields.io/badge/Planned-6e7781?style=flat-square) |
| **4. Access audit and compliance reporting** | Will find stale and orphaned accounts, and report on privileged groups and MFA registration. | PowerShell · Active Directory · Entra ID | ![Planned](https://img.shields.io/badge/Planned-6e7781?style=flat-square) |
| **5. Single sign-on and automated provisioning** | Will connect apps to single sign-on, and create and remove app accounts automatically. | Okta · Entra ID · SAML · OIDC · SCIM | ![Planned](https://img.shields.io/badge/Planned-6e7781?style=flat-square) |

## IT support labs

| Project | What it does | Stack | Proof | Status |
| --- | --- | --- | --- | --- |
| [**osTicket 1: Installation**](https://github.com/adrian-ego-aguirre/osticket-prereqs) | Installs a help desk ticketing system on a Windows 10 web server. | Azure · IIS · PHP · MySQL | Write-up and screenshots | ![Complete](https://img.shields.io/badge/Complete-2ea44f?style=flat-square) |
| [**osTicket 2: Configuration**](https://github.com/adrian-ego-aguirre/post-install-config) | Sets up roles, departments, teams, response time targets (SLAs) and help topics. | osTicket · Azure | Write-up and screenshots | ![Complete](https://img.shields.io/badge/Complete-2ea44f?style=flat-square) |
| [**osTicket 3: Ticket lifecycle**](https://github.com/adrian-ego-aguirre/ticket-lifecycle) | Follows tickets from intake through triage, escalation and closure. | osTicket · Azure | Write-up | ![Complete](https://img.shields.io/badge/Complete-2ea44f?style=flat-square) |

## Skills

| Area | Tools and topics |
| --- | --- |
| **Identity (lab)** | Active Directory · Joiner-mover-leaver · Role-based access control · Provisioning and deprovisioning · Access reporting |
| **Automation (lab)** | PowerShell · ActiveDirectory module |
| **Systems (lab)** | Windows Server 2025 · DNS · Group Policy · VirtualBox |
| **IT support (work)** | Windows 10 and 11 · Microsoft 365 · Active Directory troubleshooting · Migrations |

## Certification

![CompTIA Security+ SY0-701](https://img.shields.io/badge/CompTIA-Security%2B_SY0--701-C8202F?style=flat-square)
