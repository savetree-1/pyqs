# TCS704 — Advanced Computer Architecture (Exam PYQs & Topics Mapped by Unit)

> **Source PDF:** [tcs704-pyqs.pdf](pyqs/tcs704-pyqs.pdf)  
> **Papers Analyzed:** 5 End-Term Papers — `Dec 2025` (TCS704), `Dec 2024` (TCS704), `Dec 2023` (TCS704), `2018 [OLD]` (TCS802), `2017 [OLD]` (TCS802)

---

## 1. Unit-Wise Exam Questions & Asked Topics

### Unit 1: Fundamentals of Computer Architecture and Performance Evaluation
**Topics Asked:** Amdahl's Law (5/5 papers — theory + numerical!), Moore's Law & technology scaling/power/yield (2/5), Performance Metrics / Iron Law / CPU Time / CPI / Throughput / Benchmarks (4/5), Flynn's Taxonomy (2/5).

- **[Dec 2025 | TCS704 | Q1a]** Explain Moore's Law. Discuss how technology scaling has influenced processor performance, power consumption, and fabrication yield over the last two decades.
- **[Dec 2025 | TCS704 | Q1b]** What is the Iron Law of Performance? Using a numerical example, show how CPI, Instruction Count, and Clock Cycle Time determine system performance.
- **[Dec 2025 | TCS704 | Q1c]** *(Numerical)* A company plans to upgrade from a single-core processor to a multi-core processor for its data analytics workload. Analyze the performance improvement using Amdahl's Law, assuming 75% parallel portion and 4 processors. Also discuss the limitations of relying solely on Amdahl's Law for real systems.
- **[Dec 2024 | TCS704 | Q1a]** Analyze the implications of Amdahl's Law in the optimization of parallel systems. How does it influence design decisions for high-performance computing?
- **[Dec 2024 | TCS704 | Q1b]** Moore's Law has been a driving force in computer architecture. Discuss its current relevance and challenges. Predict its role in the next decade with supporting arguments.
- **[Dec 2024 | TCS704 | Q1c]** *(Benchmarking)* A processor is tested using Benchmark A (1.5x integer speed improvement) and Benchmark B (2.0x floating-point speed improvement). Analyze the processor's performance based on these benchmarks and discuss the reliability of these metrics in performance evaluation.
- **[Dec 2023 | TCS704 | Q1a]** Explain in detail the taxonomy of Flynn's Classification. *(Note: also overlaps Unit 5 taxonomy)*
- **[Dec 2023 | TCS704 | Q1b]** State and explain Amdahl's law for speedup performance.
- **[Dec 2023 | TCS704 | Q1c]** Explain various performance metrics and evaluation measures for the performance of processor.
- **[2018 OLD | TCS802 | Q1a]** *(Numerical)* State Amdahl's Law. Suppose we have a technique of speeding up performance of a fraction of a program by a factor of 4. What fraction of the program must be chosen so that overall speedup gained = 2?
- **[2018 OLD | TCS802 | Q1c]** Explain Flynn's Taxonomy in Computer Architecture Concepts.
- **[2017 OLD | TCS802 | Q1b]** Explain Amdahl's Law and its impact on performance enhancement. Derive the formula for $SpeedUp_{overall}$.
- **[2017 OLD | TCS802 | Q1c]** Explain: (i) Speed Up, (ii) CPU Time, (iii) Throughput, (iv) CPI, (v) $I_c$ (Instruction Count).

---

### Unit 2: Memory Hierarchy Design
**Topics Asked:** Memory hierarchy basics, Temporal & Spatial Locality (3/5), Cache Mapping Organizations — Direct, Associative, Set-Associative (4/5), Cache Hit/Miss numericals & LRU/FIFO replacement (4/5), Cache Address Breakdown Tag/Index/Offset (2/5), Cache Optimization Techniques (1/5), Virtual Memory & Fast Address Translation (3/5), Cache Coherence & Inclusion Property (covered across Unit 2/5 in OLD papers).

