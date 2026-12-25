## Encryption application


| Full-Disk Encryption (FDE)         | - Encrypts the entire storage device (HDD or SSD).<br>- Prevents data access without the correct key, even if the drive is physically stolen.<br>- Often enhanced using **TPM** for key protection.<br>- **Self-encrypting drives (Opal standard)** and tools like **VeraCrypt** offer robust disk-level protection. |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| File Encryption                    | - Encrypts individual files (e.g., Word docs, images).<br>- Only users with the correct key or profile can open them.<br>- Example: **Windows EFS (Encrypted File System)** — stores keys in user profiles.                                                                                                          |
| Volume Encryption                  | - Encrypts an entire partition or logical volume (not the full disk).<br>- **BitLocker** combined with **TPM** is a common implementation in Windows environments.<br>- Protects against data theft if a drive is removed and connected to another machine.                                                          |
| Database Encryption                | - Applies encryption to entire databases or specific fields.<br>- Protects sensitive records like financial data or customer PII.<br>- Supports compliance with data protection laws like GDPR or HIPAA.                                                                                                             |
| Record-Level Encryption            | - Encrypts individual records within a database.<br>- Each record may use its own key — increasing granularity and control.<br>- Useful for high-security systems like financial apps, healthcare platforms, or classified data repositories.                                                                        |
| Transport/Communication Encryption | - Protects data **in motion** (e.g., between client and server).<br>- **TLS (Transport Layer Security)** is the most common protocol, replacing SSL.<br>    - Used in **HTTPS**, **VPNs**, **email**, **VoIP**, and more.<br>- Ensures secure sessions by encrypting traffic and validating server identity.         |

## Data states, databases and key lengths

### Data at Rest
-  SSDs, HDDs, USB Drives, ... are considered **data at rest**
-  **Full Disk and Volume/Partition Encryption**: BitLocker, FileVault, ...
-  **File Encryption**: EFS (Encrypting File System) on NTFS, and other 3rd party tools...
### Database Encryption
-  **Transparent Encryption**: Encrypt **all** database information with a symmetric key.
-  Record-Level Encryption:
	-  Encrypt individual columns to reduce complexity.
	-  use separate symmetric keys for each column.
### Transport Encryption
-  Browsers generally use encrypted `HTTPs`
-  For secure remote access or connection between different sites, we use a VPN:
	-  Client based VPN using SSL/TLS.
	-  Site-to-Site VPN using IPsec.
### Key Lengths
-  Larger Keys tend to be more secure.
-  For symmetric Encryption, 128-bit keys or larger.
-  For asymmetric: Larger keys than symmetric, can go up to 3072-bits or more, depends on complex calculations of prime numbers.
### Key Stretching/Strengthening
Making a key secure by randomizing it even further (hashing it again and again, ...)
