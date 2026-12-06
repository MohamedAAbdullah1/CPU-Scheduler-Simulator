
# ⚙️ CPU Scheduling Simulator
### Simulating the Decisions Behind Every Running Process

<p align="center">
  <strong>One CPU. Multiple processes. A smarter way to schedule them.</strong>
</p>

<p align="center">
  A Java-based CPU scheduling simulator that brings operating-system scheduling algorithms to life through process simulation, performance analysis, and a graphical user interface.
</p>

---

## 🧠 About the Project

How does an operating system decide which process gets the CPU next?

This project explores that question by implementing and simulating CPU scheduling strategies in **Java**. It models process execution, arrival times, burst times, priorities, and context-switching overhead, then evaluates scheduler behavior through key performance metrics.

Developed as part of the **Operating Systems (CS241)** course at the **Faculty of Computers and Artificial Intelligence, Cairo University**.

## 🚀 Scheduling Algorithms

### 1. Preemptive Shortest Job First (SJF)

A preemptive scheduling algorithm that always favors the process with the **shortest remaining execution time**.

- Re-evaluates the running process as new processes arrive.
- Supports context-switching overhead.
- Helps explore how short jobs affect scheduling performance.

### 2. Adaptive Container Scheduler (ACS)

A custom multi-tier scheduling strategy designed to handle different types of workloads.

| Tier | Scheduling Strategy | Purpose |
|---|---|---|
| **Tier 1** | Round Robin (RR) | Give new processes quick and fair CPU access |
| **Tier 2** | Non-Preemptive Priority | Move CPU-bound processes after they consume a full RR quantum |
| **Tier 3** | Aging | Improve the priority of waiting processes and reduce starvation |

ACS demonstrates how a scheduler can balance responsiveness, fairness, and CPU utilization using different scheduling strategies.

## 📊 Performance Analysis

The simulator calculates scheduling metrics for individual processes and the overall workload:

- **Waiting Time**
- **Turnaround Time**
- **Response Time**
- **Average Waiting Time**
- **Average Turnaround Time**

It also supports experimentation with different **Time Quantum (Q)** and **Context Switching (CS)** values to investigate their impact on scheduler performance.

## 🖥️ Graphical User Interface

The project includes a GUI bonus feature to make scheduler simulation and results easier to interact with and understand.

## 🛠️ Tech Stack

- **Java**
- **Object-Oriented Programming (OOP)**
- **Operating Systems & CPU Scheduling**
- **Data Structures & Queue-Based Simulation**
- **GUI Development**

## 🎯 What This Project Explores

- How scheduling algorithms make CPU allocation decisions
- The trade-off between responsiveness and CPU utilization
- The effect of context switching on execution performance
- How priority aging can help prevent starvation
- How to compare scheduling strategies using measurable metrics

## 👥 Team

Built collaboratively by a team of **[4–5 members]** as part of CS241 at Cairo University.

- [Team Member 1]
- [Team Member 2]
- [Team Member 3]
- [Team Member 4]
- [Team Member 5 — if applicable]

## 📚 Academic Context

**Course:** CS241 — Operating Systems  
**Assignment:** Assignment 2 — Cloud-Cluster CPU Scheduling  
**Faculty:** Faculty of Computers and Artificial Intelligence  
**University:** Cairo University

---

<p align="center">
  <strong>From scheduling theory to simulation — understanding what happens every time a process asks for the CPU.</strong>
</p>
