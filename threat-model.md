# CTS Threat Model: attack paths, trust boundaries and mitigations

Secure Cargo Tracking and Monitoring for Small and Mid-Sized Freight Operators. Open reference architecture, draft v0.3.

Methods: STRIDE, OWASP ASVS and API Top 10, NIST CSF 2.0, LINDDUN.

Text version of `CTS_Threat_Model.jpg`.

**Legend:** AP = attack point or attacker (numbered). TB = trust boundary. Security controls are the mitigations shown in green in the diagram. Attack paths run from Zone 0 toward the components they target.

---

## 1. Trust zones

### Zone 0: Untrusted
Internet, devices, attackers.

- **Attackers:** Fake carrier (AP1), Phisher (AP3), Rooted device (AP4), QR cloner (AP2), Botnet (AP6).
- **Client components:** Web portals (dispatcher, shipper, receiver, admin), Driver app (pickup, trip, GPS), Scanner app (camera QR scan and GPS).
- **Attack paths:** Fake carrier and Phisher target the web portals. Rooted device targets the driver app. QR cloner targets the scanner app. Botnet attacks the public edge directly.

### Zone 1: Edge / DMZ
Semi-trusted: filter and authenticate.

- **WAF and DDoS shield:** TLS 1.3, mutual TLS for devices.
- **API gateway:** Schema and size checks, per-company rate limits.
- **Authentication (AP3):** MFA (not SMS-only), device binding, short-lived tokens.
- **Authorization:** Role and object-level checks, tenant isolation.
- **Rate limits and bot control (AP6):** Protects login, scan and tracking endpoints.

### Zone 2: Application
Trusted private network.

- **Service guard:** Permissions and tenant re-checked in every service.
- **Shipment and cargo:** Loads, items, E-Bill.
- **Assignment and trip:** Carrier, driver, route.
- **Driver and vehicle (AP1):** Registration, carrier vetting.
- **GPS tracking (AP4):** Location feed, spoof detection.
- **Reports and audit:** QR-coded reports.
- **Notifications:** Alerts, SMS, email.
- **Security and verification engine (AP2):** Every scan is checked in this order:
  1. Verify the signature first.
  2. Check expiry, nonce and single use.
  3. Bind load, vehicle, driver, checkpoint.
  4. Flag duplicate scans, odd travel or time.
  5. Tamper alert and automatic hold.

### Zone 3: Data
Restricted.

- **Malicious insider (AP5):** Bypasses the services.
- **Data access layer (AP5):** Least-privilege service accounts, parameterized queries, no direct database logins.
- **Shipment and cargo DB:** Encrypted at rest.
- **User and company DB:** Driver personal data encrypted.
- **GPS and location DB:** One company per tenant.
- **QR verification logs:** Every scan, who and where.
- **Audit log:** Append-only, hash-chained.

### Zone 4: Management and secrets
Privileged.

- **CI/CD pipeline (AP8):** SAST, DAST, dependency scan, SBOM, signed releases.
- **Secrets and admin access:** Vault, admin MFA, break-glass accounts.
- **Backup, recovery, HA:** Offline checkpoint mode, tested restores, failover.
- **SIEM and alerting:** Central logs, alert rules, incident response. Receives logs from the data zone.
- **KMS or HSM (AP7):** Signing keys, rotation, revocation list. Sign only, no export. The verification engine makes sign and verify calls only; the private key never leaves the KMS or HSM.

---

## 2. Trust boundaries

| ID | Boundary | Controls at the boundary |
|----|----------|--------------------------|
| TB1 | Internet to edge (Zone 0 to Zone 1) | TLS 1.3, mutual TLS for devices, WAF |
| TB2 | Edge to application (Zone 1 to Zone 2) | Authentication, authorization, input validation |
| TB3 | Application to data (Zone 2 to Zone 3) | Data access layer, least privilege, encryption |
| TB4 | Management plane (Zone 3 and Zone 4) | KMS or HSM, SIEM, CI/CD, restricted admin access |

---

## 3. Attack scenario register

Risk ratings are indicative (likelihood x impact) and must be validated for each deployment.

### AP1: Fictitious pickup and identity fraud

- **Attack:** A fraudster registers a fake carrier with forged authority papers, gets loads assigned, and sends a driver to collect the cargo.
- **Weak component:** Carrier onboarding: web portals, driver and vehicle registration, assignment.
- **Impact:** Direct cargo theft, shipper liability, loss of customer trust.
- **Risk:** CRITICAL -> MEDIUM
- **Mitigation:** Carrier and broker vetting (identity, authority, insurance). Driver, vehicle and load must match, with photo and ID capture at pickup. One live E-Bill per load.
- **Standards:** ASVS: business logic. NIST CSF: GV.SC, PR.AA.

