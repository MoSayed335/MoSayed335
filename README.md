<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:08090B,35:21090D,70:780C1C,100:100609&amp;height=250&amp;section=header&amp;text=MOHAMED%20S.%20Abdelkader&amp;fontSize=60&amp;fontColor=FFF1F2&amp;fontAlignY=36&amp;desc=BACKEND%20.NET%20%20%2F%20%20QA%20%20%2F%20%20APPSEC&amp;descSize=19&amp;descAlignY=56&amp;animation=fadeIn" alt="Mohamed S. Abdelkader — Backend .NET, QA and AppSec interests" />
  <br/>
  <img width="90%" src="https://readme-typing-svg.demolab.com/?font=Fira+Code&amp;weight=600&amp;size=23&amp;duration=2900&amp;pause=1300&amp;color=EF4444&amp;center=true&amp;vCenter=true&amp;width=780&amp;lines=%24%20whoami;%3E%20Backend%20.NET%20Developer;%24%20dotnet%20build;%3E%20Build%20with%20precision.;%24%20dotnet%20test;%3E%20Test%20with%20intent.;%24%20security%20--learn;%3E%20Think%20beyond%20the%20happy%20path." alt="Backend .NET development, testing and application security learning." />
  <p><em>Build with precision. Test with intent. Secure by design.</em></p>
  <p><strong>Cairo, Egypt</strong> &nbsp; / &nbsp; Computer Science · Class of 2027 &nbsp; / &nbsp; Open to junior roles &amp; internships</p>
  <a href="https://mosayed335.github.io/MYPortfolio/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-9F1239?style=for-the-badge&amp;logo=githubpages&amp;logoColor=white"/></a>
  <!-- <a href="https://github.com/MoSayed335/CV/blob/main/Mohamed%20AbdelKader.pdf"><img alt="View CV" src="https://img.shields.io/badge/View_CV-2B1016?style=for-the-badge&amp;logo=readme&amp;logoColor=white"/></a> -->
  <a href="https://github.com/MoSayed335/CV/blob/main/Mohamed_Sayed_Abdelkader.pdf">
  <img src="https://img.shields.io/badge/View_CV-991B1B?style=for-the-badge&logo=readme&logoColor=white" alt="View CV"/>
</a>
  <a href="https://www.linkedin.com/in/mo7amed-abdelkader/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-2B1016?style=for-the-badge"/></a>
  <a href="mailto:mo.sayed2037@gmail.com"><img alt="Email Mohamed" src="https://img.shields.io/badge/Email-9F1239?style=for-the-badge&amp;logo=gmail&amp;logoColor=white"/></a>
  <br/><br/>
  <a href="#profile">Profile</a> &nbsp; · &nbsp; <a href="#projects">Projects</a> &nbsp; · &nbsp; <a href="#booking">Inside Shatbly</a> &nbsp; · &nbsp; <a href="#stack">Tech stack</a> &nbsp; · &nbsp; <a href="#teaching">Teaching</a> &nbsp; · &nbsp; <a href="#learning">Learning</a> &nbsp; · &nbsp; <a href="#activity">Activity</a>
</div>

---

<a name="profile"></a>

## `01` / WHOAMI

I'm **Mohamed**, a final-year Computer Science student at Cairo Higher Institute. I build web applications and REST APIs with **C#, ASP.NET Core and SQL Server**. Alongside backend development, I practice software quality assurance, study application security, and teach Python in Arabic.

My favorite part of backend development is finding the question hiding behind a simple button. Take **Book now**. What if two people pick the same slot? What if the payment succeeds but the notification fails? Those are the cases I like to sketch out before I write a controller.

```yaml
mohamed@cairo:
  building:  "Booking systems, recruitment APIs and online stores"
  testing:   "QA, API behavior, business rules and permissions"
  studying:  "Application security, Clean Architecture and DDD"
  teaching:  "Python for Beginners at Baassma"
  looking_for: "Junior .NET backend roles and internships"
```

<a name="projects"></a>

## `02` / SELECTED PROJECTS

### [Shatbly ↗](https://github.com/MoSayed335/Servers-Booking-Platform) &nbsp; · &nbsp; Service booking platform

**A customer needs a service today. A worker has two hours free. How do they find each other and agree on a time?**

I built two booking paths. Customers can request help immediately or choose a future slot from a worker’s schedule. Workers manage their availability and showcase previous work. Once the two sides connect, they can chat and follow booking updates in real time.

| Feature | How I built it |
| :--- | :--- |
| Finding a worker | Service categories, worker profiles, portfolios and reviews |
| Choosing a time | Worker availability and separate flows for instant and scheduled requests |
| Staying in sync | SignalR hubs for chat and notifications |
| Paying for a service | Stripe integration and promotion codes |
| Running the application | Hangfire background jobs and ASP.NET Core Health Checks |

