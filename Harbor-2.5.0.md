# Data Size Definition

| Resource  | **Small**  | **Medium**  |
|---|---|---|
| Projects count  |  100 | 200  |
| Repositories count(per project)  | 100  | 200  |
| Artifacts count(per repository)  |  10 | 20  |
| Artifact vulnerabilities(per artifact)  | 100  | 200  |
| Artifact tags count(per artifact)  | 5  | 10  |
| Users count  | 100  | 200  |
| Project members count  | 10  | 20  |
| Audit logs count  | 500000+  | 5000000+ |

# Environment

## CPU & Memory

| CPU | Memory |
| --- | ------ |
| 16C |   16G  |

# Report

## Small Size

_Concurrency 500_

| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 879.98ms | 70.34ms | 723.51ms | 2.06s | 1.78s | 1.92s | 100% | 389.78/s |
| get-artifact-by-tag | 540.49ms | 47.17ms | 499.27ms | 1.18s | 1.02s | 1.09s | 100% | 724.31/s |
| get-catalog | 4.96s | 167.24ms | 4.89s | 9.65s | 7.89s | 8.71s | 100% | 88.95/s |
| get-project | 887.61ms | 36.1ms | 824.97ms | 1.82s | 1.61s | 1.75s | 100% | 510.81/s |
| get-repository | 411.85ms | 18.91ms | 379.2ms | 1.71s | 695.02ms | 788.52ms | 100% | 561.86/s |
| get-v2 | 285.57ms | 1.66ms | 75.76ms | 1.09s | 1.03s | 1.04s | 100% | 900.70/s |
| list-artifact-tags | 1.31s | 124.16ms | 1.18s | 2.75s | 2.32s | 2.54s | 100% | 350.47/s |
| list-artifacts | 4.31s | 1.3s | 4.09s | 9.38s | 7.03s | 7.85s | 100% | 105.52/s |
| list-audit-logs | 4.3s | 315.08ms | 3.94s | 9.49s | 7.92s | 8.62s | 100% | 102.23/s |
| list-project-logs | 1.89s | 133.63ms | 1.68s | 4.19s | 3.64s | 3.85s | 100% | 235.74/s |
| list-project-members | 512.95ms | 35.42ms | 436.12ms | 1.49s | 961.66ms | 1.03s | 100% | 656.81/s |
| list-projects | 7.07s | 260.89ms | 6.24s | 14.21s | 13.06s | 13.55s | 100% | 68.11/s |
| list-quotas | 810.55ms | 198.47ms | 569.36ms | 2.03s | 1.9s | 2s | 100% | 470.67/s |
| list-repositories | 643.07ms | 77.89ms | 556.49ms | 1.46s | 1.18s | 1.29s | 100% | 677.82/s |
| list-users | 506.47ms | 23.83ms | 212.34ms | 1.24s | 1.18s | 1.2s | 100% | 787.27/s |
| pull-artifacts-from-different-projects | 6.77s | 863.36ms | 5.76s | 16.45s | 13.05s | 14.58s | 100% | 7.00/s |
| pull-artifacts-from-same-project | 29.13s | 153.96ms | 26.34s | 76.8s | 60.65s | 68.83s | 100% | 12.33/s |
| push-artifacts-to-different-projects | 15.74s | 2.51s | 15.32s | 33.72s | 23.53s | 28.55s | 100% | 1.00/s |
| push-artifacts-to-same-projects | 53.03s | 2.82s | 48.64s | 129.01s | 98.48s | 113.17s | 100% | 0.93/s |
| search-users | 438.29ms | 19.83ms | 396.81ms | 979.02ms | 845.85ms | 880.84ms | 100% | 966.33/s |


## Medium Size

_Concurrency 500_

| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 7.41s | 588.4ms | 7.41s | 12.37s | 9.09s | 9.77s | 100% | 59.03/s |
| get-artifact-by-tag | 485.33ms | 27.69ms | 274.4ms | 1.35s | 1.27s | 1.28s | 100% | 617.90/s |
| get-catalog | 54.2s | 42.51s | 54.01s | 63.47s | 59.22s | 59.57s | 100% | 8.96/s |
| get-project | 995.51ms | 42.72ms | 876.18ms | 2.14s | 1.87s | 1.95s | 100% | 416.14/s |
| get-repository | 427.97ms | 38.27ms | 401.56ms | 1.46s | 727.13ms | 831.92ms | 100% | 628.19/s |
| get-v2 | 214.05ms | 1.74ms | 81.83ms | 841.95ms | 590.75ms | 797.54ms | 100% | 1183.19/s |
| list-artifact-tags | 2.48s | 81.63ms | 2.69s | 4.46s | 3.69s | 3.82s | 100% | 180.81/s |
| list-artifacts | 25.54s | 5.93s | 23.57s | 55.79s | 42.65s | 46.64s | 100% | 17.46/s |
| list-audit-logs | 57.43s | 14.11s | 60.1s | 61.21s | 61.17s | 61.19s | 13.5% | 8.06/s |
| list-project-logs | 59.25s | 21.25s | 60.25s | 60.95s | 60.73s | 60.9s | 9.3% | 8.24/s |
| list-project-members | 29.22s | 1.04s | 27.17s | 60.99s | 56.82s | 58.91s | 97.6% | 16.03/s |
| list-projects | 17.06s | 2.24s | 16.11s | 38.57s | 25.36s | 29.12s | 100% | 24.43/s |
| list-quotas | 1.25s | 227.71ms | 1.08s | 2.45s | 2.15s | 2.38s | 100% | 304.16/s |
| list-repositories | 1.86s | 558.23ms | 1.71s | 3.85s | 2.99s | 3.28s | 100% | 224.19/s |
| list-users | 646.01ms | 43.96ms | 420.95ms | 1.87s | 1.29s | 1.38s | 100% | 488.94/s |
| pull-artifacts-from-different-projects | 13.18s | 685.9ms | 10.94s | 33.2s | 26.27s | 29.7s | 100% | 2.69/s |
| pull-artifacts-from-same-project | 32.28s | 237.29ms | 27.89s | 86.38s | 68.1s | 75.95s | 100% | 11.21/s |
| push-artifacts-to-different-projects | 22.77s | 2.76s | 21.6s | 50.65s | 36.66s | 41.78s | 100% | 0.89/s |
| push-artifacts-to-same-projects | 67.36s | 7.13s | 61.59s | 169.5s | 118.63s | 136.02s | 100% | 0.81/s |
| search-users | 421.97ms | 24.36ms | 393.27ms | 1.28s | 749.37ms | 832.48ms | 100% | 767.51/s |