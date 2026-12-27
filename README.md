<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,100:7c3aed&height=180&section=header&text=Jasmeet%20Singh%20Wadhwa&fontSize=44&fontColor=ffffff&fontAlignY=36&desc=AI%20%2F%20Backend%20Engineer%20%C2%B7%20NYU%20MS%20CS%20%2726%20%C2%B7%20New%20York&descSize=18&descAlignY=58&animation=fadeIn" alt="Jasmeet Singh Wadhwa, AI and backend engineer, New York" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=8B5CF6&center=true&vCenter=true&width=620&lines=I+build+the+backend+that+makes+LLMs+behave.;RAG+that+cites+its+sources+or+refuses.;One+API+in+front+of+Claude+and+Gemini.;Open+to+new+grad+AI+and+backend+roles." alt="I build the backend that makes LLMs behave"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jasmeet-singh-wadhwa/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://portfolio-website-ten-kappa-14.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:j.wadhwa.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

**AI and backend engineer in New York City. MS CS, NYU Tandon '26. Open to full-time new grad roles.**

I build the backend around LLMs: retrieval, evals, failover, cost tracking. Then I measure whether each piece was worth adding.

---

## 🚀 Projects

### 🔀 [LLMGateway](https://github.com/Jasmeet-011/LLMGateway)

One FastAPI service in front of Claude and Gemini, with auth, rate limits, caching, retries, a circuit breaker, provider fallback and per-attempt cost tracking.

- **Served 100% of requests through a 30-second provider outage** with fallback on, and 0% with it off (k6 load test at 50 req/s, mock providers).
- **Adds about 1 ms of latency at p50.**
- Runs with one `docker compose up`. No API key needed.

`Python` `FastAPI` `Postgres` `Redis` `Prometheus` `Docker`



### 🛡️ [AgentGuard](https://github.com/Jasmeet-011/AgentGuard)

A research assistant for financial advisors that answers questions over SEC filings, cites a source for every sentence, and refuses when the documents don't have the answer.

- LangGraph pipeline: policy guard, query decomposition, hybrid retrieval with reranking, generation, optional verifier.
- **Every component can be switched off and measured** against 22 hand-verified questions. The verifier showed no gain, so it ships off by default.
- Traces time, tokens and cost for every step.

`Python` `LangGraph` `Qdrant` `BM25` `Claude API` `Streamlit`

### 📣 [FranchiseAds](https://github.com/Jasmeet-011/FranchiseAds)

A Spring Boot service that writes localized Google Ads copy for every location of a franchise brand, and only lets copy that passes strict rules reach human review.

- **The validator decides, not the model.** Copy that breaks a rule gets one regeneration, then it's flagged and blocked from review.
- **Every request's Claude phase is capped at 50 seconds**, retries included, and no database transaction stays open during a model call.
- 344 tests run in CI, including integration tests on real Postgres.

`Java 21` `Spring Boot` `Postgres` `Flyway` `Testcontainers` `Docker` `Claude API`

---

## 💼 Experience

- **Software Developer, Tiny Archives** (Nov 2026 to present)
- **Research, NYU, with Prof. Dennis Shasha.** Testing whether one operations system can serve many industries when every industry rule lives in config instead of code.
- **Software Engineering Intern, Qualitest** (Jun to Aug 2025). Worked on LLM prompt pipelines for COCO, an AI test-generation platform. Fixed inconsistent test cases caused by malformed output entering the pipeline.
- **Teaching Assistant, Object-Oriented Programming, NYU**

**Published:** IEEE paper on hybrid gradient boosting for dynamic pricing

---

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,java,ts,js,cpp,fastapi,spring,nodejs,react,nextjs&perline=10" alt="Python, Java, TypeScript, JavaScript, C++, FastAPI, Spring, Node.js, React, Next.js"/>
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=redis,mongodb,postgres,docker,aws,gcp,git,linux&perline=8" alt="Redis, MongoDB, Postgres, Docker, AWS, GCP, Git, Linux"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API"/>
  <img src="https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph"/>
  <a href="https://www.credly.com/badges/0f2262c3-59d5-483b-8860-7b3e987382e3/public_url"><img src="https://img.shields.io/badge/AWS-Solutions_Architect_Associate-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Solutions Architect Associate"/></a>
  <a href="https://www.credly.com/badges/dd32cf7b-7572-4b7c-b2af-0c9050238123/public_url"><img src="https://img.shields.io/badge/AWS-Cloud_Practitioner-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS Cloud Practitioner"/></a>
</p>

---

<p align="center">
  <b>Building something with LLMs that needs a solid backend? Let's talk.</b><br/>
  📫 <a href="mailto:j.wadhwa.dev@gmail.com">j.wadhwa.dev@gmail.com</a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,100:1e1b4b&height=110&section=footer" width="100%" alt=""/>
</p>
