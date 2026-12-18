
<!--
  MAINTENANCE NOTES (invisible on GitHub)
  - Everything in "Featured projects" was checked against the repositories' code in Dec 2026.
    When a project changes, re-check the bullet points before editing them.
  - Learning roadmap: move an item from "Studying now" to a project link only when a repository exists.
  - Header banner: assets/header.svg (plain SVG, edit the <text> elements to change wording).
  - Contact: LinkedIn / email / portfolio lines are commented out in the Contact section.
    Uncomment and fill in only real, public values.
-->

<div align="center">

<img src="assets/header.svg" alt="Mohcine Lamtanez — Product-minded Software Engineer. Java, Spring Boot, React; learning the mathematics behind machine learning." width="100%">

<br>

<img alt="Open to PFE 2027" src="https://img.shields.io/badge/open%20to-PFE%202027-22d3ee?style=flat-square&labelColor=0b1220">
<img alt="Based in Casablanca, Morocco" src="https://img.shields.io/badge/based%20in-Casablanca%2C%20Morocco-60a5fa?style=flat-square&labelColor=0b1220">
<img alt="Open to remote" src="https://img.shields.io/badge/remote-open-a78bfa?style=flat-square&labelColor=0b1220">

</div>

<br>

I build software that is **reliable, secure and easy to maintain**: layered Java / Spring Boot backends, role-aware React interfaces, and APIs that behave the same way next month as they do today. Alongside that, I'm building real depth in **machine learning**, starting from the mathematics rather than from the libraries.

I'm completing my engineering degree at **ISGA Casablanca** (Software Engineering, Data & AI track, 2027) and I'm looking for a **PFE / final-year internship in 2027**.

| | |
|---|---|
| **Building** | Full-stack Java / Spring Boot + React applications with real business rules, authentication and tests |
| **Studying** | Linear algebra, probability, optimisation, and supervised learning from first principles |
| **Looking for** | A 2027 PFE in software engineering or applied machine learning, in Casablanca or remote |

---

## Featured projects

### 1. BanqueApp: loan management platform

