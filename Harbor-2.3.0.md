## Hardware

### CPU & Memory

|    CPU      |    Memory   | 
| ----------- | ----------- | 
|    16C      |    32GB     |

### Disk IO

```bash
Random Read/Write IOPS: 60.4k/55.0k. BW: 5586MiB/s / 1256MiB/s
Average Latency (usec) Read/Write: 134.12/138.62
Sequential Read/Write: 11.8GiB/s / 1015MiB/s
Mixed Random Read/Write IOPS: 41.7k/13.0k
```           

## Reports

### Harbor v2.3.0

#### 300 concurrency

| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-catalog | 3.25s | 0.18ms | 2.97s | 6.31s | 5.21s | 5.44s | 100% | 84.33/s |
| list-artifact-tags | 582.4ms | 0.24ms | 536.26ms | 1.27s | 859.94ms | 1.03s | 100% | 466.91/s |
| list-artifacts | 2.44s | 0.07ms | 2.44s | 4.32s | 3.34s | 3.55s | 100% | 115.53/s |
| list-audit-logs | 2.35s | 39.67ms | 2.06s | 5.21s | 4.19s | 4.52s | 100% | 110.99/s |
| list-project-logs | 849.84ms | 0.22ms | 726.72ms | 1.82s | 1.51s | 1.71s | 100% | 315.75/s |
| list-project-members | 160.25ms | 0.09ms | 122.17ms | 425.83ms | 315.92ms | 353.43ms | 100% | 1372.97/s |
| list-projects | 1.44s | 18.62ms | 1.22s | 3.09s | 2.42s | 2.51s | 100% | 171.31/s |
| list-quotas | 421.27ms | 29.72ms | 422.15ms | 617.5ms | 512.49ms | 535.15ms | 100% | 604.77/s |
| list-repositories | 266.07ms | 0.1ms | 231.8ms | 605.27ms | 462.18ms | 514.43ms | 100% | 918.81/s |
| list-users | 137.77ms | 10.39ms | 123.59ms | 314.9ms | 225.32ms | 256.53ms | 100% | 1610.73/s |
| search-users | 152.56ms | 13.31ms | 140.8ms | 330.44ms | 261.94ms | 278.84ms | 100% | 1458.42/s |

#### 500 concurrency

| API | Avg | Min | Med | Max | P(90) | P(95) | Success Rate | Iterations Rate |
|-----|-----|-----|-----|-----|-------|-------|--------------|-----------------|
| get-catalog | 5.51s | 0.17ms | 5.16s | 11.48s | 9.88s | 10.63s | 100% | 84.78/s |
| list-artifact-tags | 964.7ms | 0.19ms | 848.41ms | 2.12s | 1.86s | 1.99s | 100% | 468.75/s |
| list-artifacts | 3.96s | 0.13ms | 3.79s | 8.32s | 5.84s | 6.52s | 100% | 117.21/s |
| list-audit-logs | 3.99s | 29.65ms | 3.65s | 8.91s | 7.2s | 8.02s | 100% | 110.62/s |
| list-project-logs | 1.49s | 0.13ms | 1.21s | 3.38s | 3s | 3.14s | 100% | 291.56/s |
| list-project-members | 338.26ms | 0.08ms | 179.11ms | 1.18s | 1.08s | 1.1s | 100% | 833.03/s |
| list-projects | 2.6s | 27.26ms | 2.37s | 5.94s | 3.96s | 4.34s | 100% | 163.01/s |
| list-quotas | 470.62ms | 33.42ms | 461.05ms | 718.84ms | 599.29ms | 641.37ms | 100% | 887.95/s |
| list-repositories | 505.34ms | 0.15ms | 233.14ms | 3.23s | 1.33s | 1.4s | 100% | 306.61/s |
| list-users | 331.38ms | 9.99ms | 208.5ms | 1.27s | 1.07s | 1.13s | 100% | 757.29/s |
| search-users | 293.57ms | 12.46ms | 154.38ms | 1.3s | 1.07s | 1.15s | 100% | 733.32/s |