- **[Dec 2025 | TCS704 | Q2a]** Explain the principles of locality (temporal & spatial). How do these principles influence the design of cache memory hierarchy?
- **[Dec 2025 | TCS704 | Q2b]** Describe different cache organizations (direct-mapped, fully associative, set associative). Compare their hit rate, access time, and complexity.
- **[Dec 2025 | TCS704 | Q2c]** Your program suffers high cache miss rates. Recommend three cache optimization techniques (blocking, prefetching, write strategies, replacement strategies) and justify how each reduces miss penalty or miss rate.
- **[Dec 2024 | TCS704 | Q2a]** Explain the memory hierarchy of a modern computer system, highlighting its different levels and characteristics.
- **[Dec 2024 | TCS704 | Q2b]** *(Numerical)* A CPU has a 32-bit address space and a cache with 16-byte block size. Calculate the number of cache blocks for a 64 KB direct-mapped cache. Describe the address breakdown into tag, index, and block offset.
- **[Dec 2024 | TCS704 | Q2c]** Discuss various techniques for fast address translation in virtual memory systems. Explain how these techniques affect system performance.
- **[Dec 2023 | TCS704 | Q2a]** What is hit ratio? Explain locality of reference and how it is used to improve cache memory performance.
- **[Dec 2023 | TCS704 | Q2b]** *(Numerical)* 2-level memory: AMAT without L1 = 150 ns, with L1 = 30 ns, L1 access time = 20 ns. (i) Calculate Hit ratio; (ii) If hit ratio is 100%, what are L1 and L2 access times?
- **[Dec 2023 | TCS704 | Q2c]** *(Numerical)* 4-way set-associative cache with 16 cache blocks; block request sequence `(0, 255, 1, 4, 3, 8, 133, 159, 216, 129, 63, 8, 48, 32, 73, 92, 155)`. Calculate Hit ratio and Miss ratio using LRU replacement policy.
- **[2018 OLD | TCS802 | Q3a]** Discuss Associative and Set Associative mapping. Justify: *"N-way set associative mapping is basically fully associative mapping"* (where N = number of cache lines).
- **[2018 OLD | TCS802 | Q3b]** *(Numerical)* Direct-mapped cache with $2^{10}$ cache lines, $2^4$ bytes/line, byte-addressable memory of $2^{24}$ bytes (or $2^x$ — verify scan). Calculate bytes required to store tags.
- **[2018 OLD | TCS802 | Q3c]** *(Numerical)* Direct-mapped cache with 4 lines (0–3), 128 memory blocks, requests `0, 7, 2, 9, 15, 8, 16, 54` with FIFO replacement. Which blocks remain in cache?
- **[2018 OLD | TCS802 | Q4c]** Define Temporal locality and Spatial locality. Explain inclusion property of memories and basic concepts of Virtual memory.
- **[2017 OLD | TCS802 | Q2a]** What is Cache Coherence Problem? How can it be resolved?
- **[2017 OLD | TCS802 | Q2b]** Discuss Direct Mapping and Associative Mapping; draw a comparative discussion.
- **[2017 OLD | TCS802 | Q2c]** *(Numerical)* 2-way set associative cache with 4 sets (0–3), 8 blocks (0–7), 128 memory blocks, LRU replacement on given sequence: find cache set and block pair for memory block 7.
- **[2017 OLD | TCS802 | Q3c(i)]** Explain Virtual memory organization.
- **[2017 OLD | TCS802 | Q5b(i, iii)]** Short notes: Hit rate and Miss rate; Inclusion property of memory.

---

### Unit 3: Pipelining
**Topics Asked:** Classic 5-stage RISC pipeline (2/5), RISC ISA principles & RISC vs CISC (2/5), Pipeline Hazards — Structural, Data (RAW/WAR/WAW), Control & hazard resolution/forwarding/stalls (5/5!), Pipeline Speedup/Efficiency/Throughput numericals (3/5).

