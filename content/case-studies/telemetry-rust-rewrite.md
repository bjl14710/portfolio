---
title: "Flight telemetry, end to end — and a Python-to-Rust rewrite"
summary: "Built the telemetry path from flight computer to Grafana. When the Python receiver became unreliable and pinned the server's CPU, I rewrote it in Rust and the telemetry issues largely stopped."
weight: 20
tags: ["Telemetry", "Rust", "AWS", "Skyryse"]
where: "Skyryse · flight telemetry"
role: "Built end to end; rewrote the receiver"
stack: "Rust, Python, AWS, InfluxDB, Grafana"
---


## Stakes

Four teams relied on live telemetry from the flight computer: SIL test, flight test, embedded and GNC. If telemetry dropped, they lost visibility into what the aircraft and the benches were doing.

## What I built

- A **transmitter** on the flight computer.
- A **receiver** on AWS that writes to **InfluxDB**, with **Grafana** dashboards on top.

## Decision

The original receiver was Python. It was unreliable and pinned the server CPU at its maximum. I chose to **rewrite the receiver in Rust**.

## Evidence

After the rewrite, the telemetry issues **largely stopped**.

*Rust is working knowledge for me rather than a specialty; this project is where I used it in production.*
