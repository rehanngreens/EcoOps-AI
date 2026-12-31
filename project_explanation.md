# EcoOps AI — Team Explanation Guide

**Read this once fully (15 min). Then re-read Sections 1, 3, 5, 6 and 12 twice — that's what teachers ask.**
Everything here is in simple language, but keeps the real technical names so you sound confident.

---

## 1. What is this project? (the 30-second answer — memorize this)

> **"EcoOps AI is a web application that checks a cloud app's setup files *before* the app is launched, finds wasted resources using AI, calculates the electricity, carbon and cost impact, and gives an improved setup file for the engineer to review — so that cloud apps use only the resources they actually need. It never changes or launches anything by itself."**

If you remember only one paragraph, remember that one.

---

## 2. The one analogy that explains everything (use this in the viva)

**A cloud app's setup file is like a RECIPE.** Instead of clicking buttons to build a server, engineers write a recipe file ("use 4 cups of CPU, 8 cups of memory") and the cloud kitchen cooks from it.

Our project is a **smart kitchen reviewer**:

1. You give it the recipe (the setup file).
2. It predicts how much food will actually be eaten (how much CPU/memory the app truly uses).
3. It tells you the cost of cooking, electricity used, and pollution created.
4. It suggests a better recipe ("3 cups is enough") — but **never cooks anything itself**. The chef (engineer) decides.

This one analogy answers half of the teacher questions. Use the words "setup file" and "recipe" together.

---

## 3. The basics you MUST understand (infrastructure, IaC, and the 3 file formats)

### What is "infrastructure"?
For any app to run, it needs machines: **servers** (powerful computers), **storage** (disks), and **networks**. On the cloud, you RENT all of these instead of buying them. All the rented parts together = **infrastructure**.

*Analogy:* opening a shop needs a building, electricity, and shelves — that's the shop's infrastructure. Cloud = renting a shop floor that can grow or shrink any day.

### What is IaC (Infrastructure as Code) and why is it used?
- **Old way:** log into the cloud website and click buttons to create each server by hand — slow, mistakes happen, no record, impossible to repeat exactly.
- **IaC way:** write everything in a **text file** (the recipe): "2 machines, 4 GB memory each, 3 copies of the app." The cloud reads the file and builds exactly that.
- **Why engineers love it:** repeatable (same file = same setup every time), shareable with the team, version-controlled (like saving drafts of a document), and **reviewable before building**.
- **Why it matters for OUR project:** the file exists *before* deployment — so it is the perfect place to catch waste **before** any money or electricity is spent. That's exactly where EcoOps AI works.

### The 3 file formats our project supports (and their role in the project)

| Format | What it is | What its file describes | What our parser reads from it |
|---|---|---|---|
| **Kubernetes** | The industry-standard "manager" that runs containerized apps across many machines at large scale — it restarts crashed apps and scales copies up/down automatically | Containers of the app, **CPU & memory limits per container, replica count, storage** | CPU, memory, replicas, storage — the core inputs for prediction |
| **Docker Compose** | The lightweight version — runs a multi-container app on **one machine**; used for development and small projects | One `docker-compose.yml` listing each service, its image, and resource limits | The services and their resource limits |
| **Terraform** | Plans **whole cloud infrastructure** (virtual machines, networks — not just containers) across clouds like AWS, written in HCL language | e.g., "create 3 AWS EC2 virtual machines of size t3.medium" | **Instance types (machine sizes) and counts** — where big savings live |

**Why these 3 and how they connect:** Terraform plans the *machines*, Kubernetes runs the *apps* on those machines, Docker Compose is the *simple single-machine* option. Together they cover how almost every real team deploys today — so supporting these 3 makes our tool useful in the real world.

*If asked "why only these 3?":* "They are the industry-standard trio. Our parser design is modular, so new formats like Helm or Pulumi can be added without changing the rest of the system."

### How they flow through OUR project
Upload any of the 3 formats → the matching **parser** extracts CPU, memory, replicas, storage, instance types → **feature extraction** → **ML predicts real usage** → **energy/carbon/cost** → **safety rules** → **suggestions + score** → an **optimized copy in the SAME format** you uploaded (round-trip validated through the same parser). The engineer uploads Kubernetes, gets improved Kubernetes back.

---

## 4. What problem does it solve?

- Cloud apps are usually given **more resources than they need** (to be "safe"). This is called **overprovisioning**.
- Wasted resources = wasted **electricity** + higher **cloud bills** + more **carbon emissions** (data centres already consume a huge share of world electricity).
- Existing tools only show problems **after** the app is running (money already wasted). Nobody checks the setup file **before** launch.
- **EcoOps AI checks before launch**, predicts real usage with AI, and prepares the improved file — waste is prevented, not discovered.

---

## 5. Key words you MUST know (glossary — learn these 10)

