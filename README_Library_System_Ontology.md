<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:090014,35:24104f,70:073b5c,100:00d9ff&text=LIBRARY%20SYSTEM%20ONTOLOGY&fontColor=ffffff&fontSize=38&fontAlignY=38&desc=Knowledge%20Representation%20%7C%20Semantic%20Web%20%7C%20OWL&descAlignY=59&animation=twinkling" width="100%" alt="Library System Ontology animated banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=2600&pause=700&color=00E5FF&center=true&vCenter=true&width=850&lines=Modeling+a+University+Library+with+OWL+2;Built+with+Prot%C3%A9g%C3%A9+Desktop;Reasoning+with+HermiT;Exploring+Knowledge+with+DL+Queries+and+SPARQL" alt="Animated project description"/>

<br/>

<img src="https://img.shields.io/badge/OWL-2-9B59FF?style=for-the-badge&logo=semanticweb&logoColor=white" alt="OWL 2"/>
<img src="https://img.shields.io/badge/Prot%C3%A9g%C3%A9-Desktop-168BFF?style=for-the-badge" alt="Protégé"/>
<img src="https://img.shields.io/badge/Reasoner-HermiT-00C853?style=for-the-badge" alt="HermiT"/>
<img src="https://img.shields.io/badge/DL_Queries-5-FF9800?style=for-the-badge" alt="DL Queries"/>
<img src="https://img.shields.io/badge/SPARQL_Queries-3-FF4081?style=for-the-badge" alt="SPARQL"/>

<br/><br/>

<img src="https://img.shields.io/badge/Classes-13-00D9FF?style=flat-square"/>
<img src="https://img.shields.io/badge/Object_Properties-9-A78BFA?style=flat-square"/>
<img src="https://img.shields.io/badge/Data_Properties-10-34D399?style=flat-square"/>
<img src="https://img.shields.io/badge/Individuals-18-FBBF24?style=flat-square"/>
<img src="https://img.shields.io/badge/Restrictions-5-F472B6?style=flat-square"/>

</div>

---

## ✨ Project Overview

The **Library System Ontology** is an academic Knowledge Representation project developed using **Protégé Desktop** and **OWL 2**.

It models the core entities and semantic relationships in a university library environment, including books, authors, readers, librarians, borrowing transactions, and fines.

The project demonstrates how ontology engineering, logical restrictions, semantic relationships, and automated reasoning can be used to represent library knowledge and answer meaningful queries.

## 🎯 Project Objectives

- Design a structured ontology for a university library system.
- Represent library entities using OWL classes and individuals.
- Define semantic relationships using Object Properties.
- Apply Data Properties with appropriate XML Schema datatypes.
- Implement logical restrictions and equivalent class definitions.
- Demonstrate automated reasoning using HermiT.
- Execute DL Queries and SPARQL queries to retrieve meaningful information.
- Visualize the ontology structure and semantic relationships.

## 📊 Project at a Glance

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

## 🧬 Ontology Architecture

The ontology connects the main library entities through semantic relationships.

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

    classDef cyan fill:#071b2b,stroke:#00e5ff,color:#e8fbff,stroke-width:2px;
    classDef violet fill:#1a1033,stroke:#a78bfa,color:#f5f0ff,stroke-width:2px;
    class A,B,B2,B3,R,BR,L,F cyan;
