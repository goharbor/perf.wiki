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
| Hosts | 4 * AMD EPYC 7402P 24-Core Processor / 64GB |
| Kubernetes |  1 * master , 3 * worker (v1.23.6) |
| Harbor | https://github.com/goharbor/harbor-helm (standard deploy) |
| Storage | https://github.com/openebs/dynamic-nfs-provisioner |

# Report

## Small Size

_Concurrency 500_

### Harbor Performance Testing Report


| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 66.24ms | 10.16ms | 39.08ms | 157.48ms | 141.65ms | 145.7ms | 100% | 2978.20/s |
| get-artifact-by-tag | 63.63ms | 8.15ms | 45.64ms | 216.01ms | 137.87ms | 145.15ms | 100% | 2783.76/s |
| get-catalog | 1.46s | 170.27ms | 1.04s | 3.5s | 3.17s | 3.41s | 100% | 284.71/s |
| get-project | 109.63ms | 8.36ms | 87.15ms | 306.8ms | 232.66ms | 277.32ms | 100% | 3046.40/s |
| get-repository | 68.94ms | 4.03ms | 52.53ms | 150.41ms | 145.14ms | 147.79ms | 100% | 5268.85/s |
| get-v2 | 50.72ms | 1.94ms | 26.11ms | 178.59ms | 136.54ms | 150.48ms | 100% | 5530.60/s |
| list-artifact-tags | 131.24ms | 11.72ms | 126.85ms | 392.39ms | 265.42ms | 309.86ms | 100% | 2499.25/s |
| list-artifacts | 907.07ms | 290.71ms | 930.59ms | 1.76s | 1.25s | 1.28s | 100% | 512.60/s |
| list-audit-logs | 68.47ms | 10.33ms | 38.34ms | 146.05ms | 137.78ms | 141.63ms | 100% | 6180.82/s |
| list-project-logs | 62.84ms | 3.97ms | 37.47ms | 147.61ms | 135.71ms | 138.48ms | 100% | 6648.78/s |
| list-project-members | 72.53ms | 5.15ms | 45.25ms | 168.12ms | 146.15ms | 150.15ms | 100% | 5608.63/s |
| list-projects | 411.68ms | 26.73ms | 222.14ms | 1.07s | 943.84ms | 1.02s | 100% | 907.33/s |
| list-quotas | 303.26ms | 178.44ms | 284.34ms | 417.55ms | 380.98ms | 393.69ms | 100% | 1359.95/s |
| list-repositories | 177.48ms | 10.86ms | 135.78ms | 485.38ms | 437.57ms | 462.84ms | 100% | 2043.91/s |
| list-users | 67.02ms | 9.54ms | 36.57ms | 145.23ms | 139.75ms | 141.93ms | 100% | 6124.62/s |
| pull-artifacts-from-different-projects | 3.41s | 341.61ms | 3.03s | 9.35s | 6.22s | 7.19s | 100% | 18.16/s |
| pull-artifacts-from-same-project | 30.1s | 311.68ms | 26.47s | 77.97s | 63.67s | 70.83s | 100% | 12.73/s |
| push-artifacts-to-different-projects | 6.37s | 1.12s | 5.6s | 12.93s | 10.57s | 11.2s | 100% | 14.97/s |
| push-artifacts-to-same-projects | 34.03s | 5.5s | 31.39s | 71.84s | 56.92s | 65.43s | 100% | 7.95/s |
| search-users | 78.09ms | 11.26ms | 51.08ms | 163.84ms | 156.11ms | 159.62ms | 100% | 5820.58/s |



## Medium Size

_Concurrency 500_

### Harbor Performance Testing Report


| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 95.3ms | 13.84ms | 64.43ms | 200.69ms | 191.74ms | 195.2ms | 100% | 2707.28/s |
| get-artifact-by-tag | 118.44ms | 4.65ms | 107.35ms | 352.66ms | 288.9ms | 321.98ms | 100% | 2223.48/s |
| get-catalog | 22.46s | 5.85s | 21.78s | 26.81s | 26.5s | 26.68s | 100% | 20.78/s |
| get-project | 206.7ms | 12.45ms | 124.75ms | 721.16ms | 474.83ms | 520.45ms | 100% | 1306.19/s |
| get-repository | 86.58ms | 13.45ms | 57.62ms | 184.5ms | 169.8ms | 176.04ms | 100% | 4012.52/s |
| get-v2 | 62.34ms | 13.65ms | 51.82ms | 196.16ms | 112.78ms | 116.56ms | 100% | 4997.92/s |
| list-artifact-tags | 175.34ms | 18.51ms | 152.8ms | 434.63ms | 390.69ms | 413.83ms | 100% | 2208.67/s |
| list-artifacts | 1.67s | 407.57ms | 1.79s | 2.8s | 2.44s | 2.49s | 100% | 276.27/s |
| list-audit-logs | 64.33ms | 3.04ms | 43.78ms | 147.13ms | 137.75ms | 140.47ms | 100% | 6229.00/s |
| list-project-logs | 86.62ms | 5.89ms | 90.27ms | 255.28ms | 164.97ms | 179.39ms | 100% | 3787.91/s |
| list-project-members | 70.8ms | 5.89ms | 47.74ms | 182.8ms | 145.77ms | 150.06ms | 100% | 5373.72/s |
| list-projects | 913.18ms | 23.68ms | 903.18ms | 2.29s | 1.54s | 1.72s | 100% | 420.47/s |
| list-quotas | 306.73ms | 88.02ms | 281.5ms | 417.36ms | 397.88ms | 413.28ms | 100% | 1376.23/s |
| list-repositories | 267.12ms | 20.98ms | 168.35ms | 707.32ms | 665.42ms | 688.61ms | 100% | 1406.79/s |
| list-users | 65.46ms | 3.32ms | 37.12ms | 144.56ms | 135.61ms | 139.01ms | 100% | 6399.15/s |
| pull-artifacts-from-different-projects | 3.36s | 392.97ms | 3.04s | 9.22s | 5.99s | 6.84s | 100% | 7.56/s |
| pull-artifacts-from-same-project | 31.76s | 303.34ms | 28.92s | 82.99s | 66.77s | 74.15s | 100% | 11.96/s |
| push-artifacts-to-different-projects | 12.85s | 6.23s | 12.31s | 24.42s | 18.13s | 18.54s | 100% | 7.89/s |
| push-artifacts-to-same-projects | 36.12s | 6.6s | 33.24s | 78.37s | 57.77s | 66.61s | 100% | 5.55/s |
| search-users | 67.96ms | 3.67ms | 32.2ms | 311.37ms | 141.13ms | 144.91ms | 100% | 3159.38/s |


## Attachments

- [v2.13.0-small.zip](https://github.com/user-attachments/files/19776913/v2.13.0-small.zip)
- [v2.13.0-medium.zip](https://github.com/user-attachments/files/19776922/v2.13.0-medium.zip)






