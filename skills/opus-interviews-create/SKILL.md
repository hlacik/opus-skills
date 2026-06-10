---
name: opus-interviews-create
description: |
  Creates interviews in the Opus HR platform via the PostGraphile GraphQL API.
  Use this skill whenever someone wants to set up a new interview, create an interview
  record, schedule an interview, or post a job opening in the Opus HR system.
  Also triggers on phrases like "create interview", "set up interview", "new interview",
  "schedule interview", "add interview", "post a job", "create a job posting" when
  the context involves the Opus HR platform.

  The skill handles the full workflow: authenticating with user credentials,
  resolving tenant context, creating the interview record via GraphQL mutation,
  and returning both the portal interview URL and the HR agent URL for live
  audio interviews.

  Configuration is stored in ~/.opus/config.json. If the config doesn't exist,
  the skill will ask the user for the required information and save it for future use.
  Defaults are provided for portal_url (https://app.opushr.pro) and agent_url (https://interview.opushr.pro).
---

# Opus Interviews Creator

This skill creates an interview in the Opus HR platform and returns access URLs.

## Workflow

### Step 1: Load configuration

Read `references/config.md` and follow the configuration setup workflow.

> **API conventions:** All GraphQL requests in this skill follow the conventions in `references/graphql-api.md`. Review it before making API calls.

### Step 2: Gather interview details from the user

You need these fields to create an interview:

| Label | GraphQL field | Required | Description |
|---|---|---|---|
| Company Name | `companyName` | Yes | Company name |
| Job Title | `jobTitle` | Yes | Job title for the position |
| Job Description | `jobDescription` | Yes | Detailed role description |
| Job Requirements | `jobRequirements` | Yes | Specific requirements |
| Company Information | `companyInfo` | Yes | Company background info |

If the user provides all 5 fields in their request, use them directly. If any of the 5 fields is missing, ask the user for it by its friendly label (e.g. "What's the company name?"). Don't proceed until you have all 5: Company Name, Job Title, Company Information, Job Description, and Job Requirements.

**Important:** The skill creates interview only. The user might try to also add candidate at the same time. In that case, inform user that you can only create an interview and candidate/interview linking is a separate action.

### Step 3: Authenticate and resolve tenant

Read `references/auth.md` and follow the authentication and tenant resolution workflow.

### Step 4: Create the interview

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "mutation($input: CreateInterviewInput!) { createInterview(input: $input) { interview { rowId companyName jobTitle tenantId createdAt } } }",
    "variables": {
      "input": {
        "interview": {
          "tenantId": "'"${tenant_id}"'",
          "companyName": "'"${company_name}"'",
          "companyInfo": "'"${company_info}"'",
          "jobTitle": "'"${job_title}"'",
          "jobDescription": "'"${job_description}"'",
          "jobRequirements": "'"${job_requirements}"'"
        }
      }
    }
  }'
```

Parse `rowId` from the response.

**Error handling:** If the response contains `errors`, inspect the error message and surface it to the user. Common errors:
- Missing `manageInterviews` permission → tell the user they don't have permission to create interviews
- Invalid `tenantId` → tenant context issue, re-check with Step 3

### Step 5: Return the URLs

Construct and return both URLs:

- **Portal URL:** `{portal_url}/interview/{rowId}`
  - Example: `https://app.opushr.pro/interview/a1b2c3d4-...`

- **Agent URL:** `{agent_url}/{rowId}`
  - Example: `https://interview.opushr.pro/a1b2c3d4-...`

Present the result clearly to the user. For example:

> Interview created successfully!
>
> **Position:** Backend Engineer at Acme Corp
> **Portal URL:** https://app.opushr.pro/interview/a1b2c3d4-...
> **Agent URL (HR interview):** https://interview.opushr.pro/a1b2c3d4-...

## Important notes

- The `manageInterviews` capability is required on the user's membership to create interviews.

## Example

**User:** "Create an interview. Company name is Acme Corp, they're a SaaS company. The role is Backend Engineer, they build APIs and microservices. Requirements: 3+ years Go, experience with PostgreSQL and Kubernetes."

**Skill actions:**
1. Loads `~/.opus/config.json`
2. Checks config has all required fields — it does
3. Authenticates and resolves tenant via `references/auth.md`
4. Calls `createInterview` with all 5 interview fields
5. Parses `rowId` from response
6. Constructs and returns URLs

**Response:**
> Interview created successfully!
> **Position:** Backend Engineer at Acme Corp
> **Portal URL:** https://app.opushr.pro/interview/abc-123
> **Agent URL (HR interview):** https://interview.opushr.pro/abc-123