**Java 21 · Spring Boot 4 · Spring Security · JWT · JPA/Hibernate · MySQL · React 19 · Vite**
&nbsp;[Repository](https://github.com/mohcinelamtanez/BanqueApp-SpringBoot) · [Architecture & security docs](https://github.com/mohcinelamtanez/BanqueApp-SpringBoot/tree/main/docs)

**The problem:** a lending institution runs on a strict workflow, from a client's application to the last repayment, and different people must be allowed to do different things at each step. BanqueApp models that lifecycle for three roles: Administrator, Bank Agent and Client.

- **Security enforced on the server.** Stateless JWT authentication (HS512) with BCrypt, and role-based authorization declared in the Spring Security filter chain, not only hidden in the UI.
- **Ownership-safe endpoints.** Every `/me` endpoint resolves the caller from the token, so a client can never reach another client's data by changing an id.
- **Layered backend.** Controllers → services (interface + implementation) → Spring Data JPA repositories, with DTO/mapper separation and one global exception handler returning a single error shape.
- **Business rules in the service layer.** Eligibility checks before an application, row-locked re-validation on approval, automatic monthly repayment schedules, and a controlled loan-status lifecycle.
- **ML integration.** The backend delegates credit-risk scoring to a small Flask service that serves a pre-trained scikit-learn MLP classifier. A contract test pins the data shape between frontend, backend and model.
- **Tested and documented.** JUnit 5 / Mockito unit tests on the service layer, OpenAPI (Swagger UI) and a Postman collection.

```mermaid
flowchart LR
    UI["React SPA<br/>role-based routes"] -->|JWT Bearer| SEC["Spring Security<br/>JWT filter"]
    SEC --> CTRL[Controllers] --> SVC[Services] --> REPO["JPA repositories"] --> DB[("MySQL")]
    SVC -->|"POST /predict"| ML["Flask risk model<br/>scikit-learn MLP"]
```

<br>

### 2. ParkVision: parking occupancy from an aerial image

**Python · OpenCV · Ultralytics YOLO11 · NumPy · Matplotlib · Jupyter**
&nbsp;[Repository](https://github.com/mohcinelamtanez/ParkVision)

**The problem:** given one aerial photo of a car park, how many cars are parked, and which bays are free? I built it as a computer-vision mini-project to see how far classical image processing and a pre-trained detector get you when combined.

- **Detection and counting.** A pre-trained YOLO11 segmentation model (COCO, no extra training) finds every car at high resolution, and only cars inside the car-park area are counted.
- **Classical vision where it fits.** HSV colour segmentation plus morphological cleaning selects red, white and black cars, decided per car using the YOLO contours rather than per pixel.
- **Car park vs. outside.** The scene is split into parking surface and surroundings (grass and kerb) before counting.
- **Free bays.** Angled bays are straightened with an affine transform using Hough-detected marking lines; a bay is occupied if a detected car's centre falls inside it, and every free bay gets a green marker.
- **Honest about limits.** The notebook documents its own weaknesses: sun glare, hand-tuned thresholds for this image, and manually delimited bays.

<p align="center">
  <img src="assets/parkvision-aerial-input.jpg" alt="Aerial photo of a car park with angled bays: the input image analysed by the ParkVision notebook" width="85%"><br>
  <sub>Input image analysed by the notebook (the annotated result is produced when it runs).</sub>
</p>

<br>

### 3. Team Task Tracker: weekly assignments and daily follow-through

**Java 21 · Spring Boot 4 · Spring Security (JWT) · JPA · MySQL · React 19 · Vite**
&nbsp;[Repository](https://github.com/mohcinelamtanez/TeamTrackingApp)

**The problem:** keeping a team's weekly responsibilities and daily completion visible, with clear rules about who can see and change what. An independent personal project inspired by operational team workflows, not an employer system.

- **Two roles with strict separation.** *Support* assigns work, manages users and reads daily / weekly / help reports. *Agents* see and complete only their own assignments, and only for today.
- **Rules that protect the data.** The same agent can't get the same task twice in a week, an assignment with completed days can't be deleted (so history is kept), and extra-help records stay separate from official assignments.
- **Tested API.** Spring Boot tests on an in-memory H2 database cover rejected credentials, role separation and the assignment rules.

---

## Tech stack

Grouped by how I've actually used it: the "used in" lines point to the projects above.

**Backend**: Java 21 · Spring Boot · Spring Security · JWT · REST · JPA / Hibernate · MySQL · layered architecture
<br><img alt="Java, Spring, MySQL" src="https://skillicons.dev/icons?i=java,spring,mysql&theme=dark" height="48">
<br><sub>Used in BanqueApp and Team Task Tracker</sub>

**Frontend**: JavaScript · React · Vite · Tailwind CSS · HTML / CSS
<br><img alt="JavaScript, React, Vite, Tailwind CSS, HTML, CSS" src="https://skillicons.dev/icons?i=js,react,vite,tailwind,html,css&theme=dark" height="48">
<br><sub>Used in BanqueApp and Team Task Tracker (Tailwind in BanqueApp)</sub>

**Machine learning & computer vision**: Python · OpenCV · Ultralytics YOLO · NumPy · Matplotlib · Jupyter
<br><img alt="Python, OpenCV, NumPy, Matplotlib, Jupyter" src="https://skillicons.dev/icons?i=py,opencv,numpy,matplotlib,jupyter&theme=dark" height="48"> <img alt="Ultralytics YOLO11" src="https://img.shields.io/badge/Ultralytics-YOLO11-111a2e?style=flat-square">
<br><sub>Used in ParkVision; model serving and integration in BanqueApp. Linear regression and gradient descent are in the roadmap below, not claimed here.</sub>

**Tools**: Git · GitHub · VS Code · Maven · Postman · Swagger UI · MySQL tooling
<br><img alt="Git, GitHub, VS Code, Maven, Postman" src="https://skillicons.dev/icons?i=git,github,vscode,maven,postman&theme=dark" height="48">

---

## Current focus: the mathematics under machine learning

I'd rather understand why an algorithm works than only call `fit()`. So I'm working from the foundations upward, and I'm keeping a clear line between what I've built and what I'm still learning.

| Area | What | Status |
|---|---|---|
| Foundations | Linear algebra · probability & statistics · derivatives & optimisation | Studying now |
| Supervised learning | Linear regression · least squares · cost functions · batch gradient descent · model evaluation | Studying now |
| Deep learning | Neural networks · applied AI | Next, no expertise claimed yet |
| Research | Reading papers; graduate research in AI | Long-term direction |

What's already behind this: a computer-vision pipeline built with OpenCV and YOLO (ParkVision), and an ML model integrated into a Spring Boot backend (BanqueApp). My longer-term direction is applied AI research, and the groundwork comes first: the maths, then implementations I can explain end to end.

---

## GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=mohcinelamtanez&show_icons=true&hide_border=true&bg_color=00000000&title_color=22d3ee&text_color=c9d1d9&icon_color=a78bfa&card_width=500">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=mohcinelamtanez&show_icons=true&hide_border=true&bg_color=00000000&title_color=0969da&text_color=24292f&icon_color=8250df&card_width=500">
    <img alt="GitHub stats for mohcinelamtanez" src="https://github-readme-stats.vercel.app/api?username=mohcinelamtanez&show_icons=true&hide_border=true&bg_color=00000000&title_color=22d3ee&text_color=c9d1d9&icon_color=a78bfa&card_width=500" width="49%">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=mohcinelamtanez&layout=compact&langs_count=6&hide=jupyter%20notebook&hide_border=true&bg_color=00000000&title_color=22d3ee&text_color=c9d1d9&card_width=500&custom_title=Languages%20in%20public%20repos">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=mohcinelamtanez&layout=compact&langs_count=6&hide=jupyter%20notebook&hide_border=true&bg_color=00000000&title_color=0969da&text_color=24292f&card_width=500&custom_title=Languages%20in%20public%20repos">
    <img alt="Most-used languages across public repositories" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mohcinelamtanez&layout=compact&langs_count=6&hide=jupyter%20notebook&hide_border=true&bg_color=00000000&title_color=22d3ee&text_color=c9d1d9&card_width=500&custom_title=Languages%20in%20public%20repos" width="49%">
  </picture>
  <br>
  <sub>Generated live from public activity. The language card shows share of code by size, not proficiency (Jupyter notebooks are excluded because embedded outputs inflate their size).</sub>
</p>

<!--
  Optional third card: contribution streak. Uncomment once there is a streak worth showing.
  <p align="center">
    <img alt="GitHub streak" src="https://streak-stats.demolab.com/?user=mohcinelamtanez&hide_border=true&background=00000000&ring=22d3ee&fire=a78bfa&currStreakLabel=22d3ee&sideLabels=8b949e&dates=8b949e&currStreakNum=c9d1d9&sideNums=c9d1d9" width="60%">
  </p>
-->

---

## Experience

**TELUS International Morocco**, B2B Technical & Operational Support

- Diagnosed and resolved technical issues for business clients, communicating clearly with both technical and non-technical people.
- Tracked KPIs and produced operational reports, which means I'm comfortable working with operational data and turning it into decisions.
- Took part in process-improvement work and learned how real business workflows break, which shapes how I design tools like Team Task Tracker.

*Personal projects on this profile are independent work; none is an employer system.*

## Education

**ISGA Casablanca**, Engineering degree · Software Engineering · Data & AI track · expected 2027

---

## Contact

I'm open to **2027 PFE / final-year internships** in software engineering (Java / Spring Boot), machine learning and AI engineering, and applied AI research collaboration: based in Casablanca, open to remote. I'm happy to talk about Spring Boot architecture, ML fundamentals, or a project you're building.

<a href="https://github.com/mohcinelamtanez"><img alt="GitHub: mohcinelamtanez" src="https://img.shields.io/badge/GitHub-mohcinelamtanez-181717?style=flat-square&logo=github&logoColor=white"></a>
<!--
  Add only real, public links. Uncomment and replace the placeholders:
  <a href="https://www.linkedin.com/in/YOUR-HANDLE/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:YOUR.PUBLIC@EMAIL"><img alt="Email" src="https://img.shields.io/badge/Email-Contact-22d3ee?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://YOUR-PORTFOLIO"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-Visit-a78bfa?style=flat-square"></a>
>>>>>>> master
-->
