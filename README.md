# LearnMate — Agentic AI for Personalized Course Pathways

<p align="center">
  <img src="https://img.shields.io/badge/IBM%20AI%20%26%20Cloud-Internship%20Project-0F62FE?style=for-the-badge&logo=ibm&logoColor=white" alt="IBM internship project">
  <img src="https://img.shields.io/badge/Python-Prototype-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/LangChain-AI%20Workflow-1C3C3C?style=for-the-badge" alt="LangChain">
  <img src="https://img.shields.io/badge/Streamlit-UI-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

**A learning path should meet the learner where they are.**

LearnMate explores an AI-assisted approach to personalised course pathways. The project was created for the IBM AI & Cloud internship programme conducted by Edunet Foundation in collaboration with IBM SkillsBuild and AICTE.

It focuses on a familiar challenge: learners have many courses to choose from, but may not know which ones match their current level or how to sequence them toward a goal.

> **Project scope:** This repository describes an internship prototype using sample learner/course data and an intended IBM watsonx / Granite integration. The deployment phases in the original project notes are plans, not evidence of a production deployment.

## The experience being explored

- Capture a learner's interests, current skill level and learning goal.
- Organise a course catalogue by domain and difficulty.
- Suggest a sequence of learning steps from foundational to more advanced material.
- Present a roadmap that can be reviewed and adapted.

## Conceptual architecture

```mermaid
flowchart TD
    A[Learner profile and goal] --> B[Intent and skill assessment]
    B --> C[Course catalogue filtering]
    C --> D[Learning path composition]
    D --> E[Personalised roadmap]
    E --> F[Progress review and next-step suggestions]
```

## Data model

The project documentation describes two sample CSV datasets:

| Dataset | Example fields | Purpose |
|---|---|---|
| `user_profiles.csv` | UserID, Interest, SkillLevel, Goal | Represent learner context |
| `course_data.csv` | CourseID, Title, Domain, Level, Platform, Duration | Organise course options |

The examples in the README are illustrative sample records, not real learner data.

## Technology

- **Language and data:** Python, Pandas, NumPy
- **AI workflow:** LangChain; IBM Granite / watsonx.ai integration explored in the internship context
- **Interface:** Streamlit (documented as a supporting interface)
- **Development:** Jupyter Notebook
- **Visualisation:** Matplotlib / Seaborn

## Project context

This work was developed as an IBM AI & Cloud internship final project through Edunet Foundation, IBM SkillsBuild and AICTE. The repository includes a conceptual architecture, sample data structure and proposed deployment phases. Review the notebooks and source files for the implementation details available in this repository.

## Possible next iterations

- Connect to a live, maintained course catalogue.
- Validate recommendations against real learner feedback.
- Persist progress between sessions.
- Add transparent explanations for why each course is recommended.
- Evaluate recommendation relevance and roadmap completion outcomes.

---

<p align="center"><strong>LearnMate — turn learning goals into a path you can follow.</strong></p>
