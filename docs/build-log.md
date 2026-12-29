# Build log

What was checked at each step of the build. Each step ended with a tagged commit. All dates are 2026 and all times are UTC.

| Tag | Step | What was checked |
| --- | --- | --- |
| `phase-1-complete` | Repository | Public repository, README and plan |
| `phase-2-complete` | App and container | Local Docker build, 50 test requests (46 returned 200, 4 returned 500), container health check passing after 15 s |
| `phase-3-complete` | Terraform | Plan with 47 resources. Apply created 46, because the fault injection template is switched off |
| `phase-4-complete` | First deploy | Image in ECR, task definition revision 2 active, 2 of 2 tasks running, 19 of 20 test requests returned 200 |
| `phase-5-complete` | Monitoring | 1,347 requests at about 5 per second, 4.83% errors, both alarms `OK` |
| `phase-6-complete` | Task stop | 2,154 requests in 8 minutes, steady again after 78 s, 4.46% errors, both alarms `OK` |
| `phase-7-complete` | Keyless deploy | Second run succeeded in 3 min 49 s. The first failed on a missing `ecs:TagResource` permission |
| `phase-9-complete` | First removal | `terraform destroy` on 28 April |
| Phase 10, no tag | Checks and bad release test | 7 tests, Terraform checks in CI, and the 29 April run in the [post-mortem](post-mortem-2026-04-29-injected-regression.md): alarm after 3 min 5 s, rollback after 6 min 24 s, 373 of 1,681 requests failed. The lab was removed again the same day |

The deploy workflow started on a push to `main` during the build. It has been manual since August 2026.

## Screenshots

Gray boxes cover the account number.

First deploy, 28 April:

![ECR image list with one image tagged latest and v1](../screenshots/02-ecr-repository.png)

The [ECS service page](../screenshots/03-ecs-service-running.png) from the same time shows 2 of 2 tasks running and two healthy
targets.

Normal traffic, 28 April:

![CloudWatch dashboard with six charts during five minutes of traffic](../screenshots/04-cloudwatch-dashboard.png)

![Both burn-rate alarms in the OK state](../screenshots/05-burn-rate-alarm.png)

Second task stop, 28 April around 20:45. The measured run at 18:37 has no screenshot:

![ECS task page with the stop time 20:46:21 UTC and the reason given for the test](../screenshots/06-chaos-task-stopping.png)

![CloudWatch dashboard. Running tasks and healthy hosts drop from two to one and return to two](../screenshots/07-dashboard-during-chaos.png)

Deploy from GitHub Actions with no stored key, 28 April:

![GitHub Actions run of the deploy workflow that succeeded in 3 minutes 49 seconds](../screenshots/08-github-actions-success.png)
