---
name: opus-reports-read
description: |
  Reads interview evaluation reports in the Opus HR platform. Returns assessment
  results, candidate feedback, and evaluation text for a specific interview.
  Use this skill when someone asks for evaluations, interview results, candidate
  assessments, report cards, or how a candidate performed — for example "show me
  the evaluation for the Acme backend engineer", "what did the interviewer think
  of Jane", "get the interview report". Do NOT use this skill for searching
  candidates or interviews by keyword — use opus-search for general lookups.

  The skill handles the full workflow: authenticating with user credentials,
  resolving tenant context, searching for the interview if needed, fetching all
  reports with candidate info and full evaluation text, and returning the results.

  Configuration is stored in ~/.opus/config.json. If the config doesn't exist,
  the skill will ask the user for the required information and save it for future use.
  Defaults are provided for portal_url (https://app.opushr.pro) and graphql_endpoint
  (https://api.opushr.pro/graphql).
---

# Opus Reports Read

This skill returns all reports (evaluations) for a specific interview in the
Opus HR platform.

## Workflow

### Step 1: Load configuration

Read `references/config.md` and follow the configuration setup workflow.

> **API conventions:** All GraphQL requests in this skill follow the conventions in `references/graphql-api.md`. Review it before making API calls.

### Step 2: Gather input from the user

Ask the user what interview they want reports for. Two scenarios:

**A) User provides an interview UUID directly** — use it as-is.

**B) User describes the interview** (company name, job title, or both) — search for matching interviews. Use the search term to query both `companyName` and `jobTitle`:

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "query($filter: InterviewFilter, $first: Int) { interviews(filter: $filter, first: $first, orderBy: UPDATED_AT_DESC) { totalCount nodes { rowId companyName jobTitle createdAt } } }",
    "variables": {
      "filter": {
        "or": [
          { "companyName": { "includesInsensitive": "'"${search_term}"'" } },
          { "jobTitle": { "includesInsensitive": "'"${search_term}"'" } }
        ]
      },
      "first": 10
    }
  }'
```

If no interviews match, tell the user and ask them to try a different search term.

If multiple interviews match, present the results as a numbered list showing company name, job title, and creation date. Ask the user to specify which interview by number or by providing more details.

If exactly one interview matches, use it directly.

Once you have a single interview identified, save its `rowId`, `companyName`, and `jobTitle`.

**Note:** If the user provides a search term, you need to authenticate and resolve tenant first (step 3) before you can search. If the user provides a UUID directly, you can proceed through step 3 without an intermediate search.

### Step 3: Authenticate and resolve tenant

Read `references/auth.md` and follow the authentication and tenant resolution workflow.

### Step 4: Fetch interview and reports

Use the `GetInterview` query which returns the interview with all its reports via the `reportsByInterviewIdAndTenantId` computed field:

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "query($rowId: UUID!) { interview(rowId: $rowId) { rowId companyName jobTitle reports: reportsByInterviewIdAndTenantId(orderBy: UPDATED_AT_DESC) { nodes { rowId evaluation createdAt candidate: candidateTenant { firstName lastName email phone } } totalCount } } }",
    "variables": {
      "rowId": "'"${interview_id}"'"
    }
  }'
```

**Error handling:**
- If the response contains `errors`, inspect the error and surface it. Common causes:
  - Interview not found (wrong UUID) -> inform the user
  - Missing `manageReports` permission -> tell the user
  - Invalid `tenantId` -> tenant context issue, re-check with Step 3
- If `data.interview` is null, the interview does not exist or is in a different tenant -> inform the user
- If `reports.totalCount` is 0, the interview exists but has no reports yet -> inform the user

### Step 5: Return the results

Present the interview summary and all reports clearly.

**Interview summary:**
- Company: {companyName}
- Position: {jobTitle}
- Total reports: {totalCount}

**For each report, display:**
- **Candidate:** {firstName} {lastName} ({email}, {phone})
- **Portal URL:** {portal_url}/report/{rowId}
- **Evaluation:**
  ```
  {evaluation text}
  ```

If there are no reports, only show the interview summary and state that no reports exist yet.

## Important notes

- The `manageReports` capability is required to read reports.
- If the user provides a search term in step 2, you must complete step 3 first before you can search.
- Each report's candidate info comes from the `candidateTenant` relationship — always available unless the candidate was deleted.

## Example

**User:** "Show me the evaluations for the Acme Corp backend engineer interview"

**Skill actions:**
1. Loads `~/.opus/config.json` -> has all required fields
2. Authenticates and resolves tenant via `references/auth.md`
3. Searches interviews for "Acme Corp backend engineer"
4. Finds one match: Acme Corp / Backend Engineer
5. Fetches interview with reports
6. Returns interview summary with reports and evaluations

**Response:**
```
Interview: Backend Engineer at Acme Corp
Total reports: 2

--- Report 1 ---
Candidate: Jane Doe (jane.doe@example.com, +421900000001)
Portal: https://app.opushr.pro/report/rpt-001

Evaluation:
Jane demonstrated strong technical skills in Go and PostgreSQL.
She designed a microservice architecture for the coding exercise.
Communication was clear and she asked thoughtful questions about
the team's technology stack. Recommended for further consideration.

--- Report 2 ---
Candidate: John Smith (john.smith@example.com, +421900000002)
Portal: https://app.opushr.pro/report/rpt-002

Evaluation:
John has solid Kubernetes experience but his Go knowledge needs
improvement. He struggled with the concurrency exercise. His
team collaboration experience is good but technical fit for this
role is questionable.
```
