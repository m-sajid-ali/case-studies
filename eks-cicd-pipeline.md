# Case Study: Secure CI/CD Pipeline to Amazon EKS — Client Web Application

**Role:** Designed and built the CI/CD pipeline and Kubernetes deployment, working alongside the client's development team
**Client:** Middle East client, via PeerSol Tech / Qubit Solutions (2020–2021)
**Stack:** AWS CodeCommit · CodePipeline · CodeBuild · SonarQube (self-hosted) · Docker · Amazon ECR · Amazon EKS · kubectl · Route 53 · SSM Parameter Store · Let's Encrypt · cron

---

## Context

The client ran a web application on an Amazon EKS cluster they had already provisioned, with their own development team working on the code. They needed an automated, repeatable path from a code change to a running deployment, with quality and security checks built in before anything reached the cluster.

## Architecture

![Secure CI/CD pipeline to Amazon EKS](images/eks-cicd-architecture.png)

## What I Built

### 1. An automated CI/CD pipeline with a security gate

A push to **AWS CodeCommit** triggers **AWS CodePipeline**. The build and deploy steps run in **AWS CodeBuild**, defined in `buildspec.yml`:

1. **Lint:** code style and static checks
2. **Test:** automated tests
3. **SonarQube analysis:** a self-hosted SonarQube server scans for bugs, code smells and security vulnerabilities and produces a report. **If the quality gate fails, the pipeline stops and nothing is deployed.**
4. **Docker build:** builds the application image, tagged with the commit ID
5. **Push to Amazon ECR:** stores the image in the private registry
6. **Deploy:** applies the Kubernetes manifests to EKS with `kubectl apply`, authenticated through CodeBuild's **IAM service role**

### 2. Kubernetes deployment design

I wrote the Kubernetes manifests for the application:

- **Deployments** for the application workloads
- **Services** for communication between the application's services
- **ConfigMaps** for non-sensitive configuration
- **Secrets** for sensitive values
- **Ingress** to route external traffic into the application
- **StatefulSet with a persistent volume** for the database, running inside the cluster

### 3. Secrets management

Secret values are stored in **AWS Systems Manager Parameter Store**. At deploy time, the pipeline reads them and creates the Kubernetes Secrets, so the secret values themselves are kept in Parameter Store rather than in the manifests.

### 4. Public access, TLS and DNS automation

- **Route 53** resolves the application's domain to the public IP of the cluster's entry instance.
- **Let's Encrypt** certificates provide HTTPS.
- The **Ingress** routes requests to the right Services and pods.
- **Keeping DNS correct after reboots:** the entry instance's public IP changed whenever the machine restarted. I wrote a script, triggered by a **cron job on reboot**, that writes the new public IP into the Route 53 A record, so the domain kept pointing at the application without manual DNS changes.

## Results

- Every code change followed the same automated path: lint → test → security scan → build → deploy.
- Code that failed the SonarQube quality gate never reached the cluster.
- Every image in the private registry (ECR) was tagged with its commit, so each deployment traced back to the exact code change.
- Secret values were managed in Parameter Store instead of being stored in the manifests.
- The domain stayed reachable after machine reboots, with no manual DNS updates.

## Lessons Learned & What I'd Do Differently

- **Use a load balancer instead of a single public IP.** The reboot script solved the changing-IP problem, but it left one entry point and a short DNS gap after each restart. Today I would use the AWS Load Balancer Controller (ALB) with ACM certificates, and ExternalDNS to manage Route 53 records automatically.
