# Software Engineering with GenAI (IT314)

Welcome to the official repository for the **Software Engineering with GenAI** lab.

This repository contains:

* 📄 Lab Assignment PDFs
* 🎥 Explanation & Solution Videos
* 📚 Lab Material (slides, guides, starter code)

---

## Labs

| No. | Lab Title | Assignment | Explanation Video | Resources |
| :-: | --------- | :--------: | :----------------: | :-------- |
| 1 | Git & GitHub Fundamentals using a Bug Fix Workflow | [📄 Assignment](Assignments/Lab1) | [🎥 Watch](https://drive.google.com/file/d/1MbLDm-Lue9CiZIQQpNVh57Wsj37M2Qg2/view) | [📚 Material](Material/Lab1) |
| 2 | AI-Powered Ticket Triage Assistant using LangChain | [📄 Assignment](Assignments/Lab2) | [🎥 Watch](https://drive.google.com/file/d/1Wjy_BR47bqvDjBw6UfBoaXEdr0n4bk1c/view?usp=sharing) | [🎥 Solution](https://drive.google.com/file/d/1rCdEhqnokGZlRVqG4keyiiizd2lnUWcZ/view?usp=sharing) <br> [📚 Material](Material/Lab2) |
| 3 | Automated Pipeline for Identifying FR and NFR | [📄 Assignment](Assignments/Lab3) | — | [📚 Reference video](https://www.youtube.com/watch?v=UtSSMs6ObqY) |
| 4 | Extending the Pipeline: User Stories, Prototyping & Automated Testing | [📄 Assignment](Assignments/Lab4) | — | — |
| 5 | AI-Powered Chrome Extension for Real-Time Requirement Analysis | [📄 Assignment](Assignments/Lab5) | [🎥 Watch](https://drive.google.com/file/d/1zHLNDweDVLNEPZdYSo6uFqeHbuqvnzT8/view) | [📚 Material](Material/Lab5) |
| 6 | Requirement Formalization & Process Modeling | [📄 Assignment](Assignments/Lab6) | — | — |
| 7 | From Requirements to UML Class Design, Implementation and Execution | [📄 Assignment](Assignments/Lab7) | — | — |
| 8 | From Requirements to UML State Design, Implementation and Execution | [📄 Assignment](Assignments/Lab8) | — | — |
| 9 | From Requirements to a Defensible System Design | [📄 Assignment](Assignments/Lab9) | — | — |
| 10 | Static Code Analysis with SonarQube | [📄 Assignment](Assignments/Lab10) | — | [📚 Material](Material/Lab10) |
| 11 | Automated Unit Testing and Coverage Analysis | [📄 Assignment](Assignments/Lab11) | — | [📚 Material](Material/Lab11) |
| 12 | Unit Tests Written by an LLM, Made Stronger with Mutation Testing | [📄 Assignment](Assignments/Lab12) | — | [📚 Material](Material/Lab12) |

> Lab 1–3 assignments come in group variants (G1–G2, G3–G4, G5–G6) — see each lab's folder. Lab 4 is a single assignment (a direct extension of Lab 3). Labs 7, 9 and 10 have multiple PDFs assigned group-wise. Lab 8 has three scenario variants (Cab Ride Booking, Home Appliance Repair, Online Food Ordering), Lab 11 has three system variants (Ride Management, Library Management, E-Commerce Order Fulfillment), and Lab 12 has three program variants (Triangle Classifier, Calendar Date Validator, Cinema Ticket Price Calculator). Labs 11 and 12 each have their own code in the matching `Material/` folder.
>
> ✅ All labs for the course are now published.

---

## Repository Structure

```text
.
├── README.md
├── LICENSE
│
├── Assignments/
│   ├── Lab1/
│   │   ├── Lab1_G1_G2.pdf
│   │   ├── Lab1_G3_G4.pdf
│   │   ├── Lab1_G5_G6.pdf
│   │   └── (starter code: 3_sum.cpp, valid_parentheses.cpp, first_last_occurrence.cpp)
│   ├── Lab2/
│   │   ├── Lab2_G1_G2.pdf
│   │   ├── Lab2_G3_G4.pdf
│   │   └── Lab2_G5_G6.pdf
│   ├── Lab3/
│   │   ├── IT314_Lab_Assignment_3_G1_G2.pdf
│   │   ├── IT313_Lab_Assignment_3_G3_G4.pdf
│   │   ├── IT313_Lab_Assignment_3_G5_G6.pdf
│   │   └── Take_Home_Assignment_2.pdf
│   ├── Lab4/
│   │   └── IT314_Lab_Assignment_4.pdf
│   ├── Lab5/
│   │   └── Lab5_Assignment.pdf
│   ├── Lab6/
│   │   └── IT314_Lab_Assignment_6.pdf
│   ├── Lab7/
│   │   ├── IT314_Lab7_Day1.pdf
│   │   ├── IT314_Lab7_Day2.pdf
│   │   └── IT314_Lab7_Day3.pdf
│   ├── Lab8/
│   │   ├── IT314_Lab_Assignment_8_Cab_Ride_Booking.docx
│   │   ├── IT314_Lab_Assignment_8_Home_Appliance_Repair.docx
│   │   └── IT314_Lab_Assignment_8_Online_Food_Ordering.docx
│   ├── Lab9/
│   │   ├── System_Design_Lab_Assignment_Day1.pdf
│   │   ├── System_Design_Lab_Assignment_Day2.pdf
│   │   └── System_Design_Lab_Assignment_Day3.pdf
│   ├── Lab10/
│   │   ├── Lab10_Day1_Instructions.pdf
│   │   ├── Lab10_Day2_Instructions.pdf
│   │   └── Lab10_Day3_Instructions.pdf
│   ├── Lab11/
│   │   ├── Lab11_Assignment_1.pdf
│   │   ├── Lab11_Assignment_2.pdf
│   │   └── Lab11_Assignment_3.pdf
│   └── Lab12/
│       ├── IT314_Lab12_DayA_Instructions.pdf
│       ├── IT314_Lab12_DayB_Instructions.pdf
│       └── IT314_Lab12_DayC_Instructions.pdf
│
└── Material/
    ├── Lab1/
    │   ├── Git Guide.pdf
    │   └── Git_GitHub_Student_Guide.pdf
    ├── Lab2/
    │   ├── IT314_Lab2_Code.zip
    │   ├── LangGraph_SE_Lab_Updated_v2.pptx
    │   ├── Langchain_Presentation_IT314.pdf
    │   └── Prompt_Engineering_Techniques.pptx
    ├── Lab5/
    │   └── Assignment_5.js
    ├── Lab10/
    │   ├── Lab10_Day1_Code.zip
    │   ├── Lab10_Day2_Code.zip
    │   └── Lab10_Day3_Code.zip
    ├── Lab11/
    │   ├── ride_management_1.zip
    │   ├── library-management_2.zip
    │   └── Lab_11_ecommerce_fulfillment_3.zip
    └── Lab12/
        ├── Lab12_DayA.zip
        ├── Lab12_DayB.zip
        └── Lab12_DayC.zip
```

---

## Notes

* Explanation and solution videos are provided for reference purposes.
* Each lab's `Material/` folder (Lab 1, Lab 2, Lab 5, Lab 10, Lab 11, and Lab 12) contains slides, guides, and starter code for that lab.
* Assignment PDFs vary slightly by group (G1–G2, G3–G4, G5–G6) but follow the same lab objective.
* Sample code and starter files are intended for learning purposes and should not be copied directly into submissions.
