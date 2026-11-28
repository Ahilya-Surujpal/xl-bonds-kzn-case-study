# 🏡 XL Bonds KZN — Home Loan Application & Management Platform

A multi-platform home loan management ecosystem developed as a final-year BCAD capstone project (Team *Midas Touch*) for a KwaZulu-Natal mortgage brokerage. The solution bridges the gap between first-time homebuyers, bond consultants, and multiple South African banking partners.

---

## 🎯 The Problem & Discovery
Applying for a home loan in South Africa involves complex paperwork, confusing affordability criteria, and slow back-and-forth communication between buyers, bond originators, and banks. 

Through direct stakeholder consultations with the brokerage director and analysis of local homebuyer pain points (first-time buyers, refinancers, and property investors in KZN), we identified three core needs:
1. **Frictionless Client Onboarding:** Allow prospective buyers to estimate bond affordability in ZAR and securely upload sensitive financial documents without mandatory account creation (using browser-token session tracking).
2. **POPIA-Compliant Security:** Protect sensitive personal and financial documents (Offers to Purchase, Deeds of Sale, Bank Statements, Title Deeds) via file validation, malware scanning, encryption, and strict audit logging.
3. **Streamlined Client-First Scope:** Pivoted away from building a separate admin mobile app after stakeholder feedback revealed that a responsive, browser-based web platform with direct email routing best matched the brokerage's workflow and maintenance budget.

---

## 🔍 My Role & Key Contributions
Working within a 6-member Agile team, I focused on **user research, problem-solving, systems analysis, business feasibility, and UI/UX design**:
* **Client Liaison & Requirements Discovery:** Authored the formal Client Agreement and translated weekly stakeholder consultations into actionable functional and non-functional requirements.
* **User Flow & UX Wireframing:** Mapped the end-to-end client journey and designed low-fidelity desktop wireframes to establish clear visual hierarchy, guided bond calculations, and POPIA-compliant document uploads.
* **High-Fidelity UI/UX Prototyping:** Designed responsive web screens in **Figma** and **Canva**, integrating the client's brand palette (`#2EA80F` Kelly Green, `#1F7A0A` Forest Green) with clear card hierarchies and guided ZAR affordability inputs.
* **Domain Modelling:** Designed the core **Domain Model Diagram** (Draw.io), mapping relationships across 10 core business entities.
* **Cloud Cost & Scalability Analysis:** Modelled Microsoft Azure infrastructure running costs and operational feasibility across 100, 1,000, and 10,000+ user growth tiers.
* **Change Management Strategy:** Developed a stakeholder impact assessment and rollout blueprint using the **ADKAR framework** to ensure smooth adoption by internal bond consultants and external clients.

---

## 🎨 Design & Analysis Showcase

### 1. End-to-End Client User Flow
*Mapping how a prospective homebuyer moves from checking bond affordability to submitting POPIA-compliant documents via browser-token session tracking—removing registration friction while keeping consultant follow-ups seamless.*

![End-to-End Client User Flow](user-flow.png)

---

### 2. Low-Fidelity Desktop Wireframes
*Early structural wireframes focusing on information architecture, South African National Credit Act (NCA) affordability inputs, and categorized document upload states before applying brand styling.*

![Low-Fidelity Desktop Wireframes](wireframes.png)

---

### 3. High-Fidelity Website Prototypes
*Following iterative client consultations, the project scope was refined from a multi-app suite to a streamlined, responsive **client-facing web platform**—focusing on speed, accessibility, and a frictionless bond application experience.*

| **Services & Value Proposition** | **Client Guidance & Resources** |
| :---: | :---: |
| ![Why Choose Us](why-choose-us.png) | ![Our Services](our-services.png) |
| ![Tips and Advice](tips-advice.png) | ![Affordability Calculator](affordability-calculator.png) |
| ![Secure Document Upload](document-upload.png) | ![Contact Us](contact-us.png) |


---

### 4. Domain Model Diagram (Systems Analysis)
*Core analytical class model defining the 10 primary entities (`Client`, `LoanApplication`, `AffordabilityCalculation`, `UploadedDocument`, `ContactEnquiry`, `Testimonial`, `Consultant`, `BankPartner`, `LoanOffer`, `WebsiteAdmin`) and their business cardinalities.*

![Domain Model Diagram](domain-model.png)

---

### 5. ADKAR Change Management & Rollout Blueprint
*Structured adoption plan addressing stakeholder resistance, client digital literacy, and a 3-phase admin training and handover schedule prior to launch.*

![ADKAR Change Management Strategy](adkar.png)

---

## 📊 Cloud Cost & Scalability Analysis
*To ensure the platform remained operationally feasible for a growing KwaZulu-Natal brokerage, I modelled monthly Microsoft Azure running costs (at $1.00 = R16.46 ZAR) across three projected user growth tiers:*

### Baseline Monthly Infrastructure Breakdown (100 Users)

| Service Component | Purpose | Cost Classification | Estimated Monthly Cost (ZAR) |
| :--- | :--- | :--- | :---: |
| **Azure App Service (B1 Tier)** | Hosts the live website and application/API code | Baseline Infrastructure | **R213.98** |
| **Azure SQL Database (S0 Tier)** | Stores applicant details and application statuses | Baseline Infrastructure | **R246.90** |
| **Azure Blob Storage (Hot Tier)** | Stores encrypted client documents and PDFs | Usage-Dependent | **R49.38** |
| **Azure Key Vault** | Secures connection strings and encryption keys | Usage-Dependent | **R0.49** *(per 10k ops)* |
| **Custom `.co.za` Domain** | Maintains the official brokerage web address | Recurring Cost | **R16.46** |
| **Affordability Calculator** | Built natively in-house (zero third-party API fees) | No External API Cost | **R0.00** |
| **Baseline Total** | **Initial production configuration** | — | **R527.21 / month** |

### Projected Scaling Budget (100 → 10,000 Users)

| Growth Stage | Active Users | Projected Monthly Budget | Key Scaling Focus |
| :--- | :---: | :---: | :--- |
| **Initial Launch** | 100 Users | **R527.21 / month** | Managed hosting, SSL/TLS, error monitoring, and domain renewal |
| **Medium Growth** | 1,000 Users | **R1,500.00 / month** | Expanded database query capacity, storage volume, and traffic handling |
| **High Growth** | 10,000 Users | **R5,000.00 / month** | Horizontal scaling, high concurrency, and advanced security monitoring |

![Projected Platform Cost by User Growth](cost-growth.png)


---

## 🛠️ Tools & Methodologies Used
* **Analysis & Modelling:** Draw.io, MS Visio, MS Project, UML, Domain Modelling, ADKAR Change Management
* **UI/UX Design:** Figma, Canva, User Journey Mapping, Wireframing, Interactive Prototyping
* **Cloud & DevOps:** Microsoft Azure, GitHub Actions CI/CD
