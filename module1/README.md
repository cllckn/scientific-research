# Module 1: Foundations of Scientific Research in Information Technology

<!-- TOC -->
* [Module 1: Foundations of Scientific Research in Information Technology](#module-1-foundations-of-scientific-research-in-information-technology)
  * [1. Introduction to Scientific Research in Information Technology](#1-introduction-to-scientific-research-in-information-technology)
  * [2. Research Areas and Domains in Information Technology](#2-research-areas-and-domains-in-information-technology)
  * [3. Scientific Research vs. Software Development and Engineering](#3-scientific-research-vs-software-development-and-engineering)
  * [4. Scientific Research Lifecycle in Information Technology](#4-scientific-research-lifecycle-in-information-technology)
    * [1. Problem Identification](#1-problem-identification)
    * [2. Literature Review](#2-literature-review)
    * [3. Research Questions & Hypotheses](#3-research-questions--hypotheses)
    * [4. Methodology Design](#4-methodology-design)
    * [5. Implementation & Data Collection](#5-implementation--data-collection)
    * [6. Data Analysis & Interpretation](#6-data-analysis--interpretation)
    * [7. Dissemination & Peer Review](#7-dissemination--peer-review)
    * [8. Iteration & Future Research](#8-iteration--future-research)
  * [5. Research Problems, Research Questions, and Hypotheses](#5-research-problems-research-questions-and-hypotheses)
    * [Research Problem (Problem Identification & Motivation)](#research-problem-problem-identification--motivation)
    * [Research Questions (RQs)](#research-questions-rqs)
    * [Hypotheses](#hypotheses)
    * [How Hypotheses Are Used](#how-hypotheses-are-used)
    * [Example (RESTful Service Case Study)](#example-restful-service-case-study)
    * [Interpreting Unexpected Results](#interpreting-unexpected-results)
    * [Relationship Between Research Problems, Research Questions, and Hypotheses](#relationship-between-research-problems-research-questions-and-hypotheses)
  * [6. Research Types in Information Technology](#6-research-types-in-information-technology)
    * [1. Research Types Based on Purpose](#1-research-types-based-on-purpose)
    * [2. Research Types Based on Methodology](#2-research-types-based-on-methodology)
    * [3. Research Types Based on Data Characteristics](#3-research-types-based-on-data-characteristics)
    * [4. Research Types Based on Research Strategy](#4-research-types-based-on-research-strategy)
  * [7. Reproducibility, Replicability, and Transparency in Scientific Research](#7-reproducibility-replicability-and-transparency-in-scientific-research)
    * [Version Control and Research Project Management](#version-control-and-research-project-management)
  * [Practical Activities and Case Study Preparation](#practical-activities-and-case-study-preparation)
    * [Case Study 1: Performance Evaluation of RESTful Service with Different DatabasecBackends](#case-study-1-performance-evaluation-of-restful-service-with-different-databasecbackends)
    * [Practical Activity 1: Setting Up the Development Environment for Case Study 1](#practical-activity-1-setting-up-the-development-environment-for-case-study-1)
      * [Node.js & npm Installation](#nodejs--npm-installation)
      * [Introduction to Git and GitHub](#introduction-to-git-and-github)
    * [Practical Activity 2: REST Architectural Principles](#practical-activity-2-rest-architectural-principles)
      * [What is a RESTful API?](#what-is-a-restful-api)
      * [HTTP Status Codes](#http-status-codes)
      * [Route definition in Express.js](#route-definition-in-expressjs)
      * [A simple Node.js-based RESTful API](#a-simple-nodejs-based-restful-api)
  * [Hands-on Exercise 1](#hands-on-exercise-1)
    * [Practical Activity 3: Repository Pattern](#practical-activity-3-repository-pattern)
      * [Using a Programming Language to Interact With a Database](#using-a-programming-language-to-interact-with-a-database)
      * [Example Workflow (Conceptual)](#example-workflow-conceptual)
      * [Repository Pattern](#repository-pattern)
  * [Hands-on Exercise 2](#hands-on-exercise-2)
<!-- TOC -->

## 1. Introduction to Scientific Research in Information Technology

Scientific research is a systematic and structured process of investigating phenomena in order to advance understanding through empirical evidence, logical reasoning, and reproducible methods.

![](../resources/images/st-what-is-scientific-research.png)

Advancing understanding is achieved by generating new knowledge or by validating and refining existing knowledge.

**Research Samples and Examples of Advancing IT Knowledge**

![](../resources/images/advancing-understanding-examples.png)

Scientific research in IT specifically focuses on the evaluation, comparison, and improvement of software systems, architectures, algorithms, data-driven models, and IT services through controlled experiments and performance analysis.

Unlike routine development or engineering tasks, scientific research aims to produce generalizable, verifiable, and reproducible findings that contribute to the academic and professional IT community.

**Key Characteristics of Scientific Research**

1. **Systematic** – Follows a planned and organized procedure, not random investigation.
2. **Structured** – Steps are logically arranged from problem definition to conclusion.
3. **Empirical** – Based on observations, measurements, or experiments.
4. **Objective** – Minimizes personal bias; conclusions rely on evidence.
5. **Reproducible** – Others can repeat the study and verify the results.
6. **Logical** – Uses reasoning and proper analysis to connect evidence to conclusions.
7. **Innovative** – Aims to generate new knowledge or improve existing understanding.

> Generating new knowledge is the most direct form of innovation, but validating, refining, or explaining existing theories is also innovative when it advances understanding, applies knowledge in new contexts, or reveals previously unknown insights.

---

## 2. Research Areas and Domains in Information Technology

Information Technology research spans multiple applied domains, including but not limited to:

- **Computer Science Core:** Algorithms, data structures, computational theory, programming languages, and compilers.
- **Artificial Intelligence & Machine Learning:** Developing systems that learn, reason, and act intelligently (e.g., neural networks, NLP, computer vision, robotics).
- **Data Science & Big Data:** Techniques for data mining, analytics, visualization, and management at massive scales.
- **Computer Systems & Networks:** Operating systems, distributed systems, cloud/edge computing, network architectures, and Internet technologies.
- **Cybersecurity & Privacy:** Cryptography, network security, software security, privacy-enhancing technologies, and digital forensics.
- **Human-Computer Interaction (HCI) & UX:** Studying and designing interfaces for effective and satisfying interaction between humans and digital systems.
- **Software Engineering:** Researching processes, methodologies, tools, and metrics for efficient, reliable, and maintainable software development and evolution.
- **Information Systems:** Studying the design, implementation, management, and impact of IT systems within organizational and social contexts.

Research in IT is typically **applied and experimental**, focusing on system behavior, performance, scalability, reliability, and usability.

---

## 3. Scientific Research vs. Software Development and Engineering

Although scientific research and software development and engineering both involve building IT systems, they differ fundamentally in their goals, processes, and outcomes:

- **Software development and engineering** aim to design, implement, deploy, and maintain functional, reliable, and usable IT systems that satisfy specified technical and business requirements.
- **Scientific research** aims to evaluate, compare, explain, or improve techniques, systems, and algorithms through controlled experiments and performance analysis.

Key distinctions include:

- Scientific research is **driven by research questions and hypotheses**; software development and engineering are **driven by functional and non-functional requirements**.
- Scientific research emphasizes **experimental evaluation and analytical reasoning**; software development and engineering emphasize **implementation, integration, and delivery**.
- Scientific research outputs include **research papers, experimental datasets, and evaluation results**; software development and engineering outputs include **deployable systems and operational artifacts**.
- Scientific research requires **reproducibility and transparency**; software development and engineering prioritize maintainability, scalability, and usability.

In scientific research, software systems are typically **research tools or experimental instruments** used to conduct experiments and generate empirical evidence, rather than the final goal.

---

## 4. Scientific Research Lifecycle in Information Technology

The scientific research lifecycle is a structured process used to produce reliable and valid scientific knowledge in a systematic way.

It breaks scientific research into distinct stages, each with specific objectives, methods, and deliverables.

![](../resources/images/st-scientific-research-lifecycle.png)

### 1. Problem Identification

A **research problem** is a clearly stated issue, gap, or limitation in existing knowledge or practice that requires systematic investigation.

It is **identified through observations and motivation**, framed within a specific context and scope, and **formally expressed as a problem statement**.

**Observations**

Noticing phenomena, limitations, gaps, or inefficiencies in existing systems or practices.

*Example:* "Response time of a RESTful service increases sharply as the number of concurrent users grows."

**Motivation**

Explaining why the identified problem matters from a technical, scientific, or practical perspective.

*Example:* "High latency under load degrades user experience, limits scalability, and affects system reliability."

**Context and Scope**

Defining where the problem occurs and under what conditions, to avoid being too broad.

*Example:* "The problem is examined in RESTful web services operating under high concurrency, focusing on backend database choice."

**Problem Statement**

A concise and clear description of the specific problem to be investigated.

*Example:* "This study investigates how the choice of database backend (in-memory vs. PostgreSQL) affects the latency and throughput performance of a RESTful service under high concurrent load."

### 2. Literature Review

- Systematic study of existing work (academic and professional).
- Understanding state-of-the-art methods, findings, and limitations.
- Identifying theoretical frameworks and avoiding reinvention.
- Synthesizing knowledge to precisely position your contribution.

*Example:*

Review existing studies on:

- RESTful service performance evaluation.
- In-memory vs. disk-based databases.
- Benchmarking and load-testing methodologies.

Identify:

- Common performance metrics (latency, throughput).
- Typical experimental setups and tools.
- Limitations or conflicting findings in prior work.

Position the research by identifying what has **not** been sufficiently evaluated (e.g., controlled comparison under identical REST architecture).

> **Latency** – The time it takes for a request to travel from a client to the RESTful service and back; lower latency means faster response.
>
> **Throughput** – The number of requests the service can handle per unit of time; higher throughput indicates better capacity and efficiency.

### 3. Research Questions & Hypotheses

**Research Questions (RQs)** refine the research problem into specific, focused questions that guide the investigation.

*Example:*

- How does database choice affect response time in a RESTful service?
- How does throughput change when concurrent user load increases?

A **hypothesis** is a testable, evidence-based statement that predicts an expected outcome. In scientific research, hypotheses are formally represented as:

- **H₀ (Null Hypothesis):** Assumes no effect, no difference, or no relationship between variables. It represents the default assumption to be tested.
- **H₁ (Alternative Hypothesis):** Represents a specific expected effect or difference that the researcher aims to find evidence for.

In most research studies, there can be multiple hypotheses, each corresponding to a different research question or aspect of the problem. Each alternative hypothesis has a corresponding null hypothesis, forming a testable pair.

*Example:*

**Hypotheses (paired):**

- **H₀₁:** Database type has no effect on average response time.
  **H₁₁:** An in-memory database exhibits lower latency than PostgreSQL under high load.

- **H₀₂:** Database type has no effect on throughput.
  **H₁₂:** An in-memory database achieves higher throughput than PostgreSQL.

### 4. Methodology Design

- Selecting an appropriate research approach:
  - Empirical / Experimental
  - Theoretical
  - Simulation-based
  - Case Study
  - Design Science
  - Mixed Methods
- Designing detailed procedures: variables, datasets, tools, and metrics.
- Planning for validity, reliability, and ethical considerations.

*Example:*

- **Research Approach:** Empirical / Experimental research.
- **Experimental Design:**
  - Independent variable: Database type (In-memory, PostgreSQL).
  - Dependent variables: Response time, throughput.
  - Controlled variables: REST API logic, hardware, workload pattern.
- **Tools & Metrics:**
  - Load-testing tool: Artillery.
  - Metrics: Mean latency, percentiles, requests per second.
- **Validity & Reliability:**
  - Same codebase and environment for both configurations.
  - Repeated experiments to reduce randomness.

A controlled benchmark-style experiment is planned.

### 5. Implementation & Data Collection

- Developing prototypes, algorithms, or experimental setups.
- Conducting experiments, simulations, surveys, or observations.
- Systematically gathering and documenting data.
- Ensuring reproducibility through detailed logging and documentation.

*Example:*

- Implement a simple RESTful API with interchangeable data layers.
- Deploy two configurations:
  - In-memory database.
  - PostgreSQL database.
- Generate traffic using Artillery with increasing concurrency levels.
- Collect logs and performance metrics systematically.
- Document configurations to ensure reproducibility.

Software acts as an **experimental testbed**, not the final product.

### 6. Data Analysis & Interpretation

- Applying appropriate statistical or qualitative analysis methods.
- Interpreting results in the context of research questions.
- Drawing evidence-based conclusions.
- Addressing limitations and alternative explanations.

**Example:**

**Quantitative Analysis**

- Compute descriptive statistics: **mean, median, P95, P99 latency**, and **throughput (requests/sec)**.
- Analyze **utilization and latency–throughput graphs** to observe system behavior under increasing load.
- Apply appropriate statistical significance tests (e.g., t-test) to compare database configurations.

**Hypothesis Evaluation**

- Statistical tests indicate a **significant difference** between configurations.
- **H₀ hypotheses are rejected**, providing evidence that database choice affects performance.

> Hypotheses may be clarified before dissemination, but new or substantially revised hypotheses belong to the next research cycle.

**Interpretation and Discussion**

- **Performance trends:** Latency increases gradually at low load and sharply after a concurrency threshold, while throughput growth slows down.
- **Saturation points:** The system reaches saturation when throughput stops increasing and tail latencies (P95/P99) rise rapidly.
- **Alternative explanations:** Differences may result from database caching, connection pooling, or query optimization strategies.

**Conclusion:** The results show a statistically significant performance difference between database configurations, providing evidence that database choice affects RESTful service latency and throughput.

### 7. Dissemination & Peer Review

- Communicating findings through papers, theses, reports, and presentations.
- Submitting to peer-reviewed venues (conferences and journals).
- Responding to critique and revising work based on feedback.
- Sharing research artifacts (code and data) for reproducibility.

The outcome is **generalizable, verifiable, and reproducible knowledge**.

### 8. Iteration & Future Research

- Considering limitations and unanswered questions to guide future research.
- Using feedback to refine research direction.
- Identifying new problems emerging from findings.
- Initiating the next research cycle.

*Example:*

- Extend the study by evaluating additional database systems (e.g., NoSQL or cloud-managed databases).
- Test the RESTful service under different workload patterns (read-heavy vs. write-heavy).
- Investigate performance in distributed or cloud-based deployment environments.
- Refine or add hypotheses based on observed saturation behavior and re-run experiments to validate robustness.

**Example of a refined hypothesis:**

- Observed behavior: Latency increases sharply after 300 concurrent users (saturation point).
- Refined hypothesis: "Beyond a concurrency threshold, PostgreSQL degrades more rapidly than the in-memory database."
- Re-run experiments around and beyond the saturation point to investigate whether this behavior consistently appears.

**Example of a new hypothesis:**

- Observed result: PostgreSQL performs better beyond a certain concurrency level.
- New hypothesis: "At high concurrency, PostgreSQL's connection pooling and query optimization lead to better performance than an in-memory database."
- Re-run experiments to investigate whether this behavior is consistent.

> Hypotheses may be clarified before dissemination, but new or substantially revised hypotheses belong to the next research cycle.

---

## 5. Research Problems, Research Questions, and Hypotheses

This subsection explains how a scientific investigation is formally defined before selecting a research type or methodology.

It also highlights the **iterative nature** of problem formulation in scientific research.

### Research Problem (Problem Identification & Motivation)

A **research problem** is a clearly stated issue, gap, or limitation in existing knowledge or practice that requires systematic investigation.

- Often originates from **observations**, practical experience, or system behavior.
- **Refined through literature review** to ensure relevance, originality, and scientific value.
- May be updated after studying the state of the art.
- Broad in scope but clearly motivated.

*Example (RESTful Service Case Study):*

Initial observation: RESTful services experience performance degradation under load.

Refined research problem (after literature review):

The performance impact of different database backends on RESTful services under high concurrency is not sufficiently quantified.

### Research Questions (RQs)

**Research questions** refine the research problem into specific, focused questions that guide the investigation.

- Clear, precise, and answerable.
- Derived from the refined research problem.
- Do not assume outcomes.

*Examples:*

- How does database choice affect response time in a RESTful service?
- How does throughput change as concurrent user load increases?

### Hypotheses

A **hypothesis** is a testable, evidence-based statement that predicts an expected outcome.

In scientific research, hypotheses are formally represented as:

- **H₀ (Null Hypothesis):** Assumes no effect, no difference, or no relationship between variables. It represents the default assumption to be tested.
- **H₁ (Alternative Hypothesis):** Represents a specific expected effect or difference that the researcher aims to find evidence for.

In most research studies, there can be **multiple hypotheses**, each corresponding to a different research question or aspect of the problem. Each alternative hypothesis has a corresponding null hypothesis, forming a testable pair.

### How Hypotheses Are Used

- Statistical tests evaluate **H₀** using collected experimental data.
- If the evidence is strong enough (e.g., p-value < 0.05), **H₀ is rejected**, providing support for **H₁**.
- Scientific experiments do **not prove H₁ directly**; they test whether there is enough evidence to reject H₀.

> Supporting the null hypothesis is scientifically meaningful, as it provides evidence-based confirmation that an assumed effect or difference does not occur under the tested conditions, contributing to reliable and reproducible knowledge.

> **Key Teaching Insight:** Each expected effect in a study should have its own H₀/H₁ pair to ensure clarity, testability, and interpretability.

### Example (RESTful Service Case Study)

- **H₀₁ / H₁₁ (Latency):**
  - H₀₁: Database type has no effect on average response time.
  - H₁₁: An in-memory database will exhibit lower average latency than PostgreSQL under high load.

- **H₀₂ / H₁₂ (Throughput):**
  - H₀₂: Database type has no effect on throughput.
  - H₁₂: Throughput will be higher for the in-memory database configuration.

- **H₀₃ / H₁₃ (Concurrency Effect):**
  - H₀₃: Concurrency level does not influence performance differences between databases.
  - H₁₃: Performance differences increase as concurrent load increases.

### Interpreting Unexpected Results

If experimental results **do not support the expected alternative hypothesis**:

*Example: Assume that PostgreSQL shows lower latency than the in-memory database.*

**Step 1: Evaluate H₀₁**

- **H₀₁ (Null Hypothesis):** "Database type has no effect on average response time."
- Use statistical tests (e.g., t-test) to determine if the difference in latency is statistically significant.

**Step 2: Compare with H₁₁**

- **H₁₁ (Alternative Hypothesis):** "In-memory database will exhibit lower latency than PostgreSQL under high load."

**Step 3: Interpretation**

- If the data shows PostgreSQL has lower latency, the evidence does **not support H₁₁**.
- Depending on the statistical test:
  - H₀₁ is **not rejected** if the difference is not statistically significant.
  - If the difference is significant but in the **opposite direction**, H₀₁ is technically rejected, but H₁₁ is **not supported**.

**Step 4: Scientific Conclusion**

- Report results honestly:
  > "Contrary to expectations, PostgreSQL exhibited lower latency than the in-memory database under high load."

**Step 5: Insights**

- The outcome is still scientifically valuable:
  - Reveals hidden performance factors (e.g., caching, connection handling, query optimization).
  - Can lead to **new hypotheses** or further investigation.
  - Demonstrates that hypotheses can be wrong, yet the experiment still provides **validated insight**.

> Hypothesis rejection does **not indicate failure**. It provides **validated evidence about the system's behavior**, reveals hidden factors, and may lead to new research questions.

### Relationship Between Research Problems, Research Questions, and Hypotheses

- **Observation** triggers inquiry.
- **Research problem** defines *what and why*.
- **Research questions** define *what to ask*.
- **Hypotheses** define *what is expected and tested*.

**Key Insight:**

> Research problems are not fixed; they are often **refined through literature review**, reflecting the iterative nature of scientific research in Information Technology.
>
> Changes in the research problem require corresponding updates to research questions and hypotheses to maintain scientific coherence (logical alignment and consistency between them) and methodological alignment.

---

## 6. Research Types in Information Technology

Scientific research in IT can be classified along several dimensions:

### 1. Research Types Based on Purpose

- **Basic (Fundamental) Research:**
  - Generates new theoretical knowledge without immediate application.
  - Less common in IT compared to applied research.
  - Example: Studying theoretical limits of network protocols.

- **Applied Research:**
  - Solves practical, real-world IT problems.
  - Very common in Information Technology research.
  - Example: Improving performance of a RESTful service architecture.

- **Developmental Research:**
  - Designs or improves systems, tools, or frameworks.
  - Often overlaps with applied research.
  - Example: Developing a new monitoring framework for distributed systems.

### 2. Research Types Based on Methodology

- **Experimental Research:**
  - Involves controlled experiments to test hypotheses.
  - Manipulates independent variables and measures dependent variables.
  - Example: Measuring API response time under varying loads.

- **Empirical Research:**
  - Based on observed and measured data.
  - Example: Evaluating multiple ML models using benchmark datasets.

- **Design Science Research:**
  - Focuses on building and evaluating IT artifacts.
  - Combines construction and evaluation.
  - Example: Designing a new caching mechanism and evaluating its performance.

- **Non-Experimental Research:**
  - Observes systems without controlled manipulation.
  - Example: Analyzing real-world server logs to identify usage patterns.

### 3. Research Types Based on Data Characteristics

- **Quantitative Research:**
  - Uses numerical data and statistical analysis.
  - Dominant in IT research.
  - Example: Accuracy, throughput, and latency measurements.

- **Qualitative Research:**
  - Uses non-numerical data such as user feedback and observations.
  - Relevant in HCI and usability research.
  - Example: User interviews for interface usability evaluation.

- **Mixed-Methods Research:**
  - Combines quantitative and qualitative approaches.
  - Example: Measuring system performance and collecting user feedback.

### 4. Research Types Based on Research Strategy

- **Case Study Research:**
  - In-depth analysis of a specific system or scenario.
  - Widely used in IT.
  - Example: Detailed evaluation of a microservice architecture.

- **Survey Research:**
  - Data collection from a population.
  - Often used for technology adoption studies.
  - Example: Survey on cloud adoption challenges.

- **Benchmarking Research:**
  - Comparison using standard datasets or workloads.
  - Example: Comparing ML classifiers using the Iris dataset.

- **Comparative Research:**
  - Evaluation of multiple approaches under similar conditions.
  - Example: Comparing relational vs. NoSQL databases.

---

## 7. Reproducibility, Replicability, and Transparency in Scientific Research

- **Reproducibility (same data, same code):**

  The ability to obtain the same results using the original data and analysis methods. This is a minimum standard in scientific research.

  Many IT-related fields, including machine learning and data science, face reproducibility challenges where published results cannot be reliably reproduced.

- **Replicability (new data, same method):**

  The ability of independent researchers to achieve consistent results by applying the same methodology to new data or in different contexts, strengthening the validity of findings.

- **Transparency Practices in Scientific Research:**
  - **Open Data:** Sharing de-identified datasets used in experiments.
  - **Open Source Code:** Publishing source code and analysis scripts.
  - **Detailed Methodology:** Clearly documenting experimental design, parameters, and hardware/software environments.
  - **Open Access:** Making research outputs freely available.
  - **Artifact Evaluation:** Enabling reviewers to verify claims using submitted code and data.

Adhering to these principles increases the credibility, reliability, and scientific value of IT research.

### Version Control and Research Project Management

Version control is a practical technique for tracking and managing changes to research-related files over time.

In scientific research, version control helps researchers manage source code, experimental configurations, analysis scripts, and documentation. It also supports collaboration, traceability, and reproducibility.

**Why Use Version Control in Scientific Research?**

- **Traceability:** Track changes to source code, experimental configurations, and analysis scripts.
- **Reproducibility:** Identify which version of the code and configuration was used to produce specific experimental results.
- **Collaboration:** Enable multiple researchers to work on the same research project.
- **Documentation:** Maintain a history of changes and decisions throughout the research process.
- **Research Artifact Management:** Organize source code, analysis scripts, and documentation in a shared repository.

**Git and GitHub**

- **Git:** A distributed version control system used to track changes in files.
- **GitHub:** A web-based platform for hosting Git repositories and supporting collaboration.

**Basic Git Operations**

- `git init` – Initialize a local Git repository.
- `git add` – Stage changes for a commit.
- `git commit` – Save a snapshot of the current changes.
- `git clone` – Create a local copy of an existing repository.
- `git push` – Upload local commits to a remote repository.
- `git pull` – Retrieve and integrate changes from a remote repository.

**Practical Activity: Creating a Research Repository**

Students will:

1. Create a GitHub repository for their research project.
2. Initialize and connect a local Git repository.
3. Add source code, experimental configurations, and documentation.
4. Commit changes with meaningful commit messages.
5. Push the repository to GitHub.
6. Maintain a README file describing the project and how to reproduce the experiments.

> Git and GitHub are introduced as supporting tools for managing research artifacts, not as a separate software development subject.


---



## Practical Activities and Case Study Preparation

### Case Study 1: Performance Evaluation of RESTful Service with Different DatabasecBackends

This case study investigates how the choice of database backend—an in-memory database versus PostgreSQL—affects the performance of a RESTful service. The service is subjected to controlled load using a benchmarking tool, and key performance metrics such as latency and throughput are measured and analyzed. The study demonstrates how experimental design, hypothesis testing, and performance evaluation are applied to real-world IT systems.

![](../resources/images/st-case-study-1-big-picture.png)

---

### Practical Activity 1: Setting Up the Development Environment for Case Study 1

#### Node.js & npm Installation

**Setting Up the Development Environment**

- Download Node.js from https://nodejs.org/en/download and install it properly.
- Install WebStorm or configure IntelliJ IDEA for Node.js-based development.
- Initialize a new Node.js project.
  - WebStorm/IntelliJ IDEA -> File -> New -> Project -> Empty Project.
  - Open the terminal in WebStorm/IntelliJ.
  - Execute `npm init -y`.
  - Create a `/src` folder for the source code.
- Create a `hello-world.js` file and write the following code:

```javascript
console.log('Hello world.');
```
* Run the app:
  - node hello-world.js

#### Introduction to Git and GitHub

Basic Steps
1. Initialize a new repository on GitHub.
2. Initialize the local project directory as a Git repository:
   git init


3. Add the project files:
   git add .


4. Commit the initial project:
   git commit -m "Initial project setup"


5. Connect the local repository to the GitHub repository:
   git remote add origin <repository-url>


6. Push the project to GitHub:
   git push -u origin main


After implementing and testing the RESTful API, students should maintain their project using Git and GitHub.

**Suggested Repository Structure**

```plain

scientific-research/
│
├── src/
│   └── server.js
│
├── experiments/
│   └── configurations/
│
├── results/
│
├── analysis/
│
├── README.md
└── package.json
```

The repository will gradually contain:
- Source code for the experimental testbed.
- Experimental configurations.
- Raw experimental measurements.
- Data analysis scripts.
- Generated graphs and tables.
- Research documentation.
  
>You should commit changes regularly and document the experimental procedures in the README file.



### Practical Activity 2: REST Architectural Principles

#### What is a RESTful API?

REST (Representational State Transfer) is an architectural style (or a set of principles) for designing networked applications.

RESTful refers to web services that adhere to the principles of REST (Representational State Transfer).

RESTful is an approach for building scalable, stateless web APIs that use standard HTTP methods and principles.

<img src="../resources/images/RESTful-anatomy.png" width="80%" alt="RESTful anatomy"></img>

**Key Characteristics**

1. **HTTP Methods**: RESTful APIs use standard HTTP methods to perform operations on resources:

   | **HTTP Method** | **Usage** |
   |---------------|---------|
   | `GET`        | Retrieve resource (Read) |
   | `POST`       | Add new resource (Insert) |
   | `PUT`        | Update existing resource (Replace) |
   | `PATCH`      | Update a specific part of resource (Modify) |
   | `DELETE`     | Remove resource |

2. **Resource-Based**: RESTful APIs use resources, which are identified by URLs.
   A resource could be a user, a product, or a function to control a heating system.

3. **JSON or XML**: Data is typically exchanged in JSON or XML format, with JSON being more common due to its
   simplicity and ease of use.

4. **Stateless**: The server does not store any client context between requests.

**Example Endpoints**

- **GET /users**: Retrieve a list of users.
- **POST /users**: Add a new user.
- **GET /users/{id}**: Retrieve a specific user by ID.
- **PUT /users/{id}**: Replaces (or fully updates) the user representation.
- **DELETE /users/{id}**: Delete a specific user by ID.
- **GET /heating-system/state**: Retrieve the current status of the heating system.
- **PUT /heating-system/state {"power":"on", "temperature":"22"}** : Full state replacement
- **PATCH /heating-system/state {"power":"off"}**: Partially update

>***In RESTful APIs, a URI (path) must identify a resource, while the HTTP method defines the action performed on that resource.***

---

#### HTTP Status Codes
HTTP Status Codes are 3-digit numbers returned by web servers to indicate the status of a requested HTTP operation
(successful, failed, not found, etc.).

Here are some common status codes and their meanings:

| **Status Code**       | **Meaning**                          |
|------------------------|--------------------------------------|
| **200 OK**             | The request was successful.          |
| **201 Created**        | The resource was created successfully.|
| **400 Bad Request**    | The client sent an invalid request.  |
| **401 Unauthorized**   | Authentication is required.          |
| **403 Forbidden**      | Access to the resource is denied.    |
| **404 Not Found**      | The requested resource does not exist.|
| **500 Internal Server Error** | A server-side error occurred.     |

---

#### Route definition in Express.js

A **route** in Express.js defines an endpoint where clients send requests to interact with the service.

<img src="../resources/images/express-route-structure.png" alt="Express.js Route Structure Structure" width="70%"></img>

Each route consists of:

1. **An HTTP method** (GET, POST, etc.)
2. **A URL pattern** (e.g., `/api/customers/:id`)
3. **A callback function / route handler ** to handle the request

Example of a simple route in Express.js:

**Code Example**

```javascript
app.get("/api/customers", (req, res) => {
    res.json({ message: "List of customers" });
});
```

**Execution Flow**

When a request enters your Express application, it follows this sequence:

1) The server receives an incoming HTTP request.
2) Express scans your defined routes from top to bottom.
3) It looks for a match involving both the Method AND the Path.
4) Once matched, it executes the handler function.
5) The handler sends a response, "closing" the request-response cycle.

---

#### A simple Node.js-based RESTful API

**Code Example: /part1/server.js**

```javascript
// ───────────────────────────────────────────────────────────────
// Import Required Modules
// ───────────────────────────────────────────────────────────────
const express = require("express"); // Import the Express.js framework

// ───────────────────────────────────────────────────────────────
// Configuration & Constants
// ───────────────────────────────────────────────────────────────
const app = express(); // Initialize an Express application
const PORT = 3000; // Define the port number where the server will listen

// ───────────────────────────────────────────────────────────────
// Middleware
// ───────────────────────────────────────────────────────────────
app.use(express.json()); // Parse JSON request bodies
app.use(express.static("public")); // Serve the frontend files (HTML, CSS, JS) from the "public" folder

// ───────────────────────────────────────────────────────────────
// In-memory database: JSON array for products
// ───────────────────────────────────────────────────────────────
let products = [
  { id: 1, name: "SSD", price: 999.99 },
  { id: 2, name: "RAM", price: 499.99 },
];
let nextId = 3; // Ids are never reused, even after a product is deleted

// ───────────────────────────────────────────────────────────────
// Validation helpers
// ───────────────────────────────────────────────────────────────
const isValidName = (value) => typeof value === "string" && value.trim() !== "";
const isValidPrice = (value) => typeof value === "number" && Number.isFinite(value) && value >= 0;

// ───────────────────────────────────────────────────────────────
// Define Routes
// ───────────────────────────────────────────────────────────────
// Routes are the connection points (end points - addresses) in a web service where clients send requests to interact with the service.

// GET all products
app.get("/api/products", (req, res) => {
  res.json(products); // Respond with the list of all products
});

// GET a single product by ID
app.get("/api/products/:id", (req, res) => {
  const product = products.find((p) => p.id === Number(req.params.id)); // Find the product by ID. Number(req.params.id) converts the id from the URL into a number.
  if (!product) return res.status(404).json({ error: "Product not found" }); // If not found, respond with 404
  res.json(product); // Respond with the found product
});

// POST - Add a new product
app.post("/api/products", (req, res) => {
  const { name, price } = req.body ?? {}; // Extract name and price from the request body. "??" returns its right side only when the left side is null or undefined:

  // Validate input (a price of 0 is allowed)
  if (!isValidName(name) || !isValidPrice(price)) {
    return res.status(400).json({
      error: "name (non-empty string) and price (non-negative number) are required",
    });
  }

  const newProduct = { id: nextId++, name: name.trim(), price }; // Add a new product with a unique ID
  products.push(newProduct); // Add the new product to the list
  res.status(201).json(newProduct); // Respond with the added product
});

// PUT - Replace a product (all mutable fields are required)
app.put("/api/products/:id", (req, res) => {
  const product = products.find((p) => p.id === Number(req.params.id)); // Find the product by ID
  if (!product) return res.status(404).json({ error: "Product not found" });

  const { name, price } = req.body ?? {};

  // Unlike PATCH, PUT must receive every mutable field
  if (!isValidName(name) || !isValidPrice(price)) {
    return res.status(400).json({
      error: "name (non-empty string) and price (non-negative number) are required",
    });
  }

  product.name = name.trim(); // The id always comes from the URL, never from the body
  product.price = price;
  res.json(product); // Respond with the replaced product
});

// PATCH - Partially update a product (only the provided fields change)
app.patch("/api/products/:id", (req, res) => {
  const product = products.find((p) => p.id === Number(req.params.id)); // Find the product by ID
  if (!product) return res.status(404).json({ error: "Product not found" });

  const { name, price } = req.body ?? {};

  // Validate only the fields that were sent (undefined means "not provided")
  if (name !== undefined && !isValidName(name)) {
    return res.status(400).json({ error: "name must be a non-empty string" });
  }
  if (price !== undefined && !isValidPrice(price)) {
    return res.status(400).json({ error: "price must be a non-negative number" });
  }

  if (name !== undefined) product.name = name.trim();
  if (price !== undefined) product.price = price;
  res.json(product); // Respond with the updated product
});

// DELETE - Remove a product
app.delete("/api/products/:id", (req, res) => {
  const index = products.findIndex((p) => p.id === Number(req.params.id));
  if (index === -1) return res.status(404).json({ error: "Product not found" });

  products.splice(index, 1); // Removes one element from the products array, starting at position index.
  res.status(204).end(); // REST best practice: 204 No Content for a successful DELETE
});

// ───────────────────────────────────────────────────────────────
// Error handling
// ───────────────────────────────────────────────────────────────
// Unknown /api routes: respond with JSON instead of Express's default HTML page
app.use("/api", (req, res) => {
  res.status(404).json({ error: "Route not found" });
});

// Errors thrown by middleware (for example, malformed JSON in the request body)
app.use((err, req, res, next) => {
  if (err.type === "entity.parse.failed") {
    return res.status(400).json({ error: "Invalid JSON" });
  }
  console.error(err);
  res.status(500).json({ error: "Internal server error" });
});


// ───────────────────────────────────────────────────────────────
// Start Express HTTP Server
// ───────────────────────────────────────────────────────────────
app.listen(PORT, () => {
  console.log(`Server running on http://localhost:${PORT}`);
});

```

**Testing REST api using HTTP Client**


**Code Example: /part1/restful-api-test.http**

```http request
###Retrieve all products
GET http://localhost:3000/api/products


### Find product by id
GET http://localhost:3000/api/products/2


### Find products by name
GET http://localhost:3000/api/products?name=SSD


###
POST http://localhost:3000/api/products
Content-Type: application/json

{"name": "SSD", "price": 500}

###
PUT http://localhost:3000/api/products/1
Content-Type: application/json

{"name": "Updated SSD", "price": 1099.99}


###
PATCH http://localhost:3000/api/products/1
Content-Type: application/json

{"price": 200}

###


DELETE http://localhost:3000/api/products/1


### Retrieve all products
GET http://localhost:4000/api/products


### Retrieve all products
GET http://localhost:3000/api/products


```

***
## [Hands-on Exercise 1](./exercises/README.md)

***


### Practical Activity 3: Repository Pattern


#### Using a Programming Language to Interact With a Database

Modern applications often need to store, retrieve, and manipulate data dynamically.
To perform these database operations from within an application, database drivers are essential.
These drivers act as a bridge between the programming language and the database management system (DBMS).

**Database Drivers – Core Functions**
Database drivers typically provide the following core capabilities:
- **Establishing a connection** to the database.
- **Executing queries** (e.g., `SELECT`, `INSERT`, `UPDATE`, `DELETE`).
- **Retrieving results** and processing query outputs.
- **Managing transactions** to ensure data consistency.
- **Closing the connection** after operations are completed.


#### Example Workflow (Conceptual)
1. **Load the driver**(library) in the project environment so that the Node.js application can
   communicate with the database.
2. **Establish a connection** to the PostgreSQL database using a connection string (URL(socket address), username, and password).
3. **Define and execute SQL statements**.
4. **Process the results** returned by the query.
5. **Close** the statement and connection to free resources.


#### Repository Pattern

***The Repository Pattern abstracts the logic of data access and storage from the business logic of an application.
It provides a clean separation between the domain layer and the data access layer.
Repositories act as mediators between the business logic and the data source (e.g., database, API, or file).
This abstraction improves maintainability, testability, and supports dependency inversion.***

![](../resources/images/interfaces.png)






***
## [Hands-on Exercise 2](./exercises/README.md)

***
