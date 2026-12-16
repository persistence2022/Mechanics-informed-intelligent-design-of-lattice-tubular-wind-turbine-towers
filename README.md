# Mechanics-informed intelligent design of lattice-tubular wind turbine towers

## Design selection from derived responses

Open MATLAB R2024b in the directory containing replay_decisions.m. These analyses require no original load data. Each entry point locates the supporting code relative to its own file.

    estimates = replay_decisions();
    updated = replay_decisions("UpdatedARD",83001);
    frozen = replay_decisions("FrozenARD",83001);

The first call gives the paired loss at 1,800 query-equivalent seconds, mean loss area through 2,700 seconds, query indices of the first feasible and optimal designs and the minimum query count for certification. The two pools contain 768 and 192 designs. Five policies share the same twelve initial designs within each of twenty seeds per pool. Each pointwise interval uses 2,000 paired bootstrap samples. A missed event is assigned the cap and has a separate return indicator.

Optional arguments also repeat selection for a policy and seed in both pools. Valid names are Mass, Random, FrozenARD, UpdatedARD and UpdatedGeometry. The following command refits and reselects all 200 trajectories for seeds 83001 through 83020. The reference costs are the measured cumulative times associated with each published trajectory. New fitting times depend on the computer.

    runs = rerun_selections();

## Plate comparisons and paired experiments

Run the following commands from the same directory. The destination for each call must be new. Retain the supplied results for comparison. One seed can be passed in place of a range to inspect individual trajectories.

    out = tempname;
    mkdir(out);
    [candidates,groups,orders] = decision_tables(fullfile(out,'MatchedDesign'));
    [info,infoEffects,infoSteps] = study_information(fullfile(out,'Information'),84001:84064,"information");
    [rank,rankEffects,rankSteps] = study_information(fullfile(out,'Ranking'),85001:85064,"crossed");
    [caps,capEffects,capSteps] = study_certificates(fullfile(out,'CertificatePolicy'),86001:86064);

MatchedDesign contains the central and cover ratios, maximum of other applicable checks, mass in kilograms and outcomes for 1,344 designs. The 336 paired groups use the unit rotational multiplier. B10 strengthens the central plate, B01 the covers and B11 both. The perturbation comparison uses the actual B11 ratios. The fixed test families enter these structural comparisons but supply no training data to the searches.

Information varies the responses used for model fitting after initialization. Complete retains only designs that reached the last stage. Earlier additionally retains stages strictly preceding early rejection. UpdatedARD learns from all observed applicable responses. Ranking crosses the three choices with two rankings. CertificatePolicy compares mass order and the same two rankings with and without a restriction to the lightest active designs that fit the remaining query budget. Caps of 214 and 65 equal the required counts for the known optima plus twelve initial slots. All three experiments use separate sets of 64 paired starts per pool and 10,000 paired resamples per contrast. The intervals describe variability over starts on the fixed catalogues.

## Data and units

Results/DecisionData contains the numerical inputs. C describes designs, membership, mass, eligibility and stage cost estimates. S holds the computed check ratios and stage costs. P contains search parameters. H contains the candidate indices and cumulative costs of the twenty-start comparisons. Evaluation reveals only the requested candidate and the responses through its stopping stage. The complete response table supplies reference outcomes to the scoring functions.

Results/Discovery and Results/Certification summarize first events and mandatory candidates for the twenty-start comparisons. Each order.csv lists one trajectory per row. Indices are one-based and refer to the Index column within the appropriate candidate set. The original pool preserves its indices in the combined original catalogue. Cumulative_s is in seconds. FirstFeasible and FirstOptimum are capped query indices. Queries counts the completed evaluations. Certified is one when the incumbent and every required rejection have been verified. QueryArea is mean loss before each query with terminal loss carried forward to the cap. It is dimensionless. The contrasts are differences in the original metric units. Table S69 multiplies area differences by 100 to express percentage points.

## Independent arithmetic

From the same directory, use a standard Python interpreter with assertions enabled. Both scripts use the standard library. The first evaluates the contrasts from candidate tables and query orders. The second enumerates lists with one to eight distinct mass ranks, all nonempty feasible subsets and the choices allowed by the mass prefix.

    python -B recalculate_outcomes.py
    python -B check_prefix.py

Tables 6 and 7 use CertificatePolicy and Ranking. Table S62 and Figure S10 use MatchedDesign. Tables S63 to S66 and Figure S11 use Information and Ranking. Tables S67 to S69 and Figure S12 use CertificatePolicy.

## Source scope

The public distribution contains code and selected derived data. A full structural calculation with run_study.m also requires the original load workbook, model inputs, supporting records and configuration supplied separately for confidential review. The original load workbook and load-dependent model files are excluded from the public distribution. See Dependencies_and_Third_Party_Notices.txt for the software environment and third-party notices.