```

### Class Hierarchy

<details>
<summary><strong>Expand class hierarchy</strong></summary>

- **Person**
  - Author
  - Librarian
  - Reader
    - Student
    - Staff
    - FrequentBorrower
- **Book**
  - Novel
  - Textbook
- **Borrowing**
  - FinedBorrowing
- **Fine**

Four disjoint class pairs are defined in the ontology to prevent incompatible classifications.

</details>

## 🔗 Object Properties

Nine Object Properties define relationships between library entities.

| Property | Domain | Range |
|---|---|---|
| `borrowedBy` | Borrowing | Reader |
| `hasFine` | Borrowing | Fine |
| `isEarlierVolumeOf` | Book | Book |
| `issuedBy` | Borrowing | Librarian |
| `makesBorrowing` | Reader | Borrowing |
| `refersToBook` | Borrowing | Book |
| `similarTo` | Book | Book |
| `writes` | Author | Book |
| `writtenBy` | Book | Author |

**Inverse property pairs:**
- `borrowedBy` ↔ `makesBorrowing`
- `writes` ↔ `writtenBy`

## 🏷️ Data Properties

Ten Data Properties describe attributes of library entities:

- `bookTitle`
- `borrowDate`
- `dueDate`
- `fineAmount`
- `hasEmail`
- `hasISBN`
- `hasName`
- `pageCount`
- `publicationYear`
- `returnDate`

Each property has a defined domain and datatype in the ontology.

## ⚙️ Property Characteristics

| Characteristic | Property | Meaning |
|---|---|---|
| Functional | `issuedBy` | A borrowing has at most one issuing librarian. |
| Transitive | `isEarlierVolumeOf` | A transitive chain can infer an earlier-volume relationship. |
| Symmetric | `similarTo` | If one book is similar to another, the reverse relationship also holds. |

### Example inferences

- **Transitive:** `Book_Saga1 → Book_Saga2` and `Book_Saga2 → Book_Saga3` allow inference of `Book_Saga1 → Book_Saga3`.
- **Symmetric:** If `Book_DBDesign` is similar to `Book_DataBasics`, the reverse relationship is inferred.
- **Functional:** `issuedBy` restricts each borrowing to at most one issuing librarian.

## 🧠 Logical Restrictions & Defined Classes

The ontology implements five restrictions and class definitions.

| Class | Restriction |
|---|---|
| Book | `writtenBy min 1 Author` |
| Borrowing | `refersToBook exactly 1 Book` |
| Reader | `makesBorrowing only Borrowing` |
| FrequentBorrower | `Reader and (makesBorrowing min 2 Borrowing)` |
| FinedBorrowing | `Borrowing and (hasFine some Fine)` |

These restrictions support semantic classification and reasoning over the library data.

## 👥 Individuals & Test Cases

The ontology contains **18 named individuals** representing library entities.

Examples include:

- **Authors:** `Author_Samira`, `Author_Rawda`
- **Readers:** `Reader_Mona`, `Reader_Salma`, `Reader_Omar`
- **Librarian:** `Lib_Hassan`
- **Books:** `Book_DBDesign`, `Book_DataBasics`, `Book_Saga1`, `Book_Saga2`, `Book_Saga3`
- **Borrowings:** `Bor_1`, `Bor_2`, `Bor_3`, `Bor_4`

Four borrowing scenarios demonstrate on-time returns, late returns, recorded fines, and an overdue transaction.

<details>
<summary><strong>Expand borrowing scenarios</strong></summary>

| ID | Reader | Borrow Date | Due Date | Return Date | Scenario |
|---|---|---|---|---|---|
| `Bor_1` | Reader_Mona | 2026-09-01 | 2026-09-15 | 2026-09-25 | Late; Fine_1 |
| `Bor_2` | Reader_Mona | 2026-11-20 | 2026-12-04 | 2026-12-01 | On time |
| `Bor_3` | Reader_Omar | 2026-10-01 | 2026-10-15 | 2026-10-20 | Late; Fine_2 |
| `Bor_4` | Reader_Salma | 2026-11-01 | 2026-11-15 | Not recorded | Overdue / open |

- `Fine_1` amount: `50.0`
- `Fine_2` amount: `30.0`
- All four borrowing transactions are issued by `Lib_Hassan`.
- The overdue SPARQL query uses **2026-12-05** as its fixed reference date.

</details>

---

## 🧠 Reasoning with HermiT

<div align="center">

<img src="https://img.shields.io/badge/HermiT-1.4.3.456-00C853?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Reasoning-Documented-00BCD4?style=for-the-badge"/>

</div>

The project uses the **HermiT 1.4.3.456 Reasoner** to perform logical inference and test ontology classifications.

### DL Queries

Five DL Queries were executed.

| Query | Expected Result |
|---|---|
| Books by Author | `Book_DBDesign`, `Book_DataBasics` |
| Frequent Borrower | `Reader_Mona` |
| Fined Borrowing | `Bor_1`, `Bor_3` |
| Transitive Property | `Book_Saga1`, `Book_Saga2` |
| Symmetric Property | `Book_DataBasics` |

The query results demonstrate class classification, property inference, and semantic relationship retrieval.

<details>
<summary><strong>Open DL Query evidence</strong></summary>

Screenshots documenting the DL Query executions are stored in:

`04_Screenshots/02_DL_Queries/`

</details>

## 🔎 SPARQL Queries

Three SPARQL queries were implemented and executed using Snap SPARQL Query.

<details>
<summary><strong>01 — Books by Author</strong></summary>

Retrieves books written by `Author_Samira`.

```sparql
PREFIX lib: <http://www.semanticweb.org/team/library#>

SELECT ?book
WHERE {
  ?book lib:writtenBy lib:Author_Samira .
}
```

**Expected result:**
- `Book_DBDesign`
- `Book_DataBasics`

</details>

<details>
<summary><strong>02 — Overdue Borrowings</strong></summary>

Retrieves borrowing transactions that passed their due date and have no recorded return date.

```sparql
PREFIX lib: <http://www.semanticweb.org/team/library#>

