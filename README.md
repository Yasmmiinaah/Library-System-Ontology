<div align="center">

# 📚 Library System Ontology

### Knowledge Base Management — DSC-404 | Fall 2026

<img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0f0c29,50:302b63,100:24243e&text=Library%20System%20Ontology&fontColor=7df9ff&fontSize=42&fontAlignY=38&desc=OWL%20%7C%20Prot%C3%A9g%C3%A9%20%7C%20HermiT%20%7C%20DL%20Query%20%7C%20SPARQL&descAlignY=58&animation=twinkling" alt="Library System Ontology Banner" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2500&pause=800&color=00F5FF&center=true&vCenter=true&width=900&lines=OWL-Based+Ontology+for+a+University+Library+System;Built+with+Prot%C3%A9g%C3%A9+Desktop+and+HermiT;Supports+Reasoning%2C+DL+Query%2C+and+SPARQL;Semantic+Web+%7C+Knowledge+Representation+%7C+Ontology+Engineering" alt="Typing SVG" />

<br/><br/>

![OWL](https://img.shields.io/badge/OWL-2-8A2BE2?style=for-the-badge&logo=semanticweb&logoColor=white)
![Protégé](https://img.shields.io/badge/Protégé-5.6.9-1E90FF?style=for-the-badge)
![HermiT](https://img.shields.io/badge/Reasoner-HermiT-00C853?style=for-the-badge)
![DL Query](https://img.shields.io/badge/DL%20Query-5%20Tests-FF8C00?style=for-the-badge)
![SPARQL](https://img.shields.io/badge/SPARQL-3%20Queries-FF1493?style=for-the-badge)
![RDF/XML](https://img.shields.io/badge/Serialization-RDF%2FXML-00BFFF?style=for-the-badge)

<br/>

<img src="https://img.shields.io/badge/Named%20Classes-13-00E5FF?style=flat-square" />
<img src="https://img.shields.io/badge/Object%20Properties-9-7C4DFF?style=flat-square" />
<img src="https://img.shields.io/badge/Data%20Properties-10-00C853?style=flat-square" />
<img src="https://img.shields.io/badge/Individuals-18-FF6D00?style=flat-square" />
<img src="https://img.shields.io/badge/Restrictions-5-E040FB?style=flat-square" />
<img src="https://img.shields.io/badge/OntoGraf-Included-00B0FF?style=flat-square" />

</div>

---

## 🌌 Project Overview

The **Library System Ontology** is an academic **Knowledge Representation** project developed using **Protégé Desktop** and **OWL**.

It models the core entities and semantic relationships in a **university library system**, including:

- **Books**
- **Authors**
- **Readers**
- **Librarians**
- **Borrowing transactions**
- **Late-return fines**

The ontology demonstrates how **semantic modeling**, **logical restrictions**, **property characteristics**, and **automated reasoning** can be used to represent library knowledge and answer meaningful queries.

---

## 🎯 Project Objectives

- Design a structured ontology for a university library system.
- Represent domain concepts using **OWL classes** and **individuals**.
- Define semantic relationships using **Object Properties**.
- Use **Data Properties** with appropriate XML Schema datatypes.
- Implement **logical restrictions** and **equivalent class definitions**.
- Demonstrate **automated reasoning** using **HermiT**.
- Execute **DL Queries** and **SPARQL queries** to retrieve useful information.
- Visualize the ontology using **Protégé OntoGraf**.

---

## ⚡ Quick Project Stats

| Component | Implementation |
|---|---:|
| Named Classes | 13 |
| Object Properties | 9 |
| Data Properties | 10 |
| Named Individuals | 18 |
| Logical Restrictions | 5 |
| Disjoint Class Pairs | 4 |
| Inverse Property Pairs | 2 |
| DL Queries | 5 |
| SPARQL Queries | 3 |

---

## 🧭 Ontology Architecture

<div align="center">

```mermaid
flowchart LR
    A[Author] -->|writes| B[Book]
    B -->|writtenBy| A
    R[Reader] -->|makesBorrowing| BR[Borrowing]
    BR -->|borrowedBy| R
    BR -->|refersToBook| B
    BR -->|issuedBy| L[Librarian]
    BR -->|hasFine| F[Fine]
    B -->|similarTo| B2[Book]
    B -->|isEarlierVolumeOf| B3[Book]

    classDef neon fill:#0f172a,stroke:#00e5ff,color:#e0f7ff,stroke-width:2px;
    classDef neon2 fill:#1a0b2e,stroke:#b388ff,color:#f3e5f5,stroke-width:2px;
    classDef neon3 fill:#102a43,stroke:#00c853,color:#e8f5e9,stroke-width:2px;
    class A,B,B2,B3,R,BR,L,F neon;
