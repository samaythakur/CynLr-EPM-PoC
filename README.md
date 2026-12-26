# CynLr Engineering Program Management (EPM) Proof of Concept

CynLr gave me a robotics brief: follow moving objects on a conveyor, then pick them up. I did not build the robot. I planned the program: 138 tasks, 604 estimated hours, the risks, and the points where the team decides to go on or stop.

[Report](Report.pdf) | [Asana export](CynLr_EPM_PoC_Asana.xlsx) | [Effort and KPI workbook](CynLr_EPM_PoC_Resource_Effort.xlsx) | [Project page](https://samaythakur.vercel.app/#cynlr-program-plan)

| Made for | When | Tools |
|---|---|---|
| CynLr engineering program management assignment | October 2026 | Asana, Microsoft Excel |

## See the plan

![Phase 1 of the plan in Asana](Project_Images/phase1.png)

*Phase 1, tracking moving objects, broken into tasks in Asana.*

<details>
<summary><b>More pictures: dashboard, Phase 2, workstreams, dependencies, effort and KPIs</b></summary>

![Dashboard for all 138 tasks](Project_Images/dashboard.png)

*Dashboard for all 138 tasks*

![Phase 2 activities](Project_Images/phase2.png)

*Phase 2 activities*

![The nine workstreams](Project_Images/asana_overview.png)

*The nine workstreams*

![External dependencies](Project_Images/dependencies.png)

*External dependencies*

![Resource and effort planning](Project_Images/effort_table.png)

*Resource and effort planning*

![Program management tasks, with the KPI and progress-balancing subtasks](Project_Images/kpi_table.png)

*Program management tasks, with the KPI and progress-balancing subtasks*

</details>

## The project, start to end

**1. The problem**

- A robot must follow moving objects, then pick them up.
- Many teams and outside suppliers have to work together.
- Work done in the wrong order wastes time and money.

**2. My part**

- I planned the program. I did not build the robot.
- I made the full plan in Asana and Excel, and wrote the report.

**3. My main decision**

- Phase 1: prove the robot can follow an object.
- Phase 2: add grasping.
- Grasping depends on tracking, so tracking comes first.

**4. What I planned**

- 9 workstreams, 41 activities and 97 subtasks.
- What waits for what: for example, calibrate the camera before building tracking.
- 604 estimated hours, with Phase 2 the biggest at 192.

**5. How it stays on track**

- Each main risk has an action.
- 21 measures: 13 warn early, 8 show final results.
- After Phase 1, a review decides: go, stop or change the plan.

**6. What is missing**

- No owners or dates yet.
- No target numbers for the measures.
- I would set these first, with the team leads.

**7. What I learned**

- Prove the risky basic step first.
- Watch outside suppliers closely, because you control them least.

## In one picture

```mermaid
flowchart TD
    S0["<b>Split into phases</b><br/>Track first, then track and grasp"]
    S1["<b>Break down the work</b><br/>9 workstreams, 138 tasks"]
    S2["<b>Map dependencies</b><br/>Inside the project and outside it"]
    S3["<b>Estimate effort</b><br/>31 sub-activities, matched to skills"]
    S4["<b>Set risks and KPIs</b><br/>What could slip, and how we would know"]
    S5["<b>Add review gates</b><br/>Go, no-go or revise"]
    S0 --> S1 --> S2 --> S3 --> S4 --> S5
```

## Questions and answers

Click a line to open it.

<details>
<summary><b>What questions</b></summary>

**What did you deliver?**<br>
An Asana plan with 138 tasks, an Excel sheet with hours and measures, and a 12-page report.

**What are the main risks?**<br>
Late imported parts, late outside partners, limited FANUC support, and hardware and software not working together.

**What would you watch first?**<br>
Open blockers and hardware readiness. They warn early, while success rates come late.

**What is missing from the plan?**<br>
Owners, dates and target numbers. These need the real team.

</details>

<details>
<summary><b>Why questions</b></summary>

**Why two phases?**<br>
Grasping depends on tracking. The review after Phase 1 stops 192 hours of work from starting on a weak base.

**Why calibrate before tracking?**<br>
A small position error in the camera would affect everything after it.

**Why 21 measures?**<br>
They cover each area: suppliers, development, hardware, testing and delivery. In daily work I would watch only a few of them.

**Why Asana and Excel?**<br>
Asana shows tasks and what waits for what. Excel is easier for hours and totals.

</details>

<details>
<summary><b>How questions</b></summary>

**How did you estimate 604 hours?**<br>
I listed 31 pieces of work, matched each to a skill and estimated its hours. It is a first estimate, so I would check it with each team lead.

**How do you handle work between teams?**<br>
I mark what waits for what, and each blocked item has a clear path: name it, find who is responsible, judge the delay, choose a fix, escalate.

**How do you decide go or stop?**<br>
At the review, compare the tracking results with a pass mark. The pass mark is not set yet, and I would agree it with the team first.

**How did you include safety?**<br>
It is a separate 16-hour task before full testing: emergency stop, safe zones and movement limits.

</details>

<details>
<summary><b>What if questions</b></summary>

**What if an imported part is late?**<br>
Move forward work that doesn’t need it, look for a substitute, and raise it at the next review.

**What if Phase 1 fails?**<br>
Don’t start Phase 2. Find the cause, then repeat the test or change the plan.

**What if two teams disagree?**<br>
Go back to the shared goal and the data, agree who decides, and write the decision down.

**What if you had to cut the time?**<br>
Do independent work in parallel, order long-delivery parts early, and keep the Phase 1 review.

</details>

## More details

Click a line to open it.

<details>
<summary><b>Program structure</b></summary>

| Workstream | Purpose |
|---|---|
| **Phase 1: track moving objects** | Show tracking with a robot, camera and conveyor |
| **Phase 2: track and grasp** | Add grasping, a gripper and a moving robot base |
| **Hardware and integration** | Bring the robot, conveyor and camera together safely |
| **Testing and validation** | Define test cases, run them and record performance |
| **External dependencies** | Vendors, imported parts and robot support |
| **Risks and decisions** | Record risks, constraints and decisions |
| **Program management** | Milestones, blockers and coordination |
| **Resource and effort planning** | Skills and hours for each activity |
| **Final review** | Results, findings and handover |

</details>

<details>
<summary><b>Estimated effort by workstream</b></summary>

| Workstream | Hours |
|---|---|
| **Phase 2: track and grasp** | 192 |
| **Phase 1: track moving objects** | 124 |
| **Hardware and integration** | 80 |
| **Testing and validation** | 64 |
| **External dependencies** | 52 |
| **Program management** | 40 |
| **Final review** | 36 |
| **Risks and decisions** | 16 |
| **Total** | 604 |

Phase 2 carries almost a third of the effort, so the plan puts a review before it. Money and time go into grasping only after tracking is shown to work.

</details>

<details>
<summary><b>Phase 1, step by step</b></summary>

| Step | Who and how long |
|---|---|
| **1. Define the experiment** | Program manager, 4 hours |
| **2. Check robot and conveyor are available** | Robotics engineer, 4 hours |
| **3. Set up the camera and sensing** | Vision engineer, 12 hours |
| **4. Calibrate camera and positions** | Vision engineer, 16 hours |
| **5. Develop object tracking** | Vision and ML engineer, 40 hours |
| **6. Connect tracking to the robot** | Robotics and software engineer, 24 hours |
| **7. Run tracking experiments** | Robotics and vision team, 24 hours |
| **8. Analyze results and hold the review** | Go, no-go or revise |

Each step unlocks the next. Calibration comes before tracking because a small position error there would affect everything after it.

</details>

<details>
<summary><b>Phase 2, step by step</b></summary>

| Step | Who and how long |
|---|---|
| **1. Define the experiment** | Program manager, 4 hours |
| **2. Confirm the robot and its rail are available** | Robotics engineer, 4 hours |
| **3. Prepare the rail setup** | Robotics and mechanical engineer, 20 hours |
| **4. Connect the robot and rail** | Robotics engineer, 40 hours |
| **5. Develop track and grasp** | Robotics and ML engineer, 60 hours |
| **6. Add the gripper** | Mechanical and robotics engineer, 32 hours |
| **7. Run grasping experiments** | Robotics and vision team, 32 hours |
| **8. Check multi-robot use and hold the review** | Go, no-go or revise |

</details>

<details>
<summary><b>Main risks</b></summary>

| Risk | Planned action |
|---|---|
| **Simulation tools are limited, so some problems appear only on real hardware** | Use the tools available and write down what they can’t show |
| **Outside manufacturing partners run late** | Confirm hardware availability early |
| **Imported parts take longer than planned** | Track lead times and find alternatives |
| **Robot software libraries can’t coordinate robots in real time** | Check coordination needs before integration starts |
| **FANUC software access or support is limited** | Bring in FANUC support as soon as access blocks work |
| **Hardware and software don’t work together as expected** | Verify communication between all parts before end-to-end tests |
| **Tracking or grasping is not reliable enough** | Start with controlled experiments, then add harder objects and motion |

</details>

<details>
<summary><b>How progress would be measured</b></summary>

| Area | Example KPIs |
|---|---|
| **External dependencies** | Open blockers, average time to resolve one |
| **Research and development** | Milestones completed, integration defects resolved |
| **Infrastructure** | Robot, camera, conveyor and gripper readiness |
| **Testing** | Tracking, grasping and end-to-end success rates |
| **Delivery** | Milestones met, critical issues left at handover |

</details>

<details>
<summary><b>Terms used</b></summary>

| Term | Plain meaning |
|---|---|
| **PoC** | Proof of concept: a small build that shows an idea can work |
| **RTU** | Rail transfer unit: a rail that moves the robot, also called the seventh axis |
| **End-of-arm tooling** | The part on the robot’s hand, such as a gripper |
| **Calibration** | Making the camera, conveyor and robot agree on where things are |
| **KPI** | Key performance indicator: a number that shows progress |
| **Leading and lagging** | Leading numbers warn early. Lagging numbers show the final result |
| **Review gate** | A meeting that decides go, no-go or revise |
| **Person-hour** | One person working for one hour |

</details>

## What is in this repository

| File or folder | What it is |
|---|---|
| [Report.pdf](Report.pdf) | The full plan in 12 pages |
| [CynLr_EPM_PoC_Asana.xlsx](CynLr_EPM_PoC_Asana.xlsx) | All tasks and subtasks, exported from Asana |
| [CynLr_EPM_PoC_Resource_Effort.xlsx](CynLr_EPM_PoC_Resource_Effort.xlsx) | Hours by activity, and all 21 KPIs |
| [Project_Images](Project_Images) | Screenshots of the plan |

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
