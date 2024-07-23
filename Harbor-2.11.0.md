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
| get-artifact-by-digest | 87.76ms | 5.45ms | 85.29ms | 235.53ms | 175.9ms | 216.26ms | 100% | 675.71/s |
| get-artifact-by-tag | 126.48ms | 5.05ms | 118.67ms | 328.89ms | 296.84ms | 315.19ms | 100% | 2691.91/s |
| get-catalog | 1.53s | 180.4ms | 1.25s | 3.56s | 3.11s | 3.42s | 100% | 280.41/s |
| get-project | 81.87ms | 8.02ms | 79.46ms | 232.02ms | 158.63ms | 208.12ms | 100% | 3874.16/s |
| get-repository | 98.1ms | 8.67ms | 89.76ms | 273.55ms | 194.63ms | 231.79ms | 100% | 3271.32/s |
| get-v2 | 35.86ms | 1.97ms | 21.18ms | 118.88ms | 88.83ms | 113.68ms | 100% | 8359.15/s |
| list-artifact-tags | 137.91ms | 10.23ms | 134.04ms | 380.13ms | 257.98ms | 343.93ms | 100% | 2583.80/s |
| list-artifacts | 797.28ms | 184.78ms | 700.16ms | 1.52s | 1.13s | 1.18s | 100% | 587.38/s |
| list-audit-logs | 1.95s | 123.89ms | 1.78s | 4.42s | 3.46s | 3.84s | 100% | 218.76/s |
| list-project-logs | 73.34ms | 4.81ms | 39.62ms | 198.76ms | 147.45ms | 175.2ms | 100% | 4985.79/s |
| list-project-members | 98.7ms | 4.39ms | 101.09ms | 271.96ms | 222.53ms | 251.6ms | 100% | 3649.08/s |
| list-projects | 447.17ms | 24.38ms | 399.28ms | 1.06s | 812.76ms | 891.2ms | 100% | 908.09/s |
| list-quotas | 298.12ms | 171.61ms | 267.78ms | 427.34ms | 389.51ms | 394.43ms | 100% | 1372.44/s |
| list-repositories | 176.28ms | 9.88ms | 118.92ms | 459.04ms | 420.74ms | 441.63ms | 100% | 2157.65/s |
| list-users | 58.7ms | 4.29ms | 21.42ms | 169.13ms | 139.45ms | 150.13ms | 100% | 5328.27/s |
| pull-artifacts-from-different-projects | 3.45s | 403.48ms | 3.07s | 8.94s | 6.42s | 7.27s | 100% | 18.61/s |
| pull-artifacts-from-same-project | 29.63s | 571.18ms | 25.58s | 76.98s | 61.46s | 68.94s | 100% | 12.89/s |
| push-artifacts-to-different-projects | 6.44s | 1.07s | 6.06s | 13.5s | 9.86s | 11.83s | 100% | 16.41/s |
| push-artifacts-to-same-projects | 25.65s | 4.09s | 23.89s | 54.57s | 40.82s | 48.22s | 100% | 9.70/s |
| search-users | 61.78ms | 3.43ms | 36.53ms | 145.58ms | 132.61ms | 135.96ms | 100% | 6440.69/s |


## Medium Size

_Concurrency 500_

### Harbor Performance Testing Report


| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-artifact-by-digest | 273.03ms | 4.75ms | 143.8ms | 759.62ms | 719.43ms | 744.88ms | 100% | 476.10/s |
| get-artifact-by-tag | 70.45ms | 4.38ms | 34.08ms | 178.76ms | 156.26ms | 158.2ms | 100% | 4219.87/s |
| get-catalog | 22.04s | 9.37s | 21.43s | 34.21s | 25.22s | 25.4s | 100% | 21.46/s |
| get-project | 215.51ms | 8.75ms | 118.87ms | 633.16ms | 514.36ms | 586.31ms | 100% | 1450.79/s |
| get-repository | 65.24ms | 5.96ms | 62.69ms | 366.16ms | 134ms | 137.36ms | 100% | 2438.99/s |
| get-v2 | 57.04ms | 4.04ms | 36.18ms | 144.84ms | 136.69ms | 141.32ms | 100% | 6852.87/s |
| list-artifact-tags | 546.34ms | 7.24ms | 506.71ms | 1.22s | 1.06s | 1.14s | 100% | 806.36/s |
| list-artifacts | 7.78s | 2.41s | 7.85s | 16.41s | 10.76s | 11.2s | 100% | 60.91/s |
| list-audit-logs | 253.56s | 7.85s | 253.67s | 566.69s | 495.63s | 525.25s | 100% | 1.74/s |
| list-project-logs | 2.26s | 9.01ms | 2.28s | 4.6s | 4.55s | 4.58s | 100% | 217.05/s |
| list-project-members | 288.97ms | 4.27ms | 214.74ms | 730.22ms | 710.97ms | 720.09ms | 100% | 1366.78/s |
| list-projects | 1.06s | 18.77ms | 1s | 2.42s | 1.84s | 2.04s | 100% | 396.24/s |
| list-quotas | 312.11ms | 84.92ms | 291.7ms | 428.36ms | 408.34ms | 410.82ms | 100% | 1356.68/s |
| list-repositories | 958.99ms | 31.82ms | 1.03s | 1.87s | 1.79s | 1.82s | 100% | 468.49/s |
| list-users | 91.93ms | 4.73ms | 56.04ms | 193.34ms | 180.73ms | 185.62ms | 100% | 4790.70/s |
| pull-artifacts-from-different-projects | 3.5s | 340.57ms | 3.23s | 8.03s | 5.84s | 6.91s | 100% | 7.46/s |
| pull-artifacts-from-same-project | 29.93s | 242.91ms | 26.68s | 77.69s | 62.5s | 69.33s | 100% | 12.75/s |
| push-artifacts-to-different-projects | 25.38s | 13.39s | 25.23s | 46.75s | 32.58s | 35.18s | 100% | 7.30/s |
| push-artifacts-to-same-projects | 25.04s | 11.78s | 24.29s | 48.38s | 35.34s | 39s | 100% | 7.17/s |
| search-users | 75.62ms | 8.56ms | 42.19ms | 161.19ms | 151.61ms | 155.49ms | 100% | 6021.22/s |


## Attachments

- [v2.11.0-small.zip](https://github.com/user-attachments/files/16344934/v2.11.0-small.zip)
- [v2.11.0-medium.zip](https://github.com/user-attachments/files/16344937/v2.11.0-medium.zip)
