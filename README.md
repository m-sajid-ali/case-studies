# Production Case Studies

Real systems I deployed and operated in production, covering the **problem, diagnosis, architecture, decisions, and results**.

---
### [Moodle LMS for a PSEB Capacity-Building Programme →](lms-pseb-programme.md)
Designed, deployed and operated a containerized Moodle platform for 3,000 trainees, with 300–400 live per session. Nginx, PHP-FPM and PostgreSQL tuning was built into the deployment before go-live, Redis handled sessions and caching, and data was backed up at three levels.
 
`Docker` `Docker Compose` `Nginx` `PHP-FPM` `Moodle` `PostgreSQL` `Redis`
 
---

### [University Admissions Portal →](admissions-portal.md)
Diagnosed and fixed crashes under peak admission load (~8–12k applicants). Containerized the app, isolated the database on a private network, tuned the app server and database, and centralized TLS for every app on the server.

`Docker` `Docker Compose` `Nginx` `Gunicorn` `Django` `PostgreSQL` `Cloudflare`

---

### [Automated DOMjudge Contest Infrastructure →](domjudge-contest-infrastructure.md)
One-command deployment of the full DOMjudge platform for ICPC Asia Regionals (300–400 teams, around two events a year) and the Ignite contest (1,375 teams), which ran to completion without interruption after live tuning. Judging capacity scales by adding judgehosts in minutes.
 
`Docker` `Bash` `DOMjudge` `Nginx` `PHP-FPM` `MariaDB`
 
---

### [Secure CI/CD Pipeline to Amazon EKS →](eks-cicd-pipeline.md)
Built an automated pipeline for a Middle East client's web application: lint, test, a SonarQube quality gate that blocks failing builds, image builds to ECR, and kubectl deployment to EKS. Also wrote the Kubernetes manifests, Parameter Store secrets handling, and Route 53 DNS automation.
 
`AWS CodePipeline` `CodeBuild` `CodeCommit` `SonarQube` `Docker` `Amazon ECR` `Amazon EKS` `Kubernetes` `Route 53`
 
---


More case studies are being added.

📫 [LinkedIn](https://www.linkedin.com/in/muhammad-sajid-ali-649aba107) · [GitHub](https://github.com/m-sajid-ali) · sajidali770@yahoo.com
