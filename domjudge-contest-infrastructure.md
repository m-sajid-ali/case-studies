# Case Study: Automated DOMjudge Contest Infrastructure — ICPC Asia Regionals & Ignite

**Role:** Designed the automated deployment and ran the platform live during contests
**Stack:** DOMjudge · Docker · Bash · Nginx · PHP-FPM · MariaDB · persistent volumes · SSL
**Scale:** ICPC Asia Regionals (300–400 teams, around two events a year) and the Ignite national contest (1,375 teams)
**Code:** [domjudge-automated-deployment](https://github.com/m-sajid-ali/domjudge-automated-deployment)

---

## Context

GIK Institute hosts programming contests on DOMjudge, the judging system used by ICPC: **ICPC Asia Regional contests** (around two a year) and the **Ignite** national coding contest. Contestants compete on site at GIK and from other venues, submitting solutions throughout a contest of about four hours, while the public follows the live scoreboard.

A contest is a hard deadline. The platform has to be up when the contest starts and stay up until it ends, with every submission judged.

## The Problem

DOMjudge was set up by hand for each event:

- manual installation without containers, plus manual certificate setup
- a slow, effort-heavy process for the team before every contest
- services going down, with the team under pressure to fix them
- no simple way to add judging capacity when the queue of submissions grew

## Architecture

![Automated DOMjudge contest infrastructure](images/domjudge-architecture.png)

## What I Built

### 1. One-command deployment

A Bash script, using Docker, brings up the full platform:

- **DOMjudge server:** web interface, submission API, judging queue and scoreboard, with optional SSL
- **MariaDB:** contest data
- **Judgehosts:** each in its own container, compiling and running submissions in a sandbox

The same script handles the whole lifecycle with one command each: **deploy, stop, start, teardown**. It also generates the credentials automatically.

### 2. Judging capacity on demand

The number of judgehosts is configurable. When the judging queue grew, **more judgehosts were added in minutes**, so long queues were cleared instead of building up during the contest.

### 3. Reliability for live events

- **Persistent volumes:** contest data survives container restarts.
- **Fast recovery:** if something goes wrong on a VM, the whole platform can be redeployed on another one in minutes.
- **Practice contests** before live events, to test the setup before contestants arrive.
- **Database tuning:** standard MariaDB tuning for contest load, including connection limits and timeouts that release idle connections.

### 4. Live operations

I deployed the platform for each event and **monitored it live** throughout the contest.

## Under Pressure: Live Tuning During Ignite

ICPC contests ran smoothly. Ignite, with 1,375 teams, pushed the platform much harder, and I tuned it live while the contest was running.

1. **Symptom:** contestants reported slow pages, and some requests returned **502 Bad Gateway** from Nginx, meaning Nginx could not get a valid response from PHP-FPM, the process pool that runs DOMjudge's web application.
2. **First diagnosis:** from user reports and watching resource usage, the server's resources were **mostly unused**. The bottleneck was the number of **PHP-FPM workers** available to handle requests.
3. **First fix:** raised the PHP-FPM worker limit (`pm.max_children`) and related settings.
4. **Second bottleneck:** errors and crash-like behaviour came back. This time the DOMjudge server's request handling and the database were **consuming the resources and competing with each other**.
5. **Second fix:** set **memory limits on each container**, including the DOMjudge server and the database, so no single service could starve the others.
6. **Outcome:** performance improved. Some slowness remained at peak, but the contest **ran to completion without interruption**.

## Results

- **ICPC Asia Regionals:** 300–400 teams per event, around two events a year, running on the same automated platform.
- **Ignite national contest:** 1,375 teams submitting throughout a four-hour contest. It **ran to completion without interruption**, after live tuning.
- Setup went from a long manual process to **a single command**, which removed the team's worry about preparing the server.
- Judging capacity could be increased in minutes when the queue grew.
- Ignite's peak load was handled live by tuning PHP-FPM workers and container memory limits.

## Lessons Learned

- **Make the platform disposable.** When the whole stack can be rebuilt from one command, recovery means redeploying, not repairing under pressure.
- **Find the real bottleneck before scaling.** When the judging queue grew, adding judgehosts cleared it. At Ignite the pressure was on the web tier and the database instead, which needed PHP-FPM and memory tuning.
- **Plan for the biggest event, not the typical one.** A setup that ran ICPC comfortably needed live tuning at Ignite's scale, and fixing the first bottleneck exposed the next one.
