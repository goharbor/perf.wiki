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
| get-artifact-by-digest | 75.95ms | 5.03ms | 50.51ms | 200.66ms | 153.68ms | 159.5ms | 100% | 665.79/s |
| get-artifact-by-tag | 102.89ms | 6.51ms | 94.5ms | 304.32ms | 255.07ms | 286.91ms | 100% | 2760.85/s |
| get-catalog | 1.48s | 173.8ms | 1.06s | 3.55s | 3.31s | 3.45s | 100% | 280.78/s |
| get-project | 83ms | 6.26ms | 48.41ms | 225.37ms | 175.52ms | 210.87ms | 100% | 3966.05/s |
| get-repository | 102.67ms | 12.83ms | 107.78ms | 295ms | 183.37ms | 250.44ms | 100% | 2985.02/s |
| get-v2 | 61.84ms | 3.9ms | 46.87ms | 174.94ms | 135.3ms | 167.18ms | 100% | 5684.50/s |
| list-artifact-tags | 129.28ms | 8.94ms | 89.96ms | 374.88ms | 306.58ms | 345.01ms | 100% | 2620.18/s |
| list-artifacts | 1.3s | 64.35ms | 1.23s | 2.44s | 2.05s | 2.09s | 100% | 358.23/s |
| list-audit-logs | 1.97s | 81.47ms | 1.81s | 4.49s | 3.55s | 4.02s | 100% | 215.51/s |
| list-project-logs | 114.71ms | 5.53ms | 94.83ms | 351.82ms | 243.89ms | 282.87ms | 100% | 2716.04/s |
| list-project-members | 105.52ms | 3.48ms | 109.87ms | 338.1ms | 188.46ms | 244.75ms | 100% | 2897.00/s |
| list-projects | 429.66ms | 28.84ms | 297.13ms | 1.09s | 928.47ms | 1.02s | 100% | 891.03/s |
| list-quotas | 298.72ms | 171.23ms | 277.73ms | 396.51ms | 382.43ms | 391.37ms | 100% | 1422.20/s |
| list-repositories | 174.86ms | 13.7ms | 133.22ms | 498.13ms | 440.34ms | 483.41ms | 100% | 1984.27/s |
| list-users | 47.42ms | 4.84ms | 44.63ms | 142.02ms | 101.44ms | 123.51ms | 100% | 5880.74/s |
| pull-artifacts-from-different-projects | 3.47s | 414.45ms | 3.03s | 8.92s | 6.42s | 7.27s | 100% | 16.92/s |
| pull-artifacts-from-same-project | 30.07s | 233.62ms | 25.38s | 77.38s | 65.4s | 71.1s | 100% | 12.74/s |
| push-artifacts-to-different-projects | 6.5s | 1.94s | 6.15s | 13.59s | 10.47s | 11.51s | 100% | 15.00/s |
| push-artifacts-to-same-projects | 33.6s | 5.6s | 31.2s | 71.22s | 54.7s | 63.79s | 100% | 8.12/s |
| search-users | 57.02ms | 3.4ms | 30.33ms | 136.47ms | 125.48ms | 128.71ms | 100% | 7118.83/s |



## Medium Size

_Concurrency 500_

### Harbor Performance Testing Report


| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 85.15ms | 7.31ms | 54.49ms | 246ms | 159.97ms | 200.22ms | 100% | 646.00/s |
| get-artifact-by-tag | 79.08ms | 5.84ms | 49.39ms | 198.29ms | 162.57ms | 165.3ms | 100% | 3751.46/s |
| get-catalog | 22.13s | 7.67s | 22.12s | 29.55s | 24.15s | 24.59s | 100% | 21.51/s |
| get-project | 124.43ms | 23.71ms | 124.86ms | 323.98ms | 214.69ms | 230.93ms | 100% | 2582.88/s |
| get-repository | 80.12ms | 17.21ms | 59.61ms | 182.59ms | 163.72ms | 169.72ms | 100% | 4064.39/s |
| get-v2 | 60.2ms | 6.72ms | 33.43ms | 181.84ms | 171.64ms | 178.9ms | 100% | 5462.40/s |
| list-artifact-tags | 176.77ms | 26.24ms | 151.74ms | 445.29ms | 367.17ms | 420.57ms | 100% | 2214.90/s |
| list-artifacts | 3.36s | 1.4s | 3.43s | 5s | 4.66s | 4.8s | 100% | 142.38/s |
| list-audit-logs | 225.05s | 7.58s | 222.42s | 500.39s | 434.3s | 463.46s | 100% | 1.98/s |
| list-project-logs | 422.61ms | 16.91ms | 376.19ms | 926.23ms | 798.16ms | 830.18ms | 100% | 1071.26/s |
| list-project-members | 119.11ms | 11.78ms | 122.09ms | 331.07ms | 196.95ms | 228.63ms | 100% | 2951.16/s |
| list-projects | 958.82ms | 39.58ms | 918.44ms | 2.15s | 1.61s | 1.77s | 100% | 419.43/s |
| list-quotas | 337.96ms | 86.93ms | 288.84ms | 476.54ms | 453.06ms | 457.52ms | 100% | 1255.39/s |
| list-repositories | 434.31ms | 36.96ms | 493.35ms | 1.01s | 725.86ms | 752.18ms | 100% | 969.98/s |
| list-users | 86.86ms | 8.08ms | 68.94ms | 243.8ms | 172.25ms | 184.97ms | 100% | 3803.84/s |
| pull-artifacts-from-different-projects | 3.46s | 511.83ms | 3.15s | 8.84s | 5.86s | 6.95s | 100% | 6.98/s |
| pull-artifacts-from-same-project | 30.89s | 305.37ms | 26.34s | 79.92s | 65.09s | 72.62s | 100% | 12.41/s |
| push-artifacts-to-different-projects | 10.09s | 4.09s | 9.59s | 19.52s | 14.27s | 15.4s | 100% | 8.03/s |
| push-artifacts-to-same-projects | 35.91s | 5.49s | 32.87s | 76.79s | 59.65s | 69.21s | 100% | 5.48/s |
| search-users | 124.23ms | 7.85ms | 125.28ms | 349.55ms | 252.29ms | 292.11ms | 100% | 2814.18/s |


## Attachments
- [v2.11.0-small.zip](https://github.com/user-attachments/files/16508916/v2.11.0-small.zip)
- [v2.11.0-medium.zip](https://github.com/user-attachments/files/16508924/v2.11.0-medium.zip)
