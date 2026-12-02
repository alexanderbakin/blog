---
title: "From 30 Pages a Week to 9: Reliability and Observability on EKS"
slug: "k8s-observability"
date: 2025-09-15T00:00:00Z
draft: false
tags:
  - Kubernetes
  - Prometheus
  - Grafana
  - Loki
  - SRE
categories:
  - Kubernetes
---

The platform I work on runs a large set of microservices on EKS, looked after by a small platform team where everyone, me included, rotates on-call. That means every noisy alert and every avoidable outage lands on one of a handful of people. When on-call was getting paged around thirty times a week, the question stopped being "how do we respond faster" and became "why is so much of this reaching a human at all." The answer took deliberate work in two places that don't get enough credit next to "just add more replicas": how pods come and go, and alerting that's tied to what users actually feel.

## Availability Isn't One Thing

Most of what we were losing wasn't outages in the dramatic sense. It was smaller and more mundane: a rollout sending traffic to a pod before it was actually ready to serve it, a spot node being reclaimed or consolidated by Karpenter and taking several replicas of the same service with it because nothing stopped that, resource requests set from guesswork causing OOMKills the moment traffic spiked above whatever number someone picked at design time. None of these show up as "the cluster is down." All of them show up as pages.

## Fixing How Pods Come and Go

Moving stateless services onto Karpenter spot capacity as part of the cost work made this urgent rather than theoretical, because nodes now disappear as a matter of routine. Every service got readiness and liveness probes tuned to what that specific service actually needs to be considered healthy, not a copy-pasted `/healthz` with a five-second timeout regardless of what the service does. Graceful shutdown (a `preStop` delay so the load balancer stops sending traffic first, and a termination grace period long enough to finish in-flight requests) means an interrupted node drains instead of dropping connections. PodDisruptionBudgets ensure a voluntary disruption can't take every replica of a service down at once, which sounds obvious once it's said and was silently absent in too many places. Topology spread constraints keep replicas spread across nodes and availability zones, so losing a node or a zone degrades a service instead of eliminating it. Requests and limits came from VPA recommendations, agreed with each service's owners, instead of guesses.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: checkout-api
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: checkout-api
```

## Terraform for the Platform Itself

Networking, IAM (EKS Pod Identity for workloads), databases, and cluster add-ons all live in a shared Terraform module library, not clicked into existence in a console, with scheduled drift detection so a hand-made change shows up as a diff instead of a surprise. That's not just tidiness. We tested a full in-region rebuild of the cluster from nothing (Terraform for the infrastructure, Argo CD for every workload, Velero for the state that has to come back) and had it serving again in under an hour. Knowing that number is worth more than any amount of confidence that "it's all in code somewhere."

## The Observability Stack

Metrics come from Prometheus, scraping `kube-state-metrics` and `node_exporter` cluster-wide plus a `/metrics` endpoint per service. Grafana is the single pane of glass for dashboards. Logs go to Loki. Alertmanager handles routing and dedup. The platform team runs all of it on rotation, and as retention needs grew we moved metrics storage to VictoriaMetrics to keep months of history without Prometheus's local storage becoming its own operational problem.

The part that made the biggest difference to investigating an alert wasn't adding more dashboards, it was wiring metrics and logs together in the same place. A Grafana panel showing a service's error rate links directly, through shared labels, to that service's logs in Loki for the exact time window the spike happened. Before that, an on-call engineer seeing an alert had to go find the right service, then `kubectl logs` across however many pods it happened to be running, hoping the failing one hadn't already been replaced. After, the alert and the explanation are two clicks apart in the same tool.

## Alerting That Doesn't Cry Wolf

Flat thresholds like "page if error rate exceeds 1%" either fire on noise or stay silent while a real problem slowly burns. Our SRE led the move to SLOs, and I helped set them up: multi-window burn-rate alerts tied to each service's SLO, where a fast-burn window catches a sharp spike before it eats the error budget and a slow-burn window catches a smaller but sustained degradation that a short window would miss entirely. Every paging alert got a runbook. And every alert that didn't indicate user impact (a single pod restarting, a disk filling slowly, a replica briefly unavailable while others served traffic) stopped paging anyone and became a ticket instead, to be handled during working hours by whoever owned it.

## Result

Pages dropped from around thirty a week to nine, the alerts that do page now come with a runbook and a direct path to the relevant logs, and we know the whole cluster can be rebuilt in under an hour.

## Lessons

- **Availability is a property of the whole system**, rollout behavior, node churn and scheduling constraints included, not just a replica count.
- **Terraform the platform, not just the workloads running on it**, and prove it by actually rebuilding from scratch.
- **A page should mean a user is affected and a human needs to act now.** Everything else is a ticket. Getting that split right did more for on-call than any single dashboard.
