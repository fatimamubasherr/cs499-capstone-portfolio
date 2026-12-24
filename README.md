# Search & Rescue · A Python and MongoDB case study

**[Explore the interactive case study](https://fatimamubasherr.github.io/cs499-capstone-portfolio/case-study.html)** · [Academic portfolio](https://fatimamubasherr.github.io/cs499-capstone-portfolio/) · [Original dashboard](https://github.com/fatimamubasherr/cs340_client_server_development)

I came back to my rescue dog dashboard with a question. If two dogs meet the same search criteria, can I explain why one appears first?

Try giving the unnamed dog a name in the [ranking experiment](https://fatimamubasherr.github.io/cs499-capstone-portfolio/case-study.html). The dog moves from second to first. That five-point change made me question whether record completeness belongs in a score intended to help people choose training candidates.

## How the system works

| Layer | Engineering decision |
| --- | --- |
| Dash interface | Send the selected rescue category to the service and display the returned records. |
| Python service | Keep water, mountain and disaster rescue profiles in one place. |
| MongoDB repository | Read selected fields, validate operations and define indexes for lookup and reporting. |
| Search engine | Filter by profile, score each match, break ties by animal ID and paginate the results. |

The category lookup retrieves up to 250 records by default before the final ranking step. This limits the scope of the result. A useful next test would compare those rankings with a full search on the same data.

## Reproduce the tests

Download the [final implementation](artifacts/CS499_Milestone_Four_Artifact_Fatima_Mubasher.zip). The archive retains its earlier milestone folder name. From the extracted folder containing `enhanced`, run the following in a Python environment with pytest installed.

```sh
cd enhanced
python -m pytest -q
```

**28 tests passed** in a local run with Python 3.12. This covers search, scoring, validation, configuration, services and repository behavior using test doubles. The interactive page displays precomputed output from the Python engine using fictional records. No live database is required for the walkthrough.

<details>
<summary>CS 499 · Original capstone documentation and program outcomes</summary>

# CS 499 Computer Science Capstone ePortfolio

This repository contains my final **CS 499 Computer Science Capstone ePortfolio** for Southern New Hampshire University.

The portfolio documents the evolution of a single CS 340 client-server application across three core areas of computer science:

- Software Design and Engineering
- Algorithms and Data Structures
- Databases

Rather than presenting three unrelated assignments, I used the same underlying system throughout the capstone so the portfolio demonstrates cumulative technical growth across architecture, algorithmic reasoning, data management, testing, validation, maintainability, and security.

## Live ePortfolio

The completed GitHub Pages portfolio is available at:

**https://fatimamubasherr.github.io/cs499-capstone-portfolio/**

## Portfolio Focus

My capstone reflects my broader interest in the intersection of:

**Computer Science · Intelligent Systems · Software Engineering**

The project emphasizes not only whether a system functions, but whether it is structured, maintainable, explainable, secure, and useful to the people who depend on it.

## Capstone Progression

The portfolio follows one system through three stages of enhancement:

**Original CS 340 Application**  
↓  
**Software Design & Engineering Enhancement**  
↓  
**Algorithms & Data Structures Enhancement**  
↓  
**Database Enhancement**

### Enhancement 1 — Software Design & Engineering

The first enhancement focused on improving the architecture and maintainability of the original application.

Key areas included:

- separation of responsibilities
- repository and service layers
- configuration management
- validation
- logging
- testing
- maintainability

### Enhancement 2 — Algorithms & Data Structures

The second enhancement focused on making information retrieval more purposeful and intelligent.

Key areas included:

- structured search criteria
- scoring
- ranking
- sorting
- pagination
- algorithmic trade-offs

### Enhancement 3 — Databases

The final enhancement strengthened the application's interaction with MongoDB and the overall data layer.

Key areas included:

- validation
- database indexing
- aggregation
- safer query behavior
- data integrity
- defensive database operations

## CS 499 Program Outcomes

The completed portfolio demonstrates the five Computer Science program outcomes:

1. **Collaboration and decision support**  
   Technical decisions are documented so developers, managers, and stakeholders can understand and evaluate them.

2. **Professional communication**  
   Technical work is communicated through source code, written narratives, documentation, visual portfolio design, and a code review.

3. **Algorithms and computing solutions**  
   The project demonstrates algorithmic reasoning through search, scoring, ranking, sorting, pagination, and evaluation of design trade-offs.

4. **Engineering practices and technical value**  
   The enhanced system demonstrates stronger architecture, testing, maintainability, reusable components, and industry-aligned development practices.

5. **Security mindset**  
   Validation, defensive programming, safer configuration practices, controlled database operations, and data protections reduce avoidable system risk.

## Repository Structure

```text
cs499-capstone-portfolio/
│
├── case-study.html
├── index.html
├── styles-v2.css
├── README.md
│
├── artifacts/
│   ├── CS499_Milestone_Two_Artifact 3.zip
│   ├── CS499_Milestone_Three_Artifact-2.zip
│   └── CS499_Milestone_Four_Artifact_Fatima_Mubasher.zip
│
└── documents/
    ├── CS499_Professional_Self_Assessment_Fatima_Mubasher_FINAL.docx
    ├── CS499_Milestone_Two_Narrative_Fatima_Mubasher.docx
    ├── CS499_Milestone_Three_Narrative_Fatima_Mubasher.docx
    └── CS499_Milestone_Four_Narrative_Fatima_Mubasher.docx


</details>