| Term | Simple meaning |
|---|---|
| **Cloud** | Renting computers over the internet instead of buying your own |
| **IaC (Infrastructure as Code)** | The "recipe file" that describes what cloud resources an app needs. A text file, not clicking buttons |
| **Kubernetes / Docker Compose / Terraform** | The 3 popular "recipe languages" (formats) our tool understands |
| **CPU / Memory (RAM)** | The computing power and working memory given to an app |
| **Replicas** | How many copies of the app run at once (more copies = more resources) |
| **Overprovisioning** | Giving more CPU/memory than the app actually uses = waste |
| **Machine Learning (ML)** | AI that learns patterns from past data to make predictions |
| **Random Forest** | The specific ML model we use (many "decision trees" voting together) |
| **Carbon emissions (CO₂e)** | Pollution produced by generating the electricity data centres use |
| **Review-only** | Our system suggests files; a human applies them. Never auto-changes anything |

---

## 6. The TWO MODES (teachers almost always ask this)

### Mode A — "Analyze my existing setup" (the app is already planned)
1. Engineer **uploads** their setup file (Kubernetes, Docker Compose, or Terraform) + a small description of the app's workload.
2. System **reads** the file and extracts resources: CPU, memory, replicas, storage.
3. **AI predicts** how much the app will actually use.
4. System **calculates** electricity (kWh), carbon (kg CO₂e), and cost.
5. **Checks safety rules** (e.g., "don't go below 2 copies" — so performance never breaks).
6. Gives **explained suggestions + a score out of 100**.
7. Outputs an **optimized COPY** of the file for download. **The original file is never changed. Nothing is deployed.**

### Mode B — "Design me a new setup" (starting from zero, no file at all)
1. Engineer just **describes what the app needs** (traffic, memory, reliability).
2. System **generates several possible infrastructures** (candidate designs).
3. **Evaluates every candidate** with the same AI + calculations as Mode A.
4. Shows a **ranked list with scores**; engineer picks one — or clicks **"Let EcoOps AI choose"**.
5. System **generates a fresh setup file** ready for review.
6. If the requirements are impossible, it **clearly rejects with a reason** instead of giving a broken answer.

**One-line summary:** Mode A = *check what you already wrote*. Mode B = *write it for you from scratch*. Both share the same AI brain in the middle.

---

## 7. How does the project actually work? (the pipeline, step by step)

```
Engineer → Web Dashboard → API → [Mode A: read file] or [Mode B: take requirements]
       → ML model predicts real usage
       → Energy + Carbon + Cost calculated
       → Safety rules checked
       → Suggestions + Score (0–100)
       → Improved/generated setup file → saved in database → engineer reviews
```

Say it like this: **"Read → Predict → Calculate → Check → Suggest → Score → Output. Nothing deploys."**

---

## 8. The technical side (what each part is, and what to say if asked)

### Frontend (what the user sees)
- **React** — the most popular technology for building website interfaces. Made with TypeScript (a safer version of JavaScript), built with **Vite**.
- Pages: **Upload page** (Mode A), **Generate page** (Mode B), **Dashboard** (results: scores, charts, recommendations).
- *If asked:* "The dashboard shows the analysis report — sustainability score, predicted usage, energy/carbon/cost numbers, and the recommendations with explanations."

### Backend (the brain/API)
- **Python + FastAPI** — FastAPI is a modern, industry-standard Python framework for building APIs (the messenger between website and logic).
- Main endpoints (web addresses the frontend calls): `/api/v1/analyze` (Mode A) and `/api/v1/generate` (Mode B).
- Inside the backend are separate "engines" (modules), each doing one job:
  - **Parsers** — read the 3 file formats (Kubernetes / Docker Compose / Terraform)
  - **Prediction service** — calls the ML model
  - **Estimation service** — energy, carbon, cost math
  - **Constraint engine** — the safety rules
  - **Recommendation engine** — creates the suggestions with reasons
  - **Score service** — the 0–100 sustainability score (weighted mix of 5 parts: resource efficiency, energy efficiency, carbon impact, cost efficiency, constraint compliance)
  - **Generation engine** — writes the optimized/new setup file

### Machine Learning (the AI)
- **scikit-learn** (the standard Python AI library), model = **Random Forest**.
- **Trained on the Google Cluster Trace** — real, public data from Google's own data centres showing how thousands of real apps actually used their resources. We also added **synthetic (generated) extra data** to improve accuracy.
- It **predicts CPU and memory utilization** for a given workload — i.e., "this app will really use ~40% of what you gave it."
- *If asked "is the prediction accurate?":* "It's a regression model validated on held-out real trace data, and the system shows confidence with each prediction. Predictions are decision support — the engineer always reviews."

### Database
- **PostgreSQL** (professional open-source database) in production; **SQLite** (simple file database) for development.
- Stores every analysis, prediction, recommendation, and generated file — so **any past analysis can be reopened and replayed**.
- Database structure is managed by **Alembic migrations** (version control for the database — 5 migrations so far).

