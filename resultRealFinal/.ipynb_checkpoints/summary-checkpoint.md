# DOPLER encoding evaluation: summary

Generated from `cells.csv` and `runs.csv`. Numbers for the result boxes of Section 6.

Operations recorded: {CRASH=2, ERROR=51, OK=1061, TIMEOUT=2}

Run configuration: Intel(R) Xeon(R) Gold 6258R CPU @ 2.70GHz; 112 cores; 251 GB RAM; Linux 6.18.59-1-lts; Java 21.0.10; timeout 28800 s per repetition, 5 repetitions after 1 warm-up.

- Expressiveness: SMT (cvc5) encodes 61 of 62 real models (1 rejected, 0 timeout/crash).
- Expressiveness: SMT (Z3) encodes 61 of 62 real models (1 rejected, 0 timeout/crash).
- Expressiveness: ILP (CBC) encodes 57 of 62 real models (5 rejected, 0 timeout/crash).
- Expressiveness: ILP (SCIP) encodes 57 of 62 real models (5 rejected, 0 timeout/crash).
- Expressiveness: CSP (CP-SAT) encodes 57 of 62 real models (5 rejected, 0 timeout/crash).
- Expressiveness: SMT with clones (Z3) encodes 62 of 62 real models (0 rejected, 0 timeout/crash).
- Agreement with SMT (cvc5) on real models: SMT (Z3) satisfiability 61/61, anomalies 61/61 (0 differ only in the value of a forced number).
- Agreement with SMT (cvc5) on real models: ILP (CBC) satisfiability 57/57, anomalies 57/57 (0 differ only in the value of a forced number).
- Agreement with SMT (cvc5) on real models: ILP (SCIP) satisfiability 57/57, anomalies 57/57 (0 differ only in the value of a forced number).
- Agreement with SMT (cvc5) on real models: CSP (CP-SAT) satisfiability 57/57, anomalies 57/57 (0 differ only in the value of a forced number).
- Agreement with SMT (cvc5) on real models: SMT with clones (Z3) satisfiability 61/61, anomalies 55/57 (0 differ only in the value of a forced number).
- Anomalies in real models (SMT (cvc5)): 61 of 61 analyzed models have anomalies; void 0, dead decisions 3, false-optional decisions 1036, dead values 20, false-optional values 21.
- Anomalies in real models (SMT (Z3)): 61 of 61 analyzed models have anomalies; void 0, dead decisions 3, false-optional decisions 1036, dead values 20, false-optional values 21.
- Anomalies in real models (ILP (CBC)): 57 of 57 analyzed models have anomalies; void 0, dead decisions 2, false-optional decisions 1009, dead values 19, false-optional values 20.
- Anomalies in real models (ILP (SCIP)): 57 of 57 analyzed models have anomalies; void 0, dead decisions 2, false-optional decisions 1009, dead values 19, false-optional values 20.
- Anomalies in real models (CSP (CP-SAT)): 57 of 57 analyzed models have anomalies; void 0, dead decisions 2, false-optional decisions 1009, dead values 19, false-optional values 20.
- Anomalies in real models (SMT with clones (Z3)): 57 of 58 analyzed models have anomalies; void 0, dead decisions 3, false-optional decisions 319, dead values 7, false-optional values 9.
- Real models, SAT, SMT (cvc5): median 10.497 ms, mean 20.471 ms, max 203.060 ms over 61 models; fastest on 4; 0 timeouts, 1 errors.
- Real models, ANOMALIES, SMT (cvc5): median 26.168 ms, mean 693.397 ms, max 22479.099 ms over 61 models; fastest on 39; 0 timeouts, 1 errors.
- Real models, SAT, SMT (Z3): median 17.129 ms, mean 21.821 ms, max 106.039 ms over 61 models; fastest on 0; 0 timeouts, 1 errors.
- Real models, ANOMALIES, SMT (Z3): median 25.671 ms, mean 2119.217 ms, max 104101.390 ms over 61 models; fastest on 20; 0 timeouts, 1 errors.
- Real models, SAT, ILP (CBC): median 5.016 ms, mean 12.880 ms, max 207.363 ms over 57 models; fastest on 41; 0 timeouts, 5 errors.
- Real models, ANOMALIES, ILP (CBC): median 100.842 ms, mean 12129.324 ms, max 435288.229 ms over 57 models; fastest on 0; 0 timeouts, 5 errors.
- Real models, SAT, ILP (SCIP): median 6.404 ms, mean 12.609 ms, max 116.154 ms over 57 models; fastest on 5; 0 timeouts, 5 errors.
- Real models, ANOMALIES, ILP (SCIP): median 99.495 ms, mean 5073.047 ms, max 181556.189 ms over 57 models; fastest on 2; 0 timeouts, 5 errors.
- Real models, SAT, CSP (CP-SAT): median 9.105 ms, mean 10.847 ms, max 39.436 ms over 57 models; fastest on 11; 0 timeouts, 5 errors.
- Real models, ANOMALIES, CSP (CP-SAT): median 248.274 ms, mean 2659.567 ms, max 66830.142 ms over 57 models; fastest on 0; 0 timeouts, 5 errors.
- Real models, SAT, SMT with clones (Z3): median 19.764 ms, mean 1185.875 ms, max 42051.629 ms over 62 models; fastest on 1; 0 timeouts, 0 errors.
- Real models, ANOMALIES, SMT with clones (Z3): median 960.975 ms, mean 22166.734 ms, max 889026.137 ms over 58 models; fastest on 1; 2 timeouts, 2 errors.

## Crashed workers (logs in logs/)

- real Ubuntu_14_10 SEAA_Z3 ANOMALIES: exit code 137; 
- real eShopFeatureIDE SEAA_Z3 ANOMALIES: exit code 137; 
