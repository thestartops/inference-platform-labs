# Inference Platform Labs

Hands-on experiments in running LLM inference on Kubernetes, with measured results and notes on what each test can prove.

## Experiments

| Experiment | Environment | Result |
| --- | --- | --- |
| [01 · Queue autoscaling baseline](labs/01-queue-autoscaling/results/baseline.md) | kind, CPU inference simulator | Average response time increased from 2.5 s to 6.9 s at peak load, with zero failures in both runs. |

The first entry establishes a fixed-capacity baseline for comparing autoscaling signals. GPU measurements will be documented when available.
