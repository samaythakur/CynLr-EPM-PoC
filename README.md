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

- A robot must follow a moving object and then pick it up.
- It needs robotics, vision, software, mechanical, electronics, purchasing and outside suppliers. If they work in the wrong order, time and money are lost.
- My job was the plan, not the robot.

**2. The basic idea**

- To pick up a moving object, the robot must first know where it is. So tracking comes before grasping.
- To track well, the camera must measure positions correctly. So calibration comes before tracking.
- The order of the plan comes from this.

**3. What I decided, and why**

- Two phases: first follow the object, then grasp it.
- A review in between, because grasping needs 192 hours and should not start on weak tracking.

**4. How I built the plan**

- I broke the work down until each piece was small enough to give to one role: 9 workstreams, 41 activities and 97 subtasks.
- I marked what has to wait for what.
- I estimated hours for 31 pieces of work, by the skill needed. The total is 604 hours.

**5. What can go wrong**

- Imported parts come late: do other work first, look for a substitute and raise it at the review.
- Tracking is not good enough: stay in Phase 1, find the cause and test again.
- A team is blocked: name the problem, find who is responsible, judge the delay, then fix or escalate.
- Safety: check emergency stop, safe zones and movement limits before full testing.

**6. How we would know it is working**

- 21 measures. 13 warn early, such as open blockers. 8 show the final result, such as grasping success.
- Early ones matter more day to day, because there is still time to act.

**7. What is missing**

- Owners, dates and target numbers, because these need the real team.
- The hours are first estimates. I would check them with each team lead.

**8. What I learned**

- Prove the risky basic step before spending on the next one.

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
