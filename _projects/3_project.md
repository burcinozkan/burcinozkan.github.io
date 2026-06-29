---
layout: page
title: Distributed Rate Limiter
description: Redis-based reactive rate limiter built with Spring WebFlux to protect APIs at scale.
importance: 3
category: work
github: https://github.com/burcinozkan/distributed-rate-limiter
---

A **distributed, reactive rate-limiting system** built to protect APIs against abuse, brute-force attacks, and excessive traffic.

## Highlights

- Implemented a **Redis-based Fixed Window** algorithm using atomic INCR and EXPIRE operations to enforce request quotas consistently across horizontally scaled application instances
- Integrated rate limiting into a non-blocking **Spring WebFlux** filter chain using reactive programming principles (Mono / WebFilter) for high concurrency and low latency
- Added support for trusted proxy handling (**X-Forwarded-For**), configurable request quotas, response rate-limit headers, and Docker-based infrastructure setup

## Tech Stack

Java, Spring Boot, Spring WebFlux, Redis, Docker

[View on GitHub](https://github.com/burcinozkan/distributed-rate-limiter)
