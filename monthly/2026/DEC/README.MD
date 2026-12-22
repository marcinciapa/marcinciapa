# Readings

## Designing Data-Intensive Applications, 2nd Edition (ISBN: 978-1-09-811902-7)

Chapter 2: Defining Nonfunctional Requirements

- There are several ways to deliver new content to users: **polling** becomes problematic when there are millions of
  users logged-in, querying for a lot of data (potentially millions of heavy read queries). **Pushing** data is an
  alternative, which can be supported with **fanout** (when one initial request results in several other requests),
  **queuing** (when a delay in delivering results is acceptable) and **materialization** (precomputing results during
  writes and updates). Writes become heavier, but that's a price of avoiding many heavy writes multiple times.
- **Response time** is a metric telling how long a user waits for request completion (includes latency, like network,
  queuing; and service time, when a request is processed by application). The unit is seconds. Response time is what
  users usually care about the most. Latency cannot be measured on the application side, hence it should be measured on
  the client's side.
- **Throughput** is a metric describing how much data is the application able to handle in a unit of time (something per
  seconds: requests/s, MB/s...). Can be potentially improved by scaling an application.
- Response time and throughput are correlated: improving throughput can potentially decrease a response time.
- There are several ways to avoid retry overload (degradation of system's performance caused by clients' retrying):
  exponential backoff, circuit breakers, token buckets, load shedding (system detects an overload and proactively
  rejects requests), backpressure (responses to clients to slow down).
- It's a good practice to track high percentiles of metrics (P90, P99, P999). Users with the worse response times are
  usually the most valuable (high response time is correlated with a lot of user's data).
- Percentiles help to define SLO (Service Level Objectives): targeting to decrease P90, P99 to desired values. Tracking
  SLO allows to define SLA (Service Level Agreements): a contractual maximal response time. Failing to keep SLA may
  cause penalties to users from a company delivering software. Even if requests are sent in parallel, the response time
  for them is a response time of the slowest one. Averaging percentiles is mathematically incorrect. The right way to
  aggregate response times is to track histograms.
- Reliability for an application is the ability to work correctly even if things go wrong. It is defined by **faults**
  and **failures**. Fault is a malfunction of a component, which doesn't cause an application to work incorrectly (like
  a single hard drive). Failure is a malfunction of a system (it no longer meets the SLO). An application is more
  fault-tolerant when many faults don't cause its failure. When there is a single fault which could cause an application
  failure, it's called a **Single Point of Failure**. Redundancy can potentially avoid SPoFs.
- Cloud systems focus less on reliability of individual machines, but more on making services highly available by
  tolerating faulty nodes (availability zones).
- Organizations often prioritize revenue-generating activities over improving reliability. Blaming a person who made a
  mistake does not make sense, the problem is the organization's priorities.
- It is a good practice to test application's fault tolerance by **fault injection** (deliberately introducing faults).
- Before working on application's scalability, one needs to know the characteristic of traffic first, to find the
  correct algorithm of scaling: are there peaks in the traffic, are payloads' sizes consistent etc. In some scenarios
  (like a peak in traffic in a single day of a year), scaling manually is more efficient than automation.
- Maintainability relies on three principles:
    - Operability: how easy it is to support an application, what metrics are available, how easy it is to change
      application's configuration, how easy it is to roll back etc.
    - Simplicity: How easy it is to understand the code, configuration, architecture, infrastructure etc.
    - Evolvability: How easy it is to change application's behavior, introduce new feature etc.

# Projects - software

## Equino

- [Delete Tags, Tag Sets, Dashboard: controller integration tests](https://github.com/equino-actracker/actracker-api/pull/198)

## Actracker

-

# Projects - hardware

-

# Tutorials

- [Title](https://github.com/link)