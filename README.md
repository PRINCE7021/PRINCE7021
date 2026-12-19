<div align="center">

<img src="assets/header.svg" width="100%" alt="Prince Singh — B.Tech CSE '29 | Systems & DSA (C++), Applied ML, AI Agents, Full-Stack" />

<br />
<br />

[![GitHub](https://img.shields.io/badge/GitHub-PRINCE7021-0F172A?style=flat-square&labelColor=0B0F17&logo=github&logoColor=E2E8F0)](https://github.com/PRINCE7021)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Prince%20Singh-0F172A?style=flat-square&labelColor=0B0F17&logo=linkedin&logoColor=38BDF8)](https://www.linkedin.com/in/prince-singh-5a5b2339b/)
[![MERN App](https://img.shields.io/badge/Live%20App-Vercel-0F172A?style=flat-square&labelColor=0B0F17&logo=vercel&logoColor=10B981)](https://shared-household-tracker.vercel.app)
[![ML App](https://img.shields.io/badge/ML%20App-Streamlit-0F172A?style=flat-square&labelColor=0B0F17&logo=streamlit&logoColor=38BDF8)](https://ml-major-project-ubezyxayqfl8txrftjbsbg.streamlit.app/)
[![Email](https://img.shields.io/badge/Email-singh2007prince%40gmail.com-0F172A?style=flat-square&labelColor=0B0F17&logo=gmail&logoColor=E2E8F0)](mailto:singh2007prince@gmail.com)

</div>

<br />

Computer Science undergraduate building **benchmarked C++ systems**, **leak-free ML pipelines**, **guardrailed AI agent tooling**, and **tested full-stack web apps**. I focus on reproducible builds (CI-verified `C++20`), explicit complexity and error analysis, fail-closed input validation, and shipped cloud deployments rather than bare prototypes.

---

### Flagship Projects

| Project | Engineering Problem & Technical Proof | Core Stack |
| :--- | :--- | :--- |
| **[`dsa-cpp-vault`](https://github.com/PRINCE7021/dsa-cpp-vault)**<br /><sub>1 ★ · CI Passing</sub> | **Problem:** Need a portable, interview-ready C++ DSA reference without `<bits/stdc++.h>`.<br />**Proof:** **9 modular domains** (STL, sliding window, binary search, backtracking, LRU/monotonic stacks, LCA, Trie/DSU/Segment Trees, graphs, DP) with complexity lookup tables, 100-problem roadmap, and **GitHub Actions CI verified** under `g++ -std=c++20 -O2 -Wall -Wextra`. | `C++17/20`<br />`STL`<br />`GitHub Actions` |
| **[`ML-Major-Project`](https://github.com/PRINCE7021/ML-Major-Project)**<br /><sub>[Live Demo](https://ml-major-project-ubezyxayqfl8txrftjbsbg.streamlit.app/)</sub> | **Problem:** Manual residential property appraisal is slow and inconsistent across Navi Mumbai nodes.<br />**Proof:** Leak-free `ColumnTransformer` + `Pipeline` across 950 records (~2% intentional missingness). Benchmarked Linear (`R² 0.9700`), Decision Tree (`R² 0.9917`), and **Random Forest (`R² 0.9961`, `MAE ₹7.36L`, `RMSE ₹9.18L`)**, serialized with `joblib` and cross-version fallback on Streamlit Cloud. | `Python`<br />`scikit-learn`<br />`pandas` · `joblib`<br />`Streamlit` |
| **[`mcp-`](https://github.com/PRINCE7021/mcp-)**<br /><sub>AI Agent Toolchain</sub> | **Problem:** Raw LLM assistants fabricate campus facts and lack safe tool boundaries.<br />**Proof:** Official `@modelcontextprotocol/sdk` **stdio MCP server** (`get_timetable`, `get_fee_status`, `hostel-rules://campus/rules`), progressive-disclosure agent skills with anti-fabrication lookups, path-traversal guardrail hook (`protect_folder.sh`), and **6 passing skill tests**. | `MCP`<br />`Node.js`<br />`Python` · `Shell` |
| **[`DSA-Expression-Calculator-CaseStudy11`](https://github.com/PRINCE7021/DSA-Expression-Calculator-CaseStudy11)**<br /><sub>C++11 Benchmarks</sub> | **Problem:** Evaluating nested infix arithmetic safely without built-in `eval()`.<br />**Proof:** Modular tokenizer + `std::chrono` benchmark comparing Shunting-Yard Infix-to-Postfix vs. Two-Stack Direct parsing across `N = 100` to `50,000` tokens (50 runs/size). Both hit **`25/25` validation parity**; Two-Stack Direct cuts peak auxiliary memory to **`30.5` vs. `39,520.8` elements** at `N = 50,000`. | `C++11`<br />`Stacks`<br />`Parsing` |
| **[`DSA-FinalProject`](https://github.com/PRINCE7021/DSA-FinalProject)**<br /><sub>AssetTrack Engine</sub> | **Problem:** Financial ledgers require fast lookup, safe undo, fair queues, and risk-aware settlement.<br />**Proof:** Modular C++ engine using `unordered_map` `O(1)` lookup, `stack` dividend rollback snapshots, `queue` FIFO allocation, stable Merge Sort `O(n log n)`, weighted graph **Dijkstra** lowest-risk settlement path, and greedy diversification scoring. | `C++`<br />`Graphs`<br />`Hash Maps` |
| **[`shared-household-tracker`](https://github.com/PRINCE7021/shared-household-tracker)**<br /><sub>[Live Demo](https://shared-household-tracker.vercel.app)</sub> | **Problem:** Flatmates buy duplicate groceries and lose track of shared pantry expiry.<br />**Proof:** Full-stack MERN app with `bcryptjs` + JWT household isolation, 6-char join codes, backend-enforced **HTTP `409 Conflict` duplicate prevention**, one-click pantry restock, and **19 automated integration tests** deployed on Vercel, Render & MongoDB Atlas. | `React 18`<br />`Node.js` · `Express`<br />`MongoDB Atlas` · `JWT` |

<details>
<summary><b>Additional Engineering Work</b> (AI Pipelines, Desktop Java &amp; Systems CLI)</summary>

<br />

| Project | Summary &amp; Verification | Stack |
| :--- | :--- | :--- |
| **[`PaySphere-KYC-Prompt-Engineering`](https://github.com/PRINCE7021/PaySphere-KYC-Prompt-Engineering)** | 4-stage chained KYC &amp; loan document audit workflow (`v1.2`) with fail-closed PII scrubbing, 26-field provenance extraction, deterministic risk tiering, and `PENDING_OFFICER_SIGN_OFF` human lock. Audited 50 synthetic packets (`80.45 ms` fallback); **`30/30` live DeepSeek-R1**, **`10/10` ChatGPT** reliability runs, and **`26/26` automated tests**. | `Python` · `Prompt Engineering` · `LLM Evals` |
| **[`retail-sales-analysis-system`](https://github.com/PRINCE7021/retail-sales-analysis-system)** | Zero-dependency Core Java Swing desktop application with clean `SalesAnalysisService` / `RetailSalesGUI` separation, Indian Rupee formatting, revenue benchmarking, and **19 automated unit tests**. | `Java` · `Swing` · `OOP` |
| **[`C-FinalProject`](https://github.com/PRINCE7021/C-FinalProject)** | Menu-driven C++17 Electricity Billing System with progressive 4-slab marginal tariffs (`double` precision against 32-bit overflow) and strict `std::getline` + `std::stoll` EOF-safe CLI validation. | `C++17` · `CLI` |

</details>

---

### Technical Stack

| Domain | Technologies (Evidenced in Public Repositories) |
| :--- | :--- |
| **Languages & Systems** | `C++11/17/20` · `Python` · `Java` · `JavaScript (ES6+)` · `SQL` · `HTML5` · `CSS3` · `Shell` |
| **ML & AI Engineering** | `pandas` · `scikit-learn` · `joblib` · `Streamlit` · `Jupyter Notebook` · `Model Context Protocol (MCP)` · `Prompt Engineering & Eval Harnesses` |
| **Web & Databases** | `React 18 (Vite)` · `Node.js` · `Express.js` · `MongoDB Atlas (Mongoose)` · `REST APIs` · `JWT / bcryptjs` |
| **Tooling, Testing & Cloud** | `Git` · `GitHub Actions (CI)` · `Vercel` · `Render` · `Postman` · `Supertest` · `unittest` · `Cisco Packet Tracer` |

---

### Currently

- **Deepening:** C++20 data structures & graph algorithms, reliable AI agent tooling, and relational/document database design.
- **Seeking:** **Software Engineering, Backend, and Applied ML Internships** (2026–2027) — reach out via [singh2007prince@gmail.com](mailto:singh2007prince@gmail.com) or [LinkedIn](https://www.linkedin.com/in/prince-singh-5a5b2339b/).
