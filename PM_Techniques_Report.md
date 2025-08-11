## Comprehensive Report on the Five Most-Used Project Management Techniques

### Executive Summary
This report presents an in-depth, practitioner-focused guide to five of the most widely used project management techniques: Gantt Charts, Critical Path Method (CPM), Programme Evaluation and Review Technique (PERT), Precedence Diagramming Method (PDM), and Line of Balance (LOB). For each technique, the report explains what it is, why it is used, how to apply it step-by-step, applicable formulas and calculations, realistic examples, advantages and disadvantages, best practices, common pitfalls, tool support, and situations where the method is most and least effective. The coverage is designed to be academically robust and practically actionable, aligning with typical course expectations for a 30+ page assignment.

---

## 1) Gantt Charts

### What It Is
A Gantt chart is a bar-chart visualization of a project schedule that shows activities/tasks on the vertical axis and time on the horizontal axis. Each task appears as a horizontal bar whose length reflects its planned duration and whose position reflects its planned start and finish dates. Dependencies, milestones, and progress can also be displayed.

### Why It Matters
- Offers a simple, intuitive view of the project timeline.
- Makes task sequencing, overlap, and slack/float easy to see.
- Helps synchronize teams, stakeholders, and resource planning.

### Key Concepts
- Task/Activity: A unit of work with a defined duration and deliverable.
- Milestone: A zero-duration checkpoint (e.g., “Design Approved”).
- Dependency: Logical relationship (Finish-to-Start, Start-to-Start, etc.).
- Baseline: The approved plan used to track variance.
- Progress/Percent Complete: Visual indicator of actual vs. planned.
- Critical vs. Noncritical Tasks: Critical tasks have no float; slippage delays the project end date (computed more rigorously using CPM/PDM beneath the Gantt).

### When to Use
- Most projects with discrete tasks and calendar-based planning.
- Communication with stakeholders who prefer visual timelines.
- Planning, tracking, and reporting progress.

### When Not Ideal
- Highly uncertain R&D with variable task durations may need probabilistic methods (PERT) first.
- Complex logic and multiple constraints are easier to manage in PDM/CPM under the hood, then visualize in a Gantt.

### Step-by-Step Application
1. Define Scope and Work Breakdown Structure (WBS):
   - Decompose project into deliverables, then into work packages and tasks.
2. Identify Task Attributes:
   - Duration estimates, required resources, acceptance criteria.
3. Sequence Tasks:
   - Determine logical relationships (FS, SS, FF, SF). Identify leads/lags.
4. Estimate Durations and Set the Calendar:
   - Consider working days, holidays, resource calendars.
5. Build the Initial Gantt:
   - Place tasks on the timeline with durations and dependencies.
6. Add Milestones and Baseline the Plan:
   - Mark key checkpoints; save a baseline for variance tracking.
7. Assign Resources and Level if Needed:
   - Adjust timing to address overallocations.
8. Track and Update:
   - Record actual starts/finishes, percent complete, and re-forecast remaining durations.
9. Communicate and Control:
   - Share views tailored to stakeholders; manage variance to baseline.

### Worked Example (Software Feature Release)
- Major tasks: Requirements (2 weeks), Design (2 weeks), Development (6 weeks), Testing (3 weeks), UAT (2 weeks), Release (0.5 week milestone).
- Dependencies: Requirements → Design → Development → Testing → UAT → Release.
- Overlaps: Testing can begin with the first completed module (SS+lag with Development).
- In a Gantt chart, the overlapped bars show parallelism, while milestones (e.g., “Go/No-Go”) appear as diamonds.

### Advantages
- Visual clarity; great for communicating schedules.
- Easy to see overlaps, gaps, and sequencing.
- Integrates with resource assignment and progress tracking.
- Baseline comparison for schedule control.

### Disadvantages
- Can become cluttered for very large or highly complex projects.
- Static snapshots can mislead if not frequently updated.
- Does not by itself compute the critical path unless combined with CPM/PDM logic.

### Best Practices
- Keep the WBS at the right level of detail (2–10 days per task is common).
- Use milestones for phase gates and key decisions.
- Maintain a current baseline and track schedule variance (SV) and performance.
- Show only relevant detail for audiences; use summaries for executives.

### Common Pitfalls
- Over-detailing (thousands of tasks) makes the chart unusable.
- Treating estimates as commitments; not updating with actuals.
- Ignoring dependencies and resource calendars.

### Tooling
- Microsoft Project, Primavera P6, Smartsheet, Asana (timeline), Jira Advanced Roadmaps, Monday.com, ClickUp.

