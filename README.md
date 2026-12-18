# Data: The Heart of Technology

> **A quick pocket guide to the systems that create, capture, process, store, transfer, secure, analyze, and use data.**

This guide turns the 26 areas of the technology landscape into interview-ready questions and concise answers. Each section links to ten foundational questions; examples use familiar services such as Amazon, YouTube, GitHub, Google Maps, Netflix, and wearable technology. Answers are intentionally brief for revision—expand them with a design trade-off or a project example in an interview.

## Contents

- [The data lifecycle](#the-data-lifecycle)
- [Architecture at a glance](#architecture-at-a-glance)
- [1. Devices and hardware](#1-devices-and-hardware)
- [2. Operating systems](#2-operating-systems)
- [3. Application ecosystem](#3-application-ecosystem)
- [4. Frontend engineering](#4-frontend-engineering)
- [5. Backend engineering](#5-backend-engineering)
- [6. Databases and storage](#6-databases-and-storage)
- [7. Infrastructure](#7-infrastructure)
- [8. Cloud computing](#8-cloud-computing)
- [9. AI and machine learning](#9-ai-and-machine-learning)
- [10. Quantum computing](#10-quantum-computing)
- [11. DevOps and platform engineering](#11-devops-and-platform-engineering)
- [12. Cybersecurity and privacy](#12-cybersecurity-and-privacy)
- [13. Networking and communication](#13-networking-and-communication)
- [14. Data engineering](#14-data-engineering)
- [15. Analytics and business intelligence](#15-analytics-and-business-intelligence)
- [16. Multimedia and digital content](#16-multimedia-and-digital-content)
- [17. Software testing and quality](#17-software-testing-and-quality)
- [18. Observability and monitoring](#18-observability-and-monitoring)
- [19. Distributed systems](#19-distributed-systems)
- [20. Software architecture](#20-software-architecture)
- [21. Automation and robotics](#21-automation-and-robotics)
- [22. Blockchain and Web3](#22-blockchain-and-web3)
- [23. Digital business and e-commerce](#23-digital-business-and-e-commerce)
- [24. Research and emerging technologies](#24-research-and-emerging-technologies)
- [25. Healthcare technology](#25-healthcare-technology)
- [26. Banking and finance](#26-banking-and-finance)
- [Application examples](#application-examples)
- [Interview answer checklist](#interview-answer-checklist)

## The data lifecycle

Data creates value when it can reliably move from its source to a useful, protected outcome. The same lifecycle appears in a wearable health reading, a YouTube video, a GitHub commit, an Amazon order, a Netflix stream, or a Google Maps route.

```mermaid
flowchart LR
    A[Create / capture] --> B[Transfer]
    B --> C[Validate and process]
    C --> D[Store]
    D --> E[Secure and govern]
    E --> F[Analyze / learn]
    F --> G[Product or business action]
    G --> A
```

## Architecture at a glance

This simplified reference architecture connects the topics in this guide. Real products vary; the diagram is a discussion aid, not a claim about any named company's internal design.

```mermaid
flowchart TD
    U[People and devices] -->|Web, mobile, sensors| EDGE[Client and edge]
    EDGE -->|HTTPS / API| APP[Application services]
    APP --> DB[(Operational databases)]
    APP --> OBJ[(Object and media storage)]
    APP --> BUS[Event stream / queue]
    BUS --> PIPE[Data pipelines]
    PIPE --> WH[(Warehouse / lake)]
    WH --> BI[Analytics and reporting]
    WH --> ML[ML training and inference]
    ML --> APP
    SEC[Identity, privacy, security] -. protects .-> EDGE
    SEC -. protects .-> APP
    SEC -. protects .-> DB
    OBS[Logs, metrics, traces] -. observes .-> APP
    OBS -. observes .-> PIPE
```

## 1. Devices and hardware

**Scope:** Computers, smartphones, tablets, IoT sensors, wearables, cameras, smart TVs, vehicles, and robotics.

1. **What is the difference between hardware and software?** Hardware is the physical equipment; software gives it instructions. A wearable's optical sensor is hardware, while its step-counting application is software.
2. **How does a CPU differ from a GPU?** CPUs handle varied, sequential tasks efficiently; GPUs execute many similar operations in parallel, useful for graphics and some machine-learning workloads.
3. **What is an embedded device?** It is a purpose-built computer inside a larger product, often with limited resources and a specific real-time or control responsibility.
4. **What is an IoT sensor?** A sensor measures a physical condition—such as temperature, location, or heart rate—and supplies digital readings to a connected system.
5. **How do RAM and storage differ?** RAM is fast, temporary working memory; storage retains data after power-off. More of either helps different bottlenecks.
6. **What is edge computing?** Processing near the data source reduces response time and network traffic; a vehicle can detect an obstacle locally without waiting for a remote server.
7. **What factors matter when selecting a device?** Workload, performance, power use, connectivity, cost, durability, security support, and lifecycle requirements.
8. **How can a device protect data?** Use secure boot, encryption, authenticated updates, least-privilege access, and minimize sensitive data retained on-device.
9. **Why do wearables need power-aware design?** Battery and thermal constraints limit sensing, radio use, and computation; sampling and synchronization should be chosen to balance accuracy and battery life.
10. **How do you diagnose a hardware performance issue?** Measure CPU, memory, storage, temperature, and network utilization under a representative workload, then isolate the saturated resource.

## 2. Operating systems

**Scope:** Windows, Linux, macOS, Android, iOS, Unix-like systems, embedded operating systems, and real-time operating systems (RTOS).

1. **What does an operating system do?** It manages hardware resources and provides services such as processes, files, memory, networking, and security to applications.
2. **What is a process?** A process is an executing program with its own address space and operating-system-managed resources.
3. **How does a thread differ from a process?** Threads within a process share its memory and resources, while separate processes are more isolated and communicate through defined mechanisms.
4. **What is virtual memory?** It gives processes an isolated address-space abstraction and lets the OS map virtual addresses to physical memory or backing storage.
5. **What is a system call?** It is a controlled interface through which a program requests a privileged operating-system service, such as opening a file.
6. **What is a real-time operating system?** An RTOS is designed for predictable response deadlines; correctness can depend on both the result and when it is produced.
7. **Why do mobile operating systems sandbox apps?** Sandboxing limits access to other apps and system resources, reducing the damage from bugs or malicious behavior.
8. **What is the role of a file system?** It organizes persistent data into named files and directories and manages metadata, permissions, and storage allocation.
9. **How do containers relate to an operating system?** Containers isolate applications using OS-level facilities while sharing the host kernel; they are not full virtual machines.
10. **How would you investigate an application that works locally but not in production?** Compare OS/runtime versions, permissions, environment variables, file paths, resource limits, and logs in both environments.

## 3. Application ecosystem

**Scope:** Web, mobile, desktop, enterprise, SaaS, and game applications.

1. **What is an application?** It is software that performs tasks for users or other systems, typically combining an interface, business logic, and data access.
2. **How does a web app differ from a native mobile app?** A web app runs through a browser and web standards; a native app is built for a platform and can use its APIs more directly.
3. **What is SaaS?** Software as a Service is software operated by a provider and accessed by customers, commonly through a subscription and network connection.
4. **What is a multi-tenant application?** It serves multiple customers from shared infrastructure while logically separating their data, configuration, and access.
5. **What is an API in an application ecosystem?** An API defines how components or applications exchange requests and responses through a documented contract.
6. **What is an application release?** It is a controlled delivery of a new or changed version, ideally with validation, monitoring, and a rollback path.
7. **How can an application remain usable during a dependency outage?** Use timeouts, bounded retries, graceful degradation, and clear user feedback; avoid retry storms.
8. **What is a feature flag?** It is a runtime-controlled switch that can enable or disable functionality without requiring a new deployment.
9. **How do you choose between building and buying a capability?** Compare user needs, differentiation, total cost, integration effort, security, vendor risk, and long-term maintenance.
10. **How do these ideas apply to Netflix or Amazon?** A large consumer application must coordinate a user experience, service APIs, data, and operational controls; exact internal implementations are company-specific.

## 4. Frontend engineering

**Scope:** HTML, CSS, JavaScript, React, Angular, Vue, user experience, and accessibility.

1. **What are HTML, CSS, and JavaScript responsible for?** HTML structures content, CSS styles it, and JavaScript adds behavior and interaction.
2. **What is responsive design?** It adapts a layout to device size and capabilities using flexible layouts, media queries, and suitable content behavior.
3. **What is a component?** A component is a reusable unit of interface and behavior, such as a navigation bar or video card.
4. **What is client-side state?** It is data held by the interface to render or control interactions; persistent or shared state may belong on a server instead.
5. **What is accessibility?** It is designing so people with different abilities can use a product, including keyboard navigation, semantic markup, and assistive-technology support.
6. **Why use semantic HTML?** Elements such as `<button>` communicate purpose and behavior to browsers, keyboards, and assistive technologies more reliably than generic containers.
7. **How can frontend performance be improved?** Measure first, then reduce unnecessary JavaScript, optimize images, cache assets, split bundles, and avoid costly re-renders.
8. **What is progressive enhancement?** Start with core content and functionality that work broadly, then add richer behavior where browser capabilities allow.
9. **How should a frontend handle API errors?** Show a clear, actionable state, preserve user input where practical, and offer a retry only when it is safe.
10. **What makes a useful interface for Google Maps or YouTube?** Users need fast feedback, clear controls, accessible alternatives, and progressive loading of map or media content; specific product internals are not assumed.

## 5. Backend engineering

**Scope:** Node.js, Python, Java, PHP, .NET, APIs, microservices, and business logic.

1. **What does a backend do?** It implements server-side business rules, validates requests, manages data access, and integrates with other services.
2. **What makes an API RESTful?** It uses resource-oriented URLs and standard HTTP semantics; stateless requests and appropriate status codes are common REST constraints and conventions.
3. **What is idempotency?** Repeating an operation with the same input has the same intended effect as performing it once; it is important for safe retries.
4. **What is middleware?** Middleware is reusable request/response processing, often used for authentication, logging, validation, or error handling.
5. **When should a system use microservices?** When independent deployment or scaling justifies the extra operational and distributed-systems complexity; they are not a default improvement.
6. **How should backend input be validated?** Validate type, size, format, and business constraints at trust boundaries, then return a consistent client error for invalid input.
7. **What is a database transaction?** It groups changes so they satisfy defined atomicity and consistency guarantees, subject to the database's isolation behavior.
8. **How do you protect an API?** Authenticate callers, authorize each action, validate input, use transport encryption, rate-limit appropriately, and avoid exposing sensitive details.
9. **What is a timeout, and why is it necessary?** A timeout bounds how long a request waits, preventing stalled dependencies from consuming resources indefinitely.
10. **What is an example of a safe API handler pattern?** Validate at the boundary, delegate business rules, and return explicit status codes; the following illustrative Node.js route rejects malformed input.

```js
app.post("/api/orders", async (req, res, next) => {
  try {
    const { itemId, quantity } = req.body ?? {};
    if (typeof itemId !== "string" ||
        !Number.isInteger(quantity) || quantity < 1) {
      return res.status(400).json({ error: "Invalid order input" });
    }

    const order = await orderService.create({ itemId, quantity });
    return res.status(201).json(order);
  } catch (error) {
    next(error);
  }
});
```

## 6. Databases and storage

**Scope:** SQL, NoSQL, MongoDB, PostgreSQL, MySQL, Redis, data lakes, and data warehouses.

1. **What is a relational database?** It stores structured data in related tables and supports queries and constraints, commonly using SQL.
2. **How does NoSQL differ from relational storage?** NoSQL systems use models such as document, key-value, graph, or wide-column; the right choice depends on access patterns and consistency needs.
3. **What is a primary key?** It uniquely identifies a row or record and provides a stable basis for references and updates.
4. **What is an index?** An index speeds selected reads by maintaining an additional lookup structure, at the cost of storage and write overhead.
5. **What is normalization?** It organizes relational data to reduce duplication and update anomalies; some analytical systems deliberately denormalize for query efficiency.
6. **When is Redis useful?** It is useful for low-latency, in-memory use cases such as caching, counters, and short-lived coordination, with persistence and durability chosen deliberately.
7. **How does a data warehouse differ from a data lake?** A warehouse typically provides curated, structured analytical data; a lake stores varied data at broader scale, with governance needed to keep it usable.
8. **What is a database transaction's ACID property?** Atomicity, consistency, isolation, and durability describe important transaction guarantees, with exact behavior depending on configuration and system.
9. **How would you model orders in SQL?** Separate customers, orders, and order items, with primary/foreign keys and constraints to maintain relationships.
10. **How do you safely retrieve an order?** Use parameterized queries to keep values separate from SQL syntax.

```sql
SELECT order_id, status, created_at
FROM orders
WHERE customer_id = :customer_id
ORDER BY created_at DESC
LIMIT 20;
```

## 7. Infrastructure

**Scope:** Servers, networking, CPUs, RAM, storage, virtualization, containers, and data centers.

1. **What is infrastructure?** It is the compute, network, storage, and supporting facilities needed to run software.
2. **What is virtualization?** It abstracts physical resources to run isolated virtual machines, each commonly with its own guest operating system.
3. **How does a container differ from a virtual machine?** A container shares the host kernel and packages an isolated process environment; a VM virtualizes hardware and runs a guest OS.
4. **What is a load balancer?** It distributes traffic among healthy targets to improve availability and resource use.
5. **What is horizontal scaling?** It adds instances to share work; vertical scaling increases resources on an existing instance.
6. **What is high availability?** It is the ability to keep a service operating despite some failures, typically through redundancy and health-aware failover.
7. **Why is capacity planning important?** It estimates demand and headroom so performance, cost, and resilience can be balanced before resources become constrained.
8. **What is a data center?** It is a facility that houses compute, network, storage, power, and cooling systems for digital services.
9. **How do you identify an infrastructure bottleneck?** Correlate latency and error rates with CPU, memory, disk, network, and dependency measurements under load.
10. **What is infrastructure as code?** It defines infrastructure in version-controlled, repeatable configuration rather than relying only on manual changes.

## 8. Cloud computing

**Scope:** AWS, Azure, Google Cloud Platform (GCP), serverless, cloud storage, managed databases, and hybrid cloud.

1. **What is cloud computing?** It provides on-demand computing resources over a network, commonly with elastic capacity and usage-based pricing.
2. **What do IaaS, PaaS, and SaaS mean?** They describe increasing provider management: infrastructure, application platform, and complete hosted software.
3. **What is a public cloud?** A provider operates shared cloud infrastructure for customers with logically isolated services and resources.
4. **What is hybrid cloud?** It combines private or on-premises environments with public cloud services, requiring deliberate connectivity and governance.
5. **What is serverless computing?** The provider manages server provisioning and scaling; customers still design for runtime limits, cost, and service dependencies.
6. **What is the shared-responsibility model?** The provider secures the underlying cloud, while the customer remains responsible for areas such as identity, data, configuration, and application security.
7. **When should you use a managed database?** When managed backups, patching, and operations provide value, while checking cost, supported features, control, and portability needs.
8. **How can cloud costs be controlled?** Tag resources, set budgets, right-size capacity, remove unused assets, and review high-volume storage and data transfer.
9. **What is cloud object storage suited for?** Durable storage of unstructured objects such as images, backups, and media files, accessed through APIs.
10. **How should an application choose a cloud region?** Consider user latency, service availability, legal/data residency requirements, resilience, and cost.

## 9. AI and machine learning

**Scope:** Large language models, generative AI, NLP, computer vision, predictive analytics, and recommendation systems.

1. **What is machine learning?** It uses data to fit a model that makes predictions or decisions, rather than specifying every rule manually.
2. **How does supervised learning work?** It learns from labeled examples, such as historical transactions labeled as fraudulent or legitimate.
3. **What is overfitting?** A model learns training-specific noise and performs poorly on unseen data; validation and suitable regularization help detect or reduce it.
4. **What is generative AI?** It creates new content, such as text or images, based on learned patterns and an input prompt or context.
5. **What is an LLM?** A large language model predicts and generates token sequences based on context; outputs can be fluent but incorrect.
6. **What is retrieval-augmented generation (RAG)?** It retrieves relevant external information and provides it as model context to ground responses in a source collection.
7. **What is a recommendation system?** It ranks items likely to be useful to a user, often combining behavioral signals, item attributes, and business constraints.
8. **How do you evaluate an ML model?** Choose metrics tied to the task and error costs, use representative held-out data, and monitor performance after deployment.
9. **What is data leakage?** It occurs when training or evaluation uses information that would not be available at prediction time, producing misleading results.
10. **How should AI recommendations be used in a product?** Treat them as predictions, monitor relevance and fairness, protect user data, and provide controls; a streaming catalog is a familiar recommendation use case.

## 10. Quantum computing

**Scope:** Qubits, quantum algorithms, quantum simulation, and quantum machine learning.

1. **What is a qubit?** It is a quantum information unit whose state can be a superposition of computational basis states.
2. **How is a qubit different from a classical bit?** A classical bit is 0 or 1; a qubit can be in a superposition, but measurement yields a classical outcome.
3. **What is entanglement?** It is a quantum correlation between systems that cannot be described as independent states.
4. **What does quantum measurement do?** It produces a classical result according to the state’s probability distribution and generally changes the measured state.
5. **What is a quantum gate?** It is an operation that transforms one or more qubit states, analogous in role to logic operations in a circuit.
6. **What is quantum error correction?** It encodes logical information across physical qubits to detect and correct certain errors without directly copying unknown quantum states.
7. **Why are current quantum computers difficult to use?** Qubits are noisy and fragile, and useful computation requires careful control, error handling, and often many physical qubits.
8. **What is a quantum algorithm?** It is a procedure designed to use quantum operations for a particular computational task; benefits are problem-dependent.
9. **What is quantum simulation?** It uses controllable quantum systems to model other quantum systems that are hard to simulate classically.
10. **Will quantum computers replace classical computers?** No general replacement is expected; quantum machines may accelerate selected tasks while classical systems remain essential for most workloads.

## 11. DevOps and platform engineering

**Scope:** Git, GitHub, CI/CD, Docker, Kubernetes, Terraform, and Backstage.

1. **What is DevOps?** It is a set of practices and cultural principles that improve collaboration and automate software delivery and operations.
2. **What is version control?** It records changes to files over time, enabling collaboration, review, and recovery; Git is a widely used distributed version-control system.
3. **What is a pull request on GitHub?** It is a reviewable proposal to merge changes, commonly used for discussion, automated checks, and approval.
4. **What is continuous integration?** It frequently integrates changes and automatically runs checks to detect defects early.
5. **What is continuous delivery?** It keeps validated changes ready for release; continuous deployment goes further by automatically releasing qualifying changes.
6. **What is Docker used for?** It packages an application and its runtime dependencies into a portable container image.
7. **What is Kubernetes?** It orchestrates containerized workloads, including scheduling, service discovery, health management, and desired-state reconciliation.
8. **What is Terraform?** It is an infrastructure-as-code tool that describes resources declaratively and plans changes before applying them.
9. **What is a developer platform?** It provides reusable workflows, templates, and services that make common engineering tasks safer and easier.
10. **What makes a deployment safer?** Automated checks, small changes, staged rollout, health monitoring, and a tested rollback or mitigation strategy.

## 12. Cybersecurity and privacy

**Scope:** Encryption, identity and access management (IAM), authentication, authorization, privacy, and threat detection.

1. **How do authentication and authorization differ?** Authentication establishes who a user or service is; authorization determines what that identity may do.
2. **What is least privilege?** Grant only the permissions necessary for a defined task, and remove or expire access when it is no longer needed.
3. **What is encryption in transit?** It protects data while it moves across a network, commonly using TLS.
4. **How does hashing differ from encryption?** Hashing is designed to be one-way; encryption is reversible by an authorized holder of the key.
5. **How should passwords be stored?** Store salted, slow password hashes using a modern password-hashing algorithm, never plaintext or a fast general-purpose hash.
6. **What is multi-factor authentication?** It requires evidence from more than one factor category, reducing reliance on a single compromised credential.
7. **What is data minimization?** Collect and retain only data needed for a clear purpose, reducing privacy exposure and breach impact.
8. **What is a security threat model?** It identifies assets, trust boundaries, likely threats, and mitigations before or during design.
9. **What is a security incident response plan?** It defines how to detect, contain, investigate, recover from, and learn from security incidents.
10. **How should a product protect wearable or location data?** Limit collection and retention, restrict access, encrypt it, explain its use, and provide user controls consistent with applicable law.

## 13. Networking and communication

**Scope:** Internet, Wi-Fi, Bluetooth, 5G, DNS, HTTP, TCP/IP, and APIs.

1. **What is an IP address?** It identifies a network interface for routing traffic within an IP network.
2. **What does DNS do?** The Domain Name System translates names such as `example.com` into records, often including IP addresses.
3. **How do TCP and UDP differ?** TCP provides ordered, reliable byte-stream delivery; UDP sends datagrams without TCP's delivery guarantees.
4. **What is HTTP?** It is an application protocol for exchanging requests and responses between clients and servers.
5. **What does HTTPS add?** It uses TLS to authenticate the server and protect the confidentiality and integrity of HTTP traffic in transit.
6. **What is a network port?** It is a transport-layer number used to direct traffic to an application endpoint on a host.
7. **How does Wi-Fi differ from Bluetooth?** Wi-Fi typically provides local network access and higher throughput; Bluetooth is designed for short-range device connections with different power and usage trade-offs.
8. **What is latency?** It is the time taken for data or a request to travel between endpoints; bandwidth measures capacity, not delay.
9. **What is a CDN?** A content delivery network serves cached content from distributed locations closer to users, reducing latency and origin load.
10. **How would you troubleshoot a web request failure?** Check DNS resolution, connectivity, TLS, HTTP status, server logs, and dependent services in order.

## 14. Data engineering

**Scope:** Extract-transform-load (ETL), extract-load-transform (ELT), pipelines, streaming, Kafka, data quality, and integration.

1. **What is data engineering?** It builds and operates systems that make data available, reliable, and usable for products, analytics, and machine learning.
2. **How do ETL and ELT differ?** ETL transforms data before loading it to its destination; ELT loads first and transforms within the destination platform.
3. **What is a data pipeline?** It is a sequence of steps that ingests, validates, transforms, and delivers data.
4. **What is batch processing?** It processes accumulated records on a schedule or in bounded jobs, often suited to periodic reporting.
5. **What is stream processing?** It processes continuously arriving events with low delay, useful for near-real-time use cases.
6. **What is Apache Kafka commonly used for?** It is a distributed event-streaming platform used to publish, retain, and consume ordered records within partitions.
7. **What is schema evolution?** It is changing a data structure over time while managing compatibility between producers and consumers.
8. **How do you ensure data quality?** Apply checks for validity, completeness, uniqueness, consistency, and freshness, then surface failures to owners.
9. **What is idempotent pipeline processing?** Reprocessing the same input does not create unintended duplicate effects, making recovery and retries safer.
10. **What is a simple transformation example?** Normalize and validate events before analytics; this Python example explicitly rejects missing required fields.

```python
REQUIRED = {"event_id", "user_id", "event_type", "occurred_at"}

def validate_event(event):
    missing = REQUIRED - event.keys()
    if missing:
        raise ValueError(f"Missing required fields: {sorted(missing)}")
    if not event["event_id"] or not event["event_type"]:
        raise ValueError("event_id and event_type must be non-empty")
    return event
```

## 15. Analytics and business intelligence

**Scope:** Reports, dashboards, Power BI, Tableau, key performance indicators (KPIs), and business intelligence.

1. **What is business intelligence?** It turns governed data into reports and analysis that support operational and strategic decisions.
2. **What is a KPI?** A key performance indicator is a metric selected to track progress toward an important objective.
3. **How does a KPI differ from a metric?** A metric is any measurement; a KPI is a measurement tied to a defined goal and decision.
4. **What is a dashboard?** It presents selected measures and context so users can monitor performance and investigate changes.
5. **What is a data warehouse?** It is a curated analytical store designed for reporting and analysis across integrated data.
6. **What is a fact table?** It records measurable events or quantities, often linked to descriptive dimension tables.
7. **Why define metrics centrally?** Shared definitions reduce conflicting numbers and make reports comparable across teams.
8. **What is an A/B test?** It compares variants under a controlled experiment, using a defined outcome and appropriate statistical analysis.
9. **What can make a dashboard misleading?** Poor definitions, stale data, cherry-picked ranges, unclear units, and missing context such as sample size.
10. **How might a streaming service use analytics?** It can examine aggregated engagement and service-quality measures to guide product decisions, while respecting privacy and avoiding unsupported causal claims.

## 16. Multimedia and digital content

**Scope:** Images, video, audio, animation, streaming, graphics, and augmented/virtual reality (AR/VR).

1. **What is a codec?** It encodes and decodes media, often trading file size against quality and computational cost.
2. **How does lossy compression differ from lossless compression?** Lossy compression discards some information for smaller files; lossless compression preserves the original information.
3. **What is adaptive bitrate streaming?** It switches among encoded quality levels as network conditions and device capability change.
4. **What is a media container?** It packages streams and metadata, such as audio, video, and subtitles, into a file or stream format.
5. **Why create multiple video renditions?** Different resolutions and bitrates allow playback across varied devices and network conditions.
6. **What is a CDN's role in video delivery?** It caches media segments near viewers to reduce latency and load on the origin.
7. **What is a thumbnail used for?** It provides a compact visual preview that helps users recognize and choose content.
8. **Why add captions and transcripts?** They improve accessibility, support comprehension in noisy environments, and can enable search and translation workflows.
9. **What is AR versus VR?** AR overlays digital content onto a view of the real world; VR immerses the user in a simulated environment.
10. **What factors affect playback quality?** Encoding, network throughput and stability, buffering strategy, device decoding capability, and CDN/origin performance.

## 17. Software testing and quality

**Scope:** Unit, integration, system, performance, security, and automated testing.

1. **What is a unit test?** It checks a small unit of behavior in isolation, commonly a function or class.
2. **What is an integration test?** It verifies that components work together across a defined boundary, such as an application and database.
3. **What is an end-to-end test?** It exercises a complete user flow through the system's major layers.
4. **What is regression testing?** It checks that existing behavior still works after a change.
5. **What is a test pyramid?** It is a guideline to have many fast, focused tests and fewer slower, broad tests, while choosing levels appropriate to the system.
6. **What is a performance test?** It measures behavior under a defined workload, including latency, throughput, and resource use.
7. **What is a security test?** It evaluates whether controls resist relevant threats, using methods such as code analysis and authorized testing.
8. **What makes a test reliable?** It is deterministic, isolated from uncontrolled dependencies, clear about expected behavior, and cleans up its state.
9. **What should a test do when an external service is unavailable?** Use a controlled test double for deterministic tests, and separately test the integration contract and failure handling.
10. **How can you test a data transformation?** Check valid output, malformed input, boundary values, and repeat processing where idempotency is required.

```python
def test_validate_event_rejects_missing_fields():
    event = {"event_id": "e-1", "event_type": "play"}
    try:
        validate_event(event)
    except ValueError as exc:
        assert "Missing required fields" in str(exc)
    else:
        raise AssertionError("Expected incomplete event to be rejected")
```

## 18. Observability and monitoring

**Scope:** Logs, metrics, traces, alerts, telemetry, Splunk, Grafana, and Prometheus.

1. **What is observability?** It is the ability to infer a system's internal state from its external outputs, especially telemetry.
2. **How do logs, metrics, and traces differ?** Logs record events, metrics summarize numeric measurements over time, and traces follow a request across components.
3. **What is a service-level indicator (SLI)?** It is a measured aspect of service behavior, such as successful request proportion or latency.
4. **What is a service-level objective (SLO)?** It is a target for an SLI over a defined period.
5. **What is an alert?** It notifies a responder when a condition requires action; alerts should be actionable and minimize noise.
6. **What is distributed tracing?** It links timed spans across services to show where a request spends time or fails.
7. **What is a useful log field?** A timestamp, severity, service name, and correlation or trace identifier help connect events without logging secrets.
8. **What is a Prometheus metric?** It is a labeled time-series measurement that can be queried and used for monitoring and alerting.
9. **How should a dashboard help during an incident?** It should show user impact, relevant service health, trends, and dependencies with links to deeper diagnostics.
10. **What is an error budget?** It is the allowed unreliability implied by an SLO; remaining budget can inform release risk and reliability work.

## 19. Distributed systems

**Scope:** Microservices, distributed databases, message queues, and event-driven systems.

1. **What is a distributed system?** It is a system whose components run on multiple networked machines and coordinate to provide a service.
2. **Why are distributed systems difficult?** Networks can delay or lose messages, machines can fail independently, and observations may be inconsistent.
3. **What is eventual consistency?** Replicas may temporarily differ but are expected to converge if updates stop and replication continues.
4. **What is a message queue?** It buffers messages between producers and consumers, helping decouple work and absorb bursts.
5. **What is an event-driven architecture?** Components communicate through events that represent facts or state changes, enabling loose coupling but requiring clear event contracts.
6. **What is a retry storm?** Many clients retrying failures simultaneously can increase load and worsen an outage; bounded exponential backoff and jitter help.
7. **What is a circuit breaker?** It temporarily blocks calls to a failing dependency so the caller can fail fast or use a fallback.
8. **What does exactly-once processing mean?** It is a scoped guarantee that depends on system boundaries; end-to-end effects often require idempotency and transactional coordination.
9. **What is partitioning (sharding)?** It splits data or workload across nodes, improving scale but adding routing and rebalancing complexity.
10. **How should a distributed service handle partial failure?** Set deadlines, isolate dependencies, make retries safe, expose degraded states, and monitor user-visible outcomes.

## 20. Software architecture

**Scope:** System design, design patterns, domain-driven design (DDD), integration, and APIs.

1. **What is software architecture?** It describes a system's major components, boundaries, interactions, and quality attributes.
2. **What is a non-functional requirement?** It specifies a quality or constraint—such as latency, availability, security, or maintainability—rather than a user-visible function.
3. **What is separation of concerns?** It places distinct responsibilities in appropriately defined modules, reducing unnecessary coupling.
4. **What is domain-driven design?** DDD aligns software models and boundaries with the business domain and shared language.
5. **What is a design pattern?** It is a reusable approach to a recurring design problem, not a universal recipe.
6. **What is an architectural trade-off?** It is a choice that improves one quality or constraint while potentially making another worse.
7. **What is an API contract?** It specifies request/response shape, semantics, errors, and compatibility expectations between a provider and its consumers.
8. **How do you design for scalability?** Identify bottlenecks and workload, then choose measured strategies such as caching, partitioning, or horizontal scaling.
9. **How do you choose a service boundary?** Group cohesive business capabilities and data ownership, while minimizing chatty cross-boundary calls.
10. **What should a system-design answer include?** Requirements, assumptions, APIs, data model, high-level components, failure handling, security, scale bottlenecks, and explicit trade-offs.

```mermaid
flowchart LR
    Client --> API[API boundary]
    API --> Domain[Business capability]
    Domain --> Store[(Owned data)]
    Domain --> Event[Published event]
    Event --> Consumer[Independent consumer]
```

## 21. Automation and robotics

**Scope:** Robotic process automation (RPA), industrial automation, autonomous systems, and smart manufacturing.

1. **What is automation?** It uses software or machines to perform repeatable tasks with reduced manual intervention.
2. **What is RPA?** Robotic process automation uses software agents to automate rule-based interactions with digital systems.
3. **How does industrial automation differ from RPA?** Industrial automation controls physical processes and machinery; RPA automates digital workflows.
4. **What is a sensor's role in robotics?** It provides observations such as position, distance, or force that help a robot estimate conditions and act.
5. **What is a control loop?** It measures system output, compares it with a target, and adjusts control input to reduce error.
6. **What is a digital twin?** It is a digital representation linked to a physical asset or process, used for monitoring, analysis, or simulation.
7. **Why is safety critical in autonomous systems?** Actions can affect people or equipment, so hazards, limits, fail-safe behavior, and human oversight must be addressed.
8. **How can a factory use predictive maintenance?** Analyze sensor and service data to identify likely equipment issues early, validating predictions before scheduling intervention.
9. **What is a human-in-the-loop system?** It allows a person to review, approve, or correct automated decisions where judgment or safety warrants it.
10. **What should be measured in an automation rollout?** Accuracy, completion rate, exceptions, time saved, safety, maintainability, and the cost of failures.

## 22. Blockchain and Web3

**Scope:** Distributed ledgers, smart contracts, digital assets, and decentralized applications.

1. **What is a blockchain?** It is a replicated ledger in which records are grouped into linked blocks and validated under a network protocol.
2. **What is a distributed ledger?** It is a database replicated across participants who coordinate updates according to shared rules.
3. **What is a smart contract?** It is code executed by a blockchain platform that enforces programmed state transitions.
4. **What is a decentralized application?** It combines a user interface with services or contracts that rely partly on decentralized infrastructure.
5. **What is consensus?** It is the mechanism participants use to agree on valid ledger state and transaction ordering.
6. **What does immutability mean in this context?** Confirmed records can be difficult to alter under the protocol, but immutability is not absolute and depends on governance and security assumptions.
7. **What is a wallet?** It manages keys used to authorize transactions; assets are represented by ledger state, not stored inside the wallet itself.
8. **What risks affect smart contracts?** Coding errors, flawed assumptions, key compromise, unsafe integrations, and governance or upgrade weaknesses.
9. **When is a blockchain useful?** When multiple parties need shared state and have a reason not to rely on one operator, and the costs and limitations are acceptable.
10. **Why should sensitive personal data generally not be placed directly on a public ledger?** Public replication and difficult deletion can conflict with confidentiality and privacy obligations; keep sensitive data off-chain and minimize references.

## 23. Digital business and e-commerce

**Scope:** Amazon, Flipkart, banking, enterprise resource planning (ERP), customer relationship management (CRM), supply chains, and logistics.

1. **What is e-commerce?** It is the buying and selling of products or services through digital channels.
2. **What is a product catalog?** It organizes product details, identifiers, prices, and availability for discovery and purchase.
3. **What is the role of a shopping cart?** It temporarily represents a customer's intended items and quantities before checkout.
4. **What makes checkout reliable?** Validate stock and price, protect payment data, make order creation idempotent, and clearly communicate each outcome.
5. **What is an ERP system?** It integrates core business processes such as finance, inventory, procurement, and operations.
6. **What is a CRM system?** It manages customer interactions and related information to support sales, service, and customer relationships.
7. **What is supply-chain visibility?** It is the ability to track product, inventory, and shipment status across connected partners and processes.
8. **Why is inventory accuracy important?** Incorrect stock data can cause overselling, missed sales, fulfillment delays, or unnecessary replenishment.
9. **What is a payment gateway?** It securely facilitates payment information and transaction processing between a merchant and payment providers.
10. **What data challenges arise in a marketplace?** Reconciling catalog, seller, price, inventory, order, and delivery data while controlling access and ensuring consistent identifiers.

## 24. Research and emerging technologies

**Scope:** Edge computing, digital twins, specialized computing, bioinformatics, and future technologies.

1. **What is edge computing?** It runs computation near data sources or users to reduce latency, bandwidth use, or dependence on a distant cloud.
2. **What is a digital twin?** It is a data-connected model of a real asset, process, or system that supports analysis or simulation.
3. **What is specialized computing?** It uses hardware or software optimized for specific workloads, such as GPUs for parallel computation.
4. **What is bioinformatics?** It applies computational methods to biological data, including sequencing, structure, and clinical datasets.
5. **What is federated learning?** It trains a shared model across distributed data holders while keeping raw data local, though updates may still leak information without protections.
6. **What is synthetic data?** It is artificially generated data designed to resemble selected properties of real data; it must be validated for utility and privacy risk.
7. **What is an important research prototype consideration?** Define a testable hypothesis, baseline, evaluation method, limitations, and reproducibility plan.
8. **How should emerging technology be evaluated?** Compare measurable value, maturity, safety, privacy, integration effort, cost, and alternatives.
9. **What is a data provenance record?** It describes where data came from and how it was transformed, supporting reproducibility and trust.
10. **How can edge and cloud work together?** Edge devices can filter or respond locally, while cloud systems coordinate fleets, retain selected data, and run larger analyses.

## 25. Healthcare technology

**Scope:** Patient records, medical images, prescriptions, and connected health devices.

1. **What is an electronic health record (EHR)?** It is a digital record of a patient's clinical and administrative information, maintained for authorized care workflows.
2. **Why is interoperability important in healthcare?** Providers need to exchange understandable, accurate information across systems to support continuity of care.
3. **What is medical imaging data?** It is digital information produced by imaging devices, often accompanied by metadata needed for interpretation and clinical use.
4. **Why must prescription workflows be carefully validated?** Errors in medication, dose, patient, or timing can cause harm, so checks and authorized review are essential.
5. **How should health data be protected?** Use strong access controls, encryption, audit trails, data minimization, and applicable healthcare privacy and security requirements.
6. **What is clinical decision support?** It presents relevant information or recommendations to assist a clinician; it should not obscure limitations or replace professional judgment.
7. **What is a wearable health measurement?** It is a sensor-derived estimate that may have uncertainty and should not automatically be treated as a clinical diagnosis.
8. **Why is data quality critical in a patient record?** Incomplete, stale, or mismatched records can undermine care decisions and downstream analysis.
9. **What is de-identification?** It reduces or removes direct identifiers, but re-identification risk can remain when data is combined with other information.
10. **How should a health application respond to a suspected data error?** Preserve an audit trail, route correction through an authorized workflow, and avoid silently overwriting clinically significant history.

## 26. Banking and finance

**Scope:** Transactions, accounts, credit scores, payments, and financial risk.

1. **What is a financial transaction?** It is a recorded movement or change in value between accounts or parties, with defined authorization and settlement rules.
2. **What is double-entry bookkeeping?** Each accounting transaction records equal debits and credits across accounts, helping maintain a balanced ledger.
3. **What is transaction settlement?** It is the process that finalizes the transfer of funds or assets between parties after authorization and processing.
4. **What does transaction idempotency prevent?** It helps prevent duplicate financial effects when clients retry a request after an uncertain response.
5. **What is a credit score?** It is a model-derived estimate of credit risk based on permitted inputs; it is not itself a guarantee of repayment.
6. **Why is reconciliation important?** It compares records across systems to detect missing, duplicate, or inconsistent transactions.
7. **What is fraud detection?** It identifies suspicious activity using rules, analytics, or models, with review and controls to manage false positives.
8. **Why is auditability essential in finance?** Traceable records support accountability, dispute resolution, operational control, and regulatory obligations.
9. **What is a ledger?** It is an authoritative record of financial entries, often designed to preserve ordering, integrity, and traceability.
10. **How should a payment API handle an uncertain timeout?** Use a stable idempotency key and provide a way to retrieve the transaction's status rather than blindly creating a new payment.

## Application examples

These are **conceptual examples** to connect the interview topics; they do not describe private or verified internal architectures of the named services.

| Application | Data journey to discuss | Related guide sections |
|---|---|---|
| **Amazon** | Product and inventory data → search and checkout → payment and fulfillment → business analytics | [Databases](#6-databases-and-storage), [data engineering](#14-data-engineering), [e-commerce](#23-digital-business-and-e-commerce) |
| **YouTube** | Video capture and encoding → media storage and delivery → playback telemetry and discovery | [Frontend](#4-frontend-engineering), [multimedia](#16-multimedia-and-digital-content), [observability](#18-observability-and-monitoring) |
| **GitHub** | Source changes → version history and review → automated checks → deployment workflows | [DevOps](#11-devops-and-platform-engineering), [testing](#17-software-testing-and-quality), [architecture](#20-software-architecture) |
| **Google Maps** | Location and map data → routing computation → device/network delivery → user feedback | [Devices](#1-devices-and-hardware), [networking](#13-networking-and-communication), [AI/ML](#9-ai-and-machine-learning) |
| **Netflix** | Media encoding and delivery → playback quality telemetry → content discovery and recommendations | [Cloud](#8-cloud-computing), [AI/ML](#9-ai-and-machine-learning), [multimedia](#16-multimedia-and-digital-content) |
| **Wearable technology** | Sensor readings → on-device filtering → secure synchronization → health trends or alerts | [Devices](#1-devices-and-hardware), [cybersecurity](#12-cybersecurity-and-privacy), [healthcare](#25-healthcare-technology) |

### Example: wearable data flow

```mermaid
sequenceDiagram
    participant S as Wearable sensor
    participant D as Device application
    participant C as Secure cloud API
    participant P as Personal dashboard
    S->>D: Measurement with timestamp
    D->>D: Validate, filter, and buffer
    D->>C: Upload with authenticated request
    C->>C: Authorize, protect, and store
    C-->>P: Return permitted summary
    P-->>D: Show trends and user controls
```

## Interview answer checklist

For a stronger answer, briefly cover:

1. **Context:** What problem and users are involved?
2. **Data:** What is created, where does it come from, and how sensitive is it?
3. **Design:** What components and interfaces solve the problem?
4. **Trade-offs:** Why this approach over a reasonable alternative?
5. **Failure:** What happens during bad input, overload, or dependency outage?
6. **Measurement:** How will correctness, performance, security, and user impact be verified?

---

*Use this as a revision guide, then verify implementation details against the relevant product documentation, technical standards, and applicable laws.*
