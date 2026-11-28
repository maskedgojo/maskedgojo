
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:1E3A8A,100:6D28D9&height=210&section=header&text=Kushaagra%20Singh&fontSize=48&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Software%20Engineering%20%7C%20Full-Stack%20%7C%20Applied%20AI&descSize=17&descAlignY=60" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=1000&color=818CF8&center=true&vCenter=true&width=650&lines=Building+software+that+solves+real+problems;Exploring+the+intersection+of+Software+and+AI;Turning+ideas+into+meaningful+products;Always+learning.+Always+building." alt="Software Engineering | Applied AI" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kushaagra-singh)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhkushaagra2004@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maskedgojo)

</div>

---

## 👨‍💻 Who Am I?

I'm a **Computer Science and Engineering undergraduate** at 
**Kalinga Institute of Industrial Technology (KIIT)**, 
passionate about building software products that address 
meaningful real-world challenges.

I am particularly interested in the intersection of software 
engineering, backend architecture, cybersecurity, and 
artificial intelligence.

Through industry internships and collaborative projects, 
I've gained hands-on experience in full-stack development, 
relational database design, application security, software 
testing, healthcare analytics, and AI model integration.

I enjoy understanding problems from their fundamentals, 
designing structured solutions, and transforming ideas 
into functional products.

<div align="center">

| 🎓 Academic Background | 💼 Industry Experience | 🏆 Competitive Achievement |
|:---:|:---:|:---:|
| **9.42 / 10 CGPA** | **3 Internships** | **Top 8 / 700+ Teams** |
| B.Tech CSE · 2023–2027 | Software Development | IIT Delhi Energy Hackathon |

</div>

---

## 🚀 Featured Engineering Projects

> Real problems. Thoughtful engineering. Meaningful solutions.

### 01 — TrustOnes

#### 🤝 Freelancer–Client Trust Platform

