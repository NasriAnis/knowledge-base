## Deception and Disruption Technology
these tools are designed not just to block attackers, but to confuse, slow down, and study them.

This approach shifts the advantage back to the defenders by creating traps and decoys that expose malicious activity, reveal attacker behavior, and protect real systems. Let’s take a closer look at the most common deception techniques used today.

##### **Honeypot**
A **honeypot** is a decoy system or application that mimics a real service but is isolated from the main environment. It’s intentionally left vulnerable to attract attackers.  
Security teams use honeypots to:

- Observe attack methods in real time
- Distract attackers from real assets
- Collect intelligence to strengthen defenses

For example, a fake website or server may be created to lure hackers away from the real production environment.

##### **Honeynet**
A **honeynet** is an extended version of a honeypot — a group of interconnected decoys designed to simulate an entire network.  
It provides a more realistic environment and:

- Helps researchers analyze complex attacks
- Creates confusion for attackers
- Keeps threats occupied while alerting security teams  

Think of it as a fake neighborhood that attackers think is real — while the real systems remain hidden and protected.

##### **Honeyfile**
A **honeyfile** is a fake but convincing file — often placed where an attacker is likely to look (like a desktop folder or shared drive).  
Example: A file named passwords.xlsx that contains no real data but triggers an alert when opened.

This simple trick helps:

- Detect unauthorized access
- Pinpoint an intruder’s location
- Signal a potential breach early  
##### **Honeytoken**

A **honeytoken** is a piece of fake data designed to look valuable — like a fake database record, API key, or internal credential.

When an attacker tries to use it:

- The system triggers an alert
- The source of the activity can be traced
- Investigators gain insight into where and how the attack is happening

Honeytokens can be used to monitor insider threats as well as external attackers.

##### **Fake Information**
Sometimes deception goes beyond files and tokens. Organizations may return **intentionally false data** to confuse attackers or block further reconnaissance.

Two examples include:
- **DNS Sinkholes:** When a malicious domain is requested, the DNS server redirects the request to a controlled or fake address (instead of the real target), stopping malware from connecting to command-and-control servers.  

- **Fake Telemetry:** Attackers who think they’re extracting data may actually be receiving fake logs, false system information, or useless telemetry, leading them in the wrong direction.

## More honeytoken examples

- Fake API credentials placed on public cloud shares
- Fictitious email addresses that are monitored for appearance online
- Database records, browser cookies, or embedded pixels on web pages