### Docker (packaging)
- The whole system runs as **Docker containers** — like sealed lunchboxes containing the app + everything it needs, so it runs the same on any computer.
- **Docker Compose** starts everything with one command: frontend (served by **Nginx**), backend, database. Production setup has health checks and runs non-root (security hardening).

### CI/CD (automatic quality checking)
- **GitHub Actions** — every time we push code, GitHub automatically runs **all tests**. If anything breaks, we know immediately.

---

## 9. Requirements

**Hardware:** normal laptop — Intel i5 / Ryzen 5 or above, 8 GB RAM (16 GB better for ML training), 256 GB SSD.

**Software:** Python 3.11, FastAPI, React + TypeScript + Vite, scikit-learn, NumPy, pandas, PostgreSQL/SQLite, Docker + Docker Compose, Nginx, Git/GitHub, GitHub Actions. Dataset: **Google Cluster Trace**. Tools: VS Code, Postman, Chrome.

**One-liner if asked:** "Everything is free and open-source — no licences, no cloud bills needed to develop."

---

## 10. Numbers to memorize (throwing real numbers = instant credibility)

| Number | What it means |
|---|---|
| **317** | Backend automated tests — all passing |
| **22** | ML test suite — all passing |
| **44** | Frontend tests — all passing |
| **63** | End-to-end checks of every project phase — all passing |
| **~94%** | Backend code coverage (how much of the code the tests verify) |
| **5** | Components of the sustainability score |
| **3** | IaC formats supported (Kubernetes, Docker Compose, Terraform) |
| **2** | Modes (A: analyze existing, B: design new) |

Say: *"The project is not just designed — it is fully built and verified by an automated test battery running in CI."*

---

## 11. What each member did (work plan — know YOUR part and say it in one line)

| Member | Role | One-line for the viva |
|---|---|---|
| **Rehann John** | Coding & Technical Implementation (backend, ML pipeline, integration) | "I built the system end to end." |
| **Krishna Priya P R** | Product & Frontend Design, Monitoring & QA | "I designed the product and the screens, and monitored quality." |
| **Edwin Paul** | Testing & Validation | "I tested the system and validated the results." |
| **Joyel P J** | Documentation & Resource Allocation | "I handled documentation and managed resources." |
| **Jesteena K J** | Research, Data Collection & ML Dataset Support | "I handled the research and the data the AI learns from." |

---

## 12. Likely teacher questions & your answers

**Q: What is your project in one line?**
A: An AI-powered web app that checks cloud setup files before deployment and prepares optimized files for review — saving electricity, carbon, and cost.

**Q: What is IaC / a setup file?**
A: "A text file that describes what cloud resources an app needs — like a recipe. Engineers write the recipe and the cloud builds from it. Kubernetes, Docker Compose and Terraform are its three popular formats."

**Q: Which AI/ML did you use?**
A: A Random Forest model from scikit-learn, trained on Google's real cluster data (Google Cluster Trace) plus synthetic data. It predicts the CPU and memory an app will actually use.

**Q: How does it calculate energy and carbon?**
A: From the predicted usage — CPU and memory usage over time, converted to electricity (kWh), then multiplied by the carbon intensity of the electricity grid to get CO₂ emissions, and by cloud prices for cost.

**Q: What are the two modes?**
A: Mode A analyzes an existing setup file; Mode B designs a new setup from just the workload description. Both share the same AI + estimation core.

**Q: Does it deploy anything?**
A: No — by design. It only produces files for engineer review. This makes it completely safe and zero-risk to adopt.

**Q: How do you know it works?**
A: 317 backend, 22 ML and 44 frontend automated tests, ~94% backend coverage, 63 end-to-end checks — all passing automatically in CI on every code change.

**Q: What is the sustainability score?**
A: A 0–100 number, a weighted average of 5 parts: resource efficiency, energy efficiency, carbon impact, cost efficiency, and constraint compliance.

**Q: Why is this different from AWS/Azure optimizer tools?**
A: Those only analyze apps that are already running. Ours checks the setup file BEFORE launch — that's when changing is free. And we combine energy + carbon + cost + safety in one tool, which none of them do.

**Q: What are the limitations? (answer honestly — it shows maturity)**
A: (1) The ML model predicts workload utilization, not the electricity meter of a server directly — energy is derived from predicted usage. (2) The Terraform parser supports the AWS EC2 subset, and Docker Compose parser the services subset — we support the most common parts first. (3) Cloud deployment of the tool itself is a planned final phase.

---

## 13. Golden rules for the review

1. **Never say "I think it does..."** — say "The system does..." and use Section 7's chain: *read → predict → calculate → check → suggest → score → output*.
2. **"Review-only, never auto-deploys"** — repeat this; it's our safety selling point, and teachers like it.
3. If you don't know a detail: *"That part was handled by Rehann — the technical lead — but at a high level, it works like this: [use the pipeline chain]."*
4. Use the **recipe analogy** (Section 2) whenever a teacher looks confused.
5. Speak the **numbers** (Section 10) — they prove the project is real and finished.