- **[Dec 2025 | TCS704 | Q3a]** Explain the classic five-stage RISC pipeline with a neat diagram. Describe the role of each stage.
- **[Dec 2025 | TCS704 | Q3b]** Discuss data hazards (RAW, WAR, WAW) and structural hazards in pipelining. Suggest methods to reduce or eliminate pipeline hazards.
- **[Dec 2025 | TCS704 | Q3c]** Consider a pipelined CPU where branch instructions cause frequent pipeline stalls. Propose methods (forwarding, hazard detection, branch handling) to reduce these stalls and explain how each improves pipeline performance.
- **[Dec 2024 | TCS704 | Q3a]** Explain the design principles of a RISC ISA and how they support efficient pipelining. Compare RISC and CISC architectures in terms of pipelining performance.
- **[Dec 2024 | TCS704 | Q3b]** *(Trace)* 5-stage pipeline executes `Load R1, 100(R2)`, `Add R3, R1, R4`, `Store R3, 200(R2)`. Identify potential hazards and suggest ways to resolve them.
- **[Dec 2024 | TCS704 | Q3c]** Describe pipelining in computer architecture. Describe the five stages of the classic RISC pipeline, explaining the purpose of each stage.
- **[Dec 2023 | TCS704 | Q3a]** Explain the concept of control dependence with an example. With what problem may a pipeline suffer if a control dependence is there?
- **[Dec 2023 | TCS704 | Q3b]** *(Numerical)* What are pipeline stalls and their effect on utilization? Non-pipelined takes 50 ns; 6-segment pipeline has 10 ns clock cycle. Determine speedup and efficiency for 100 tasks, and maximum speedup.
- **[Dec 2023 | TCS704 | Q3c]** Discuss various performance issues and hazards of pipelining.
- **[Dec 2023 | TCS704 | Q5c(ii)]** Differentiate between Linear and Non-Linear pipeline.
- **[2018 OLD | TCS802 | Q2a]** Define dependency and hazard. What is data hazard? Mention all types of data hazards with examples.
- **[2018 OLD | TCS802 | Q2b]** *(Numerical)* 4-stage pipeline $(S_1..S_4)$ executing 4 instructions $(I_1..I_4)$ with given per-stage delay table: find total execution time, speedup, efficiency, and throughput.
- **[2018 OLD | TCS802 | Q2c]** Explain Structural Dependency and Control Dependency with examples.
- **[2018 OLD | TCS802 | Q4b]** Comparative discussion between RISC and CISC with respect to architecture.
- **[2017 OLD | TCS802 | Q4a]** *(Numerical)* 4-stage pipeline with 20% branch instructions (60% conditional, 30% satisfied), branch penalty = 3 cycles, unsatisfied penalty = 1 cycle, clock = 10 ns: find average access/execution time per instruction.
- **[2017 OLD | TCS802 | Q4b]** Discuss Data Dependencies and Control Dependencies in instruction pipelining.
- **[2017 OLD | TCS802 | Q4c]** Explain instruction pipelining; compute speedup factor for a 5-stage pipeline with stage times `(5, 2, 3, 1, 4)` units.

---

### Unit 4: Branch Prediction and Instruction Level Parallelism (ILP)
**Topics Asked:** Branch Prediction — Direction, Local vs Global, Hierarchical / Multi-level Predictors (3/5), If-Conversion & Conditional Move + cycle-savings numerical (2/5), ILP & RAW/WAW dependencies & compiler/hardware mitigation / Register Renaming (4/5).

- **[Dec 2025 | TCS704 | Q4a]** What is branch prediction? Explain direction predictors and hierarchical predictors with examples.
- **[Dec 2025 | TCS704 | Q4b]** Define Instruction Level Parallelism (ILP). Explain RAW and WAW dependencies and how compiler or hardware techniques can overcome these limitations.
- **[Dec 2025 | TCS704 | Q4c]** Your processor frequently mispredicts conditional branches in a loop-heavy program. Discuss how if-conversion, conditional move, and advanced branch predictors can reduce mispredictions and improve performance.
- **[Dec 2024 | TCS704 | Q4a]** Discuss hierarchical branch predictors. How do multi-level predictors (e.g., global-local predictor) work to improve accuracy? Compare hierarchical vs single-level predictors in design complexity and performance.
- **[Dec 2024 | TCS704 | Q4b]** Identify and describe the types of data dependencies that limit ILP. How can compiler techniques and processor mechanisms mitigate these dependencies to maximize parallelism?
- **[Dec 2024 | TCS704 | Q4c]** *(Numerical)* Program has 5,000 branch instructions (1,000 simple conditional branches). Replacing conditional branches with conditional move eliminates 3-cycle penalty. Calculate total cycle savings if misprediction occurs 10% of the time.
- **[Dec 2023 | TCS704 | Q4a]** Explain RAW and WAW dependencies and discuss measures to overcome these dependencies.
- **[Dec 2023 | TCS704 | Q4b]** Discuss the difference between local and global branch prediction strategies, and how a two-bit selector may be used per branch to select between the two.
- **[Dec 2023 | TCS704 | Q4c]** Explain how Tomasulo's algorithm can be used to implement register renaming and operand forwarding.
- **[2018 OLD | TCS802 | Q5a]** What is the benefit of ILP? Mention various techniques for increasing ILP.

