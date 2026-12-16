---
title: "Owning test software for two satellite LRUs"
summary: "At Amazon Project Kuiper I was the software SME for the solar-array and magnetic-torquer LRUs, building their test stations on the program's standard framework."
weight: 40
tags: ["Hardware test", "Python", "Jenkins", "Kuiper"]
where: "Amazon Project Kuiper (contract via Actalent)"
role: "Software SME for two LRUs"
stack: "Python, Jenkins, AWS"
---


## Stakes

Every line-replaceable unit (LRU) on the satellite needed automated hardware tests before it could be trusted. Two of those LRUs — the **solar arrays** and the **magnetic torquers** — were mine.

## Context

The program had already standardized a test framework across LRUs. My job was to make it work for my two units: the framework was shared, the LRU-specific engineering was mine.

## Action

For both LRUs I built:

- the **test-station code** and **test-stand setup**;
- the **Python scripts** and the **required tests**;

and I made the **LRU-specific design decisions**. I also contributed a little to the flight-computer LRU.

## Stack

Python, Jenkins, AWS.
