---
title: The Programming Framework
emoji: 🛠️
colorFrom: yellow
colorTo: red
sdk: static
pinned: true
license: mit
---

# 🛠️ The Programming Framework

A Universal Method for Process Analysis

## Summary

The **Programming Framework** is a method for analyzing complex processes by combining Large Language Models (LLMs) with visual flowcharts. It turns textual process descriptions into structured, interactive Mermaid flowcharts stored as JSON, so they can be compared, cross-referenced and read by other tools.

It was first demonstrated through GLMP's regulatory-process flowcharts and has since been extended to mathematics (algorithms plus axiomatic theories as dependency graphs, the ATAP engine), chemistry, physics, computer science and organismal biology. The Space page shows the current number of processes in each collection, read live from the suite's status file. The Framework is the shared method behind the CopernicusAI Knowledge Engine's process databases.

**Foundational typology (2026):** [GLMP Foundational Typology](https://storage.googleapis.com/regal-scholar-453620-r7-podcast-storage/mathematics-processes-database/GLMP_Foundational_Typology.html) (*Primitive Relations and Computational Complexity*) bridges the mathematics and GLMP collections. The Google Cloud Storage tables below are the authoritative machine-readable indices; this Space is the hub for the interactive viewers.

## ⚙️ How It Works

1. **Input Process** - Provide scientific papers, documentation, or process descriptions
2. **LLM Analysis** - The LLM extracts steps, decisions, branches, and logic flow
3. **Generate Flowchart** - Create a Mermaid diagram encoded as a JSON structure
4. **Visualize & Iterate** - Review the interactive flowchart, find gaps, and refine

The Space page walks through a worked example (DNA replication) and shows a live diagram of this loop.

## 📚 Process Diagram Collections

### 🧬 Biology
- [GLMP Database Table](https://storage.googleapis.com/regal-scholar-453620-r7-podcast-storage/glmp-database-table.html) - GLMP regulatory flowcharts (gene circuits, logic gates)
- [Biology Processes Database](https://storage.googleapis.com/regal-scholar-453620-r7-podcast-storage/biology-processes-database/biology-database-table.html) - Higher-level organismal processes (reproduction, development, behavior, defense, nutrition, sensory, transport, coordination)

### ⚗️ Chemistry
- [Chemistry Database Table](https://storage.googleapis.com/regal-scholar-453620-r7-podcast-storage/chemistry-processes-database/chemistry-database-table.html?v=20260429) - Reaction families, analytical methods, materials systems, and mechanistic transformations

### 🔢 Mathematics
- [Mathematics Database Table](https://storage.googleapis.com/regal-scholar-453620-r7-podcast-storage/mathematics-processes-database/mathematics-database-table.html) - Algorithms and axiomatic theories (procedural flowcharts plus axiom–theorem dependency graphs)

### ⚛️ Physics
- [Physics Database Table](https://storage.googleapis.com/regal-scholar-453620-r7-podcast-storage/physics-processes-database/physics-database-table.html?v=20260429) - Classical mechanics, electromagnetism, quantum mechanics, thermodynamics, solid-state physics, optics, and astrophysics

### 💻 Computer Science
- [Computer Science Database Table](https://storage.googleapis.com/regal-scholar-453620-r7-podcast-storage/computer-science-processes-database/computer-science-database-table.html?v=20260429) - Algorithms, systems, networks, software engineering, machine learning, security, and theory

## ✅ What is checked, and what is not

**Checked before publication:**
- Every published flowchart renders without Mermaid syntax errors
- Metadata fields are checked against a JSON schema
- Each process carries research-paper citations with links

**Known limitations:**
- **LLM-dependent accuracy:** a flowchart is only as accurate as the LLM's reading of its sources; complex processes may need several refinement cycles
- **Domain expertise required:** the method is domain-agnostic, but judging whether a flowchart is right takes domain knowledge. For GLMP, a molecular biologist's validation is still the open step, and GLMP's first-pass Circuit Class labels are partly known to be wrong (see the [GLMP Space](https://huggingface.co/spaces/garywelz/glmp))
- **Source material quality:** accuracy is limited by the quality and completeness of the input sources
- **Scope so far:** the method is meant to apply to any field, but it has so far been applied only to the science collections above

## 🔧 Technical Architecture

- **Drafting:** earlier flowcharts were drafted with Google Gemini 2.0 Flash, which Google has since retired. Charts built in the Framework's repository now come from a source-grounded engine that turns human-authored specs with cited sources into flowcharts; it calls no LLM
- **Visualization:** Mermaid.js, rendered in the browser
- **Storage:** JSON files in Google Cloud Storage; Firestore for metadata indexing; version control with Git
- **Frontend:** Static HTML + Tailwind CSS

## 🎯 Position Within CopernicusAI Knowledge Engine

The Programming Framework is the **foundational method** of the CopernicusAI Knowledge Engine:

- **GLMP** and **ATAP** build their flowcharts and dependency graphs with it
- **CopernicusAI** draws on its process collections; the **Research Tools Dashboard** (a prototype, first deployed December 2025) gives a web interface to them alongside papers and audio briefings
- **Research Paper Metadata Database** supplies source papers for process citations

## 🔗 Related Projects

### 🧬 GLMP - Genome Logic Modeling
The first specialized application of the Programming Framework, to regulatory circuits.
- [Visit GLMP →](https://huggingface.co/spaces/garywelz/glmp)

### 🔬 CopernicusAI
The knowledge engine that the Programming Framework's collections feed into.
- [Visit CopernicusAI →](https://huggingface.co/spaces/garywelz/copernicusai)

### How to Cite This Work

Welz, G. (2024–2025). *The Programming Framework: A Universal Method for Process Analysis*.
Hugging Face Spaces. https://huggingface.co/spaces/garywelz/programming_framework

Welz, G. (2024). *From Inspiration to AI: Biology as Visual Programming*. Medium.
https://medium.com/@garywelz_47126/from-inspiration-to-ai-biology-as-visual-programming-520ee523029a

---

**A Universal Method for Process Analysis**

© 2025–2026 Gary Welz. Released under the MIT License.

