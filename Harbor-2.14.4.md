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
| get-artifact-by-digest | 112.3ms | 19.19ms | 103.09ms | 239.81ms | 205.7ms | 212.23ms | 100% | 2962.28/s |
| get-artifact-by-tag | 122.68ms | 35.19ms | 103.33ms | 251.93ms | 219.96ms | 228.48ms | 100% | 3105.41/s |
| get-catalog | 802.04ms | 47.22ms | 578.23ms | 2.02s | 1.79s | 1.89s | 100% | 491.18/s |
| get-project | 110.07ms | 18.01ms | 95.35ms | 240.48ms | 210.05ms | 219.64ms | 100% | 3645.74/s |
| get-repository | 88.6ms | 13.98ms | 77.89ms | 196.24ms | 162.16ms | 171.94ms | 100% | 3897.50/s |
| get-v2 | 95.58ms | 7.56ms | 57.57ms | 1.03s | 172.71ms | 182.22ms | 100% | 927.23/s |
| list-artifact-tags | 89.27ms | 14.06ms | 74.53ms | 201.42ms | 164.01ms | 172.54ms | 100% | 4329.04/s |
| list-artifacts | 443.98ms | 190.22ms | 412.6ms | 915.07ms | 670.74ms | 729.69ms | 100% | 966.47/s |
| list-audit-logs | 100.37ms | 8.97ms | 93.04ms | 219.35ms | 195.66ms | 202.47ms | 100% | 4080.88/s |
| list-project-logs | 101.99ms | 8.15ms | 83.83ms | 249.43ms | 209.41ms | 224.09ms | 100% | 3861.94/s |
| list-project-members | 108.12ms | 12.79ms | 85.17ms | 249.77ms | 216.8ms | 228.09ms | 100% | 3608.13/s |
| list-projects | 393.16ms | 51.31ms | 360.81ms | 922.37ms | 631.63ms | 764.09ms | 100% | 1046.20/s |
| list-quotas | 311.3ms | 161.13ms | 273.16ms | 450.61ms | 408.71ms | 424.96ms | 100% | 1326.81/s |
| list-repositories | 183.04ms | 13.83ms | 170.93ms | 457.4ms | 376.25ms | 400.8ms | 100% | 2151.29/s |
| list-users | 121.72ms | 44.82ms | 119.39ms | 245.84ms | 191.65ms | 195.97ms | 100% | 2987.49/s |
| pull-artifacts-from-different-projects | 5.86s | 814.49ms | 4.97s | 14.14s | 11.27s | 12.29s | 100% | 19.25/s |
| pull-artifacts-from-same-project | 27.67s | 697.18ms | 24.33s | 72.37s | 57.15s | 64.18s | 100% | 13.71/s |
| push-artifacts-to-different-projects | 11.78s | 3.56s | 11.46s | 23.37s | 17.09s | 18.71s | 100% | 17.34/s |
| push-artifacts-to-same-projects | 11.82s | 3.76s | 11.62s | 21.49s | 17.01s | 18.52s | 100% | 17.63/s |
| search-users | 280.06ms | 16.5ms | 175.12ms | 1.21s | 1.18s | 1.19s | 100% | 807.68/s |




## Medium Size

_Concurrency 500_

### Harbor Performance Testing Report


| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 117.56ms | 23.89ms | 100.33ms | 256.06ms | 210.48ms | 222.18ms | 100% | 2650.75/s |
| get-artifact-by-tag | 161.55ms | 37.81ms | 144.41ms | 320.04ms | 283.65ms | 299.75ms | 100% | 2482.75/s |
| get-catalog | 6.42s | 3.02s | 6.33s | 11.56s | 8.13s | 8.99s | 100% | 70.56/s |
| get-project | 122.76ms | 16.94ms | 107.1ms | 268.98ms | 229.33ms | 236.72ms | 100% | 3282.17/s |
| get-repository | 88.38ms | 9.85ms | 80.56ms | 182.5ms | 166.62ms | 173.11ms | 100% | 4200.19/s |
| get-v2 | 87.78ms | 9.46ms | 73.13ms | 200.42ms | 168.77ms | 174.37ms | 100% | 4756.26/s |
| list-artifact-tags | 144.44ms | 19.72ms | 146.64ms | 346.27ms | 263.99ms | 304.72ms | 100% | 2803.18/s |
| list-artifacts | 714.59ms | 242.65ms | 631.36ms | 1.39s | 1.09s | 1.15s | 100% | 607.70/s |
| list-audit-logs | 106.71ms | 21.28ms | 106.33ms | 221.81ms | 171.51ms | 181.43ms | 100% | 3618.26/s |
| list-project-logs | 102.13ms | 8.97ms | 87.34ms | 246.79ms | 201.59ms | 221.71ms | 100% | 3778.70/s |
| list-project-members | 100.99ms | 18.35ms | 74.35ms | 241.78ms | 193.46ms | 205.94ms | 100% | 3788.25/s |
| list-projects | 694.7ms | 67.31ms | 577.99ms | 1.65s | 1.36s | 1.5s | 100% | 591.64/s |
| list-quotas | 339.13ms | 73.99ms | 277.06ms | 497.96ms | 467.42ms | 479.12ms | 100% | 1247.36/s |
| list-repositories | 250.1ms | 25.89ms | 227.71ms | 598.2ms | 514.04ms | 547.38ms | 100% | 1602.06/s |
| list-users | 203.81ms | 26.37ms | 181.5ms | 444.69ms | 393.05ms | 415.25ms | 100% | 2105.10/s |
| pull-artifacts-from-different-projects | 5.73s | 819.42ms | 4.95s | 13.68s | 10.41s | 11.9s | 100% | 9.78/s |
| pull-artifacts-from-same-project | 28.76s | 232.61ms | 24.42s | 73.48s | 61.21s | 67.99s | 100% | 13.33/s |
| push-artifacts-to-different-projects | 11.19s | 4.48s | 10.64s | 22.12s | 16.37s | 17.35s | 100% | 12.51/s |
| push-artifacts-to-same-projects | 11.63s | 3.43s | 11.49s | 21.77s | 16.52s | 18.05s | 100% | 12.37/s |
| search-users | 372.95ms | 11.04ms | 89.68ms | 1.35s | 1.21s | 1.23s | 100% | 729.82/s |



## Attachments

* [harbor-v2.14.4-small.zip](https://github.com/user-attachments/files/34472429/harbor-v2.14.4-small.zip)
* [harbor-v2.14.4-medium.zip](https://github.com/user-attachments/files/34472427/harbor-v2.14.4-medium.zip)