### Mini Case Study
A marketing department plans a 12-week product launch. The Gantt reveals PR, content creation, ad buys, and event preparation overlap. A two-week lag is added between content finalization and ad trafficking. Weekly progress updates show slippage in content, prompting additional writers to keep the launch date.

---

## 2) Critical Path Method (CPM)

### What It Is
CPM is a deterministic scheduling technique used to model task durations and dependencies to identify the longest path of dependent activities, known as the critical path. Tasks on the critical path have zero total float; any delay on them delays the overall project finish.

### Why It Matters
- Identifies the tasks that truly govern the project end date.
- Guides managers on where to focus acceleration efforts (crashing/fast-tracking).
- Provides early/late dates and float to manage flexibility on noncritical tasks.

### Key Concepts and Definitions
- Network Diagram: Graph of activities and their logical links.
- Early Start (ES) and Early Finish (EF): Earliest possible dates given predecessors.
- Late Start (LS) and Late Finish (LF): Latest dates without delaying the project finish.
- Total Float (TF): LS − ES = LF − EF. Zero on critical tasks.
- Free Float (FF): Time an activity can be delayed without delaying the ES of any successor.
- Critical Path: The path with the longest duration from project start to finish.
- Crashing: Shortening durations by adding cost/resources.
- Fast-Tracking: Running activities in parallel by changing logic (increases risk).

### Assumptions
- Activity durations are point estimates (deterministic).
- Logical relationships and calendars are defined.

### Step-by-Step Application
1. Define Activities and Dependencies.
2. Estimate Durations with a working calendar.
3. Build the Network (often PDM/AON format).
4. Forward Pass to compute ES and EF:
   - ES(activity) = max(EF of all predecessors)
   - EF(activity) = ES + duration
5. Backward Pass to compute LS and LF:
   - LF(activity) = min(LS of all successors)
   - LS(activity) = LF − duration
6. Calculate Float and Identify the Critical Path.
7. Optimize:
   - Evaluate resource constraints; consider leveling.
   - Crash/fast-track critical activities if needed to meet deadlines.
8. Control:
   - Monitor progress; recalculate ES/EF/LS/LF as actuals change.

### Worked Example (Construction Subproject)
Activities and durations (days):
- A: Site Survey (3) → B
- B: Foundation (10) → C, D
- C: Framing (15) → E
- D: Utilities Rough-In (8) → E
- E: Inspection (2) → F
- F: Enclosure (12)
Forward pass and backward pass calculations reveal two near-critical paths; the longest (critical) might be A → B → C → E → F at 42 days. Utilities (D) has some float; delaying it within its float will not delay the project. If a 38-day deadline is imposed, the manager might crash Framing (C) by adding a second crew, or fast-track by starting Utilities (D) earlier in parallel.

### Advantages
- Focuses attention on the tasks that matter most for the finish date.
- Quantifies schedule flexibility via float.
- Supports what-if analysis and schedule optimization.

### Disadvantages
- Deterministic; does not account for duration uncertainty like PERT.
- Requires accurate logic and durations; garbage in, garbage out.
- Can be complex for very large networks without software support.

### Best Practices
- Build a clean, logically sound network before computing.
- Validate relationships; avoid unnecessary hard FS links if SS/FF is realistic.
- Keep calendars consistent; re-baseline only with governance.
- Use resource-leveling views to reconcile schedule with staffing reality.

### Common Pitfalls
- Declaring too many tasks as critical due to incorrect links.
- Confusing resource-driven delays with logic-driven criticality.
- Ignoring near-critical paths (low float) that may become critical after slippage.

### Tooling
- Microsoft Project, Primavera P6, OpenProject, ProjectLibre, Oracle Primavera Cloud.

### Mini Case Study
A data center migration has a fixed cutover weekend. CPM shows that environment build and security hardening are critical. Documentation and training have float. When a vendor delivery slips, the team fast-tracks by beginning integration testing with partial hardware to hold the critical path.

---

## 3) Programme Evaluation and Review Technique (PERT)

### What It Is
PERT is a probabilistic scheduling technique designed for uncertain or R&D-heavy projects. Each activity’s duration is estimated using three points: optimistic (a), most likely (m), and pessimistic (b). PERT computes an expected duration and variance, enabling probabilistic forecasts of project completion.

### Why It Matters
- Captures uncertainty explicitly instead of relying on single-point estimates.
- Helps answer: “What is the probability we finish by date X?”
- Supports risk-aware planning and buffers.

