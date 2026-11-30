# Case Study: Moodle LMS for a PSEB Capacity-Building Programme

**Role:** Designed, deployed and operated the full platform, end to end
**Programme:** Pakistan Software Export Board (PSEB) capacity-building programme (USTP), hosted at GIK Institute
**Stack:** Docker · Docker Compose · Nginx · PHP-FPM · Moodle · PostgreSQL · Redis · HTTPS
**Scale:** 3,000 trainees enrolled, with 300–400 trainees live per session

---

## Context

The programme needed a learning platform for **3,000 trainees**: courses, learning tracks, assignments, and high-stakes **mid and final assessments**. Each live session brought **300–400 trainees** online at the same time, so the platform had to stay fast and available throughout.

## Architecture

![Moodle LMS architecture](images/lms-architecture.png)

## What I Built

### 1. A containerized Moodle stack

The whole platform runs on Docker Compose on a single GIK server:

- **Nginx:** web server and HTTPS entry point, using the SSL certificate issued by the admins for the subdomain
- **PHP-FPM:** runs Moodle
- **PostgreSQL:** database
- **Redis:** handles both **user sessions** and Moodle's **application cache**

### 2. Tuning built into the deployment, not added later

Before going live, I put the lessons from the [admissions portal](admissions-portal.md) and [DOMjudge contests](domjudge-contest-infrastructure.md) into the deployment itself:

- **Nginx:** worker settings, caching, and routing for Moodle's public directory
- **PHP-FPM:** pool settings to balance load across concurrent users
- **PostgreSQL:** tuning for concurrent load

These settings are part of the automated deployment, so every deployment comes up already tuned.

### 3. Data protection at three levels

- **Persistent volumes** for Moodle's data files and the database
- **Scheduled database dumps**
- **Moodle course backups**, configured inside Moodle

### 4. Day-to-day operation

I ran the platform throughout the programme, including the delivery of mid and final assessments, quizzes and assignments.

## The One Outage: A Dependency Outside the Server

The platform's one period of downtime **did not come from the server**. The domain's routing from the internet to the server is managed by the IT admins, and when that routing broke, external traffic stopped reaching the platform.

Because the domain was outside my control, the fix was to **identify that the problem was upstream of the server and work with the admins** to restore routing.

## Results

- **3,000 trainees** used the platform for learning tracks, assignments, and mid and final assessments.
- Live sessions with **300–400 concurrent trainees** ran with few issues, because tuning was in place before go-live.
- Early deployment issues were resolved before the live sessions.
- Course and exam data were protected by volumes, database dumps and Moodle course backups.

## Lessons Learned

- **Tune before launch, not during it.** Building the tuning from earlier projects into the deployment meant this platform didn't need firefighting during live sessions.
- **Know every dependency in the request path, including the ones you don't own.** The one outage came from domain routing outside the server, so knowing who owns each step is part of keeping a service up.
