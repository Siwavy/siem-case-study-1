# SIEM Case Study #1 – SOC Alert Triage & Escalation

Hello, and welcome to my first SOC case study.

In this project, I take on the role of a Tier 1 SOC Analyst investigating alerts in a cloud-native environment using custom Kibana dashboards. This scenario is based on a skills assessment from Hack The Box's Security Monitoring & SIEM Fundamentals module.

I hope you're able to learn something from this breakdown, whether you're new to SOC operations or looking to improve your triage workflow.

---

##  Summary

This case study simulates a SOC environment where I triage and escalate alerts related to:

- Service account misuse
- Disabled account access attempts
- RDP abuse
- Admin activity from unauthorized endpoints
- Privilege escalation via local group modification
- SSH root login policy violations

Each alert was reviewed and analyzed using a structured investigation workflow based on real-world SOC practices.

---

## 🔍 Visualizations & My Analysis

so to begin my explanation there was 7 different scenarios/visualizations that I evaluated in this case study. Im going to explain the in order 1 by 1 so put on your listening cap. 

 Visualization 1: Failed logon attempts (All users)
 Visualization 2: Failed logon attempts (Disabled user)
 Visualization 3: Failed logon attempts (Admin users only)
 Visualization 4: RDP logon for service account
 Visualization 5: User added or removed from a local group
 Visualization 6: Admin logon not from PAW
 Visualization 7: SSH Logins

Visualization 1: Failed Logon Attempts (All Users)

In this visualization, a service account named sql-svc1 attempted to log in to a Windows system multiple times and failed.

To clarify, service accounts are automated, non-interactive accounts used to run backend services or scheduled tasks. They are not meant to be used by humans, especially not for interactive logins.

My immediate mindset was to escalate this to Tier 2/3 due to the type of account involved and the abnormal behavior. This level of activity suggests the account may have been:

Misused by an attacker
Or reprogrammed or hijacked for lateral movement or persistence
Because service accounts often hold elevated permissions and fly under the radar in normal SIEM alerting, they’re a prime target for attackers trying to move across systems without raising alarms.

Either way, this behavior is a strong red flag — and from a business and security standpoint, this needs deeper investigation. I would escalate immediately for threat hunting and containment.


Visualization 2: Failed Logon Attempts (Disabled User)

In this visualization, a disabled account (name: ****) attempted to log in to the system.

Disabled accounts should be fully decommissioned and have no access to any systems. The fact that login attempts are still occurring indicates a serious issue. My initial thought was that this could be a former employee trying to regain access — possibly out of revenge or to steal data.

However, other possibilities include:

A replay attack: where previously captured credentials or session tokens are reused by an attacker
An insider threat: someone with current access trying to manipulate or test old accounts
A system misconfiguration: where security settings failed to enforce the disabled status correctly
Regardless of intent, this activity represents a critical policy violation and a potential breach vector. Because of the sensitivity around disabled accounts being used again, this alert would be immediately escalated to Tier 2/3 for deeper investigation and forensic analysis.


Visualization 3: Failed logon attempts (Admin users only)
In visualization 3 there was a failed logon attempt from an admin account logging in from outside of a PAW or DC. A PAW is short for Priviledge Access Workstation, and DC is short for Domain Controller. A PAW is a hardened specialized device that is isolated, and used only for sensitive tasks, priviledged account access. A Domain Controller enforces security policies, manages user accounts, and maintains a centralized directory with users, different groups, and systems(like microsoft active directory).





## 🛠️ Tools & Concepts Used

- Elastic Stack (Kibana dashboards)
- Security Information & Event Management (SIEM)
- MITRE ATT&CK TTP mapping
- SOC Tier 1 escalation logic
- CIS hardening / PAW / root access policies

---

## 📁 Ethical Use

This project is based on a Hack The Box educational module. All content here reflects **my interpretation, analysis, and learning process** — no proprietary solutions or flags are included.

---

## 🔗 Connect

Feel free to explore the repo, reuse the structure, or connect with me if you're also working on SOC skills.

[LinkedIn](https://linkedin.com/in/sihonevans) • [GitHub Projects](https://github.com/siwavy)

