# Queue autoscaling baseline

**Question:** What happens to response latency when more users send requests than one engine replica can serve concurrently?

## Setup

- Local kind Kubernetes cluster with one engine replica and four request slots.
- The engine was [llm-d Inference Simulator](https://github.com/llm-d/llm-d-inference-sim), version `v1.2.0`, running on CPU.
- Each 45-second run used closed-loop traffic. Each simulated user waited for its full response before sending the next request. Replica count was fixed for this experiment.

## Measurements

From two runs on November 28, 2026:

| Load | Concurrent users | Successful responses | Failures | Mean full response | Slowest response |
| --- | ---: | ---: | ---: | ---: | ---: |
| Normal | 3 | 56 | 0 | 2.5 s | 4.4 s |
| Peak | 12 | 81 | 0 | 6.9 s | 10.0 s |

A separate live peak sample showed four requests running and eight waiting on one ready replica. The fixed-capacity baseline shows that users can experience much higher latency while all requests still succeed.

## What this establishes

These are observations from a CPU simulator. The next comparison is CPU-based versus queue-based autoscaling under a matched workload. GPU throughput and latency require a separate run with a real model and hardware.
