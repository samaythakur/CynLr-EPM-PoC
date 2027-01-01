# CynLr Engineering Program Management (EPM) Proof of Concept

This is an engineering program plan for a robotic system that tracks moving objects and picks them up. The plan organizes 138 tasks across 9 workstreams, with 604 estimated hours and 21 KPIs.

[Report](Report.pdf) | [Asana export](CynLr_EPM_PoC_Asana.xlsx) | [Effort and KPI workbook](CynLr_EPM_PoC_Resource_Effort.xlsx) | [Project page](https://samaythakur.vercel.app/#cynlr-program-plan)

| Made for | When | Tools |
|---|---|---|
| CynLr engineering program management assignment | October 2026 | Asana, Microsoft Excel |

## The plan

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

## Introduction

A robot that picks up a moving object needs the work of many teams, along with outside suppliers. If their work is done in the wrong order, time and money are lost. This plan shows the tasks, the links between them, the effort they need, and the response if something goes wrong.

I prepared it for an engineering program management assignment from CynLr. My responsibility was the program plan, not the robot itself.

## Approach

The order of the plan comes from two facts. A robot cannot pick up an object unless it knows where the object is, so tracking must come before picking up. Tracking is reliable only when the camera measures positions correctly, so calibration must come before tracking.

For this reason, I divided the program into two phases.

- **Phase 1** shows that the robot can track an object. It needs an estimated 124 hours.
- **Phase 2** adds picking it up. It needs an estimated 192 hours.

Each phase ends with a review at which the team decides to continue, to stop, or to revise the plan.

## Planning method

The work was divided into tasks small enough for one role. This gave 41 activities and 97 subtasks, grouped into 9 workstreams and recorded in Asana. The links between tasks were then recorded, both inside the project and with outside suppliers.

The effort was estimated by the skill required, across 31 sub-activities. Phase 2 accounts for almost a third of the total, so a review was placed before it. The larger effort begins only after tracking works reliably.

Progress is measured with 21 key performance indicators (KPIs). Of these, 13 are leading indicators, which give an early warning, and 8 are lagging indicators, which show the final result.

## Risk assessment

The main risks are late parts, unreliable tracking, hardware and software that do not work together, blocked teams, and limited tools and support. The plan defines a response for each one. For example, if tracking is unreliable, the team stays in Phase 1, finds the cause and repeats the test. The full list is under Technical details.

## Limitations

Owners, dates and KPI targets have not been assigned, because they must be agreed with the project team. The hours are first estimates and must be confirmed by each team lead.

## Conclusion

The step with the most risk, which is tracking here, should be proven before money and time are spent on the step that depends on it.

The [project page](https://samaythakur.vercel.app/#cynlr-program-plan) gives the complete explanation, with pictures and references.

## Technical details

Select a line to open it.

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

Phase 2 carries almost a third of the effort, so the plan puts a review before it. Time and money are spent on picking up only after tracking works reliably.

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

Each step makes the next one possible. Calibration comes before tracking, because a small position error there would affect everything after it.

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
| **Simulation tools are limited, so some problems appear only on real hardware** | Use the tools available and write down what they cannot show |
| **Outside manufacturing partners run late** | Confirm hardware availability early |
| **Imported parts take longer than planned** | Track lead times and find alternatives |
| **Robot software libraries cannot coordinate robots in real time** | Check coordination needs before integration starts |
| **FANUC software access or support is limited** | Bring in FANUC support as soon as access blocks work |
| **Hardware and software do not work together as expected** | Verify communication between all parts before end-to-end tests |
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
<summary><b>Terms</b></summary>

| Term | Definition |
|---|---|
| **Track** | To track means to follow a moving object and know its position. |
| **Grasp** | To grasp means to pick up an object and hold it. |
| **PoC** | A proof of concept is a small build that shows an idea can work. |
| **RTU** | A rail transfer unit is a rail that moves the robot. It is also called the seventh axis. |
| **End-of-arm tooling** | End-of-arm tooling is the part on the robot’s hand, such as a gripper. |
| **Calibration** | Calibration makes the position measurements of the camera, conveyor and robot agree. |
| **KPI** | A key performance indicator is a number that shows progress. |
| **Leading and lagging** | Leading indicators give an early warning. Lagging indicators show the final result. |
| **Review gate** | A review gate is a meeting that decides go, no‑go or revise. |
| **Person-hour** | A person-hour is one person working for one hour. |

</details>

## Repository contents

| File or folder | What it is |
|---|---|
| [Report.pdf](Report.pdf) | The full plan in 12 pages |
| [CynLr_EPM_PoC_Asana.xlsx](CynLr_EPM_PoC_Asana.xlsx) | All tasks and subtasks, exported from Asana |
| [CynLr_EPM_PoC_Resource_Effort.xlsx](CynLr_EPM_PoC_Resource_Effort.xlsx) | Hours by activity, and all 21 KPIs |
| [Project_Images](Project_Images) | Screenshots of the plan |

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
