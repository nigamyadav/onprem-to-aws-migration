# On-Premises to AWS Migration Demo

A working demonstration of how I migrate an application from on-premises style infrastructure to AWS. The same application runs two ways: first as a traditional server setup with Docker Compose, then on Amazon EKS with Helm. The migration checklist and cutover plan used in real client projects are included.

Built by [Nigam Yadav](https://www.linkedin.com/in/nigam-yadav-a2b286146), Senior DevOps Engineer with 8+ years in fintech and insurance, specialising in on-premises to cloud migration.

## Why this project exists

Companies delay migration because they fear downtime, data loss and cost surprises. This demo shows the safe path: assess, prepare the landing zone, move in stages, test in parallel, cut over with a rollback plan, then optimise.

## What is inside

```
.
├── app/                     # Sample Node.js application
│   ├── server.js
│   ├── package.json
│   └── Dockerfile
├── onprem/
│   └── docker-compose.yml   # "Before": app + database on one server
├── k8s/
│   ├── namespace.yaml
│   ├── deployment.yaml      # "After": app on EKS
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   └── hpa.yaml             # Autoscaling
├── helm/
│   └── sample-app/          # Helm chart for repeatable deploys
└── docs/
    ├── migration-checklist.md
    ├── cutover-plan.md
    └── architecture.png
```

## Before: on-premises style

One server runs the application and database together with Docker Compose. Simple, but a single point of failure, manual scaling, and patching means downtime.

```bash
cd onprem
docker compose up -d
curl http://localhost:3000/health
```

## After: AWS EKS

The application runs as replicated pods behind an Application Load Balancer, scales automatically with traffic, and deploys with zero downtime using rolling updates.

```bash
kubectl apply -f k8s/
kubectl get pods -n production
```

Or with Helm:

```bash
helm install sample-app ./helm/sample-app -n production --create-namespace
```

## Architecture

![Migration architecture](docs/architecture.png)

## The 6-step migration approach

1. **Assess:** inventory servers, applications, databases, dependencies and traffic patterns. Identify quick wins and risks.
2. **Prepare:** build the AWS landing zone first: VPC, IAM, logging, monitoring. See my [aws-landing-zone-terraform](https://github.com) project.
3. **Pilot:** migrate one low-risk workload. Validate performance, security and cost against the estimate.
4. **Migrate in waves:** move applications in dependency order. Databases use replication so the source stays live until cutover.
5. **Cut over safely:** parallel run, data sync check, DNS switch in a low-traffic window, with a tested rollback plan.
6. **Optimise:** right-size instances, add autoscaling, set budgets and alerts, review cost monthly.

Full detail: [migration checklist](docs/migration-checklist.md) and [cutover plan](docs/cutover-plan.md).

## Need this for your company?

I help companies migrate from on-premises infrastructure to AWS safely, without downtime surprises: assessment and roadmap, landing zone setup, migration, Kubernetes and CI/CD.

Message me on WhatsApp: https://wa.me/919136174013
LinkedIn: https://www.linkedin.com/in/nigam-yadav-a2b286146
