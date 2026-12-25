## What PKI is

**PKI** refers to the:
-  Policies
-  Procedures
-  Hardware
-  Software
-  People
that are related to managing digital certificates

In the architecture of modern digital security, **Digital Certificates** and **Certificate Authorities (CAs)** function as the "passport" and the "issuing government" of the internet. A digital certificate is an electronic file—specifically following the **X.509** standard—that uses public-key cryptography to bind an identity (like a website, person, or device) to a specific public key. Its primary job is to provide **authentication**, ensuring that when you connect to "bank.com," you are actually talking to the bank and not an imposter.
## The Certificate Authority (CA)
A **Certificate Authority** is a mutually trusted third party that validates the identity of entities and issues their certificates. They are the backbone of the **Public Key Infrastructure (PKI)**.

CAs don't work in isolation; they operate in a "Chain of Trust":
- **Root CA:** The ultimate source of trust. Their certificates are "self-signed" and come pre-installed in your Ubuntu trust store or your web browser. Because they are so powerful, Root CAs are kept offline in high-security vaults.
- **Intermediate CA:** These act as the "middlemen." The Root CA signs an Intermediate CA's certificate, which then signs the end-user certificates. This layering protects the Root CA; if an Intermediate CA is compromised, it can be revoked without needing to replace the Root CA.
- **Leaf Certificate:** The final certificate installed on a website or device.
## Types of Digital Certificates
Certificates are categorized both by **what they secure** and **how much they are vetted**.
### 1. By Purpose
- **SSL/TLS Certificates:** Used for securing websites (HTTPS).
- **S/MIME Certificates:** Used for signing and encrypting emails to prove the sender's identity.
- **Code Signing Certificates:** Used by software developers to sign applications, ensuring the code hasn't been tampered with since it was signed.
- **Client Certificates:** Used by users to authenticate themselves to a server (e.g., accessing a high-security corporate database without a password)
### 2. By Validation Level (Vetting)
- **Domain Validation (DV):** The CA only checks that you own the domain. These are often automated (like **Let's Encrypt**) and issued in minutes.
- **Organization Validation (OV):** The CA manually verifies the legal existence and physical address of the company.
- **Extended Validation (EV):** The highest level of vetting. The CA performs a deep background check on the organization. While the "green bar" in browsers has mostly disappeared, the certificate details still show rigorous identity proofing.

## Contents, creation and revocation

Digital certificates are electronic IDs stored in files, containing:
-  Public Key: for encryption and signature verification
-  Digital Signature: confirms authenticity and integrity
-  Metadata: serial number, issuer, subject, etc.

They establish trust by verifying identities and enabling secure communication.

### The Role of Trust
Trust is key in IT security, especially for access control. Certificates link entities to their public keys, backed by trusted authorities.

Trust is built through:
-  Digital signing by a Certificate Authority (CA)
-  Web of trust models with mutual signing
-  Internal CAs within organizations

### Certificate Authorities & Trust Models
A CA is a trusted third party that issues and signs certificates, verifying identities. Trust is established via:
-  Validation by the CA
-  Digital signatures on certificates
-  Inclusion of CA certificates in browsers and OS

Alternatively, a web of trust allows decentralized signing among users.
### Creating & Validating Certificates
Steps include:
1. Generate key pair
2. Create CSR with identity info and public key
3. Submit CSR to CA
4. CA verifies and signs the certificate
5. Install the certificate

>This process ensures trust through CA validation.
### Internal CAs

Organizations can set up internal CAs with tools like Windows Certificate Services or OpenCA, reducing reliance on external CAs. They involve:
-  Installing CA software
-  Distributing the root certificate
-  Signing internal certificates

>Trust depends on the internal CA's root certificate being trusted.
### Certificate Details & Extensions

Certificates include:
-  Serial Number & Version
-  Signature Algorithm
-  Issuer & Subject
-  Public Key
-  Subject Alternative Name (SAN): supports multiple domains, including wildcards (e.g., *.domain.com)

>SANs simplify managing multiple domains with one certificate.
### Revocation & Management

Certificates are revoked if:
-  Servers are decommissioned
-  Keys are compromised
-  Vulnerabilities are found (e.g., Heartbleed)

Revocation is managed via:
-  CRL: list of revoked certificates
-  OCSP: real-time status checking

>OCSP allows browsers to verify certificate status during SSL handshakes.
### Revocation Protocols

OCSP is still on the exam, but it is being phased out in practice: Let's Encrypt shut down its OCSP service in 2025, and browsers increasingly rely on CRLs. It involves:
-  Embedding OCSP responses (stapling)
-  Querying OCSP responders directly

>This helps prevent use of revoked certificates. Some older systems may lack OCSP support.

## Certificate revocation list (CRL)

A Certificate Revocation List (CRL) is ==a digitally signed, time-stamped list issued by a Certificate Authority (CA) containing revoked digital certificates that should no longer be trusted==. It acts as a "blacklist" to identify invalid certificates before their expiration date due to key compromise, CA issues, or misrepresentation. Clients check CRLs during SSL/TLS handshake to verify certificate validity.