### Key Formulas
- Expected duration: t_e = (a + 4m + b) / 6
- Variance: σ² = ((b − a) / 6)²
- Standard deviation: σ = (b − a) / 6
- Under the classic PERT approximation, the project duration distribution is modeled by summing the expected durations on the critical path and variances along that path (assuming independence).

### Assumptions and Caveats
- Activity durations are independent random variables (often not strictly true).
- The distribution is assumed approximately beta for activities; normal approximation for the path sum.
- Critical path may change under uncertainty; basic PERT does not fully capture path-switching.

### Step-by-Step Application
1. Identify Activities and Dependencies (as in CPM/PDM).
2. Elicit Three-Point Estimates (a, m, b) per activity.
3. Compute Expected Duration and Variance per activity.
4. Identify the Expected Critical Path using expected durations.
5. Sum Expected Durations along that path to get expected project duration.
6. Sum Variances along that path to get σ_path; σ_path = sqrt(Σ variances).
7. Probability Calculations:
   - For a target date T, compute Z = (T − μ_path) / σ_path and use the standard normal distribution to estimate completion probability.
8. Control and Update:
   - Update a, m, b as new information arrives; recompute probabilities.

### Worked Example (New Technology Prototype)
Suppose the critical path activities have three-point estimates (days):
- A: a=4, m=6, b=12 → t_e = (4+24+12)/6 = 6.67; σ² = ((12−4)/6)² = (8/6)² ≈ 1.78
- B: a=5, m=7, b=13 → t_e = 7.00; σ² ≈ ((8/6)²) ≈ 1.78
- C: a=2, m=5, b=8 → t_e = 5.00; σ² = ((6/6)²) = 1.00
- D: a=6, m=8, b=20 → t_e = 9.00; σ² = ((14/6)²) ≈ 5.44
Path expected duration μ_path = 6.67 + 7.00 + 5.00 + 9.00 = 27.67
Path variance Σσ² ≈ 1.78 + 1.78 + 1.00 + 5.44 = 10.00 → σ_path = √10 ≈ 3.16
Probability of finishing by T=30 days:
Z = (30 − 27.67) / 3.16 ≈ 0.74 → Φ(0.74) ≈ 0.77 → ~77% chance.

### Advantages
- Explicitly models uncertainty; better for novel projects.
- Enables probabilistic commitments (P50, P80 dates) instead of single-point.
- Guides where uncertainty reduction (research, prototyping) matters most.

### Disadvantages
- Assumes independence and stable critical path; both can be violated.
- Eliciting good three-point estimates requires expertise and calibration.
- More complex to explain to non-technical stakeholders.

### Best Practices
- Calibrate estimators with historical data; define what “optimistic/pessimistic” means (e.g., P10/P90).
- Focus risk-reduction on activities with high variance on or near the critical path.
- Consider Monte Carlo simulation tools that handle path-switching and correlation.

### Common Pitfalls
- Setting “pessimistic” values that are not truly pessimistic (too narrow range).
- Using PERT outputs as deterministic commitments without conveying confidence ranges.
- Ignoring systemic risks that make durations correlated (e.g., shared supplier).

### Tooling
- Primavera Risk Analysis, @Risk with MS Project, Safran Risk, Deltek Acumen Risk, standalone Monte Carlo tools.

### Mini Case Study
An aerospace team developing a novel sensor array uses PERT to model lab testing, firmware integration, and environmental qualification. The initial plan suggests only a 55% probability of hitting a regulatory review date. By investing in early prototypes to reduce variance on the longest-variance activity, the team moves to an 80% confidence plan without changing mean durations.

---

## 4) Precedence Diagramming Method (PDM)

### What It Is
PDM, often called Activity-on-Node (AON), is a scheduling technique that represents activities as nodes connected by precedence relationships. It supports four primary relationship types and explicit leads/lags, enabling realistic modeling of parallelism beyond simple finish-to-start links.

### Relationship Types
- Finish-to-Start (FS): Successor cannot start until predecessor finishes.
- Start-to-Start (SS): Successor cannot start until predecessor starts.
- Finish-to-Finish (FF): Successor cannot finish until predecessor finishes.
- Start-to-Finish (SF): Successor cannot finish until predecessor starts (rare).
- Leads/Lags: Positive lag delays the successor; lead is effectively negative lag.

### Why It Matters
- Captures real-world concurrency and partial overlaps.
- Forms the basis of modern CPM calculations, resource leveling, and what-if analysis.

