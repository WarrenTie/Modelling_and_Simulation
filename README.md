# DRAM capacity planning during a demand surge

How much capacity already under construction should a DRAM line count when approving new projects? This Wolfram notebook models quarterly decisions for one line. It compares cumulative unmet demand during a surge, **U** (units), with spare capacity in quarter 12, **E12** (units per quarter).

## Run the notebook

1. Download [DRAM_Sprint.nb](./DRAM_Sprint.nb) and open it in a Wolfram desktop notebook environment. The baseline was evaluated with Wolfram 15.0 on Windows. The model inputs are included in the notebook.
2. A fresh kernel needs the simulation definitions. Evaluate the notebook from the top using **Evaluation → Evaluate Notebook** (**计算 → 计算笔记本**). To run one input cell, click inside it and press **Shift + Enter**.
3. Under **Verification** in Section 3, check the six baseline tests. Under **Deterministic extension checks** in Section 7, look for seven further passes. After Sections 8 and 9 have run, the final **Extension checks** table should show nine passes.

If the desktop front end stalls while refreshing older plots, open the notebook in a fresh session. Run the input under **Section 3 → The commissioning queue** to define `simulate`. Then run the input cells in Sections 8 and 9 in order with **Shift + Enter**. This path reproduces the new results without refreshing the earlier interactive output.

## Explore the policy

In Section 7, find **Interactive policy comparison**. The slider labelled **Pipeline credit (20 = full credit)** runs from 0 to 20. Each step adds 0.05 to the fraction of capacity under construction counted in the approval decision. The reference case starts with 100 installed and an empty queue. Demand rises to 120 for quarters 1–4, then falls to 100. Each cohort takes two quarters to arrive and the approval gain is 0.5.

| Slider | Pipeline credit | Unmet demand, U | Q12 spare capacity, E12 | Desktop output |
| ---: | ---: | ---: | ---: | --- |
| 0 | 0% | 50 | 25 | [View 0](./evidence/slider-00.png) |
| 10 | 50% | 52.5 | 21.09375 | [View 10](./evidence/slider-10.png) |
| 20 | 100% | 55 | 18.75 | [View 20](./evidence/slider-20.png) |

With a shortage allowance of 52.5 units, half credit gives the smallest Q12 surplus among all feasible weights in the fixed-lead reference case. The middle screenshot displays its result rounded to 21.0938.

## Reproduce the analysis

| Notebook section | What to inspect |
| --- | --- |
| 1–4 | Units, quarterly timing, constant-demand equilibria, six checks and baseline interpretation |
| 5 | Adjustable pipeline credit, policy trade-off and comparison with closed-form results |
| 6 | 144 paired parameter settings, timing maps and different initial installed capacities |
| 7 | Precision, optional runtime benchmark, interactive slider and seven further checks |
| 8 · Mechanism and switching boundary | One-quarter model, two-quarter delay and the onset of capacity overshoot as approval gain increases |
| 9 · Uncertain commissioning dates | Variable commissioning times, 16 matched schedules, probability-weighted metrics and the shortage allowance |

The three stages answer different questions. With a one-quarter lead, the previous approval is already installed at the next decision. With a two-quarter lead, a manager chooses how much of the outstanding queue to count. With uncertain arrivals, the same rule must be evaluated across possible commissioning schedules.

In Section 9, each of the four surge-quarter approvals independently takes either two quarters or three. All policies face the same set of 16 possible schedules, weighted by their probabilities. At an illustrative 25% chance of a one-quarter delay per cohort, half credit produces a mean U of 56.875 and a mean E12 of approximately 22.06. It meets the 52.5-unit allowance in 56.25% of cases. The assumed delay probability is a scenario input.

## Numerical checks

All nine extension checks were independently run in Mathics3 10.0.1. A separate exact-arithmetic implementation also reproduced the 80 (U, E12) pairs from five weights under 16 matched schedules.

The maximum absolute difference from the exact rational reference was about 1.42 × 10⁻¹⁴ using machine numbers. At 40-digit precision the front end displayed 0. × 10⁻³⁷. For histories of 60, 120 and 240 quarters, the median wall times over five calls after a warm-up were 0.0003422, 0.0006996 and 0.001373 seconds respectively on the measured Windows system. These times depend on the machine and session.
