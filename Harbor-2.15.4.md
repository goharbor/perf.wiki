# Data Size Definition

| Resource  | **Small**  | **Medium**  |
|---|---|---|
| Projects count  |  100 | 200  |
| Repositories count(per project)  | 100  | 200  |
| Artifacts count(per repository)  |  10 | 20  |
| Artifacts total | 100000  | 800000  |
| Artifact tags count(per artifact)  | 5  | 10  |
| Users count  | 100  | 200  |
| Project members count  | 10  | 20  |
| Audit logs count  | 500000+  | 5000000+ |

# Environment

| Type | Description |
| -- | -- |
| Hosts | m8a.4xlarge (worker nodes in AWS) |
| Kubernetes |  1 * master , 3 * worker (v1.37) |
| Harbor | https://github.com/goharbor/harbor-helm (standard deploy) |
| Storage | AWS EBS|

# Report

## Small Size

_Concurrency 500_

### Harbor Performance Testing Report


## Small Size

| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 2.55s | 804.14ms | 2.52s | 5.23s | 3.44s | 3.98s | 100% | 177.03/s |
| get-artifact-by-tag | 2.58s | 626.56ms | 2.54s | 4.92s | 3.55s | 4.23s | 100% | 177.75/s |
| get-catalog | 3.62s | 303.02ms | 3.41s | 7.96s | 6.85s | 7.12s | 100% | 125.36/s |
| get-project | 2.57s | 698.84ms | 2.52s | 4.84s | 3.46s | 4s | 100% | 182.73/s |
| get-repository | 2.55s | 798.8ms | 2.54s | 4.74s | 3.02s | 3.51s | 100% | 180.48/s |
| get-v2 | 79.38ms | 12.24ms | 74.15ms | 193.15ms | 139.34ms | 145.16ms | 100% | 5105.29/s |
| list-artifact-tags | 2.61s | 678.21ms | 2.58s | 5s | 4.02s | 4.32s | 100% | 186.23/s |
| list-artifacts | 3.27s | 446.42ms | 3.28s | 6.16s | 4.85s | 5.23s | 100% | 149.48/s |
| list-audit-logs | 2.2s | 665.89ms | 2.19s | 3.92s | 3.24s | 3.51s | 100% | 184.85/s |
| list-project-logs | 2.54s | 640.11ms | 2.49s | 4.85s | 3.18s | 3.62s | 100% | 185.44/s |
| list-project-members | 2.54s | 780.59ms | 2.45s | 4.94s | 3.32s | 3.97s | 100% | 184.26/s |
| list-projects | 2.97s | 719.68ms | 2.88s | 5.88s | 4.59s | 4.91s | 100% | 159.66/s |
| list-quotas | 2.78s | 415.4ms | 2.72s | 5.26s | 3.69s | 3.84s | 100% | 170.92/s |
| list-repositories | 2.65s | 700.27ms | 2.63s | 5.24s | 4.3s | 4.52s | 100% | 180.97/s |
| list-users | 2.5s | 748.36ms | 2.44s | 4.85s | 3.06s | 3.38s | 100% | 186.17/s |
| pull-artifacts-from-different-projects | 7.07s | 1.06s | 6.5s | 16.74s | 13.75s | 14.85s | 100% | 15.17/s |
| pull-artifacts-from-same-project | 29.94s | 644.25ms | 26.69s | 74.71s | 61.6s | 67.91s | 100% | 13.07/s |
| push-artifacts-to-different-projects | 12.57s | 3.9s | 11.87s | 25.92s | 18.96s | 19.73s | 100% | 8.01/s |
| push-artifacts-to-same-projects | 12.44s | 2.71s | 11.48s | 19.54s | 17.66s | 18.06s | 100% | 7.91/s |
| search-users | 2.49s | 330.8ms | 2.42s | 4.64s | 3.61s | 3.72s | 100% | 184.16/s |



## Medium Size

_Concurrency 500_

### Harbor Performance Testing Report


| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 2.73s | 948.68ms | 2.68s | 5.26s | 3.53s | 3.91s | 100% | 166.47/s |
| get-artifact-by-tag | 2.7s | 767.87ms | 2.7s | 5.41s | 4.05s | 4.57s | 100% | 166.82/s |
| get-catalog | 5.87s | 996.6ms | 5.63s | 11.99s | 8.66s | 9.03s | 100% | 75.97/s |
| get-project | 2.6s | 651.34ms | 2.57s | 4.92s | 3.36s | 3.67s | 100% | 181.50/s |
| get-repository | 2.5s | 356.73ms | 2.47s | 4.81s | 3.2s | 3.7s | 100% | 180.93/s |
| get-v2 | 83.84ms | 11.57ms | 80.33ms | 186.17ms | 159.2ms | 173.8ms | 100% | 5290.61/s |
| list-artifact-tags | 2.68s | 362.01ms | 2.68s | 5.17s | 4.07s | 4.46s | 100% | 183.18/s |
| list-artifacts | 3.11s | 433.03ms | 3.07s | 5.94s | 5.23s | 5.55s | 100% | 155.50/s |
| list-audit-logs | 2.48s | 1.19s | 2.45s | 4.55s | 3.34s | 3.58s | 100% | 182.43/s |
| list-project-logs | 2.56s | 779.61ms | 2.58s | 5.22s | 3.34s | 4.14s | 100% | 184.46/s |
| list-project-members | 2.67s | 770.65ms | 2.64s | 5.09s | 3.64s | 4.34s | 100% | 176.90/s |
| list-projects | 3.08s | 510.64ms | 3s | 6.46s | 4.61s | 5.14s | 100% | 151.52/s |
| list-quotas | 2.92s | 216.69ms | 2.83s | 5.63s | 4.15s | 4.24s | 100% | 163.72/s |
| list-repositories | 2.63s | 730.78ms | 2.63s | 5.19s | 4.07s | 4.42s | 100% | 183.24/s |
| list-users | 2.49s | 562.66ms | 2.43s | 4.81s | 3.45s | 3.9s | 100% | 182.27/s |
| pull-artifacts-from-different-projects | 7.1s | 1.82s | 6.92s | 16.11s | 12.38s | 14.66s | 100% | 7.46/s |
| pull-artifacts-from-same-project | 30.23s | 299.44ms | 27.15s | 76.33s | 61.83s | 69.04s | 100% | 12.97/s |
| push-artifacts-to-different-projects | 12.57s | 3.79s | 12.21s | 23.81s | 17.31s | 18.49s | 100% | 6.21/s |
| push-artifacts-to-same-projects | 11.91s | 3.39s | 10.82s | 22.57s | 19.55s | 20.71s | 100% | 6.09/s |
| search-users | 2.47s | 211.37ms | 2.43s | 4.78s | 3.11s | 3.66s | 100% | 186.45/s |



## Attachments

* [harbor-v2.15.4-small.zip](https://github.com/user-attachments/files/34472603/harbor-v2.15.4-small.zip)
* [harbor-v2.15.4-medium.zip](https://github.com/user-attachments/files/34472605/harbor-v2.15.4-medium.zip)






