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
| **Etap 3: Branding** | Customization | Company Branding, |
| **Etap 4: Offboarding** | Emergency Revocation & Account Securing | Active Session Revocation, Account Disabling |

---

## 🛠️ Step-by-Step Implementation

### 👤 Etap 1: User Onboarding (Tworzenie użytkowników)

Provisioned two distinct user identities with specific organizational attributes (Department, Job Title, Company):

1. **Jan Kowalski** – *Helpdesk Specialist* (`IT` Department)
2. **Anna Nowak** – *HR Recruiter* (`HR` Department)

#### 📸 Documentation:
* **Jan Kowalski Creation & Attributes:**  
  ![Jan Kowalski Attributes](img/01.png)

* **Anna Nowak Creation & Attributes:** 
  ![Anna Nowak Attributes](img/02.png)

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
  ![SG-IT-Helpdesk Member Addition](img/03.png)  
  ![SG-HR-Dept Member Addition](img/04.png)  
  ![Active Security Groups Overview](img/05.png)

* **Directory Role Assignment:**  
  ![Role Assignment - Helpdesk Admin](img/06.png)  
  ![Role Confirmation - Jan Kowalski](img/07.png)

---

### 🎨 Etap 3: Custom Branding

1. **Company Branding:** Configured custom sign-in environment hints and branding parameters (`Wpisz swoje imie i nazwisko rozdzielone kropką`) to enhance corporate identity and phishing protection.

#### 📸 Documentation:
* **Company Branding Configuration:**  
  ![Company Branding Setup](img/08.png)  
  ![Company Branding Preview](img/09.png)

---

### 🛑 Etap 4: Emergency Offboarding Procedure

Executed immediate offboarding workflow following an HR request for employee termination:

1. **Active Session Revocation:** Instantly invalidated all active browser, application, and device tokens (*Odwołaj sesje / Revoke sessions*).
2. **Account Disabling:** Toggled account status to `Account enabled: No` (*Konto włączone: Nie*).

#### 📸 Documentation:
* **Session Revocation Prompt:**  
  ![Revoke Active Sessions](img/10.png)

* **Account Disabling Confirmation:**  
  ![Account Disabled Status](img/11.png)

---

## 🔍 Key Administrative Insights

* **Security Group Management:** Standardized naming conventions (`SG-*`) simplify policy enforcement and auditing.
* **RBAC Granularity:** Assigning scoped administrative roles (e.g., Helpdesk Administrator) eliminates the need for Global Administrator privileges for routine support tasks.
* **Licensing Awareness:** Successfully diagnosed Azure Portal UI restrictions by verifying feature requirements against Entra ID SKU capabilities (Free vs P1/P2).
* **Incident Response (Offboarding):** Invalidating active refresh tokens during termination is critical to preventing post-offboarding unauthorized access.

---
