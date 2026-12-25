## Zero trust
Zero Trust challenges the outdated assumption that users or devices inside the network perimeter are inherently safe. Instead, it requires **continuous verification of identity and trustworthiness**, no matter where a user or system is located.

Every request — whether from a user or a device — must be:
- **Verified** (Is this really who/what it claims to be?)
- **Authorized** (Should this request be allowed?)
- **Monitored** (What is happening with this access?)

This approach reduces the chance of unauthorized access and lateral movement inside the network, even if an attacker gets through the perimeter.
### Network Parallel: Control Plane vs. Data Plane
Just like Zero Trust separates access control from assumptions of internal safety, modern networks separate **control** and **data** functions:

- The **Control Plane** handles **policy decisions**, access control, and coordination. It’s like the brain of the network.
- The **Data Plane** handles **the actual flow of traffic**, forwarding packets between systems.

![Pasted image 20260114193125](../../Files/Attachments/Pasted%20image%2020260114193125.png)

Key components include:
- **Policy Engine:** Makes access decisions based on defined rules and live context (e.g., SIEM alerts, user behavior, device status).
- **Policy Administrator:** Enforces the decision made by the policy engine. It delivers access tokens or instructions to the system.
- **Policy Enforcement Point (PEP):** This acts as the gatekeeper. It inspects requests, verifies permissions, and allows or blocks access based on the received instructions — much like a bouncer checking your ID at the door.


| Adaptive Identity            | Traditional identity systems grant fixed permissions. But in a Zero Trust environment, identity must adapt to context. **Adaptive Identity** adjusts access rights based on factors               | - Device type and health<br>- Location<br>- Time of access<br>- Behavior patterns                           |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Threat Scope Reduction       | A core goal of Zero Trust is to **limit the attack surface**. By minimizing what's visible and accessible, organizations reduce the number of ways attackers can enter or move through a network. | - Reducing exposed services<br>- Removing unnecessary permissions<br>- Keeping systems patched and isolated |
| Policy-Driven Access Control | Rather than relying on manual approvals or basic rules, Zero Trust promotes **automated, policy-based decisions**. It ensures consistent enforcement and reduces the risk of human error.         | - Who can access what<br>- Under what conditions<br>- With what level of trust                              |
## Trust zones in network architectures
Trust zones allow organizations to classify parts of their network based on how much trust is assigned and how strict access should be.

| Implicit Trust Zone      | A network segment where systems are assumed to trust each other without needing constant re-verification. While convenient, this model can introduce risk if not tightly controlled.                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Internal Network Zone    | This includes trusted company devices behind firewalls (e.g., domain controllers, intranet servers). Often referred to as the **LAN**. While generally secure, Zero Trust recommends treating even internal users with caution.                               |
| Demilitarized Zone (DMZ) | A buffer zone between the trusted internal network and the untrusted internet. It hosts services that need to be accessed from both sides (like web servers or VPN gateways). These systems are more exposed, so they’re isolated and more tightly monitored. |
| External Network Zone    | This is the **untrusted internet** — full of unknown users and risks. Any traffic coming from this zone must go through heavy inspection, authentication, and validation before interacting with internal resources.                                          |

## Planes, mechanisms and workflow

Many networks traditionally have a relatively open internal environment once past the firewall.
### Concept
-  Covers every device, every process, every person.
-  Assume Nothing is inherently trusted.
-  Uses multi-factor authentication, encryption, system permissions, additional firewalls, monitoring and analytics, ...etc.
### Planes of Operation
Split the network into functional planes, applies to physical, virtual, and cloud components (basically anything network).
#### Data Plane
Is the part of the device that's performing the **actual** security process, can be a switch, router, or a firewall.
-  Process the frames, packets, and network data.
-  Processing, forwarding, trunking, encrypting, NAT.
#### Control Plane
Where we manage all the actions occurring in the data plane.
-  Define policies and rules.
-  Determines how packets should be forwarded.
-  Routing tables, session tables, NAT tables.
#### Notes
Both physical switches and virtual devices (like virtual firewalls) can be segmented into data and control planes, ensuring flexible deployment across physical, virtual, and cloud environments. 
### Zero Trust Mechanisms
#### Adaptive Identity
-  Consider the source and the requested resources.
-  Multiple Risk Indicators (Relationship to the organization, Physical Location, Type of Connection, IP Address, ...etc)
#### Threat Scope Reduction
-  Decrease the number of possible entry points as much as operationally possible.
#### Policy-driven Access Control
-  Combine the Adaptive identity with a predefined set of rules.
#### Security Zones
Organize network segments into security zones based on trust levels:
- Untrusted zones (public internet)
- External zones
- Internal trusted zones (corporate offices, data centers)
Interests in **where you are coming from**, and **where you are going**.
#### Policy Enforcement Components
1. **Policy Enforcement Point (PEP):** Inspects traffic and enforces policies.
2. **Policy Decision Point (PDP):** Evaluates requests against policies, consists of:
	1. **Policy Engine:** Decides whether to grant access.
	2. **Policy Administrator:** Implements decisions by communicating with the **PEP**, providing credentials or tokens.
#### Zero Trust Workflow
1. Request originates from an untrusted zone.
2. Traffic passes through PEP.
3. PEP sends info to PDP.
4. Policy Engine evaluates request.
5. Decision sent to Policy Administrator.
6. If approved, PEP grants access.
This process ensures ongoing verification and strict access control.
