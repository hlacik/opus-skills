---
name: opus-candidates-create
description: |
  Creates candidates in the Opus HR platform via the PostGraphile GraphQL API.
  Use this skill whenever someone wants to add a new candidate, create a candidate
  record, register a job applicant, upload a candidate CV, or add a person to
  the candidate database in the Opus HR system.
  Also triggers on phrases like "add candidate", "create candidate", "register
  candidate", "new applicant", "upload CV", "add a person as candidate", "record
  a candidate" when the context involves the Opus HR platform.

  The skill handles the full workflow: authenticating with user credentials,
  resolving tenant context, creating the candidate record with optional CV via
  GraphQL mutation, and returning the portal candidate URL.

  Configuration is stored in ~/.opus/config.json. If the config doesn't exist,
  the skill will ask the user for the required information and save it for future use.
  Defaults are provided for portal_url (https://app.opushr.pro) and graphql_endpoint
  (https://api.opushr.pro/graphql).
---

# Opus Candidates Creator

This skill creates a candidate record in the Opus HR platform and returns the
portal URL. The candidate can later be looked up by phone number during HR
agent live audio interviews, and if a CV was provided, the agent will use it
to ask relevant questions.

## Workflow

### Step 1: Load configuration

Read `references/config.md` and follow the configuration setup workflow.

> **API conventions:** All GraphQL requests in this skill follow the conventions in `references/graphql-api.md`. Review it before making API calls.

### Step 2: Gather candidate details from the user

You need these fields to create a candidate:

| Label | GraphQL field | Required | Description |
|---|---|---|---|
| First Name | `firstName` | Yes | Candidate's first name |
| Last Name | `lastName` | Yes | Candidate's last name |
| Email | `email` | Yes | Candidate's email address |
| Phone | `phone` | Yes | E.164 format (e.g. +420777307745) |
| CV | `cv` | No | Candidate's CV in markdown format |

If the user provides all required fields in their request, use them directly. If any of the 4 required fields is missing, ask the user for it by its friendly label. Don't proceed until you have all 4.

For the optional `cv` field, if the user provides CV text, ask if they want it included. If they don't mention a CV, proceed without it.

### Step 3: Authenticate and resolve tenant

Read `references/auth.md` and follow the authentication and tenant resolution workflow.

### Step 4: Create the candidate

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "mutation($input: CreateCandidateInput!) { createCandidate(input: $input) { candidate { rowId firstName lastName email phone tenantId } } }",
    "variables": {
      "input": {
        "candidate": {
          "tenantId": "'"${tenant_id}"'",
          "firstName": "'"${first_name}"'",
          "lastName": "'"${last_name}"'",
          "email": "'"${email}"'",
          "phone": "'"${phone}"'"
        }
      }
    }
  }'
```

If the user provided a CV, include the `cv` field:

```json
"candidate": {
  "tenantId": "'"${tenant_id}"'",
  "firstName": "'"${first_name}"'",
  "lastName": "'"${last_name}"'",
  "email": "'"${email}"'",
  "phone": "'"${phone}"'",
  "cv": "'"${cv}"'"
}
```

Parse `rowId` from the response.

**Error handling:** The API returns generic error messages (e.g. `"An error occurred"` with a hash). When the mutation fails, query existing candidates by email and phone to diagnose the issue:

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "query($filter: CandidateFilter) { candidates(filter: $filter, first: 5) { totalCount nodes { rowId firstName lastName email phone } } }",
    "variables": {
      "filter": {
        "or": [
          { "email": { "equalTo": "'"${email}"'" } },
          { "phone": { "equalTo": "'"${phone}"'" } }
        ]
      }
    }
  }'
```

If a matching candidate is found, tell the user it already exists and share the details. If no match is found, surface the generic error. Other possible causes:
- Missing `manageCandidates` permission
- Invalid `tenantId` -> re-check with Step 3

### Step 5: Return the portal URL

Construct and return the portal URL:

- **Portal URL:** `{portal_url}/candidate/{rowId}`
  - Example: `https://app.opushr.pro/candidate/a1b2c3d4-...`

Present the result clearly to the user. For example:

> Candidate created successfully!
>
> **Name:** Jane Doe
> **Email:** jane.doe@example.com
> **Phone:** +420777307745
> **Portal URL:** https://app.opushr.pro/candidate/a1b2c3d4-...

If a CV was included, add `**CV:** Included`.

## Important notes

- The `manageCandidates` capability is required on the user's membership to create candidates.
- Phone numbers are unique per tenant. When a duplicate error occurs, the candidate already exists — share the existing record's portal URL.

## Example

**User:** "Add a candidate. Jane Doe, jane.doe@example.com, phone 777307745, and here's her CV: Jane has 5 years of React experience working on enterprise SaaS platforms..."

**Skill actions:**
1. Loads `~/.opus/config.json`
2. Checks config has all required fields — it does
3. Gathers details: firstName=Jane, lastName=Doe, email=jane.doe@example.com, phone=777307745, cv="Jane has 5 years of React experience..."
4. Authenticates and resolves tenant via `references/auth.md`
5. Calls `createCandidate` with all fields including CV
6. Parses `rowId` from response
7. Constructs and returns portal URL

**Response:**
> Candidate created successfully!
>
> **Name:** Jane Doe
> **Email:** jane.doe@example.com
> **Phone:** +420777307745
> **CV:** Included (33 words)
> **Portal URL:** https://app.opushr.pro/candidate/abc-123
