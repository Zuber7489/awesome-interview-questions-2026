# 🚀 Awesome Technical Interview Questions & Solutions (2026 Edition)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/)
[![Voice AI Practice](https://img.shields.io/badge/Live_Voice_Practice-Intervio.net-blue?style=flat&logo=google-chrome)](https://intervio.net)
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated, comprehensive guide of top **Technical, Coding, System Design, and Behavioral Interview Questions** for software engineers preparing for **FAANG / MAANG (Google, Meta, Amazon, Microsoft)** and **Mass Recruiters / Tier-1 Tech (TCS, Infosys, Accenture, Wipro, Cognizant)** in 2026.

---

> ### 🎙️ Practice These Questions Live with Voice AI at [Intervio (intervio.net)](https://intervio.net)
> 
> Don't just read answers — simulate real interview pressure! **[Intervio](https://intervio.net)** is a **100% Free AI Voice Interview Simulator** powered by Sophia. Upload your resume, speak via your microphone, and get instant feedback on technical accuracy, communication clarity, and STAR response structure.
> 
> * 🔗 **Try it 100% Free:** [https://intervio.net](https://intervio.net)
> * 🎯 **Google SDE Practice Room:** [intervio.net/practice/google-sde-mock-interview](https://intervio.net/practice/google-sde-mock-interview)
> * 🎯 **TCS NQT Practice Room:** [intervio.net/practice/tcs-mock-interview](https://intervio.net/practice/tcs-mock-interview)
> * 🎯 **System Design Room:** [intervio.net/practice/system-design-mock-interview](https://intervio.net/practice/system-design-mock-interview)

---

## 📑 Table of Contents

- [🏢 Company-Specific Tracks & Practice Rooms](#-company-specific-tracks--practice-rooms)
- [🧩 1. Data Structures & Algorithms (DSA)](#1-data-structures--algorithms-dsa)
- [🏗️ 2. System Design & Scalability](#2-system-design--scalability)
- [⚡ 3. Full-Stack & Web Technologies](#3-full-stack--web-technologies)
  - [React & Frontend](#react--frontend)
  - [Node.js & Backend](#nodejs--backend)
  - [Java & Spring Boot](#java--spring-boot)
  - [Python & Backend](#python--backend)
- [🤖 4. Generative AI & Machine Learning](#4-generative-ai--machine-learning)
- [☁️ 5. DevOps, Cloud & Kubernetes](#5-devops-cloud--kubernetes)
- [🎯 6. TCS, Infosys, Accenture & Campus Placement Rounds](#6-tcs-infosys-accenture--campus-placement-rounds)
- [🗣️ 7. Behavioral & STAR Method Questions](#7-behavioral--star-method-questions)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🏢 Company-Specific Tracks & Practice Rooms

| Target Company / Role | Primary Focus Areas | Live AI Voice Practice Link |
| :--- | :--- | :--- |
| **Google SDE (L3/L4/L5)** | Graph Theory, Dynamic Programming, Scalability | [Practice on Intervio](https://intervio.net/practice/google-sde-mock-interview) |
| **Meta (Facebook) SDE** | Speed Coding (2 Qs / 45 min), Graph Architecture | [Practice on Intervio](https://intervio.net/practice/meta-sde-mock-interview) |
| **Amazon SDE** | DSA + 16 Leadership Principles (STAR method) | [Practice on Intervio](https://intervio.net/practice/amazon-sde-mock-interview) |
| **Microsoft SDE** | Low-Level Design (LLD), SOLID Principles, Azure | [Practice on Intervio](https://intervio.net/practice/microsoft-sde-mock-interview) |
| **TCS (Ninja, Digital, Prime)** | TCS NQT, DSA, SQL Queries, Java/Python, HR | [Practice on Intervio](https://intervio.net/practice/tcs-mock-interview) |
| **Infosys (SE, DSE, SP)** | Core Java, Python, OOPs, Data Structures | [Practice on Intervio](https://intervio.net/practice/infosys-mock-interview) |
| **Accenture (ASE, FSE)** | Pseudocode, Full Stack, Critical Reasoning | [Practice on Intervio](https://intervio.net/practice/accenture-mock-interview) |
| **Wipro (Elite & Turbo)** | Coding Round, Cloud fundamentals, Java/C++ | [Practice on Intervio](https://intervio.net/practice/wipro-mock-interview) |

---

## 1. Data Structures & Algorithms (DSA)

### Top High-Frequency Problems (2026)

#### 1. Two Sum / Three Sum (Hash Map & Two Pointers)
* **Problem:** Given an integer array `nums` and target `target`, return indices of numbers such that they add up to target.
* **Optimal Approach:** Use a hash table to store `(target - num) -> index` for $O(N)$ time and $O(N)$ space.
* 🎙️ *Interactive Voice Test:* [DSA Mock Interview on Intervio](https://intervio.net/practice/dsa-mock-interview)

#### 2. LRU Cache Implementation (Doubly Linked List + Hash Map)
* **Problem:** Design a data structure for Least Recently Used (LRU) cache with $O(1)$ `get` and `put`.
* **Optimal Solution:**
```python
class Node:
    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity
        self.cache = {} # key -> Node
        self.head, self.tail = Node(), Node()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node):
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add(self, node):
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key in self.cache:
            node = self.cache[key]
            self._remove(node)
            self._add(node)
            return node.val
        return -1

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])
        node = Node(key, value)
        self.cache[key] = node
        self._add(node)
        if len(self.cache) > self.cap:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]
```

#### 3. Merge K Sorted Lists (Min-Heap / Divide & Conquer)
* **Time Complexity:** $O(N \log K)$ where $N$ is total elements and $K$ is number of lists.
* **Space Complexity:** $O(K)$ for the priority queue.

---

## 2. System Design & Scalability

### Essential Design Patterns & System Blueprints

| Problem | Key Components & Bottlenecks | Live Mock Interview |
| :--- | :--- | :--- |
| **URL Shortener (TinyURL / Bitly)** | Base62 encoding, KGS (Key Generation Service), Redis Cache, Cassandra | [System Design Room](https://intervio.net/practice/system-design-mock-interview) |
| **Real-time Chat App (WhatsApp)** | WebSockets, Long Polling, Message Queue (Kafka), Cassandra, Redis presence | [System Design Room](https://intervio.net/practice/system-design-mock-interview) |
| **Ride Sharing (Uber / Lyft)** | QuadTree / Geospatial Indexing (H3 / S2 cells), WebSockets, Consistent Hashing | [System Design Room](https://intervio.net/practice/system-design-mock-interview) |
| **Video Streaming (YouTube / Netflix)** | Transcoding workers, CDN caching edge, Adaptive Bitrate Streaming (HLS/DASH) | [System Design Room](https://intervio.net/practice/system-design-mock-interview) |

---

## 3. Full-Stack & Web Technologies

### React & Frontend
* **Q1: What are React 19 Server Components and how do they differ from SSR?**
  * *Answer:* React Server Components (RSC) execute exclusively on the server and emit a serialized virtual DOM stream (zero client bundle cost). SSR executes on the server to render initial HTML, which must subsequently be hydrated by the client JS bundle.
* **Q2: Explain React Reconciliation and the Fiber Architecture.**
* 🎙️ *Practice:* [React Voice Mock Interview](https://intervio.net/practice/react-mock-interview) | [Read Full 50 React Q&A Guide](https://intervio.net/blog/react-interview-questions-2026)

### Java & Spring Boot
* **Q1: How do Spring Boot `@Transactional` annotations work internally with AOP proxies?**
  * *Answer:* Spring creates a dynamic CGLIB or JDK dynamic proxy around the bean. When the method is invoked, the interceptor opens a transaction via the `PlatformTransactionManager`, executes the target method, and commits upon successful completion or rolls back upon unhandled `RuntimeException`.
* 🎙️ *Practice:* [Java Spring Boot Mock Interview](https://intervio.net/practice/java-mock-interview) | [50 Java Spring Boot Questions Guide](https://intervio.net/blog/java-spring-boot-interview-questions-2026)

### Python & Backend
* **Q1: Explain the Python Global Interpreter Lock (GIL) and free-threaded Python 3.13.**
  * *Answer:* The GIL is a mutex protecting access to Python objects, preventing multiple threads from executing Python bytecode simultaneously. In Python 3.13+, PEP 703 introduces experimental free-threaded mode (`--disable-gil`), replacing the global lock with mimalloc thread-safe allocators and biased reference counting.
* 🎙️ *Practice:* [Python Voice Mock Interview](https://intervio.net/practice/python-mock-interview) | [50 Python Questions Guide](https://intervio.net/blog/python-interview-questions-2026)

---

## 4. Generative AI & Machine Learning

1. **RAG (Retrieval-Augmented Generation) Architecture:**
   * Document chunking (recursive character vs semantic chunking)
   * Dense vector embeddings (OpenAI `text-embedding-3`, BGE-M3) + Hybrid Search (BM25 + Vector + Reciprocal Rank Fusion)
   * Re-ranking (Cohere Rerank / Cross-Encoder) before context window injection.
2. **LoRA & QLoRA Fine-Tuning:**
   * Low-Rank Adaptation freezes pre-trained model weights $W$ and decomposes weight updates $\Delta W = B \times A$ with low rank $r \ll d$.
   * QLoRA quantizes the base model to 4-bit NormalFloat (NF4) with Double Quantization and Paged Optimizers to train 70B models on consumer GPUs.
* 🎙️ *Practice:* [Generative AI & ML Mock Interview Room](https://intervio.net/practice/generative-ai-ml-mock-interview)

---

## 5. DevOps, Cloud & Kubernetes

* **Kubernetes Core Concepts:** Pods, Deployments, ReplicaSets, Services (ClusterIP, NodePort, LoadBalancer), Ingress Controllers, and StatefulSets.
* **GitOps CI/CD:** Automated deployment sync with ArgoCD or Flux using declarative Git repositories as the single source of truth.
* **Terraform State Locking:** Preventing race conditions during `terraform apply` using DynamoDB tables with S3 backends or Azure Blob storage leases.
* 🎙️ *Practice:* [DevOps & Cloud Practice Room](https://intervio.net/practice/devops-cloud-mock-interview)

---

## 6. TCS, Infosys, Accenture & Campus Placement Rounds

### Common TCS NQT & Digital Coding Questions

1. **Find the Nth Fibonacci Number without Recursion** ($O(N)$ time, $O(1)$ space).
2. **SQL Window Functions:**
```sql
-- Find the 2nd Highest Salary per Department
WITH RankedSalaries AS (
    SELECT 
        emp_id, 
        emp_name, 
        department_id, 
        salary,
        DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) as rank_num
    FROM employees
)
SELECT emp_id, emp_name, department_id, salary
FROM RankedSalaries
WHERE rank_num = 2;
```
* 🎙️ *Practice:* [TCS Ninja & Digital Mock Interview](https://intervio.net/practice/tcs-mock-interview) | [Read TCS 2026 Roadmap](https://intervio.net/blog/how-to-crack-tcs-ninja-digital-roadmap-questions-2026)

---

## 7. Behavioral & STAR Method Questions

Structure your behavioral answers using the **STAR Method**:
* **S (Situation):** Set the context (Company, project, challenge, timeline).
* **T (Task):** What was your specific responsibility or goal?
* **A (Action):** What specific technical or leadership steps did you take?
* **R (Result):** Quantifiable outcome (e.g., *"Reduced latency by 35% and saved $12,000/year"*).

### Top 5 Behavioral Questions:
1. *"Tell me about a time you had a technical disagreement with a teammate."*
2. *"Describe a situation where a production bug occurred on your watch. How did you resolve it?"*
3. *"Tell me about a project that fell behind schedule. What did you do?"*
4. *"Give an example of how you explained a complex technical concept to a non-technical stakeholder."*
5. *"Tell me about yourself (90-second elevator pitch)."*

🎙️ **Practice Live:** Test your STAR responses with voice AI feedback on **[Intervio (intervio.net)](https://intervio.net)**.

---

## 🤝 Contributing

Contributions are welcome! If you have additional interview questions, system design architectures, or company-specific patterns:
1. Fork this repository.
2. Create your feature branch (`git checkout -b feature/new-interview-questions`).
3. Commit your additions (`git commit -m 'Add Meta E5 System Design Question'`).
4. Push to your branch (`git push origin feature/new-interview-questions`).
5. Open a Pull Request.

---

## 📄 License

This repository is licensed under the [MIT License](LICENSE).

---
*Maintained with ❤️ for the global software engineering community. Practice live with [Sophia AI at Intervio](https://intervio.net).*