---

### Unit 5: Multiprocessor Architecture
**Topics Asked:** Taxonomy of Parallel Architectures (2/5), Centralized / Symmetric Shared-Memory vs Distributed Shared-Memory Architecture (4/5), Message Passing vs Shared Memory comparison + matrix multiplication / data transfer numerical (4/5), Directory-based Cache Coherence & Memory Consistency (3/5).

- **[Dec 2025 | TCS704 | Q5a]** Explain the taxonomy of parallel architectures. Compare centralized shared-memory and distributed shared-memory systems with examples.
- **[Dec 2025 | TCS704 | Q5b]** Discuss message-passing architecture. Compare message passing with shared-memory communication in terms of speed, programmability, and scalability.
- **[Dec 2025 | TCS704 | Q5c]** Recommend whether distributed shared-memory or message-passing architecture is more suitable for a scientific computing cluster; justify using communication overhead, cost, and scalability.
- **[Dec 2024 | TCS704 | Q5a]** Elaborate on the structure and working of distributed shared-memory architecture. Compare it with centralized shared-memory systems.
- **[Dec 2024 | TCS704 | Q5b]** Compare the performance of message-passing systems and shared-memory systems for solving a matrix multiplication problem involving large datasets, with examples and calculations.
- **[Dec 2024 | TCS704 | Q5c]** *(Numerical)* Message-passing system: Bandwidth = 200 MB/s, Total data = 10 GB, Network latency = 5 ms. Calculate total time required to transfer the data.
- **[Dec 2023 | TCS704 | Q5a]** Explain in detail symmetric shared-memory architectures with reference to multiprocessor cache coherence problem.
- **[Dec 2023 | TCS704 | Q5b]** Explain distributed shared-memory architecture highlighting the directory-based cache coherence protocol with examples and state diagrams.
- **[Dec 2023 | TCS704 | Q5c(i)]** Differentiate between Message Passing and Shared Memory.
- **[2018 OLD | TCS802 | Q5b]** Discuss issues in memory consistency in: (i) Centralized shared-memory architecture, (ii) Distributed shared-memory architecture.
- **[2017 OLD | TCS802 | Q5a]** What are the issues in memory consistency in Centralized shared-memory architecture?

---

## 2. Out-of-Current-Syllabus Topics Asked in OLD Papers (`TCS802` 2017/2018)
*These appeared in `TCS802` (2017/2018) but are NOT explicitly listed in the `TCS704` (2023–27) syllabus:*
- **Feng's Classification** (`2018 Q1b`, `2017 Q1a`)
- **Von-Neumann Architecture** (`2018 Q4a`, `2017 Q5c`)
- **Array & Vector Processors, VLIW Processors, Superscalar Processors, Super-pipelining, Data-flow Computers, Cluster Computers** (`2018 Q5c`, `2017 Q3a, Q3b, Q3c(ii), Q5b(ii, iv)`)

---

## 3. Syllabus vs Exam Coverage Gap (For `TCS704`)
| Syllabus Topic | Exam Frequency (2023–2025) | Study Priority |
|---|---|---|
| **Amdahl's Law & Performance Metrics (Iron Law, Benchmarks, Moore's Law)** | Very High (Every single paper) | Must-do (theory + numericals) |
| **Lhadma's Law** (Unit 1) | **0 times** | Briefly check definition (1-page prep) |
| **Instruction Set Architecture: The Myopic View** (Unit 1) | **0 times** explicitly | Short note prep |
| **Cache Mapping, Locality, Numericals (AMAT, Tag/Index/Offset, LRU)** | Very High (Every single paper) | Must-do (numericals + comparison) |
| **Classic 5-Stage RISC Pipeline + Hazards (RAW/WAR/WAW/Structural/Control)** | Very High (Every single paper) | Must-do (diagram + hazard resolution + speedup numericals) |
| **Branch Prediction (Direction, Hierarchical/Global-Local), If-Conversion, Conditional Move, ILP (RAW/WAW, Register Renaming)** | High (Every recent paper) | Must-do (diagram + cycle-savings numerical) |
| **Parallel Taxonomy, Centralized vs Distributed Shared Memory, Message Passing vs Shared Memory** | Very High (Every single paper) | Must-do (architecture diagrams + transfer time numerical) |
