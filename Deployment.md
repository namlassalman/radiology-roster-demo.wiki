# Deployment

Only the **integration lead** deploys, from the main clone. Claimed (feature) clones never
deploy. There is one environment and no CI pipeline.

## Deploy

```bash
npx cdk deploy --profile deploy
```

- One stack, `RosterApp`, in the Region of the `deploy` profile (`us-west-2` or `us-east-1`).
- The account is already bootstrapped for CDK. Never run `cdk bootstrap`.
- The deployment role only allows S3, CloudFront, Cognito, API Gateway, Lambda, DynamoDB and CloudWatch Logs, and IAM roles named after the stack. So never set physical resource names, and add no other services.
- The Lambda is bundled with esbuild (`NodejsFunction`), with no Docker.

When to deploy: once after the walking skeleton, then after each Unit lands on `main`.

## After each deploy

1. `npm run smoke`: the page loads and `/api/*` without a token gets 401.
2. Sign in to `SiteUrl` as `coord1` and as a doctor, and check the page.
3. The first time only: create the test users (`coord1`, `asha.rao`, `ben.ochieng`, `chen.li`, `dana.novak`) in the user pool, typing their passwords at the terminal, then run `npm run seed`. Running seed twice leaves the same data.

## Roll back and tear down

- Roll back by redeploying the previous `main` commit.
- At the end of the workshop, remove everything with `npx cdk destroy`. Tables, the bucket and the user pool are all set to be destroyed with the stack.
