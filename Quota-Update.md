# Background

Harbor provides the function of quota management, you can configure different quotas for each project to limit the occupation of space for each project, but in the scenario of high concurrent push to the same project, because the update is the same quota_usage record in the db, so it will cause a lot of optimistic locking, which will cause the db connection number spike and a lot of occupation.

# Solution

In the v2.9, harbor introduces the quota update by redis to resolve the issue. The basic idea is to shift the implementation of optimistic locking mechanism from the database (Postgres) to utilizing the Watch mechanism in Redis. This change makes the updating of quota usage asynchronous, resulting in improved throughput and reduced database connections. However, the downside is that the displayed project quota usage in the UI may experience some delay and won't be updated in real-time. Nevertheless, the delay will be kept within a few minutes.

**USAGE**

Apply the environment variable `QUOTA_UPDATE_PROVIDER` to the following options, or not set for default behavior(update quota by DB).

- QUOTA_UPDATE_PROVIDER="Redis"
- QUOTA_UPDATE_PROVIDER="DB" (by default)

**NOTICE**

If you have multiple core instances, please make sure the configuration is consistent, both use DB to update quota or both use Redis to update, otherwise, it may result in inconsistent data, leading to incorrect quota usage.

# Comparison

Benchmark scenario is pushing a total of 5000 artifacts to the same project at 500 concurrence.

> script reference: https://github.com/goharbor/perf/blob/main/scripts/test/push-artifacts-to-same-project.js

### DB connections

update quota by DB
<img width="1833" alt="iShot_2023-06-29_17 34 52" src="https://github.com/goharbor/perf/assets/31262637/b0f8482f-94f5-457e-98ce-cfcc9b8fb0d9">

update quota by Redis
<img width="1831" alt="iShot_2023-06-29_17 26 51" src="https://github.com/goharbor/perf/assets/31262637/5837be88-bec5-4ef4-9213-7d4f9e17b23a">

### Core resource usage

update quota by DB
<img width="1583" alt="iShot_2023-06-29_17 33 34" src="https://github.com/goharbor/perf/assets/31262637/973d6a90-26d7-4790-9ec2-97fd6aa76739">

update quota by Redis
<img width="1591" alt="iShot_2023-06-29_17 25 14" src="https://github.com/goharbor/perf/assets/31262637/74f5405e-0c03-4859-be1c-cf9e1942db01">

### DB resource usage

update quota by DB
<img width="1572" alt="iShot_2023-06-29_17 33 51" src="https://github.com/goharbor/perf/assets/31262637/97705411-6b68-41eb-b664-13be1893a312">

update quota by Redis
<img width="1581" alt="iShot_2023-06-29_17 25 28" src="https://github.com/goharbor/perf/assets/31262637/e80f49af-fd89-4b17-b14a-0b49d69b2208">

### Redis resource usage

update quota by DB
<img width="1571" alt="iShot_2023-06-29_17 34 03" src="https://github.com/goharbor/perf/assets/31262637/f3c90fe9-4570-4d2d-a96d-327712da8d0a">

update quota by Redis
<img width="1591" alt="iShot_2023-06-29_17 25 39" src="https://github.com/goharbor/perf/assets/31262637/885eb31b-ca27-488e-ac0b-dfa72e827b78">

### Response time
<img width="897" alt="iShot_2023-06-29_17 55 11" src="https://github.com/goharbor/perf/assets/31262637/50096bba-0c87-46e4-906d-c3c7652c8c6f">

### TPS
<img width="899" alt="iShot_2023-06-29_17 58 00" src="https://github.com/goharbor/perf/assets/31262637/4a703516-4d99-4178-bb2a-3f417b8022ba">


