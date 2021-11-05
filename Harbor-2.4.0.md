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
| Audit logs count  | 100000  | 200000  |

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
| get-catalog | 5.96s | 316.33ms | 5.5s | 12.25s | 10.67s | 11.36s | 100% | 78.30/s |
| get-v2 | 338.85ms | 1.48ms | 38.12ms | 1.27s | 1.15s | 1.16s | 100% | 747.42/s |
| list-artifact-tags | 1.2s | 299.75ms | 1.04s | 2.56s | 2.13s | 2.33s | 100% | 376.10/s |
| list-artifacts | 3.81s | 1.19s | 3.69s | 7.79s | 5.42s | 5.82s | 100% | 119.42/s |
| list-audit-logs | 4.01s | 665.83ms | 3.67s | 8.84s | 7.08s | 7.76s | 100% | 110.36/s |
| list-project-logs | 1.91s | 140.95ms | 1.7s | 4.2s | 3.91s | 4.06s | 100% | 234.56/s |
| list-project-members | 538.41ms | 54.93ms | 453.93ms | 1.61s | 988.24ms | 1.05s | 100% | 473.02/s |
| list-projects | 4.52s | 987.52ms | 4.22s | 9.98s | 6.95s | 7.21s | 100% | 97.77/s |
| list-quotas | 633.55ms | 193.55ms | 445.03ms | 1.26s | 1.22s | 1.22s | 100% | 614.35/s |
| list-repositories | 784.32ms | 51.85ms | 682.88ms | 2.31s | 1.45s | 1.53s | 100% | 426.98/s |
| list-users | 529.74ms | 33.51ms | 298.18ms | 1.33s | 1.26s | 1.28s | 100% | 735.46/s |
| pull-artifacts-from-different-projects | 8.1s | 1.09s | 6.88s | 19.28s | 15.39s | 17.03s | 100% | 5.01/s |
| pull-artifacts-from-same-project | 29.49s | 246.6ms | 26.32s | 78.55s | 60.98s | 68.26s | 100% | 12.32/s |
| push-artifacts-to-different-projects | 15.25s | 2.63s | 14.8s | 32.11s | 22.08s | 26.41s | 100% | 1.00/s |
| push-artifacts-to-same-projects | 58.33s | 2.96s | 52.35s | 139.36s | 105.66s | 121.43s | 100% | 0.92/s |
| search-users | 408.15ms | 42.6ms | 361.08ms | 1.12s | 746.42ms | 834.01ms | 100% | 886.79/s |