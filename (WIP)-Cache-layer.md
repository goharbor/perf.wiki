# Background

Cloud-native technologies represented by Kubernetes have become the core driving force of enterprises' digital transformation and driving business. As one of the cornerstone technologies of the cloud-native ecosystem, harbor as the image registry that supports the flexible image distribution plays an extremely important role. With the more and more applications and CI/CD pipelines, harbor sometimes needs to handle the thousands or more requests at one time, so these scenarios take some performance issues to harbor, we try to resolve such issues by introducing cache layer.

# User Story

- AS the developer/tester, I want to pull/push my business application to the registry for feature testing or bug validation.
- As the ops, I want to maintain the registry so execute some daily scan/replication/retention/gc... jobs.
- As the user, I want to deploy the applications by pulling images from the registry. 

Above are some classic user stories in the real world, but in fact it's much more than that, the image registry will be integrated to different platforms, these platforms will also request data from the registry transiently or periodically. In summary, it's hard to evaluate the concurrency requests from outside, so we need some adaptive and advanced modules to help to improve the performance.

# Design

In a word, **introduce cache layer for harbor to improve performance.** By the way, the design of cache layer is around the scenario of massive pulling images with high concurrency because this case is the most common and widely. In this page, we'll not introduce too much about cache layer, but you could refer to [proposal](https://github.com/goharbor/community/pull/185) for more details.

## Architecture

![cache layer](https://user-images.githubusercontent.com/31262637/173272540-2b2d79a2-919e-4a26-a883-01b616b354d5.jpeg)

**Notice: Image blob will not be cached in the harbor side, could use outside solution like `CDN` to cache them if needed.**

## Comparison

### Environment
| Type | Description |
| -- | -- |
| Hosts | 4 * AMD EPYC 7402P 24-Core Processor / 64GB |
| Kubernetes |  1 * master , 3 * worker (v1.23.6) |
| Harbor | https://github.com/goharbor/harbor-helm (standard deploy) |
| Storage | https://github.com/openebs/dynamic-nfs-provisioner |

### Test Scenario

Pulling the manifest with high concurrency and compare results from three dimensions(TPS/Response Time/Success Rate).

Manifest: `library/alpine`

Benchmark Tool: https://github.com/rakyll/hey

Example Script: `hey -c 500 -z 10s -H "Authorization: YWRtaW46SGFyYm9yMTIzNDU=" https://harbor.domain/v2/library/alpine/manifests/sha256:4ff3ca91275773af45cb4b0834e12b7eb47d1c18f770a0b151381cd227f4c253`

### TPS

![tps](https://user-images.githubusercontent.com/31262637/176851980-bd8b655d-1e3c-4308-b9a5-8bc4680f3c24.jpeg)


### Response Time

![rt](https://user-images.githubusercontent.com/31262637/176852035-e2dad9ff-714e-4bc6-a8a2-67db8487ee7b.jpeg)


### Success Rate

![cache-rate](https://user-images.githubusercontent.com/31262637/176852781-ef6ac296-42bd-4edb-ab85-48d13effaa11.png)