### AP2: QR cloning and replay

- **Attack:** A thief photographs or copies a QR code from a bill, prints forged paperwork and presents it at pickup or at a checkpoint.
- **Weak component:** QR codes, scanner app, verification engine.
- **Impact:** Forged cargo release, false verified status, undetected diversion.
- **Risk:** CRITICAL -> LOW
- **Mitigation:** Signed QR (Ed25519) checked first. Short expiry. Nonce and single use. Bound to load, vehicle, driver and checkpoint. Revocation list.
- **Standards:** ASVS: cryptography. API2, NIST CSF: PR.DS.

### AP3: Account takeover

- **Attack:** Phishing or a SIM swap captures a dispatcher login. The attacker reassigns vehicles and edits consignments and E-Bills.
- **Weak component:** Web portals, identity provider, role-based access.
- **Impact:** Unauthorized load reassignment, cross-customer data exposure.
- **Risk:** HIGH -> LOW
- **Mitigation:** Phishing-resistant MFA (not SMS-only). Device binding. Short-lived tokens. Object-level and tenant checks in every service. Login anomaly alerts.
- **Standards:** ASVS: authentication, access control. API1, API2, API5, NIST CSF: PR.AA.

### AP4: Rooted device and GPS spoofing

- **Attack:** A rooted phone with a mock-location app and a tampered offline cache fakes position and scan results.
- **Weak component:** Driver app, scanner app, GPS tracking service.
- **Impact:** False proof of delivery or checkpoint, hidden route diversion.
- **Risk:** HIGH -> MEDIUM
- **Mitigation:** App attestation. Root detection. Certificate pinning. Encrypted, signed offline cache. Impossible-travel and geofence checks. Seal number and photo evidence.
- **Standards:** ASVS: configuration, data protection. NIST CSF: DE.CM.

### AP5: Insider tampering

- **Attack:** A malicious insider bypasses the services, writes straight to the database, alters records and erases the trail.
- **Weak component:** Data access layer, shipment database, audit log.
- **Impact:** Falsified records, lost evidence, legal and regulatory exposure.
- **Risk:** HIGH -> LOW
- **Mitigation:** Least-privilege service accounts. Parameterized queries. Append-only, hash-chained audit log. Separation of duties. SIEM alerts on direct access.
- **Standards:** ASVS: validation, logging. API8, NIST CSF: PR.AA, DE.CM.

### AP6: DDoS and API abuse

- **Attack:** A botnet or script floods the scan endpoint or enumerates load IDs or checkpoints or scrapes data.
- **Weak component:** API gateway, scan endpoint at the edge.
- **Impact:** Checkpoint outage, scans cannot be verified, data scraping.
- **Risk:** MEDIUM -> LOW
- **Mitigation:** WAF and DDoS protection. Rate limiting and bot control. All device traffic through the gateway. Offline checkpoint mode. Redundancy and disaster recovery.
- **Standards:** API4. NIST CSF: PR.IR.

### AP7: Signing-key theft

- **Attack:** An attacker compromises an app server or admin account and extracts the QR signing key to mint valid-looking codes.
- **Weak component:** QR signing keys, application hosts.
- **Impact:** Any QR code can be forged; the trust model collapses.
- **Risk:** CRITICAL -> LOW
- **Mitigation:** Keys held in a KMS or HSM (sign only, no export). Key rotation. Revocation list. Dual control for key operations.
- **Standards:** ASVS: cryptography. NIST CSF: PR.DS.

### AP8: Supply-chain compromise

- **Attack:** A malicious dependency or tampered build inserts a backdoor that disables signature checks or leaks data.
- **Weak component:** CI/CD pipeline, third-party libraries.
- **Impact:** Silent bypass of every control in released software.
- **Risk:** HIGH -> MEDIUM
- **Mitigation:** SAST, DAST and dependency scanning. SBOM. Signed releases. Protected branches. Reproducible builds.
- **Standards:** ASVS: malicious code, configuration. NIST CSF: GV.SC.

---

## 4. Risk summary

| ID | Scenario | Before | After |
|----|----------|--------|-------|
| AP1 | Fictitious pickup and identity fraud | Critical | Medium |
| AP2 | QR cloning and replay | Critical | Low |
| AP3 | Account takeover | High | Low |
| AP4 | Rooted device and GPS spoofing | High | Medium |
| AP5 | Insider tampering | High | Low |
| AP6 | DDoS and API abuse | Medium | Low |
| AP7 | Signing-key theft | Critical | Low |
| AP8 | Supply-chain compromise | High | Medium |

---

*This is a generic reference design for small and mid-sized freight operators. It contains no employer code or data. Risk ratings are indicative (likelihood x impact) and must be validated for each deployment. AP = attack path, TB = trust boundary.*
