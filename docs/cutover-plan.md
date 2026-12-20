# Cutover Plan Template

## Scope
Application, database and integrations moving in this wave. What stays on-premises.

## Roles
- Cutover lead: owns the timeline and the go or no-go decision
- Application owner: validates business functionality
- Database owner: replication, final sync, verification
- Communications: updates stakeholders at each checkpoint

## Timeline (example, low-traffic window)
- T-24h: lower DNS TTL, freeze non-essential changes, final backup
- T-2h: verify replication lag near zero, pre-cutover checks
- T-0: stop writes on source, final sync, verify counts and checksums
- T+30m: switch DNS or load balancer to AWS
- T+1h: smoke tests and monitoring review
- T+2h: go or no-go decision point
- T+24h: hypercare, then return to normal operations

## Rollback triggers
- Data verification fails
- Error rate above agreed threshold for 15 minutes
- Key business transaction failing with no fix inside the window

## Rollback steps
1. Point DNS back to on-premises.
2. Resume writes on source database.
3. Communicate status and next attempt date.
4. Root cause review before rescheduling.

## Success criteria
- All smoke tests pass
- Error rate and latency at or better than baseline
- Alerts firing correctly in a test
- Business owner sign-off
