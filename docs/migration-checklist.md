# Migration Checklist

The checklist I use for client migrations from on-premises to AWS.

## 1. Assess
- [ ] Inventory: servers, applications, databases, storage, network devices
- [ ] Dependencies: what talks to what, ports, protocols, external integrations
- [ ] Traffic patterns: peak hours, seasonal load, growth rate
- [ ] Compliance: data residency, audit, encryption requirements
- [ ] Current cost: hardware, licences, power, maintenance, staff time
- [ ] Quick wins and high-risk workloads identified

## 2. Prepare
- [ ] AWS landing zone: VPC, subnets, IAM roles, CloudTrail, monitoring
- [ ] Naming and tagging standard agreed
- [ ] Backup and disaster recovery approach decided
- [ ] Budget alarm and cost dashboard set up
- [ ] Access for the migration team with least privilege

## 3. Pilot
- [ ] One low-risk workload migrated end to end
- [ ] Performance compared with on-premises baseline
- [ ] Actual cost compared with estimate
- [ ] Team trained on the new operating model

## 4. Migrate in waves
- [ ] Applications grouped by dependency, waves scheduled
- [ ] Database replication running, lag monitored
- [ ] File and object data synced, checksums verified
- [ ] Each wave tested in parallel before cutover

## 5. Cut over
- [ ] Cutover window in low-traffic period, stakeholders informed
- [ ] Final data sync, row counts and checksums verified
- [ ] DNS TTL lowered 24 hours before switch
- [ ] Rollback plan tested, decision point and owner named
- [ ] Smoke tests: login, key transactions, integrations, alerts

## 6. Optimise
- [ ] Right-size instances from real usage data
- [ ] Autoscaling and schedules for non-production
- [ ] Savings plans or reserved capacity for steady workloads
- [ ] Monthly cost and security review scheduled
- [ ] On-premises hardware decommissioned only after stability period
