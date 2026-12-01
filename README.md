# Enterprise Healthcare Cybersecurity Governance & BC/DR Program

A comprehensive enterprise cybersecurity governance framework, multi-domain Incident Response policy, and **Business Continuity & Disaster Recovery (BC/DR)** plan tailored for a large-scale private healthcare network (case study modeled on *Dr. Sulaiman Al Habib Medical Group*). Developed in December 2025 at the **Department of Cybersecurity, Umm Al-Qura University**, the program aligns critical clinical infrastructure protection with **NIST CSF**, **NCA-ECC**, and Saudi **PDPL** requirements.

---

### 🛡️ Core Program Pillars

1. **Asset Identification & Risk Classification**
   - Classifies critical healthcare assets—including Electronic Health Records (**VIDA EHR**), **IoMT** medical devices (MRI, infusion pumps, ICU monitors), **PACS** imaging systems, and multi-site network infrastructure—across *Confidential*, *Internal/Restricted*, and *Public* tiers.
2. **Integrated Cyber-Physical Incident Response Framework (`I-CSIRT`)**
   - Unifies response protocols across **Cyber** (EHR ransomware, exfiltration), **Physical** (data center intrusion, stolen devices with remote wipe), and **Environmental** (FM-200 clean-agent suppression, EPO, moisture/thermal triggers) domains, including digital/physical **Chain of Custody** preservation.
3. **Enterprise Security Policy Suite**
   - **Access Control Policy (`AC-HSP-001`):** Enforces RBAC, MFA on EHR/PACS/pharmacy systems, least privilege, and clinical "break-the-glass" auditability.
   - **Remote Access Security Policy (`RA-SEC-001`):** Mandates ZTNA/VPN with MFA, 15-minute session timeouts, and privileged session recording.
   - **Physical Security & Facility Access Policy (`PS-HSP-001`):** Establishes tiered security zones, biometric/PIN data center controls, and 24/7 surveillance retention.
4. **Business Continuity & Disaster Recovery (`HMG-BCDR-003`)**
   - Defines tiered **RTO/RPO** recovery objectives from **Tier 0** life-safety systems ($0\text{ min}$ RTO/RPO) to **Tier 1** clinical core systems ($<4\text{ hrs}$ RTO, $<15\text{ mins}$ RPO).
   - Incorporates air-gapped weekly ransomware backups, high-availability server clustering, and **"Code Yellow" Red Folder** manual clinical downtime procedures.

---

### 📐 Compliance & Regulatory Alignment
- **NCA-ECC** (National Cybersecurity Authority — Essential Cybersecurity Controls)
- **NIST CSF** (National Institute of Standards and Technology — Cybersecurity Framework)
- **Saudi PDPL** (Personal Data Protection Law)

---

### 📄 Documentation
- **Full Program & Policy Document:** [`Healthcare_Cybersecurity_Governance_Program.pdf`](./Healthcare_Cybersecurity_Governance_Program.pdf)