[![Repository](https://img.shields.io/badge/Explore_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Shwati-Khilar/TrustOnes/tree/main)
![Status](https://img.shields.io/badge/Status-In_Development-EAB308?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-2_Developers-6366F1?style=for-the-badge)

**The Problem**

Freelance engagements often suffer from payment uncertainty, 
unauthorized use of deliverables, unclear project commitments, 
and disputes between freelancers and clients.

**Our Vision**

TrustOnes aims to establish a structured trust layer throughout 
the freelance project lifecycle, protecting the interests of 
both parties rather than simply connecting them.

**Current Implementation**

- Dedicated client and freelancer portals.
- Public project discovery and private invitations.
- Freelancer directory.

**Development Roadmap**

- Structured proposals and project negotiations.
- Milestone-based payment verification.
- Preview-first work submissions.
- Controlled access to final deliverables.
- Approval, revision, and dispute resolution workflows.

**Proposed Project Lifecycle**

```mermaid
flowchart LR
    A[Project Discovery] --> B[Negotiation]
    B --> C[Milestone Funding]
    C --> D[Work Submission]
    D --> E[Review]
    E --> F[Payment and Delivery]
    E --> G[Revision or Dispute]
```

> The lifecycle above represents the intended product architecture. 
> Payment, submission, and dispute workflows are under development 
> or planned.

**Technology Stack**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

---

### 02 — KNOWALL

#### 🏙️ Smart Society Management & Civic Services

[![Repository](https://img.shields.io/badge/Explore_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maskedgojo/KNOWALL)
![Status](https://img.shields.io/badge/Status-Implemented-22C55E?style=for-the-badge)
![Team](https://img.shields.io/badge/Team-6_Developers-6366F1?style=for-the-badge)

**The Problem**

Residential communities often depend on disconnected applications, 
physical records, spreadsheets, and messaging groups to manage 
residents, facilities, complaints, and community decisions.

**Our Solution**

A centralized residential management platform consisting of six 
interconnected modules that connect residents, administrators, 
and simulated civic authorities.

| System Scope | Details |
|---|---|
| Residential Infrastructure | 4 towers |
| Preconfigured Residential Units | 240 flats |
| Functional Modules | 6 |
| Development Team | 6 members |

**Platform Architecture**

```mermaid
flowchart TD
    A[KNOWALL Platform] --> B[Identity and Resident Access]
    B --> C[Communication and Governance]
    B --> D[Society Operations]
    B --> E[Locality Intelligence]
    B --> F[Civic Issue Reporting]
    B --> G[Authority Resolution]
    E --> F
    F --> G
```

<details>
<summary><b>Explore all six functional modules</b></summary>

<br/>

| Module | Functionality |
|---|---|
| Identity & Resident Access | Authentication, household memberships and OCR verification |
| Communication & Governance | Announcements, discussions, polls and proposals |
| Society Operations | Facility bookings, events and maintenance management |
| Locality Intelligence | Nearby services, community events and alerts |
| Civic Issue Reporting | Location-based complaints and community prioritization |
| Authority Resolution | Case assignment, escalation and resolution tracking |

</details>

**My Contribution — Module 1: Identity, OCR & Resident Access**

Designed and implemented the foundational identity and access 
management module used by the remaining application modules.

- Relational database modelling for 240 preconfigured flats.
- Owner, tenant, and family membership management.
- Session-based authentication and email verification.
- Role-based authorization and CSRF protection.
- Protected REST APIs and administrative approval workflows.
- Surya OCR integration for document-assisted verification.
- Invitation-based family onboarding.
- Database migrations, Swagger documentation, and Pytest testing.

**Technology Stack**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square)
![Surya OCR](https://img.shields.io/badge/Surya_OCR-7C3AED?style=flat-square)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

### 03 — VeriLabel

#### 💊 AI-Powered Pharmaceutical Label Compliance

[![Repository](https://img.shields.io/badge/Explore_Repository-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maskedgojo/VERILABEL/tree/kush)
![Status](https://img.shields.io/badge/Status-Working_Prototype-22C55E?style=for-the-badge)

**The Problem**

Manual pharmaceutical label verification is time-consuming 
and susceptible to inconsistencies in drug names, composition, 
batch information, expiry dates, and other critical details.

**Our Solution**

An AI-powered verification system that extracts pharmaceutical 
label information and compares it against reference data using 
multiple validation techniques.

**Core Engineering Features**

- GLM-OCR integration through Ollama for local model inference.
- Automated text extraction from pharmaceutical label images.
- Multi-strategy validation engine.
- Field-level discrepancy detection and compliance results.

**Validation Strategies**

| Technique | Purpose |
|---|---|
| Exact Matching | Identifies direct text matches |
| Fuzzy Matching | Handles spelling variations and minor text discrepancies |
| Numerical Matching | Compares numerical pharmaceutical information |
| Semantic Matching | Evaluates meaning-based text similarities |

**Verification Pipeline**

```mermaid
flowchart LR
    A[Label Image] --> B[GLM-OCR]
    B --> C[Extracted Data]
    C --> D[Validation Engine]
    E[Reference Data] --> D
    D --> F[Compliance Results]
```

**Technology Stack**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![GLM OCR](https://img.shields.io/badge/GLM--OCR-7C3AED?style=flat-square)

---

## 🛠️ Technical Stack

<div align="center">

### Programming Languages

<img src="https://skillicons.dev/icons?i=java,python,javascript,typescript" alt="Java, Python, JavaScript, TypeScript" />

<br/>

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)

### Frontend & Backend Development

<img src="https://skillicons.dev/icons?i=react,nextjs,flask,laravel,tailwind" alt="React, Next.js, Flask, Laravel, Tailwind CSS" />

### Databases & ORM

<img src="https://skillicons.dev/icons?i=postgres,mysql,prisma" alt="PostgreSQL, MySQL, Prisma" />

<br/>

![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square)
![Eloquent ORM](https://img.shields.io/badge/Eloquent_ORM-FF2D20?style=flat-square)

### Artificial Intelligence & Data

![Generative AI](https://img.shields.io/badge/Generative_AI-6366F1?style=flat-square)
![LLMs](https://img.shields.io/badge/LLMs-8B5CF6?style=flat-square)
![AI Agents](https://img.shields.io/badge/AI_Agents-7C3AED?style=flat-square)
![OCR](https://img.shields.io/badge/OCR-2563EB?style=flat-square)

<br/>

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![Metabase](https://img.shields.io/badge/Metabase-509EE3?style=flat-square&logo=metabase&logoColor=white)

### Developer Tools & Testing

<img src="https://skillicons.dev/icons?i=git,github,docker,postman" alt="Git, GitHub, Docker, Postman" />

<br/>

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)

</div>

### Computer Science Fundamentals

| Core Concepts | Engineering Practices |
|---|---|
| Data Structures and Algorithms | Software Development Life Cycle |
| Object-Oriented Programming | Software Testing |
| Database Management Systems | REST API Development |
| Operating Systems | Relational Database Design |
| Cybersecurity | Authentication and Authorization |

---

## 💼 Professional Journey

### VizionForge Technologies Private Limited

**Software Developer Intern**  
*Jun 2026 – Oct 2026*

- Performed unit and regression testing on Microsoft Power Apps.
- Validated application workflows against business requirements.
- Collaborated with the development team on application features.
- Explored Generative AI and LLM fundamentals through Claude-focused training.

### D3CODE Health Technologies Pvt. Ltd.

**Software Developer Intern**  
*Jan 2026 – Jun 2026*

- Developed healthcare analytics dashboards using SQL and Metabase.
- Implemented dynamic filters, visualizations, and KPI tracking.
- Optimized SQL queries and supported backend debugging.

### Acceleron Solutions

**Management Trainee**  
*May 2025 – Jul 2025*

- Developed an incident-linked document management module using 
  Laravel and Eloquent ORM.
- Implemented full-stack application features, authentication, 
  CRUD operations, and server-side validation.
- Built a node-based workflow editor using JavaScript, SVG, 
  and structured JSON data.

---

## 🏆 Achievements & Extracurriculars

- **Top 8 among 700+ teams** — IIT Delhi Energy Hackathon, 
  for an AI-based air pollution solution.

- **Runner-up & Category Winner** — FMAE Moto Student India, Season 3.

- **Second Prize** — Yuva Utsav 2024, ASME KIIT Team.

- Participated in Smart India Hackathon with an AI-based 
  traffic management concept.

- Contributed to an NIR-based diabetes detection prototype 
  using 20+ samples.

- Participated in KIIT Model United Nations and Ideathon.

---

## 🌱 Leadership & Community

| Organization | Role | Contribution |
|---|---|---|
| FED KIIT | Marketing Lead | Increased technical event participation by 20% |
| CyberPeace Corps | Event Management Volunteer | Organized ethical hacking bootcamp for 100+ participants |
| ASME KIIT | Technical Team Member | EHPVC vehicle design and engineering |
| KIIT Animal & Environment Welfare Society | General Volunteer | Supported welfare initiatives impacting 50+ animals |

---

## ⚡ Developer Focus

### Currently Building

**[TrustOnes — Freelance Trust Platform](https://github.com/Shwati-Khilar/TrustOnes/tree/main)**

![Status](https://img.shields.io/badge/Development-Ongoing-EAB308?style=flat-square)

Working towards an end-to-end platform that makes freelance 
engagements more reliable, transparent, and accountable.

### Engineering Interests

![System Design](https://img.shields.io/badge/System_Design-1E293B?style=flat-square)
![Backend Architecture](https://img.shields.io/badge/Backend_Architecture-1E293B?style=flat-square)
![Applied AI](https://img.shields.io/badge/Applied_AI-1E293B?style=flat-square)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-1E293B?style=flat-square)
![Product Engineering](https://img.shields.io/badge/Product_Engineering-1E293B?style=flat-square)
![AI Agents](https://img.shields.io/badge/AI_Agents-1E293B?style=flat-square)

### What I'm Working Towards

- Building maintainable and secure software systems.
- Strengthening my problem-solving and system design capabilities.
- Exploring practical applications of LLMs and AI agents.
- Transforming real-world problems into meaningful software products.

---

<div align="center">

## Let's Build Something Meaningful Together.

I'm open to software engineering opportunities, 
technical collaborations, and conversations about 
building impactful products.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kushaagra-singh)
[![Email](https://img.shields.io/badge/Send_an_Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:singhkushaagra2004@gmail.com)

<br/>

### Build with purpose. Engineer with precision.

*Always learning. Always building.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,50:1E3A8A,100:6D28D9&height=100&section=footer" width="100%" />

</div>
