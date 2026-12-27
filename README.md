<div align="center">

<table>
<tr>
<td width="190" align="center" valign="middle">
<a href="https://prakash-chakali-portfolio.vercel.app/"><img src="https://prakash-chakali-portfolio.vercel.app/images/profile.jpg" width="160" height="160" alt="Prakash Chakali profile photo" style="border-radius:50%; object-fit:cover;"/></a>
</td>
<td align="left" valign="middle">
<h1>Prakash Chakali. The best way to build the systems you rely on.</h1>
</td>
</tr>
</table>

[Overview](https://prakash-chakali-portfolio.vercel.app/)　·　
[Projects](https://prakash-chakali-portfolio.vercel.app/work)　·　
[Stack](https://prakash-chakali-portfolio.vercel.app/stack)　·　
[About](https://prakash-chakali-portfolio.vercel.app/about)　·　
[Contact](https://prakash-chakali-portfolio.vercel.app/contact)

</div>

---

### Focus areas

<table>
<tr>
<td align="left" width="16%"><img src="https://img.icons8.com/color/48/java-coffee-cup-logo.png" width="30"/><br/><b>Java & Spring Boot</b></td>
<td align="left" width="16%"><img src="https://img.icons8.com/color/48/lock--v1.png" width="30"/><br/><b>Security & Auth</b></td>
<td align="left" width="16%"><img src="https://img.icons8.com/color/48/database.png" width="30"/><br/><b>Database Internals</b></td>
<td align="left" width="16%"><img src="https://img.icons8.com/color/48/globe--v1.png" width="30"/><br/><b>AI & Retrieval</b></td>
<td align="left" width="16%"><img src="https://img.icons8.com/color/48/react-native.png" width="30"/><br/><b>Full-Stack React</b></td>
<td align="left" width="16%"><img src="https://img.icons8.com/color/48/security-shield-green.png" width="30"/><br/><b>Cybersecurity</b></td>
</tr>
</table>

</div>

---

## Projects. Take a look at what I've built, right now.

<table>
<tr>
<td width="20%" valign="top">

<a href="https://prakash-chakali-portfolio.vercel.app/work/mysterystay"><img src="https://raw.githubusercontent.com/Chakaliprakash/Chakaliprakash/main/assets/projects/mysterystay.webp" width="100%" alt="MysteryStay"/></a>

<sub>Hotel Inventory Brokerage Platform · Live</sub>

### [MysteryStay](https://prakash-chakali-portfolio.vercel.app/work/mysterystay)

Hotels carry perishable unsold room inventory, yet public discounting erodes brand pricing parity.

[Case study](https://prakash-chakali-portfolio.vercel.app/work/mysterystay) · [GitHub](https://github.com/Chakaliprakash/MysteryStay) · [Live demo](https://mysterystay-six.vercel.app/)

</td>
<td width="20%" valign="top">

<a href="https://prakash-chakali-portfolio.vercel.app/work/bidsecure"><img src="https://images.pexels.com/photos/31066018/pexels-photo-31066018/free-photo-of-black-and-white-auction-scene-with-bidders.jpeg?auto=compress&dpr=1&h=750&w=1260" width="100%" alt="BidSecure"/></a>

<sub>Secure Real-Time Auction Backend · Backend System</sub>

### [BidSecure](https://prakash-chakali-portfolio.vercel.app/work/bidsecure)

Simultaneous bid submissions can cause lost updates, race conditions, and unauthorized state mutations.

[Case study](https://prakash-chakali-portfolio.vercel.app/work/bidsecure) · [GitHub](https://github.com/Chakaliprakash)

</td>
<td width="20%" valign="top">

<a href="https://prakash-chakali-portfolio.vercel.app/work/minidb"><img src="https://images.pexels.com/photos/6804613/pexels-photo-6804613.jpeg?auto=compress&dpr=1&h=750&w=1260" width="100%" alt="MiniDB"/></a>

<sub>In-Memory SQL Database Engine · Core Java</sub>

### [MiniDB](https://prakash-chakali-portfolio.vercel.app/work/minidb)

High-level ORMs hide how SQL tokenization, query parsing, indexing, and row storage work internally.

[Case study](https://prakash-chakali-portfolio.vercel.app/work/minidb) · [GitHub](https://github.com/Chakaliprakash/MiniDB)

</td>
<td width="20%" valign="top">

<a href="https://prakash-chakali-portfolio.vercel.app/work/sentinelx"><img src="https://raw.githubusercontent.com/Chakaliprakash/Chakaliprakash/main/assets/projects/sentinelx.webp" width="100%" alt="SentinelX"/></a>

<sub>Cybersecurity Detection Platform · In development</sub>

### [SentinelX](https://prakash-chakali-portfolio.vercel.app/work/sentinelx)

Security teams face noisy login anomalies and duplicate alerts across distributed ingestion endpoints.

[Case study](https://prakash-chakali-portfolio.vercel.app/work/sentinelx) · [GitHub](https://github.com/Chakaliprakash/SentinelX)

</td>
<td width="20%" valign="top">

<a href="https://prakash-chakali-portfolio.vercel.app/work/citewise"><img src="https://raw.githubusercontent.com/Chakaliprakash/Chakaliprakash/main/assets/projects/citewise.webp" width="100%" alt="CiteWise"/></a>

<sub>AI-Powered Document Research Platform · Codegnan Hackathon Build</sub>

### [CiteWise](https://prakash-chakali-portfolio.vercel.app/work/citewise)

General LLM responses often lack verifiable grounding in uploaded source documents.

[Case study](https://prakash-chakali-portfolio.vercel.app/work/citewise) · [GitHub](https://github.com/Chakaliprakash/CiteWise) · [Live demo](https://citewise-theta.vercel.app/)

</td>
</tr>
</table>

<div align="right">

[‹](https://prakash-chakali-portfolio.vercel.app/work)　[›](https://prakash-chakali-portfolio.vercel.app/work)　[View all projects ↗](https://prakash-chakali-portfolio.vercel.app/work)

</div>

---

## Backend architecture. See a request flow in real time.

**INTERACTIVE TRACE**

The live portfolio contains an interactive request-flow simulation:

`API Gateway → Auth → Spring Boot → Database → Response`

**Example request**

`POST /api/v1/bookings · HTTP/1.1 · TLS 1.3`

The trace demonstrates how an incoming request is routed, authenticated, processed by backend services, persisted, and returned.

[**Open the interactive architecture demo ↗**](https://prakash-chakali-portfolio.vercel.app/)

### Engineering principles

- **Reliability first** — Transactions, optimistic locks, and predictable error states come before surface features.
- **Understand the internals** — Building engines like MiniDB from scratch sharpens how I use Spring Data JPA and SQL in production.
- **Simple, testable boundaries** — Clear separation between transport, security filters, domain services, and persistence.

---

## Technical stack. Java, Spring Boot, databases, and tools.

<div align="center">

[**OPEN FULL TECHNICAL STACK ↗**](https://prakash-chakali-portfolio.vercel.app/stack)

</div>

| Category | Technologies |
|---|---|
| **Programming** | Java · Python · SQL · JavaScript · HTML5 · CSS3 |
| **Backend** | Spring Boot · Spring Security · Hibernate · JPA · REST APIs · JWT |
| **Frontend** | React.js · Responsive UI Design |
| **Databases** | MySQL · PostgreSQL · Redis |
| **Core Computer Science** | DSA · OOP · DBMS · Multithreading · Concurrency · Operating Systems · Computer Networks |
| **Tools & AI** | Git · GitHub · Maven · Docker · Postman · GitHub Actions · IntelliJ IDEA · Gemini API · Spring AI |

<div align="center">

<img src="https://skillicons.dev/icons?i=java,spring,python,js,react,mysql,postgres,redis,docker,maven,git,github,idea,postman&perline=7" alt="Technology stack"/>

</div>

---

## Experience & hackathon. Applied engineering builds.

<table>
<tr>
<td width="34%" valign="top">

<img src="https://prakash-chakali-portfolio.vercel.app/images/mysterystay.jpg" width="100%" alt="MysteryStay full-stack platform"/>

</td>
<td valign="top">

**INTERNSHIP**

### Software Development Intern

**MysteryStay — Full-Stack Hotel Inventory Platform**

Built the full-stack MysteryStay platform using Java, Spring Boot, React.js, MySQL, Hibernate, and JPA.

- Engineered inventory and availability management with masked booking workflows.
- Implemented role-based access control and layered REST API architecture.
- Built multi-criteria search, filtering, and an interactive DSA Laboratory.

</td>
</tr>
<tr>
<td width="34%" valign="top">

<img src="https://prakash-chakali-portfolio.vercel.app/images/about.jpg" width="100%" alt="CiteWise hackathon project"/>

</td>
<td valign="top">

**CODEGNAN IT SOLUTIONS · NOVEMBER 2026**

### 12-Hour Intensive Hackathon

**Full-Stack Team Lead — CiteWise (Team of 3)**

- Led a three-member team to build CiteWise within 12 hours.
- Developed Java 21 and Spring Boot REST APIs for document upload and text extraction.
- Integrated Google Gemini API for context-aware, citation-backed answers.
- Applied HashMap, Trie, and PriorityQueue structures for retrieval and ranking.

</td>
</tr>
</table>

## Education & certifications

### Sri Indu College of Engineering and Technology

**B.Tech — Computer Science and Engineering (Cyber Security)**

2022–2026 · CGPA: 7.6/10

- Oracle Cloud Infrastructure 2025 AI Foundations Associate
- Google Cloud Generative AI Program
- Data Structures and Algorithms in Java — Smart Interviews
- Cybersecurity Essentials — Cisco Networking Academy

[**Read more about me ↗**](https://prakash-chakali-portfolio.vercel.app/about)

---

## Repository map

<!-- AUTO-REPOSITORY-MAP:START -->
| Repository | Focus |
|---|---|
| [Nexgile-WealthAgent-Portal](https://github.com/Chakaliprakash/Nexgile-WealthAgent-Portal) | Enterprise Wealth Management & Institutional Retirement Portal (Spring Boot, JDBC, MySQL, Spring AI, React) |
| [SentinelX](https://github.com/Chakaliprakash/SentinelX) | Java-based intelligent cyber attack detection and response platform. |
| [PrakashChakali_portfolio](https://github.com/Chakaliprakash/PrakashChakali_portfolio) | JavaScript project |
| [PlacementManagement_System-Assessment-](https://github.com/Chakaliprakash/PlacementManagement_System-Assessment-) | Java project |
| [CiteWise](https://github.com/Chakaliprakash/CiteWise) | JavaScript project |
| [DSA-Contest-Arena](https://github.com/Chakaliprakash/DSA-Contest-Arena) | JavaScript project |
| [Dsa_Java](https://github.com/Chakaliprakash/Dsa_Java) | Java project |
| [MysteryStay](https://github.com/Chakaliprakash/MysteryStay) | Java project |
| [Finix_BankingFInancialTransaction](https://github.com/Chakaliprakash/Finix_BankingFInancialTransaction) | Java project |
| [SpringAI](https://github.com/Chakaliprakash/SpringAI) | Java project |
| [MiniDB](https://github.com/Chakaliprakash/MiniDB) | An in-memory relational database management system (DBMS) written in Java 21. |
| [LogSentry](https://github.com/Chakaliprakash/LogSentry) | A Multithreaded Log Analyzer & Search Engine in Core Java |
| [Secure-Digital-Wallet--Banking-API](https://github.com/Chakaliprakash/Secure-Digital-Wallet--Banking-API) | JavaScript project |
| [AI-Email-Generator](https://github.com/Chakaliprakash/AI-Email-Generator) | JavaScript project |
| [Ecommerce](https://github.com/Chakaliprakash/Ecommerce) | JavaScript project |
| [Leave-Management-System](https://github.com/Chakaliprakash/Leave-Management-System) | Java project |
<!-- AUTO-REPOSITORY-MAP:END -->

---

## Get in touch

<div align="center">

### Let's build something useful.

Send a message through my portfolio or reach me directly.

**Email:** [prakashchakali6216@gmail.com](mailto:prakashchakali6216@gmail.com)

**Location:** Hyderabad, Telangana, India

[![Contact](https://img.shields.io/badge/CONTACT-MESSAGE%20ME-0F766E?style=for-the-badge)](https://prakash-chakali-portfolio.vercel.app/contact)
[![Resume](https://img.shields.io/badge/RESUME-DOWNLOAD-111827?style=for-the-badge)](https://prakash-chakali-portfolio.vercel.app/documents/Prakash_Chakali_Resume.pdf)
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-VISIT-111827?style=for-the-badge)](https://prakash-chakali-portfolio.vercel.app/)

</div>

---

<div align="center">

<sub>Built with React, Vite, Motion, and GSAP. Project simulations run client-side to demonstrate backend concepts interactively.</sub>

<sub>© 2026 Prakash Chakali · Hyderabad, Telangana, India</sub>

</div>
