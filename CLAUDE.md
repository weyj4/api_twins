# CLAUDE.md — Instructions for generating API Twin PRDs

This repo contains PRDs for building shallow clones of public APIs. Use the workflow below to add new API twins.

## Project structure

```
api_twins/
  {api_name}/
    {api_name}_spec.md   # Human-readable API spec
    prd.json             # Ralph-format PRD for autonomous implementation
```

## Workflow for adding a new API twin

### Step 1: Research the target API

Read the target API's public documentation thoroughly. Focus on:
- Authentication method (API keys, OAuth, etc.)
- Base URL and versioning scheme
- Core resources and their CRUD endpoints
- Request/response shapes (JSON schemas)
- Pagination format (cursor, offset, etc.)
- Error response format
- Rate limiting headers
- Any idiosyncratic conventions (e.g. Stripe's form-encoded bodies)

### Step 2: Write the spec

Create `{api_name}/{api_name}_spec.md` covering:
- Global conventions (auth, content-type, pagination, errors)
- Each resource group with its endpoints, parameters, and example responses
- Keep it practical — only include the most-used endpoints, not every obscure sub-resource

Use `stripe/stripe_spec.md` as a reference for format and level of detail.

### Step 3: Generate the PRD

Use the `/prd` skill to generate a PRD from the spec. The PRD should:
- Target a Node.js/TypeScript Express server
- Use in-memory storage (no database)
- Accept dummy auth tokens (e.g. any key with the right prefix)
- Return correctly-shaped JSON with realistic dummy data
- Include pagination, error handling, and standard middleware
- Break the work into incremental user stories ordered by dependency

### Step 4: Convert to Ralph format

Use the `/ralph` skill to convert the PRD into `prd.json` format. This produces a structured JSON file that Ralph Wiggum can consume to build the twin autonomously, story by story.

Place the output at `{api_name}/prd.json`.

## Conventions

- **Port**: Each twin should run on a unique port. Use 12111 + offset (Stripe = 12111).
- **Auth**: Accept any token with the service's test prefix (e.g. `sk_test_*` for Stripe).
- **Storage**: In-memory only. No databases.
- **Scope**: Cover the most commonly used endpoints. A good target is 8-15 resource groups.
- **ID format**: Match the target API's ID format (e.g. Stripe uses `cus_`, `pi_` prefixes).

## Good candidates for new twins

- GitHub REST API
- Twilio
- SendGrid
- Slack Web API
- OpenAI API
- AWS S3 (REST API subset)
- Shopify Admin API
