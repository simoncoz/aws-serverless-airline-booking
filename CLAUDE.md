# CLAUDE.md — AWS Serverless Airline Booking

This file provides guidance to AI assistants (Claude Code and others) working in this repository.

---

## Project Overview

This is a **reference serverless application** built on AWS that demonstrates production-grade patterns for a multi-service airline booking system. It combines AWS Amplify, AppSync (GraphQL), Lambda, Step Functions, DynamoDB, SNS, and Stripe into a cohesive architecture.

**Live demo stack**: Vue.js SPA + AWS Amplify Console CI/CD, deployed entirely serverlessly.

---

## Repository Structure

```
aws-serverless-airline-booking/
├── amplify/                    # Amplify CLI backend config (auth, API, GraphQL schema)
│   └── backend/
│       ├── api/                # AppSync GraphQL API definition
│       └── auth/               # Cognito User Pool configuration
├── src/
│   ├── backend/
│   │   ├── booking/            # Booking service — Python, Step Functions, SAM
│   │   ├── catalog/            # Flight catalog — AppSync VTL resolvers, SAM
│   │   ├── loyalty/            # Loyalty service — TypeScript, REST API, SAM
│   │   ├── payment/            # Payment service — Python, Stripe SAR, SAM
│   │   └── shared/libs/        # Lambda Layer — shared Python dependencies
│   ├── frontend/               # Vue.js + Quasar SPA
│   ├── e2e-tests/              # Cypress end-to-end tests
│   └── perf-tests/             # Gatling performance tests
├── docs/                       # Architecture docs, decision log, getting started guide
├── media/                      # Architecture diagrams
├── bin/                        # Helper shell scripts
├── Makefile                    # Root-level orchestration
├── amplify.yml                 # Amplify Console CI/CD pipeline definition
├── .env                        # Sets PYTHONPATH for shared Lambda layer libs
├── .graphqlconfig.yml          # GraphQL IDE config
└── jsconfig.json               # JavaScript/Vue path aliases
```

---

## Technology Stack

### Frontend
- **Framework**: Vue.js with Quasar (v1.15.1)
- **State**: Vuex (modules per domain: catalog, booking, loyalty, profile)
- **Auth**: AWS Amplify Auth → Cognito User Pools
- **GraphQL**: AWS Amplify API → AppSync
- **Payment UI**: Stripe Elements (Stripe.js)
- **Build**: Quasar CLI (webpack-based)

### Backend Services

| Service | Language | Primary AWS Services | Notes |
|---------|----------|----------------------|-------|
| Catalog | VTL (Apache) | AppSync, DynamoDB | Flight search via GSI |
| Booking | Python 3.9 | Step Functions, DynamoDB, SNS, Lambda | Saga pattern; 5-step workflow |
| Payment | Python 3.9 | Lambda, API Gateway, Stripe SAR | Stripe pre-auth/collect/refund |
| Loyalty | TypeScript | Lambda, API Gateway, DynamoDB, SNS | REST API; airmile calculation |
| Shared Libs | Python 3.9 | Lambda Layers | aws-lambda-powertools, common deps |

### Infrastructure
- **IaC**: AWS SAM (`template.yaml` per service) + Amplify CLI
- **Deployment**: AWS Amplify Console (full CI/CD pipeline in `amplify.yml`)
- **Config store**: AWS SSM Parameter Store (`/{env}/service/{service}/{key}`)
- **Observability**: CloudWatch Logs, CloudWatch Metrics (EMF), AWS X-Ray

---

## Development Workflows

### Prerequisites

```bash
# Required tools
node >= 10, npm >= 6.13.4, yarn >= 1.21.1
python >= 3.7
poetry                    # Python dependency management
AWS SAM CLI               # SAM deployments
Docker                    # Required by SAM local
Amplify CLI >= 4.13.1
Stripe account (test keys)
```

### Backend (Python services — Booking, Payment)

Each Python service uses **Poetry** for dependencies and a **Makefile** for common tasks.

```bash
cd src/backend/booking      # or payment

make dev                    # Install dependencies via Poetry
make format                 # Run isort + black (code formatting)
make lint                   # Run flake8 (linting)
make test                   # Run pytest with coverage
make deploy                 # Deploy via SAM (requires AWS creds + env vars)
```

To invoke a Lambda locally:
```bash
sam local invoke ReserveBookingFunction --event src/reserve-booking/event.json
```

### Backend (TypeScript — Loyalty)

