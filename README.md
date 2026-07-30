# 🛡️ Microsoft Entra ID – Practical Identity & Access Management (IAM) Administration Lab

> **Environment:** Microsoft Entra ID (Azure Free Tier Custom Tenant)  
> **Scope:** User Lifecycle Management, RBAC, Security Groups, Company Branding, Offboarding Procedures  

---

## 📋 Executive Summary

This project demonstrates a real-world, "day-in-the-life" IT administration workspace environment built within **Microsoft Entra ID**. The lab covers the end-to-end employee lifecycle—from initial onboarding and Role-Based Access Control (RBAC) provisioning to company branding customization and immediate security offboarding.

---

## ⚙️ Project Architecture & Scope

| Module | Administrative Focus | Key Technologies / Concepts |
| :--- | :--- | :--- |
| **Etap 1: Onboarding** | User Provisioning & Identity Creation | User Attributes, Primary Domain, Temporary Credentials |
| **Etap 2: RBAC & Groups** | Access Management & Least Privilege | Security Groups (`SG-*`), Entra Directory Roles |
| **Etap 3: Branding** | Customization & Self-Service Analysis | Company Branding, |
| **Etap 4: Offboarding** | Emergency Revocation & Account Securing | Active Session Revocation, Account Disabling |

---

## 🛠️ Step-by-Step Implementation

### 👤 Etap 1: User Onboarding (Tworzenie użytkowników)

Provisioned two distinct user identities with specific organizational attributes (Department, Job Title, Company):

1. **Jan Kowalski** – *Helpdesk Specialist* (`IT` Department)
2. **Anna Nowak** – *HR Recruiter* (`HR` Department)

#### 📸 Documentation:
* **Jan Kowalski Creation & Attributes:**  
  ![Jan Kowalski Creation](img/01_jan_kowalski_creation.png)  
  ![Jan Kowalski Attributes](img/02_jan_kowalski_attributes.png)

* **Anna Nowak Creation & Attributes:**  
  ![Anna Nowak Creation](img/03_anna_nowak_creation.png)  
  ![Anna Nowak Attributes](img/04_anna_nowak_attributes.png)

---

### 👥 Etap 2: Role-Based Access Control (RBAC) & Security Groups

Implemented group-based access structure adhering to the Principle of Least Privilege (PoLP):

1. **Security Groups Created:**
   * `SG-IT-Helpdesk` (Group for IT personnel)
   * `SG-HR-Dept` (Group for HR department)
2. **Directory Role Assignment:**
   * Assigned the **Helpdesk Administrator** (*Administrator pomocy technicznej*) role directly to **Jan Kowalski** to allow him to perform password resets and basic user troubleshooting.

#### 📸 Documentation:
* **Security Group Creation & Member Assignment:**  
  ![SG-IT-Helpdesk Member Addition](img/05_sg_it_helpdesk.png)  
  ![SG-HR-Dept Member Addition](img/06_sg_hr_dept.png)  
  ![Active Security Groups Overview](img/07_groups_overview.png)

* **Directory Role Assignment:**  
  ![Role Assignment - Helpdesk Admin](img/08_role_assignment.png)  
  ![Role Confirmation - Jan Kowalski](img/09_role_confirmed.png)

---

### 🎨 Etap 3: Custom Branding

1. **Company Branding:** Configured custom sign-in environment hints and branding parameters (`Wpisz swoje imie i nazwisko rozdzielone kropką`) to enhance corporate identity and phishing protection.

#### 📸 Documentation:
* **Company Branding Configuration:**  
  ![Company Branding Setup](img/10_company_branding_setup.png)  
  ![Company Branding Preview](img/11_company_branding_preview.png)

---

### 🛑 Etap 4: Emergency Offboarding Procedure

Executed immediate offboarding workflow following an HR request for employee termination:

1. **Active Session Revocation:** Instantly invalidated all active browser, application, and device tokens (*Odwołaj sesje / Revoke sessions*).
2. **Account Disabling:** Toggled account status to `Account enabled: No` (*Konto włączone: Nie*).

#### 📸 Documentation:
* **Session Revocation Prompt:**  
  ![Revoke Active Sessions](img/12_revoke_sessions.png)

* **Account Disabling Confirmation:**  
  ![Account Disabled Status](img/13_account_disabled.png)

---

## 🔍 Key Administrative Insights

* **Security Group Management:** Standardized naming conventions (`SG-*`) simplify policy enforcement and auditing.
* **RBAC Granularity:** Assigning scoped administrative roles (e.g., Helpdesk Administrator) eliminates the need for Global Administrator privileges for routine support tasks.
* **Licensing Awareness:** Successfully diagnosed Azure Portal UI restrictions by verifying feature requirements against Entra ID SKU capabilities (Free vs P1/P2).
* **Incident Response (Offboarding):** Invalidating active refresh tokens during termination is critical to preventing post-offboarding unauthorized access.

---
