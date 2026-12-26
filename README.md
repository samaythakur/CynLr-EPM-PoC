# CynLr Engineering Program Management (EPM) Proof of Concept

**An open-ended robotics brief, tracking and grasping moving objects, turned into a program plan teams could start from.**

[Report](Report.pdf) | [Asana export](CynLr_EPM_PoC_Asana.xlsx) | [Effort and KPI workbook](CynLr_EPM_PoC_Resource_Effort.xlsx) | [Project page](https://samaythakur.vercel.app/#cynlr-program-plan)

| Made for | When |
|---|---|
| CynLr engineering program management assignment | October 2026 |

## Contents

1. [At a glance](#at-a-glance)
2. [See the plan](#see-the-plan)
3. [Understand the project](#understand-the-project)
4. [How the plan works](#how-the-plan-works)
5. [Risks, measures and limits](#risks-measures-and-limits)
6. [Study guide](#study-guide)
7. [What is in this repository](#what-is-in-this-repository)

**Short on time?** Read [At a glance](#at-a-glance). **Studying it?** Go in order, then answer the questions in the [Study guide](#study-guide) without looking.

## At a glance

- **Problem:** A robot had to track moving objects, then grasp them. Many teams and outside vendors had to work in the right order.
- **What I did:** Turned the brief into a full program plan: work breakdown, dependencies, effort, risks, KPIs and review gates.
- **Result:** A plan of nine workstreams and 604 estimated hours, documented in Asana, Excel and a report.
- **Limit:** It is a planning exercise. The robot was not built, and no dates or owners are assigned yet.
- **Tools:** Asana, Microsoft Excel

## See the plan

![Phase 1 of the plan in Asana](Project_Images/phase1.png)

*Phase 1, tracking moving objects, broken into tasks in Asana.*

<details>
<summary><b>More pictures: dashboard, Phase 2, dependencies, effort and KPIs</b></summary>

![Dashboard for all 138 tasks](Project_Images/dashboard.png)

*Dashboard for all 138 tasks*

![Phase 2 activities](Project_Images/phase2.png)

*Phase 2 activities*

![Links between tasks](Project_Images/dependencies.png)

*Links between tasks*

![Estimated hours by activity](Project_Images/effort_table.png)

*Estimated hours by activity*

![The KPIs](Project_Images/kpi_table.png)

*The KPIs*

</details>

## Understand the project

### In simple words

Imagine a robot that must watch objects moving on a conveyor, follow them, and then pick them up. Many teams have to build it together: robotics, cameras, software, mechanical, electronics, purchasing and outside suppliers.

The hard part is not only the technology. It is making sure everyone does the right work in the right order. I did not build the robot. I planned the program.

I split it into two steps: first prove the robot can follow an object, then teach it to grasp. I broke that into 138 tasks, estimated 604 hours, listed the risks, and added a review where the team decides to go, stop or change the plan.

### Problem

The brief was a proof of concept for a robot that tracks moving objects and then grasps them. It needs robotics, vision, software, mechanical, electronics, procurement and outside vendors.

My job was the program plan, not the robot: how the work would be organized, measured and delivered.

### What was planned and what was built

| The robot project (planned, not built) | My work (done) |
|---|---|
| A robot, a camera and a gripper that follow and pick up moving objects | The plan for how teams would build and test it |
| Robotics, vision, software, mechanical and electronics work | Tasks, order, hours, risks, KPIs and review points |

PoC means proof of concept: a small build that shows an idea can work. EPM means engineering program management.

## How the plan works

### How I approached it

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

### Program structure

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

### Estimated effort by workstream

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

### Phase 1, step by step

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

### Phase 2, step by step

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

### Dependencies that set the order

- Camera setup comes before calibration, and calibration before tracking development.
- Tracking works before it is connected to the robot.
- The Phase 1 review comes before Phase 2 work.
- Hardware integration comes before end-to-end testing.
- Outside the team: manufacturing partners, imported parts, robot software libraries and FANUC support.

## Risks, measures and limits

### Main risks

- Imported parts and outside manufacturing take longer than planned.
- Robot software libraries don’t support what the project needs.
- Simulation tools are limited, so some problems appear only on real hardware.
- Tracking or grasping is not reliable enough in experiments.

The plan handles these with readiness checks, dependency tracking, escalation in reviews, and phase gates.

### How progress would be measured

| Area | Example KPIs |
|---|---|
| **External dependencies** | Open blockers, average time to resolve one |
| **Research and development** | Milestones completed, integration defects resolved |
| **Infrastructure** | Robot, camera, conveyor and gripper readiness |
| **Testing** | Tracking, grasping and end-to-end success rates |
| **Delivery** | Milestones met, critical issues left at handover |

### Limits

- Hours are planning estimates and have not been tested against real work.
- Tasks don’t have owners or dates yet.
- KPIs don’t have number targets yet.
- The effort sheet covers 31 sub-activities, so some planning and review work is not counted in the 604 hours.
- In Asana, the link that makes Phase 2 wait for the Phase 1 review still needs to be added.

### What I would do next

- Agree owners and dates with each team lead, then find the critical path.
- Set a pass mark for the Phase 1 review, such as a tracking success rate.
- Order parts with long delivery times early, instead of after Phase 1.

## Study guide

### Words to know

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

### What I learned

- Prove the risky basic step first. If tracking doesn’t work, time spent on grasping is wasted.
- Dependencies outside the team need the most attention, because the team can’t speed them up on its own.
- A review gate is only useful with a clear pass mark. That is the first thing I would add.

### Test yourself

Answer out loud first, then open the answer.

<details>
<summary><b>Why is tracking a separate phase?</b></summary>

Grasping depends on it. A review after Phase 1 stops 192 hours of Phase 2 work from starting on a weak base.

</details>

<details>
<summary><b>How reliable is the 604-hour estimate?</b></summary>

It is a first planning estimate for 31 sub-activities. I would check it with each engineering lead before using it as a commitment.

</details>

<details>
<summary><b>What would you do if an imported part is late?</b></summary>

Move forward work that doesn’t need the part, look for a substitute, and raise the impact at the next review instead of waiting for the deadline.

</details>

<details>
<summary><b>Which numbers would you watch first?</b></summary>

Open blockers and hardware readiness. They warn early, while success rates only show the result later.

</details>

<details>
<summary><b>What is missing from the plan?</b></summary>

Owners, dates and number targets for the KPIs. These need the real team.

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