```bash
cd src/backend/loyalty

npm install                 # Install dependencies
npm run build               # Compile TypeScript → webpack bundle
npm test                    # Jest test suite
npm run lint                # tslint
make deploy                 # SAM deploy
```

### Frontend

```bash
cd src/frontend

npm install                 # Install dependencies
npm run serve               # Dev server (http://localhost:8080)
npm run build               # Production build (output: dist/)
npm run lint                # ESLint
```

Create `.dev.env` in `src/frontend/` with:
```
STRIPE_PUBLIC_KEY=pk_test_xxx
PAYMENT_CHARGE_URL=https://<api-gateway-url>/charge
```

### End-to-End Tests

```bash
cd src/e2e-tests

npm install
npm run test:ui             # Open Cypress (targets deployed backend)
npm run test:ui:dev         # Open Cypress (targets localhost:8080)
```

### Root Makefile

```bash
make init                   # Bootstrap environment and install tools
make deploy                 # Deploy all backend SAM services
make delete                 # Delete all CloudFormation stacks
```

---

## Deployment Architecture

### Amplify Console Pipeline (`amplify.yml`)

The CI/CD pipeline has two independent phases:

**Backend build:**
1. Installs Amplify CLI + SAM CLI
2. Runs `amplify push` (Cognito, AppSync, DynamoDB catalog)
3. Extracts outputs → writes to SSM Parameter Store
4. Deploys each SAM service (`booking`, `payment`, `loyalty`, `shared/libs`)

**Frontend build:**
1. Reads SSM parameters to build `.prod.env` (Stripe key, payment URL)
2. `npm run build` → Quasar/webpack → static SPA
3. Served via CloudFront with strict security headers

### SAM Templates

Each service has its own `template.yaml`. Key patterns:
- Lambda functions reference `Handler: module.lambda_handler` (Python) or `Handler: index.handler` (TypeScript)
- Environment variables pulled from SSM Parameter Store at deploy time
- DynamoDB table ARNs passed as parameters between stacks

### Environment Variables / Parameters

All runtime config lives in SSM Parameter Store under:
```
/{PARAM_PREFIX}/service/{service}/{resource}
```
Where `PARAM_PREFIX` is set per environment (e.g., `dev`, `prod`).

---

## Code Conventions

### Python (Booking, Payment, Shared Libs)

- **Formatting**: `black` (line length 80) + `isort`
- **Linting**: `flake8`
- **Dependencies**: Poetry (`pyproject.toml`)
- **Handler pattern**: Each Lambda function lives in its own directory:
  ```
  src/backend/booking/src/
  ├── reserve-booking/
  │   ├── reserve.py         # handler: reserve.lambda_handler
  │   └── event.json         # sample event for local invocation
  ├── confirm-booking/
  └── cancel-booking/
  ```
- **Observability**: Use `aws-lambda-powertools` decorators:
  ```python
  @logger.inject_lambda_context
  @tracer.capture_lambda_handler
  @metrics.log_metrics
  def lambda_handler(event, context): ...
  ```
- **Metrics**: Publish custom metrics via EMF (e.g., `SuccessfulBookings`, `ColdStart`)
- **Naming**: `snake_case` for functions/variables, `PascalCase` for CloudFormation logical IDs

### TypeScript (Loyalty)

- **Compiler**: `tsc` → bundled by webpack
- **Linting**: tslint
- **Tests**: Jest with `aws-sdk-mock`
- **Handler**: `src/index.ts` compiled to `dist/index.js`

### Frontend (Vue.js)

- **Vuex modules**: One module per domain in `src/store/{module}/`
  - `actions.js` — async backend calls
  - `mutations.js` — state changes (UPPER_SNAKE_CASE mutation names)
  - `state.js` — initial state
  - `graphql.js` — custom GraphQL operations
- **Components**: Reusable UI in `src/components/`, full-page views in `src/pages/`
- **Models**: Data formatting classes in `src/shared/` (e.g., `FlightClass`)
- **Documentation**: JSDoc style for all functions
- **Linting**: ESLint

### CloudFormation / SAM

- Resource logical IDs: `PascalCase` (e.g., `BookingTable`, `ReserveBookingFunction`)
- Outputs exported with `!Sub "${AWS::StackName}-ResourceName"` pattern
- Parameters use SSM dynamic references where possible

---

## Key Architectural Patterns

### Booking Saga (Step Functions)

The booking workflow is a saga pattern with compensating transactions:

```
Reserve Flight Seat
  → Reserve Booking (DynamoDB — UNCONFIRMED)
    → Collect Payment (Stripe charge)
      → Confirm Booking (DynamoDB — CONFIRMED)
        → Notify Customer (SNS)
```

