# sre-reference-app

A small Flask service on AWS ECS Fargate, built to practise reliability work and then broken on purpose, twice.
When one of its two tasks was stopped, the service was steady again after 78 seconds. When a bad release made 30%
of requests fail, the burn-rate alarm fired after 3 minutes 5 seconds and the release was rolled back.

[![Two timelines. Test 1: one of two tasks is stopped on 28 April 2026, a new task starts after 39 seconds and the service is steady after 78 seconds. Test 2: a release with a 30 percent error rate goes live on 29 April 2026, the page is sent after 3 minutes 5 seconds and the rollback is finished after 6 minutes 24 seconds.](https://cdn.jsdelivr.net/gh/JadenRazo/sre-reference-app@9bf3f49d1127417e3d87b23761f7dd07d07afffe/docs/diagrams/experiments.png)](docs/diagrams/experiments.svg)

> **This was a short lab, not a running service.** It was measured on 28 and 29 April 2026 and then removed.
> There is no live address. The code, screenshots and post-mortem are what remains.

## At a glance

- **Two measured failures**, with the method, the numbers and what they do not prove:
  [task stop](docs/chaos-experiments.md) and [bad release](docs/post-mortem-2026-04-29-injected-regression.md).
- **A hypothesis that was wrong.** The alarm was expected after 60 to 70 minutes. The post-mortem keeps the original
  text and explains the difference.
- **No AWS keys in GitHub.** Deploys use GitHub OIDC and a role that only this repository can assume
  ([Terraform](infra/modules/cicd/main.tf), [workflow](.github/workflows/deploy.yml)).
- **Everything in Terraform:** four modules for network, service, observability and CI/CD.
- **Checks without cloud access:** pytest, Terraform validation, TFLint and Checkov run on every pull request.

The same service was later rebuilt on Google Kubernetes Engine:
[sre-reference-app-gke](https://github.com/JadenRazo/sre-reference-app-gke). A multi-account version with a standby
region is in [sre-landing-zone](https://github.com/JadenRazo/sre-landing-zone).

## Architecture

[![AWS architecture. Clients reach two Flask tasks on ECS Fargate in private subnets through an Application Load Balancer in public subnets. One NAT gateway carries outbound traffic. Load balancer counts feed two CloudWatch burn-rate alarms, and an SNS topic sends them by email. GitHub Actions deploys through an OIDC role.](https://cdn.jsdelivr.net/gh/JadenRazo/sre-reference-app@9bf3f49d1127417e3d87b23761f7dd07d07afffe/docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

| Part | What it does |
| --- | --- |
| Application Load Balancer | Takes HTTP on port 80, checks `/health` every 15 seconds, waits 30 seconds to drain a stopped task |
| ECS service | Keeps two Fargate tasks running in private subnets and starts a new one when a task stops |
| NAT gateway | One, in the first zone. Carries image pulls and log delivery |
| Amazon ECR | Holds images tagged with the commit SHA. A tag cannot be overwritten |
| CloudWatch | JSON request logs, a dashboard with six charts, and the two alarms below |
| SNS topic | Sends both alarms to one email address |

[docs/architecture.md](docs/architecture.md) goes through each module, the request path and the trade-offs.

## Availability target and alarms

The target is that 99% of requests return a status below 500 over 30 days. Two alarms watch how fast the 1% error
budget is being spent, with the window sizes from chapter 5 of the
[Google SRE Workbook](https://sre.google/workbook/alerting-on-slos/).

| Alarm | Window | Error rate | Burn rate | Meaning |
| --- | --- | --- | --- | --- |
| `sre-app-fast-burn` | 1 hour | above 14.4% | 14.4x, budget gone in about 2 days | page |
| `sre-app-slow-burn` | 6 hours | above 6% | 6x, budget gone in 5 days | ticket |

The demo fails 5% of requests by design (`ERROR_RATE=0.05`), so the charts have something to show. That is five times
the error budget: the lab never met its own 99% target, and the results below are about the alarms and the recovery.
The maths is in [docs/slos.md](docs/slos.md).

## Results

| Test | Conditions | Result |
| --- | --- | --- |
| Normal traffic, 28 April 2026 | 1,347 requests in 5 minutes, about 5 per second | 4.83% errors, both alarms `OK` |
| One of two tasks stopped, 28 April 2026 | 2,154 requests in 8 minutes, about 5 per second | Steady again after 78 s. 4.46% errors over the whole run, both alarms `OK` |
| Error rate raised from 5% to 30%, 29 April 2026 | 1,681 requests between 07:39 and 07:47 UTC, no traffic earlier in that hour | Fast-burn alarm after 3 min 5 s, rollback finished after 6 min 24 s, 373 failed requests |

Read them with these limits:

- Each failure was tested once, with generated traffic and no real users. 78 seconds is one measurement, not a recovery
  time to plan with.
- After the task stop, the fast-burn alarm was `OK` because it had no data for the hour yet, and missing data counts as
  healthy. The slow-burn alarm did have data: 4.84% against its 6% limit.
- The fast detection depends on the empty hour before the test. Earlier healthy traffic dilutes the errors and delays the
  alarm. The [GKE version](https://github.com/JadenRazo/sre-reference-app-gke) measured that case.
- The alarm closing again was not observed. The 08:46 UTC all-clear in the timeline file is calculated.

![CloudWatch dashboard from 28 April 2026. The running task count and healthy host count drop from two to one and return to two within about two minutes.](https://cdn.jsdelivr.net/gh/JadenRazo/sre-reference-app@9bf3f49d1127417e3d87b23761f7dd07d07afffe/screenshots/07-dashboard-during-chaos.png)

This dashboard shows a second task stop later the same day, around 20:45 UTC. The 78-second measurement is from the run at
18:37 UTC. More screenshots are in the [build log](docs/build-log.md).

## Delivery pipeline

[![Three lanes. Pull requests run pytest, Terraform validation, TFLint and Checkov with no AWS access. The deploy workflow is started by hand, checks identity through OIDC, pushes an image, registers a new task revision and waits for the service to be stable. Rollback is done by a person with the runbook.](https://cdn.jsdelivr.net/gh/JadenRazo/sre-reference-app@9bf3f49d1127417e3d87b23761f7dd07d07afffe/docs/diagrams/delivery.png)](docs/diagrams/delivery.svg)

1. **Check.** [`test.yml`](.github/workflows/test.yml) and [`terraform.yml`](.github/workflows/terraform.yml) run on
   every pull request and on `main`. They hold no AWS credentials.
2. **Deploy.** [`deploy.yml`](.github/workflows/deploy.yml) never runs on a push. A person starts it and types
   `deploy-lab`. It exchanges a GitHub OIDC token for a short-lived role session, pushes an image tagged with the commit,
   registers a new task definition revision and waits until ECS reports the service stable.
3. **Roll back.** There is no rollback workflow yet. The [runbook](runbooks/high-latency.md) points the service back at an
   earlier revision with the AWS CLI.

Third-party actions are pinned to commit SHAs. The accepted Checkov exceptions and what production would need instead are
in [docs/security-baseline.md](docs/security-baseline.md).

## Problems solved

| What went wrong | Why | Fix |
| --- | --- | --- |
| The alarm fired about 20 times sooner than predicted | CloudWatch evaluates the current, partly filled hour. With no earlier traffic, the error share crossed 14.4% within minutes | The [post-mortem](docs/post-mortem-2026-04-29-injected-regression.md#7-what-went-wrong) records the correct behaviour and a follow-up test |
| AWS Fault Injection Service was refused on a new account | `SubscriptionRequiredException` | `aws ecs stop-task` stops one task the same way. The template stays in Terraform behind `enable_fis = false` |
| The first keyless deploy failed | The role was missing `ecs:TagResource` | Added for this task family only, in [policies.tf](infra/modules/cicd/policies.tf) |
| The traffic script lost its counters | Its background process was killed before it wrote them | It now writes them on every exit. The published numbers come from CloudWatch |

## Run it

On your own machine, with no cloud account:

```sh
docker build -t sre-app:local ./app
docker run --rm -p 8080:8080 sre-app:local
curl http://localhost:8080/health
```

`/health` always returns 200. `/` returns 500 for about 5% of requests; set `ERROR_RATE` to change that.
Run the tests with `pip install -r app/requirements-dev.txt` and `python -m pytest`.

To build the lab in your own AWS account, follow [docs/run-in-aws.md](docs/run-in-aws.md). The April 2026 estimate
for leaving it idle in `us-west-2` is about $2.69 a day, mostly for the NAT gateway and the two tasks.

## Known limits

- HTTP only. There is no certificate and no HTTPS listener.
- No autoscaling. Two tasks, fixed.
- One region and one NAT gateway. Losing the first zone also cuts outbound traffic for the second.
- No alarm on slow responses. The dashboard shows p99 latency, but nothing fires on it.
- The deploy role trusts any branch of this repository. Production should allow only `main` or a protected environment.
- No database and no user data.

## Repository

```
app/                 Flask app, Dockerfile and 7 tests
infra/modules/       network, service, observability, cicd
runbooks/            On-call steps for errors and slow responses
scripts/             inject-regression.sh, which ran the second test
docs/                Architecture, SLO maths, experiments, post-mortem, security baseline, build log
docs/diagrams/       The pictures above: SVG source and PNG copies
screenshots/         Console captures from the build day
regression-timeline.json   Recorded times of the second test
```

## License

[MIT](LICENSE)