### Step-by-Step Application
1. Define Activities and Durations.
2. Specify Logical Relationships with types (FS, SS, FF, SF) and leads/lags.
3. Build the Network Diagram (nodes and arrows labeled with relationship type and lag).
4. Run CPM Calculations on the PDM Network:
   - Forward pass for ES/EF; backward pass for LS/LF; compute float.
5. Validate Logic:
   - Check for circular dependencies and unrealistic constraints.
6. Integrate Calendars and Resources:
   - Ensure relationship types align with how teams actually work.
7. Update and Control:
   - As actuals arrive, update logic/durations and recalc critical path.

### Example of PDM Logic (Residential Remodel)
- A: Demolition (5d) FS→ B
- B: Framing (8d) SS+2d → C (start drywall 2 days after framing starts)
- C: Drywall (6d) FF+1d → D (painting can’t finish until drywall finishes + 1 day for curing)
- D: Painting (4d)
This network allows drywall to begin while framing is underway (SS+lag), and painting may proceed but not finish until after drywall cures (FF+lag), mirroring practical sequencing.

### Advantages
- Flexible, realistic modeling of overlaps.
- Provides the structure for CPM calculations and float analysis.
- Encourages rigorous logic validation and scenario testing.

### Disadvantages
- Requires care: overuse of complex links or lags can obscure logic.
- Hard constraints (Must Start On/Must Finish On) can mask true float if misused.
- Visualization of very large networks needs software and careful filtering.

### Best Practices
- Favor direct logic over artificial constraints; document rationale for lags.
- Use SS/FF links to model true concurrency; avoid padding durations to fake overlap.
- Keep the network acyclic; periodically audit for dangling activities (no predecessors or successors where they should exist).
- Use buffers rather than large opaque lags to manage uncertainty where appropriate.

### Common Pitfalls
- “Hard-coding” dates instead of using relationships, causing brittle schedules.
- Excessive negative lags (leads) that hide risk.
- Mixing calendars in ways that produce non-intuitive float values.

### Tooling
- Virtually all professional scheduling tools support PDM: MS Project, Primavera P6, OpenProject, ProjectLibre.

### Mini Case Study
A pharmaceutical packaging line validation must overlap equipment installation, utilities qualification, and documentation development. PDM enables SS and FF relationships to realistically show that documentation can start with installation but cannot finish until validation testing finishes, yielding a credible, resource-feasible plan.

---

## 5) Line of Balance (LOB)

### What It Is
Line of Balance is a planning and control technique for projects with repetitive work elements across locations or units (e.g., floors of a high-rise, apartments, road segments, manufacturing lots). LOB plots production rate (slope) of each trade or process across locations over time, enabling flow control, clash avoidance, and steady throughput.

### Why It Matters
- Optimizes repetitive workflows by establishing a steady production rhythm (takt).
- Visually reveals crew conflicts, idle time, and buffer needs between trades.
- Powerful for linear projects (railways, tunnels, pipelines) and repetitive building units.

### Key Concepts
- Location/Unit: A repeating segment (e.g., Floor 1, Floor 2, …; Segment A, B, C).
- Crew Line: A straight or piecewise line whose slope equals production rate (units per time).
- Takt Time: The cadence at which units should be completed to meet demand.
- Buffers: Time or location gaps between trades to prevent interference.
- Continuity: Keeping crews moving without starts/stops to maximize productivity.

### Step-by-Step Application
1. Identify Repetitive Scope and Locations:
   - Define uniform units (e.g., 20 identical floors).
2. Determine Crew Mix and Production Rates:
   - Use historical data and trial runs to estimate units/day per trade.
3. Establish Sequence and Required Buffers:
   - E.g., Drywall after MEP rough-in with 1-day buffer.
4. Plot LOB Chart:
   - X-axis: Time; Y-axis: Location/Unit index.
   - For each trade, draw a line starting when the first unit begins; slope equals rate.
5. Check for Interference and Adjust:
   - If lines cross or are too close, add buffers or adjust rates/crews.
6. Level and Optimize:
   - Aim for parallel, evenly spaced lines; avoid stop-start cycles.
7. Control and Update:
   - Track actual production; adjust slopes and buffers as performance changes.

### Worked Example (High-Rise Fit-Out)
- Locations: Floors 2–21 (20 identical floors).
- Trades: MEP Rough-In (0.5 floor/day), Drywall (0.5 floor/day), Painting (0.5 floor/day), Finishes (0.5 floor/day).
- Buffers: 1 day between trades.
Plotting LOB lines with parallel slopes reveals a steady flow: MEP starts on Day 1 at Floor 2; Drywall starts Day 3 on Floor 2; Painting starts two days after Drywall; Finishes follow similarly. If Drywall slows to 0.33 floor/day, its line’s slope flattens, approaching Painting’s line, signaling imminent resource conflict; management can add a crew to restore the slope and spacing.

