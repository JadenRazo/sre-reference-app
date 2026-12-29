# Build the lab in your own AWS account

The lab this repository describes was removed on 29 April 2026. These steps follow the current Terraform code, which was
tightened in August 2026, after the last build. They have not been run against AWS since then.

You need an AWS account you can delete things in, Terraform 1.15.3 or newer, Docker, and the AWS CLI. The original build used
`us-west-2`.

## 1. Create the infrastructure

```sh
cd infra
terraform init
terraform plan  -var "alarm_email=YOUR_EMAIL"
terraform apply -var "alarm_email=YOUR_EMAIL"
```

Pass `alarm_email` every time. Without it, Terraform uses the default address in `variables.tf`. AWS sends a confirmation
email, and alarms reach you only after you accept it.

The first apply starts a public placeholder image. It does not answer on port 8080, so the targets stay unhealthy until you
deploy the app.

## 2. Push the app image

ECR tags cannot be overwritten, so use the commit SHA as the tag and not `latest`.

```sh
REPO=$(terraform output -raw ecr_repository_url)
TAG=$(git rev-parse HEAD)

aws ecr get-login-password --region us-west-2 | docker login --username AWS --password-stdin "${REPO%%/*}"
docker build --platform linux/amd64 -t "$REPO:$TAG" ../app
docker push "$REPO:$TAG"
```

## 3. Run it on ECS

Terraform registers the new task definition, but it ignores changes to the running service on purpose. Point the service at
the newest revision yourself:

```sh
terraform apply -var "alarm_email=YOUR_EMAIL" -var "container_image=$REPO:$TAG"

aws ecs update-service --region us-west-2 --cluster sre-app-cluster --service sre-app --task-definition sre-app
aws ecs wait services-stable --region us-west-2 --cluster sre-app-cluster --services sre-app
```

`terraform output` prints the load balancer address. `curl http://<that address>/health` should return 200.

## 4. Deploy from GitHub Actions (optional)

In a fork, set the `github_repo` variable to your repository and change `AWS_DEPLOY_ROLE_ARN` in
`.github/workflows/deploy.yml` to your `deploy_role_arn` output. Then start the `deploy` workflow by hand and type
`deploy-lab`. A push never deploys.

## 5. Repeat the bad release test (optional)

```sh
scripts/inject-regression.sh --skip-all-clear-wait
```

This makes 30% of requests fail on purpose, waits for the alarm and rolls back. It writes `regression-timeline.json`, so use
`--out` to keep the recorded file. The run on 29 April 2026 cost about $0.50 for about 30 minutes.

## Cost and removal

Estimated idle cost from the April 2026 build, in `us-west-2` with two tasks. Check current prices first:

| Resource | Per day | Per month |
| --- | --- | --- |
| NAT gateway (1) | about $1.08 | about $32 |
| Application Load Balancer | about $0.60 | about $18 |
| ECS Fargate (2 tasks, 256 CPU, 512 MB) | about $0.96 | about $29 |
| CloudWatch logs, dashboard and alarms | about $0.05 | about $1.50 |
| Total | about $2.69 | about $80 |

Remove everything when you are done:

```sh
cd infra
terraform destroy
```

Check that `aws ecs list-clusters` no longer lists `sre-app-cluster` and that
`aws ec2 describe-vpcs --filters Name=tag:Project,Values=sre-app` returns no VPC.