**[Try Shatbly](https://shtbly.runasp.net/)** &nbsp; / &nbsp; [Browse the source](https://github.com/MoSayed335/Servers-Booking-Platform)

<table>
<tr>
<td width="50%" valign="top">

### [JobApplication.API ↗](https://github.com/MoSayed335/JobApplication.API)

**Recruitment workflows**

Recruiters publish jobs. Candidates browse openings and submit applications. I separated reads and writes with MediatR and used roles to control recruiter actions.

`ASP.NET Core` `CQRS` `MediatR` `JWT`

</td>
<td width="50%" valign="top">

### [LostAndFound.API ↗](https://github.com/MoSayed335/LostAndFound.API)

**Item reports and ownership claims**

I built this API during an eight-day EraaSoft bootcamp. A unique index enforces the duplicate-claim rule at the database level, even when requests arrive together.

`.NET 9` `Identity` `EF Core` `Hangfire`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Student Management ↗](https://github.com/MoSayed335/Student_Management_System)

**Access to academic records**

Students and instructors need different views of the same records. I worked with row-level security for data access and encryption for national ID numbers.

`SQL Server` `RLS` `Authorization`

</td>
<td width="50%" valign="top">

### [DockerDemo.API ↗](https://github.com/MoSayed335/DockerDemo.API)

**From source code to a container**

I used a small API to practice multi-stage Docker builds, separate the SDK from the runtime and map a local port to the container’s HTTP port.

`.NET 10` `Docker` `Web API`

</td>
</tr>
</table>

<details>
<summary><strong>More work &nbsp; / &nbsp; E-commerce and cinema booking</strong></summary>

- **E-commerce API** — Product search, filtered and paginated catalogs, shopping carts, discounts, Stripe checkout and order management. I also worked on refresh token issuance and revocation.
- **Cinema management** — An ASP.NET Core MVC application with admin tools for managing listings and a customer flow for choosing seats.

[Browse all repositories →](https://github.com/MoSayed335?tab=repositories)

</details>

<a name="booking"></a>

## `03` / SYSTEM ANATOMY — SHATBLY

### What happens after someone clicks “Book now”?

Here’s how I think about a scheduled booking. This simplified design shows where I’d put the checks and which outcomes I’d test.

```mermaid
flowchart TD
    A[Booking request] --> B{Allowed to book?}
    B -->|No| C[Reject request]
    B -->|Yes| D{Slot available?}
    D -->|No| E[Offer another time]
    D -->|Yes| F[Reserve slot in SQL Server]
    F -->|Conflict| E
    F -->|Saved| G[Confirm booking]
    G --> H[Notify worker via SignalR]
    G --> I[Schedule reminder via Hangfire]

    classDef core fill:#171014,stroke:#9F1239,color:#FFF1F2,stroke-width:1.5px;
    classDef decision fill:#450A16,stroke:#EF4444,color:#FFF1F2;
    classDef outcome fill:#261116,stroke:#BE123C,color:#FFF1F2;
    class A,F,G,H,I core;
    class B,D decision;
    class C,E outcome;
```

**The tricky case is two customers seeing the same free slot.** Both requests can pass the availability check before either one saves. For fixed slots, I’d enforce uniqueness on the worker and slot in SQL Server. For bookings with variable durations, I’d check for overlapping time ranges inside a transaction with appropriate isolation.

<details>
<summary><strong>Open my test plan &nbsp; / &nbsp; Five cases worth checking</strong></summary>

| Scenario | Expected behavior |
| :--- | :--- |
| Two customers request the same slot at once | Only one reservation succeeds. The other customer can choose a new time. |
| A customer tries to cancel someone else’s booking | Access is denied and the booking stays unchanged. |
| A customer submits the same request twice | A repeated request with the same idempotency key returns the original outcome. |
| A worker goes offline before confirmation | The booking remains saved and the worker can see it after reconnecting. |
| A reminder runs after cancellation | The job checks the current booking status and skips the reminder. |

I’d use **unit tests** for cancellation rules and **integration tests** with SQL Server for concurrent reservations. An in-memory collection can’t tell me how the database handles two competing writes.

</details>

<a name="stack"></a>

## `04` / TECH STACK

<p align="center">
  <img alt="C#" src="https://img.shields.io/badge/C%23-9F1239?style=for-the-badge&amp;logo=csharp&amp;logoColor=white"/>
  <img alt=".NET" src="https://img.shields.io/badge/.NET-9F1239?style=for-the-badge&amp;logo=dotnet&amp;logoColor=white"/>
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-2B1016?style=for-the-badge&amp;logo=microsoftsqlserver&amp;logoColor=white"/>
  <img alt="Redis" src="https://img.shields.io/badge/Redis-2B1016?style=for-the-badge&amp;logo=redis&amp;logoColor=white"/>
  <br/>
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2B1016?style=for-the-badge&amp;logo=docker&amp;logoColor=white"/>
  <img alt="Git" src="https://img.shields.io/badge/Git-2B1016?style=for-the-badge&amp;logo=git&amp;logoColor=white"/>
  <img alt="GitHub" src="https://img.shields.io/badge/GitHub-2B1016?style=for-the-badge&amp;logo=github&amp;logoColor=white"/>
  <img alt="Postman" src="https://img.shields.io/badge/Postman-2B1016?style=for-the-badge&amp;logo=postman&amp;logoColor=white"/>
  <br/>
  <img alt="Visual Studio" src="https://img.shields.io/badge/Visual%20Studio-2B1016?style=for-the-badge&amp;logo=visualstudio&amp;logoColor=white"/>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-2B1016?style=for-the-badge&amp;logo=visualstudiocode&amp;logoColor=white"/>
  <img alt="Python" src="https://img.shields.io/badge/Python-9F1239?style=for-the-badge&amp;logo=python&amp;logoColor=white"/>
</p>

| Area | What I use |
| :--- | :--- |
| **Backend** | C# · ASP.NET Core Web API · MVC · Razor · LINQ |
| **Data** | SQL Server · Entity Framework Core · Redis |
| **Identity** | ASP.NET Core Identity · JWT · Refresh tokens · Google sign-in · Email verification |
| **Authorization** | Roles · Claims · Policies · Row-level security |
| **Application design** | SOLID · Dependency injection · DTOs · AutoMapper · CQRS · MediatR |
| **Real-time and background work** | SignalR · Hangfire · Health Checks |
| **Testing and delivery** | Unit testing · Postman · Scalar · Git · Docker |
| **Other languages** | Python · C++ · Java |

<a name="teaching"></a>

## `05` / KNOWLEDGE SHARING

At [Baassma](https://baassma.tech/), I designed **48 short lessons** for *Python for Beginners*. Each lesson takes about five to seven minutes and gives students something they can run or change while they follow along.

| First project | What students practice |
| :--- | :--- |
| **Number guessing game** | Read a guess, compare it with a hidden number and keep the loop running until the player gets it right. |
| **Calculator using functions** | Split operations into functions, return results and handle division by zero. |

One question I like asking beginners is **“What changes if you replace `return` with `print`?”** A calculator makes the difference easy to see. Try using the first answer in a second calculation.

[Course code ↗](https://github.com/MoSayed335/Python-For-Beginner) &nbsp; / &nbsp; [Visit Baassma ↗](https://baassma.tech/)

<a name="learning"></a>

## `06` / CURRENT TRAINING

- **Quality assurance (QA)** — Practicing API testing, edge cases, negative scenarios and business rule validation.
- **Application security** — Writing tests that check whether a signed-in user can access only the resources they own.
- **Software architecture** — Exploring how to keep booking rules independent of controllers, database access and notification providers.
- **Networking** — Following an HTTP request from DNS lookup through TCP and TLS to the ASP.NET Core pipeline.

<a name="activity"></a>

## `07` / CONTRIBUTION LOG

<p align="center">
  <a href="https://github.com/MoSayed335?tab=repositories"><img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=MoSayed335&amp;bg_color=0D090B&amp;color=FCA5A5&amp;line=DC2626&amp;point=FFF1F2&amp;area=true&amp;area_color=7F1D1D&amp;hide_border=true&amp;custom_title=Contribution%20Log" alt="Mohamed Sayed’s recent GitHub contributions"/></a>
</p>

---

## `08` / CONTRIBUTION SNAKE

<div align="center">

<img src="https://raw.githubusercontent.com/MoSayed335/MoSayed335/output/github-contribution-grid-snake-dark.svg" width="100%" alt="GitHub contribution snake"/>

</div>

---

<div align="center">
  <h2>OPEN FOR COLLABORATION</h2>
  <p><em>Discipline in every detail. Progress in every commit.</em></p>
  <p>I'm looking for a junior .NET backend role or internship in Egypt or remotely.</p>
  <p><a href="mailto:mo.sayed2037@gmail.com"><strong>mo.sayed2037@gmail.com</strong></a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/mo7amed-abdelkader/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://mosayed335.github.io/MYPortfolio/">Portfolio</a></p>
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:08090B,35:21090D,70:780C1C,100:100609&amp;height=110&amp;section=footer" width="100%" alt=""/>
</div>