SELECT ?borrowing ?reader ?book ?due
WHERE {
  ?borrowing a lib:Borrowing ;
             lib:borrowedBy ?reader ;
             lib:refersToBook ?book ;
             lib:dueDate ?due .
  OPTIONAL { ?borrowing lib:returnDate ?returned . }
  FILTER (STR(?due) < "2026-12-05" && !BOUND(?returned))
}
```

**Expected result:**
- Borrowing: `Bor_4`
- Reader: `Reader_Salma`
- Book: `Book_DBDesign`
- Due Date: `2026-11-15`

> The query uses **2026-12-05** as a fixed reference date for reproducible testing.

</details>

<details>
<summary><strong>03 — Borrowing Count per Reader</strong></summary>

Uses `COUNT`, `GROUP BY`, and `ORDER BY` to calculate borrowing statistics.

```sparql
PREFIX lib: <http://www.semanticweb.org/team/library#>

SELECT ?reader (COUNT(DISTINCT ?b) AS ?borrowingCount)
WHERE {
  ?b a lib:Borrowing ;
     lib:borrowedBy ?reader .
}
GROUP BY ?reader
ORDER BY DESC(?borrowingCount)
```

**Expected result:**

| Reader | Borrowing Count |
|---|---:|
| `Reader_Mona` | 2 |
| `Reader_Salma` | 1 |
| `Reader_Omar` | 1 |

</details>

SPARQL query screenshots are stored in:

`04_Screenshots/03_SPARQL_Queries/`

---

## 🌐 Ontology Visualization

The ontology structure and semantic relationships are visualized using **Protégé OntoGraf**.

<div align="center">

<img src="04_Screenshots/01_Ontology/OntoGraf_Final.jpg" alt="Library System Ontology OntoGraf visualization" width="95%"/>

</div>

The visualization illustrates relationships between the ontology's classes, properties, and selected individuals.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| OWL 2 | Ontology representation |
| Protégé Desktop 5.6.9 | Ontology development |
| HermiT 1.4.3.456 | Automated reasoning |
| SPARQL | Semantic querying |
| Snap SPARQL Query 6.0.0 | SPARQL execution |
| OntoGraf | Ontology visualization |
| RDF/XML | Ontology serialization |

---

## 📁 Repository Structure

```text
Library-System-Ontology/
│
├── 01_Requirements/
│
├── 02_Ontology/
│
├── 03_Queries/
│
├── 04_Screenshots/
│   ├── 01_Ontology/
│   ├── 02_DL_Queries/
│   └── 03_SPARQL_Queries/
│
├── 05_Report/
│
├── 07_Final_Submission/
│
├── 99_Archive/
│
├── CHANGELOG.md
└── README.md
```

The final OWL ontology and final PDF report are stored in `07_Final_Submission/`. Supporting requirements, ontology files, query files, screenshots, reports, and archived materials are organized in their corresponding folders.

## 🚀 How to Run the Project

<details>
<summary><strong>Step 1 — Prerequisites</strong></summary>

- Protégé Desktop 5.6.9
- HermiT Reasoner
- Snap SPARQL Query 6.0.0

</details>

<details>
<summary><strong>Step 2 — Open the Ontology</strong></summary>

Open the final ontology file:

```text
07_Final_Submission/library.owl
```

</details>

<details>
<summary><strong>Step 3 — Start the Reasoner</strong></summary>

1. Open the **Reasoner** menu.
2. Select **HermiT**.
3. Start the reasoner.
4. Inspect the inferred ontology results.

</details>

<details>
<summary><strong>Step 4 — Execute DL Queries</strong></summary>

1. Open the **DL Query** tab.
2. Select the **Instances** option where applicable.
3. Execute the expressions documented in `03_Queries/DL_Queries.txt`.
4. Compare the results with the documented expected results.

</details>

<details>
<summary><strong>Step 5 — Execute SPARQL Queries</strong></summary>

1. Open **Snap SPARQL Query**.
2. Load the ontology.
3. Execute the queries documented in `03_Queries/SPARQL_Queries.txt`.
4. Compare the returned results with the report.

</details>

<details>
<summary><strong>Step 6 — View the Ontology Graph</strong></summary>

Open the saved graph through Protégé OntoGraf to explore the ontology structure and relationships.

</details>

## 📝 Important Modeling Notes

- Fines are represented as explicit ontology assertions; fine amounts are not calculated automatically by the reasoner.
- The overdue SPARQL query uses a fixed reference date for reproducible testing.
- Previous ontology versions and historical screenshots are retained in the archive.
- The final OWL ontology and PDF report are stored in `07_Final_Submission/`.

---

## 👨‍💻 Team Members

**Knowledge Base Management — DSC-404**  
**Helwan National University | Fall 2026**

- سميره حازم احمد
- روضه علي حسن
- ياسمين رمضان عبدالواحد
- احمد صلاح حسين محمد
- ابو بكر كامل ابو بكر حمزه
- سيف احمد ابراهيم

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&section=footer&height=150&color=0:090014,40:24104f,75:073b5c,100:00d9ff" width="100%" alt="Animated footer"/>

### 💠 Library System Ontology

**Knowledge Representation · Semantic Web · Ontology Engineering**

<sub>Developed as part of the Knowledge Base Management course — DSC-404.</sub>

</div>
