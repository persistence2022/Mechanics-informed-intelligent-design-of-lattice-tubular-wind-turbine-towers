# Mechanics-informed intelligent design of lattice-tubular wind turbine towers

## Reproduce the design decisions

Use MATLAB R2024b in the directory containing replay_decisions.m. Run the following commands separately.

    results = replay_decisions();
    updated = replay_decisions("UpdatedARD",83001);
    frozen = replay_decisions("FrozenARD",83001);

The first call reconstructs the loss at 1,800 query-equivalent seconds, normalized loss area through 2,700 seconds, capped queries to first feasibility and first optimum, and the minimum query count for certification. The two catalogues contain 768 and 192 search candidates. Five policies share the same initial designs within each of twenty seeds per catalogue. Each pointwise interval uses 2,000 paired bootstrap samples. A missed event receives the 120-query cap. Return indicators in the discovery table distinguish a miss from an event at that cap.

The optional arguments also repeat candidate selection in both pools for one policy and seed. Valid policies are Mass, Random, FrozenARD, UpdatedARD and UpdatedGeometry. Seeds run from 83001 through 83020. Each new fit incurs local computing time. The published cost comparisons use recorded times and the corresponding completed queries.

## Data

Results/DecisionData contains two compact numerical datasets. C holds the candidate descriptors, membership masks, masses in kilograms, input checks and stage cost estimates. S holds the derived constraint ratios and measured stage costs for the replay evaluator. The selector observes only the evaluated prefix. P holds selection and evaluation parameters. H supplies the historical sequences of candidate indices and cumulative query-equivalent seconds.

Results/Certification identifies the input-admissible designs lighter than the optimum, the required query set and the count after accounting for initialization. Results/Discovery reports seed-level outcomes and paired estimates. Design membership and numerical responses refer to finite-element models.

## Scope of the source files

The public distribution includes the decision datasets, analysis code and structural modeling routines. The independent replay above uses only these derived data. The full finite-element workflow in run_study.m also requires the original load workbook, load-dependent inputs, supporting records and run configuration supplied separately for editorial review. The original load measurements and source actions are excluded from the public distribution.
