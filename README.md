## Hi, I'm Parmida 👋

I test software and the data behind it. I spent three years as a data analyst making sure reports could be trusted, then moved into QA automation during my MSc at the University of Genoa. Lately I work on **testing AI systems**: using LLMs as judges, and checking those judges against people.

📍 Genoa, Italy · open to relocation and remote work

---

### 🔍 Projects

#### QA automation & AI testing

**[AUREA: AI-assisted web platform auditor](https://github.com/parmida-shahani/AUREA-Web-Platform-Auditor)**
Audits a live website for UI, API, security and GDPR issues in one browser session. Python + Playwright collect the page, its API calls and cookies; a local Llama 3 model judges privacy text and error messages. 21 indicators per run, tested on PagoPA and Just Eat UK. First-author paper, accepted and presented at IEEE SEEDA-CECNSM 2026.

**[LLM Evaluation Suite](https://github.com/parmida-shahani/llm-evaluation-suite)**
Pytest suite that tests an AI support chatbot before it goes live: answer accuracy with an LLM-as-a-judge, 10 prompt-injection attacks and consistency at temperature 0. On its first run it caught a real system-prompt leak.

**[Playwright E2E Framework](https://github.com/parmida-shahani/playwright-e2e-framework)**
UI tests for an e-commerce demo site with Playwright, pytest and the Page Object Model. 22 tests on Chromium, Firefox and WebKit in GitHub Actions, with known bugs tracked as strict xfail.

**[API Test Suite](https://github.com/parmida-shahani/api-test-suite)**
REST API tests for Restful-Booker with pytest and requests: auth, CRUD, JSON schema validation. 18 pass and 6 document real API bugs (wrong status codes), checked every week in CI.

**[JMeter Performance Tests](https://github.com/parmida-shahani/jmeter-performance-tests)**
Load test for a FastAPI shop API in Docker, with a p95 and error-rate gate in GitHub Actions. It points to the search endpoint as the bottleneck, about 4x slower than the rest.

#### Data

**[Data Quality Pipeline](https://github.com/parmida-shahani/data-quality-pipeline)**
12 data quality rules in SQL for NYC taxi trips: removes 18 broken trips (like 9.4 miles in 7 seconds), flags 178 suspicious ones and writes a report. 37 pytest tests.

**[NYC Taxi Analysis](https://github.com/parmida-shahani/nyc-taxi-analysis)**
SQL + Python analysis on the cleaned data: when demand peaks, why airports are 6% of trips but 17% of revenue, and a tipping gap worth checking with the data owner.

**[Smart Factory Scheduling](https://github.com/parmida-shahani/smart-factory-scheduling)**
MSc course project: multi-objective scheduling of a small production line with constraint optimisation (ProcessScheduler + Z3), with Gantt charts of the optimal plan.

### 📄 Publication

**AUREA: an LLM-Augmented Web Platform Auditing Framework**, first author. Accepted and presented at IEEE SEEDA-CECNSM 2026, Thessaloniki (proceedings in press).

Master's thesis: [A Human-Factor-Centered Framework for Automated Evaluation of Industrial Digital Platforms](https://zenodo.org/records/24930020)

### 🛠️ What I work with

| Area | Tools |
| :--- | :--- |
| Test automation | Python, Pytest, Playwright, REST API testing, JSON Schema |
| AI / LLM testing | Ollama, Llama 3, LLM-as-a-judge, prompt-injection testing, RAG (LangChain) |
| Performance & quality | Apache JMeter, SonarQube, Docker, GitHub Actions |
| Data | SQL (SQL Server, SQLite), pandas, Power BI, data quality checks, optimisation (Z3) |

### 📫 Get in touch

[LinkedIn](https://www.linkedin.com/in/parmidashahani/) · [parmida.shahani98@gmail.com](mailto:parmida.shahani98@gmail.com)