On failure at any step, compensating Lambdas (cancel/refund) roll back previous steps.

### Loyalty Integration via SNS

When a booking is confirmed, an SNS notification triggers the Loyalty service to:
1. Calculate airmiles earned for the flight
2. Update the customer's loyalty record (DynamoDB)
3. Calculate tier status (Bronze / Silver / Gold based on airmile thresholds)

### Security Model

- **Authentication**: Cognito User Pools + JWT tokens
- **AppSync authorization**: `@auth` directives with `owner` and `groups` rules
- **Loyalty API**: IAM SigV4 signed requests only (no public access)
- **Payment API**: API Gateway resource policy + Lambda authorizer
- **Frontend CSP**: Strict Content-Security-Policy headers via CloudFront

### Shared Lambda Layer

`src/backend/shared/libs/` publishes a Lambda Layer containing:
- `aws-lambda-powertools` (Logger, Tracer, Metrics)
- Common third-party Python dependencies

All Python Lambda functions reference this layer to avoid bundling duplicates.

---

## Testing

### Unit / Integration Tests

| Service | Framework | Command |
|---------|-----------|---------|
| Booking | pytest + pytest-cov | `make test` or `poetry run pytest` |
| Payment | pytest + pytest-cov | `make test` or `poetry run pytest` |
| Loyalty | Jest + aws-sdk-mock | `npm test` |
| Frontend | (minimal) | `npm run test` |

Test files live in `tests/` directories within each service.

### E2E Tests (Cypress)

Located in `src/e2e-tests/`. Tests cover the full booking flow against a deployed environment. Requires a running backend (not mocked).

### Performance Tests (Gatling)

Located in `src/perf-tests/`. Gatling-based load tests for backend services.

---

## Important Files to Know

| File | Purpose |
|------|---------|
| `amplify.yml` | Full CI/CD pipeline definition — read before changing build steps |
| `amplify/backend/api/*/schema.graphql` | GraphQL schema — source of truth for API shape |
| `src/backend/booking/template.yaml` | Booking SAM template — Lambda functions + Step Functions state machine |
| `src/backend/booking/src/*/reserve.py` etc. | Lambda handler files |
| `src/frontend/src/store/` | Vuex state — all frontend business logic |
| `src/frontend/src/router/index.js` | Route definitions + auth guards |
| `docs/decision_log.md` | Architectural decisions and their rationale — read before proposing major changes |
| `docs/getting_started.md` | Deployment guide |
| `.env` | Sets `PYTHONPATH` to include shared Lambda layer libs locally |

---

## Common Gotchas

1. **PYTHONPATH**: The `.env` file at the root sets `PYTHONPATH` to include `src/backend/shared/libs/`. Source it before running Python services locally: `source .env`.

2. **Stripe test keys**: Use `pk_test_*` / `sk_test_*` keys only. Never commit real Stripe keys.

3. **Amplify vs SAM**: The Catalog service is managed via Amplify CLI (not SAM directly). Do not manually edit files under `amplify/backend/` that are auto-generated by Amplify.

4. **SSM Parameter Store**: Backend services read config from SSM at deploy time. If a deployment fails with a parameter error, check that the prior service stack (e.g., `shared/libs`) was deployed first.

5. **Step Functions definition**: The state machine definition is embedded in `template.yaml` using `DefinitionSubstitutions`. Editing the workflow requires updating both the ASL definition and the corresponding Lambda functions.

6. **Loyalty API auth**: The Loyalty service uses IAM authorization. Frontend calls go through AppSync, which uses an HTTP data source with SigV4 signing — not direct REST calls.

7. **DynamoDB GSIs**: The Catalog service uses GSIs for flight search by departure schedule. Adding new query patterns requires updating both the DynamoDB table definition and the AppSync resolver VTL.

---

## CI/CD Notes

- The **Amplify Console** is the primary CI/CD system — not GitHub Actions.
- Pushing to the tracked branch triggers the full pipeline defined in `amplify.yml`.
- Backend and frontend builds run independently; backend must succeed before frontend can read SSM parameters.
- Security headers are set in `amplify.yml` under `customHeaders` — do not remove them.

---

## References

- [AWS Lambda Powertools (Python)](https://docs.powertools.aws.dev/lambda/python/latest/)
- [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/)
- [AWS Amplify CLI](https://docs.amplify.aws/cli/)
- [Quasar Framework](https://quasar.dev/)
- [Project getting started guide](docs/getting_started.md)
- [Architectural decision log](docs/decision_log.md)
