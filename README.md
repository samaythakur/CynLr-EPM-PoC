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
6. [Terms and takeaways](#terms-and-takeaways)
7. [What is in this repository](#what-is-in-this-repository)

**Short on time?** Read [At a glance](#at-a-glance). New words are explained in [Terms and takeaways](#terms-and-takeaways).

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

## Understand the project

### In simple words

Imagine a robot that must watch objects moving on a conveyor, follow them, and then pick them up. Many teams have to build it together: robotics, cameras, software, mechanical, electronics, purchasing and outside suppliers.

The hard part is not only the technology. It is making sure everyone does the right work in the right order. I did not build the robot. I planned the program.

I split it into two steps: first prove the robot can follow an object, then teach it to grasp. I broke that into 138 tasks, estimated 604 hours, listed the risks, and added a review where the team decides to go, stop or change the plan.

### Problem

The brief was a proof of concept for a robot that tracks moving objects and then grasps them. It needs robotics, vision, software, mechanical, electronics, procurement and outside vendors.

My job was the program plan, not the robot: how the work would be organized, measured and delivered.

### Goal

- Split the robot problem into phases, activities and subtasks a team can start on.
- Show what depends on what, inside the project and outside it.
- Estimate the people and hours needed.
- Name the risks early, with an action for each.
- Define how progress, testing and final delivery would be judged.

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

### Other work, step by step

<details>
<summary><b>Show the other 17 items in the effort sheet, with who does each and the hours</b></summary>

| Task | Workstream | Who | Hours |
|---|---|---|---|
| **Integrate robot, conveyor, camera, and RTU** | Hardware and integration | Robotics and electronics engineer | 40 |
| **Verify end-to-end hardware communication** | Hardware and integration | Electronics and software engineer | 24 |
| **Validate system safety and operational readiness** | Hardware and integration | Robotics and safety engineer | 16 |
| **Define test cases and success criteria** | Testing and validation | Program manager and technical leads | 8 |
| **Execute end-to-end tracking and grasping tests** | Testing and validation | Cross-functional team | 32 |
| **Measure performance and document results** | Testing and validation | Test and data engineer | 24 |
| **Coordinate with hardware manufacturing partners** | External dependencies | Program manager and external vendor | 12 |
| **Track procurement of imported components** | External dependencies | Procurement and finance team | 12 |
| **Coordinate robot kinematic library support** | External dependencies | Robotics and software engineer | 16 |
| **Coordinate FANUC support** | External dependencies | Robotics and vendor support | 12 |
| **Review simulation and virtual validation limitations** | Risks and decisions | Program manager and technical leads | 8 |
| **Review procurement and manufacturing risks** | Risks and decisions | Program manager and procurement | 8 |
| **Weekly progress tracking and coordination** | Program management | Program manager | 24 |
| **Maintain risks, decisions, and dependencies** | Program management | Program manager | 16 |
| **Review overall PoC results** | Final review | Program manager and technical leads | 8 |
| **Document findings and recommendations** | Final review | Program manager and technical leads | 12 |
| **Prepare final demonstration and handover** | Final review | Cross-functional team | 16 |

</details>

### Dependencies that set the order

- Camera setup comes before calibration, and calibration before tracking development.
- Tracking works before it is connected to the robot.
- The Phase 1 review comes before Phase 2 work.
- Hardware integration comes before end-to-end testing.
- Outside the team: manufacturing partners, imported parts, robot software libraries and FANUC support.

### Blocked work: what happens

- Name the activity that is stuck.
- Confirm which team, vendor or partner is responsible.
- Estimate what the delay does to the plan.
- Choose a fix or a fallback.
- Escalate it at the next program review if it is still open.

### How the teams work together

| Discipline | What it brings to the program |
|---|---|
| **Robotics** | Robot availability, integration, motion and grasping |
| **Computer vision and ML** | Object tracking and the vision work behind it |
| **Software** | Connecting tracking to the robot, and the interfaces between systems |
| **Mechanical** | The gripper and other end-of-arm tooling |
| **Electronics** | Hardware communication and system integration |
| **Procurement and finance** | Buying parts and following up on outside orders |
| **Program management** | Planning, dependencies, risks and reviews |
| **Outside vendors** | Manufacturing and technical support |

Eight groups have to work toward one result. The plan makes their handoffs and dependencies visible instead of treating each group as separate work.

### What would be tested

- Track an object moving on the conveyor.
- Track objects of different shapes, sizes and positions.
- Move the robot in step with the object.
- Grasp an object while it is moving.
- Repeat the trials to see if results hold.
- Check emergency stop, safe zones and movement limits before any experiment.

### Review points

- Phase 1 experiment definition: is the test worth running?
- Phase 1 integration: does tracking reach the robot?
- Phase 1 results: go on, change the plan or repeat.
- Phase 2 integration: do the robot, rail and gripper work together?
- Final review: results, open issues, demonstration and handover.

## Risks, measures and limits

### Main risks

| Risk | Planned action |
|---|---|
| **Simulation tools are limited, so some problems appear only on real hardware** | Use the tools available and write down what they can’t show |
| **Outside manufacturing partners run late** | Confirm hardware availability early |
| **Imported parts take longer than planned** | Track lead times and find alternatives |
| **Robot software libraries can’t coordinate robots in real time** | Check coordination needs before integration starts |
| **FANUC software access or support is limited** | Bring in FANUC support as soon as access blocks work |
| **Hardware and software don’t work together as expected** | Verify communication between all parts before end-to-end tests |
| **Tracking or grasping is not reliable enough** | Start with controlled experiments, then add harder objects and motion |

### How progress would be measured

| Area | Example KPIs |
|---|---|
| **External dependencies** | Open blockers, average time to resolve one |
| **Research and development** | Milestones completed, integration defects resolved |
| **Infrastructure** | Robot, camera, conveyor and gripper readiness |
| **Testing** | Tracking, grasping and end-to-end success rates |
| **Delivery** | Milestones met, critical issues left at handover |

### All 21 KPIs, in full

<details>
<summary><b>Show all 21 KPIs, with owner and review time</b></summary>

| KPI | How it is measured | Type | Owner | Reviewed |
|---|---|---|---|---|
| **Number of unresolved external blockers** | Track dependency status, owner, due date and escalation date | Leading | Program manager | Weekly |
| **Average dependency resolution time** | Record blocker identification and resolution dates | Leading | Program manager | Weekly |
| **Critical dependencies resolved before milestone** | Compare dependency resolution date against required milestone | Leading | Program manager | Weekly |
| **Research milestones completed** | Track planned and completed research milestones | Leading | Technical leads | Phase reviews |
| **Time to validate technical approach** | Record start and validation completion dates | Leading | Technical leads | Phase reviews |
| **Unresolved research questions** | Keep a log of research questions and decisions | Leading | Technical leads | Weekly |
| **Development tasks completed** | Compare planned and completed development tasks | Leading | Engineering leads | Weekly |
| **Integration defects identified and resolved** | Track defects through identification and closure | Lagging | Engineering leads | Weekly |
| **Planned development milestones completed** | Compare planned and actual milestone completion | Leading | Program manager | Weekly |
| **Robot, camera, conveyor, RTU, gripper and software readiness** | Readiness checklist | Leading | Engineering leads | Before integration |
| **Number of infrastructure blockers** | Track setup blockers and status | Leading | Program manager | Weekly |
| **Setup activities completed** | Compare planned and completed setup activities | Leading | Engineering leads | Weekly |
| **Test-case completion rate** | Completed test cases divided by planned test cases | Leading | Test and data engineer | Test reviews |
| **Object-tracking success rate** | Successful tracking trials divided by total tracking trials | Lagging | Vision and ML team | Experiment review |
| **Grasping success rate** | Successful grasps divided by total grasping trials | Lagging | Robotics team | Experiment review |
| **End-to-end test success rate** | Successful end-to-end tests divided by total tests | Lagging | Cross-functional team | Final testing |
| **Number of critical defects** | Track critical defects during testing | Lagging | Engineering leads | Test reviews |
| **Milestone completion rate** | Completed milestones divided by planned milestones | Leading | Program manager | Weekly and final |
| **Deliverables completed** | Track required deliverables | Lagging | Program manager | Final review |
| **Unresolved critical issues at handover** | Review open issue register | Lagging | Program manager | Final review |
| **Final PoC acceptance status** | Final technical and program review | Lagging | Program manager and technical leads | Final review |

</details>

### Early signs to watch

- Hardware and software are ready.
- Calibration is complete.
- Test cases are defined.
- Every dependency has an owner.
- Blockers are cleared within the agreed time.
- Milestones are met as planned.

### Final results to measure

- Tracking performance.
- Grasping performance.
- Reliability of the whole system, end to end.
- Agreed deliverables completed.
- Final acceptance of the proof of concept.

### Keeping progress balanced

| When this happens | The plan’s response |
|---|---|
| **A team meets a milestone at the agreed quality** | Recognize it |
| **A team clears a critical dependency early** | Recognize it, because it protects everyone else’s schedule |
| **Work is delayed or blocked** | Escalate it at the program review |
| **Work keeps taking longer than estimated** | Redo the estimate |
| **A bottleneck threatens a key milestone** | Move people to it |
| **Tasks are finished but quality or integration is weak** | Don’t count it as success on task completion alone |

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

## Terms and takeaways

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

## What is in this repository

| File or folder | What it is |
|---|---|
| [Report.pdf](Report.pdf) | The full plan in 12 pages |
| [CynLr_EPM_PoC_Asana.xlsx](CynLr_EPM_PoC_Asana.xlsx) | All tasks and subtasks, exported from Asana |
| [CynLr_EPM_PoC_Resource_Effort.xlsx](CynLr_EPM_PoC_Resource_Effort.xlsx) | Hours by activity, and all 21 KPIs |
| [Project_Images](Project_Images) | Screenshots of the plan |

---

Built by [Samay Thakur](https://github.com/samaythakur). More projects on [samaythakur.vercel.app](https://samaythakur.vercel.app/).
