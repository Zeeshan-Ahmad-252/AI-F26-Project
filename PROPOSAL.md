# Smart Study & Exam Revision Planner Agent

## Team
| Name | Roll Number | GitHub | Branch Name |
| :--- | :--- | :--- | :--- |
| Zeeshan Ahmad | 24014119-252 | https://github.com/Zeeshan-Ahmad-252|zeeshan-252 |
| Umar Abbas | 24014119-069 | https://github.com/Umar-Abbas-069 | umar-code |
|   Mahad    |  24014119-167     |   https://github.com/Mahadtech53   | mahad167 |
## Idea
### Problem Statement
Students often struggle to manage their revision time effectively when exams approach. Traditional timetables are static and fail to adjust when a student gets stuck on a difficult topic or runs short on time, leading to poor exam preparation.

### Proposed Solution
The **Smart Study & Exam Revision Planner Agent** is an autonomous CLI-based agent designed to dynamically structure and adjust daily study schedules. Instead of relying on rigid timetables, the agent evaluates a syllabus dataset alongside user constraints (such as daily available study hours and exam dates) to prioritize topics that require immediate attention.

### Key Features
-**Dynamic Prioritization:** Ranks pending chapters using a priority score calculated from difficulty level, exam proximity, and prior revision frequency.
-**Adaptive Time Allocation:** Automatically distributes available daily study hours based on topic difficulty.
-**Progress Tracking & Recalibration:** Allows users to mark topics as completed, instantly recalculating the remaining schedule.
-**Shortage Alerts:** Detects when total required study hours exceed available daily hours and flags high-risk subjects.

## Agent Design
### Perceive – Decide – Act
-**Perceive:** Reads `syllabus.csv` (topic, difficulty, exam date, revisions done, status) and takes daily available study hours via CLI.
-**Decide:** Ranks pending topics by priority score (difficulty, remaining days, and past revisions), allocates daily study hours, and flags time shortages.
-**Act:** Prints the daily revision schedule in the terminal, exports `daily_study_plan.md`, and updates `syllabus.csv` as topics are completed.
### Mermaid Flowchart
```mermaid
flowchart TD
    A([Start]) --> B[Perceive: Load syllabus.csv & Daily Hours]
    B --> C{Pending Topics?}
    C -- No --> D[Show Completed Message]
    D --> E([End])
    C -- Yes --> F[Decide: Score & Rank Topics]
    F --> G{Hours Sufficient?}
    G -- No --> H[Show Shortage Alert]
    G -- Yes --> I[Allocate Study Slots]
    H --> I
    I --> J[Act: Print Plan & Export Markdown]
    J --> K{Update Progress?}
    K -- Yes --> L[Update syllabus.csv & Recalculate]
    L --> F
    K -- No --> E
```
## Tools, Plan and Risks
### Tools & Technologies
-**Programming Language:** Python 3 (standard libraries `datetime`, `json`, `csv`)
-**Data Manipulation:** `pandas`, `numpy`
-**User Interface:** Terminal CLI with Markdown report exports (`daily_study_plan.md`)
-**Version Control:** Git & GitHub

### Weekly Work Plan
| Week / Phase | Target Deliverable | Responsible Member |
| :--- | :--- | :--- |
| **Week 1 (Dec 01 - Dec 07)** | Group setup, repository initialization, and Task 03 proposal submission (`PROPOSAL.md`). | All Members |
| **Week 2 (Dec 08 - Dec 14)** | Develop core modules: `perceive.py` (CSV loader) and `decide.py` (Priority algorithm engine). | Member 1 & Member 2 |
| **Week 3 (Dec 15 - Dec 21)** | Develop `act.py` (Markdown exporter & CLI runner), conduct end-to-end testing, and fix edge cases. | Member 3 & All |
| **Week 4 (Dec 22 - Dec 24)** | Final documentation review, presentation preparation, and live demo testing. | All Members |

### Risks & Mitigation Strategies
<!-- Member 3 will complete additional risk details alongside Agent Design -->
-**Risk:** User provides insufficient daily study hours relative to pending hard topics.
  -*Mitigation:* The agent flags a high-priority warning banner and suggests extending study windows for critical subjects.
-**Risk:** Malformed data or missing columns in `syllabus.csv`.
  -*Mitigation:* Input validation in `perceive.py` ensures required schema rules before processing.