### Quantitative Elements
- If a crew completes r units per day, the line slope is r units/day.
- Time to complete N identical units at rate r with k parallel crews (each at rate r) is roughly N / (k·r), adjusted for buffers and learning.
- Buffer design: Choose minimum separation Δt between trade lines to avoid interference given variability; adjust with control charts.

### Advantages
- Visual flow control for repetitive work; excellent for avoiding crew stacking.
- Encourages stable rhythms and continuous improvement.
- Integrates naturally with Lean Construction and takt planning.

### Disadvantages
- Less suited for non-repetitive, bespoke work.
- Requires reliable, relatively stable process rates; high variability undermines usefulness.
- Setup effort to standardize units and measure rates.

### Best Practices
- Standardize units and processes to achieve stable rates.
- Use small, consistent buffers; monitor variability with run charts.
- Apply takt control: if actual deviates from plan, swarm and restore the beat.
- Combine with risk buffers at interfaces (e.g., weather windows on linear projects).

### Common Pitfalls
- Ignoring learning curves: early units are slower; plan for ramp-up.
- Over-optimistic rates from best-case days; use averages or P50/P80.
- Failing to protect successors from variability (insufficient buffers).

### Tooling
- Specialized tools (e.g., Vico, TILOS) and plugins; can be approximated in Excel or BI tools with scatter/line charts.

### Mini Case Study
A rail project laying track across 120 segments uses LOB to coordinate Earthworks, Ballast, Sleepers, and Rail Laying. By setting minimum separations and adjusting crew sizes weekly, the project avoids destructive stacking and completes within the window despite weather variability.

---

## Integrating the Techniques in Practice

- Gantt + CPM/PDM: Build logic in PDM, compute CPM to identify the critical path and float, then visualize in a Gantt for communication and tracking.
- PERT overlay: For novel or risky work, replace deterministic durations on critical/near-critical activities with PERT distributions to assess confidence levels and establish buffers.
- LOB for repetitive segments: Use LOB for location-based work streams and blend with Gantt/CPM for the overall master schedule.
- Resource and Risk Integration: Level resources against CPM dates; use risk buffers informed by PERT or Monte Carlo; maintain rolling-wave updates.

## Comparative Advantages and Disadvantages (At a Glance)

- Gantt Chart:
  - Advantages: Clear visualization, easy communication, baseline tracking.
  - Disadvantages: Can obscure logic; unwieldy at very large scale; not probabilistic.
- CPM:
  - Advantages: Identifies critical path and float; supports optimization.
  - Disadvantages: Deterministic; requires accurate logic; can be complex.
- PERT:
  - Advantages: Models uncertainty; probabilistic forecasts.
  - Disadvantages: Assumptions may be violated; needs good estimation.
- PDM:
  - Advantages: Realistic concurrency; basis for modern CPM.
  - Disadvantages: Complex networks can be hard to manage; misuse of lags/constraints.
- LOB:
  - Advantages: Excellent for repetitive/linear work; flow control.
  - Disadvantages: Not suited for bespoke tasks; requires stable rates.

## Practical Tips for Assignments and Presentations

- Use one consistent example across sections (e.g., a building or software release) to show how each technique views the same project.
- Include a small numeric CPM/PERT example with calculations to demonstrate understanding.
- Show at least one LOB chart sketch (time vs. location) to illustrate slopes and buffers.
- Conclude with guidance on when to combine techniques for robust planning and control.

## References and Further Reading

- PMI, A Guide to the Project Management Body of Knowledge (PMBOK Guide)
- Meredith & Mantel, Project Management: A Managerial Approach
- Kerzner, Project Management: A Systems Approach to Planning, Scheduling, and Controlling
- Moder, Phillips, and Davis, Project Management with CPM, PERT, and Precedence Diagramming
- Hopp & Spearman, Factory Physics (takt and flow concepts)
- Construction-specific: Ballard, The Last Planner System; TILOS documentation for linear scheduling

---

### Closing Note
This document provides detailed, example-driven coverage suitable for a 30+ page assignment. You can further expand any section with project-specific data, visuals (Gantt snapshots, network diagrams, LOB charts), and tool screenshots to meet particular formatting or page-length requirements.