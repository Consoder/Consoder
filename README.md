![Kartik Bhargava, full-stack and backend engineer, beside an illustrated portrait](./assets/editorial-cover.svg)

[Portfolio ↗](https://kartik-portfolio-6k36.vercel.app/)　·　[LinkedIn ↗](https://www.linkedin.com/in/kartik-bhargava-248796257)　·　[Email me](mailto:kartikbhargava1111@gmail.com)

I build APIs and the interfaces people use to explore their data. I’m studying computer science at SKIT and I’m open to full-stack and backend roles, including remote work.

## Pulse.io

*What should a visitor have to wait for when they click a short link?*

![Pulse.io request flow. A click reaches the link API, which returns the redirect and queues analytics separately through BullMQ.](./assets/pulse-routes.svg)

**For the visitor** · Express looks up the destination in Redis and redirects them. On a cache miss, it reads from MongoDB and caches the destination for the next click.

**For the link owner** · A BullMQ worker processes click data in the background. The dashboard shows which campaigns brought people in, where they came from, and which devices they used.

[Read the Pulse.io source ↗](https://github.com/Consoder/Pulse.io)

## Selected builds

### [ROASTCODE ↗](https://github.com/Consoder/ROASTCODE)

A code reviewer for seven languages. Each submission gets a SHA-256 fingerprint, so when someone submits identical code, FastAPI can return the review already stored in Redis.

### [Vision Navigation ↗](https://github.com/Consoder/Vision-Based-Autonomous-Navigation-System)

A 121K-parameter steering model drives a simulator on CPU. Grad-CAM overlays let me inspect which parts of the road influenced a turn.

**Also on my workbench** · [Multi-tenant notes API](https://github.com/Consoder/saas-notes-app) · [SMS spam classifier](https://github.com/Consoder/SMS-IDENTIFIER)


## Experience

**Wisflux Pvt. Ltd.** · Full-Stack Engineering Intern · May–Jun 2026  
Built REST endpoints and authorization features for a MERN link-management platform.

**KisTechno Software Pvt. Ltd.** · Python & Machine Learning Intern · May–Jul 2025  
Collected driving frames, trained a steering model, and evaluated it in a simulator. After mentor feedback, I added Grad-CAM overlays to inspect what the model saw.

**SKIT** · B.Tech in Computer Science & Engineering · Class of 2027 · 8.3 CGPA

<details>
<summary><strong>Tools I work with</strong></summary>

- **Languages** · TypeScript, JavaScript, Python, C++, C, SQL
- **Applications** · React, Next.js, Tailwind CSS, Node.js, Express, FastAPI
- **Data & delivery** · PostgreSQL, MongoDB, Redis, Docker, AWS, GitHub Actions

</details>

<details>
<summary><strong>Highlights &amp; coursework</strong></summary>

- Placed second at an IEEE hackathon with a working prototype and go-to-market strategy.
- Coordinated a DevOps workshop for 100+ students.
- HackerRank SQL (Advanced) · AWS Cloud Practitioner Essentials · Google Vertex AI Prompt Design · Deloitte Data Analytics Job Simulation

</details>
