---
name: opus-search
description: |
  Searches for candidates or interviews in the Opus HR platform by name, email,
  phone, company name, or job title using the GraphQL API.
  Use this skill when someone wants to look up people (candidates) or job postings
  (interviews) by keyword — for example "find candidates named Jane", "search for
  Acme Corp interviews", "look up John's phone number". This is for finding records,
  not for reading interview evaluations/reports or creating new records.

  The skill handles the full workflow: authenticating with user credentials,
  resolving tenant context, constructing the appropriate GraphQL search filter,
  executing the search with pagination, and returning formatted results with
  portal URLs.

  Configuration is stored in ~/.opus/config.json. If the config doesn't exist,
  the skill will ask the user for the required information and save it for future use.
  Defaults are provided for portal_url (https://app.opushr.pro) and graphql_endpoint
  (https://api.opushr.pro/graphql).
---

# Opus Search

This skill searches candidates and interviews in the Opus HR platform and returns
formatted results with portal URLs.

## Workflow

### Step 1: Load configuration

Read `references/config.md` and follow the configuration setup workflow.

> **API conventions:** All GraphQL requests in this skill follow the conventions in `references/graphql-api.md`. Review it before making API calls.

### Step 2: Understand what to search

Determine what to search and the search query from the user's request:

- If the user asks about **people, candidates, applicants** or mentions names/emails/phones — search **candidates**
- If the user asks about **jobs, positions, interviews, openings, roles** or mentions company names/job titles — search **interviews**
- If ambiguous, ask the user: "Would you like to search candidates or interviews?"

Extract the search query from the request. For **interview searches**, go a step further: try to separate the company name from the job role. Users often give both, and searching them together is much more precise than searching a single term across both fields.

Look for **company name** clues:
- The phrase following prepositions like **"at"**, **"for"**, **"with"** is usually the company name. For example, "backend engineer at Acme Corp" → company = "Acme Corp"
- If you find multiple candidates (e.g., "frontend at Google and backend at Amazon"), use the first one or ask the user to clarify
- If no clear preposition is present, check for terms that look like company names (proper nouns, capitalized words that aren't job titles)

The **remaining text** (the query without the company name) is the role/position term — job title, skills, seniority level, or keywords describing the position.

If you can cleanly split the query into a company term and a role term, note both separately. You'll use them together in Step 4 for a precise `and` filter. If you can't split (just a company name, just a job title, or a single word), use the full query as a single general term.

For **candidate searches**, keep the full query as-is — there are more indexed fields and no natural split between field types.

If the user wants to see a specific page beyond the first, note their requested page number. Default to `first: 20` results per page.

**Note:** The skill performs read-only search. You cannot create or modify records — only find and display them.

### Step 3: Authenticate and resolve tenant

Read `references/auth.md` and follow the authentication and tenant resolution workflow.

### Step 4: Execute the search

Build the search filter and query the appropriate entity type. Both use the `includesInsensitive` operator (case-insensitive substring match) with `or` to search across multiple indexed fields.

#### Searching candidates

Indexed search fields: `firstName`, `lastName`, `email`, `phone`.

**Do not search on `cv`** — it has no index and filtering will be slow on large datasets.

Execute the query:

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "query($filter: CandidateFilter, $first: Int, $offset: Int) { candidates(filter: $filter, first: $first, offset: $offset, orderBy: UPDATED_AT_DESC) { totalCount nodes { rowId firstName lastName email phone createdAt } } }",
    "variables": {
      "filter": {
        "or": [
          { "firstName": { "includesInsensitive": "'"${query}"'" } },
          { "lastName": { "includesInsensitive": "'"${query}"'" } },
          { "email": { "includesInsensitive": "'"${query}"'" } },
          { "phone": { "includesInsensitive": "'"${query}"'" } }
        ]
      },
      "first": 20,
      "offset": 0
    }
  }'
```

#### Searching interviews

Indexed search fields: `companyName`, `jobTitle`.

**Do not search on `companyInfo`, `jobDescription`, or `jobRequirements`** — they have no index and filtering will be slow on large datasets.

Use the parsed terms from Step 2. There are two approaches depending on what you extracted:

**A) You identified both a company name and a role term** — use `and` to pair them. This gives precise results by requiring both the company field and the role field to match.

Execute with the paired query:

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "query($filter: InterviewFilter, $first: Int, $offset: Int) { interviews(filter: $filter, first: $first, offset: $offset, orderBy: UPDATED_AT_DESC) { totalCount nodes { rowId companyName companyInfo jobTitle jobDescription jobRequirements createdAt } } }",
    "variables": {
      "filter": {
        "and": [
          { "companyName": { "includesInsensitive": "'"${company_term}"'" } },
          { "jobTitle": { "includesInsensitive": "'"${role_term}"'" } }
        ]
      },
      "first": 20,
      "offset": 0
    }
  }'
```

**B) You have only a single general search term** (just a company name, just a job title, or couldn't split the query) — use `or` to search both fields.

Execute with the general query:

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "query($filter: InterviewFilter, $first: Int, $offset: Int) { interviews(filter: $filter, first: $first, offset: $offset, orderBy: UPDATED_AT_DESC) { totalCount nodes { rowId companyName companyInfo jobTitle jobDescription jobRequirements createdAt } } }",
    "variables": {
      "filter": {
        "or": [
          { "companyName": { "includesInsensitive": "'"${query}"'" } },
          { "jobTitle": { "includesInsensitive": "'"${query}"'" } }
        ]
      },
      "first": 20,
      "offset": 0
    }
  }'
```

#### Pagination

If the user wants more results beyond the first page, adjust the `offset` parameter:
- Page 1: `offset: 0`
- Page 2: `offset: 20`
- Page N: `offset: (N-1) * pageSize`

You can also adjust `first` if the user wants more/fewer results per page.

**Error handling:**
- If the response contains `errors`, inspect the error and surface it. Common causes:
  - Missing `manageCandidates` permission for candidate search -> inform the user
  - Missing `manageInterviews` permission for interview search -> inform the user
  - Invalid `tenantId` -> tenant context issue, re-check with Step 3
- If `data.candidates` or `data.interviews` is null, the user may lack the required permission
- Always check `totalCount` — a count of 0 means no matches (not an error)

### Step 5: Return the results

Present the search results clearly. Start with a summary line showing the total count, then list each result.

**Candidate results format:**

For each candidate found, show:
- **Name:** {firstName} {lastName}
- **Email:** {email}
- **Phone:** {phone}
- **Portal URL:** {portal_url}/candidate/{rowId}

**Interview results format:**

For each interview found, show:
- **Company:** {companyName}
- **Position:** {jobTitle}
- **Created:** {createdAt}
- **Portal URL:** {portal_url}/interview/{rowId}

**When there are no results:**

Tell the user no matching records were found and suggest they try a different search term. Remind them that only indexed fields are searchable (candidates: name, email, phone; interviews: company name, job title).

**When there are results across multiple pages:**

Note the current page and total pages at the bottom. Offer to show the next page if there are more results.

Example summary:

> Found 2 candidates matching "Jane":
>
> --- Result 1 ---
> **Name:** Jane Doe
> **Email:** jane.doe@example.com
> **Phone:** +421900000001
> **Portal URL:** https://app.opushr.pro/candidate/abc-123
>
> --- Result 2 ---
> **Name:** Jane Smith
> **Email:** jane.smith@example.com
> **Phone:** +421900000002
> **Portal URL:** https://app.opushr.pro/candidate/def-456
>
> Page 1 of 1 (2 total results)

## Important notes

- Only indexed fields are searchable. Candidate fields: firstName, lastName, email, phone. Interview fields: companyName, jobTitle. Searching unindexed fields (cv, companyInfo, jobDescription, jobRequirements) will be slow on large datasets — avoid it.
- The `manageCandidates` capability is required to search candidates. The `manageInterviews` capability is required to search interviews. If a search returns no results or errors, the user may lack the required capability.
- This is a read-only operation — it searches and displays results only. It does not create or modify any records.

## Example

**Example 1 — Search candidates by name:**

**User:** "Find candidates named Jane in my tenant"

**Skill actions:**
1. Loads `~/.opus/config.json` -> has all required fields
2. Determines entity type: candidates (user mentioned "candidates" and a name)
3. Authenticates and resolves tenant via `references/auth.md`
4. Executes candidate search with `includesInsensitive` on firstName, lastName, email, phone for "Jane"
5. Returns formatted results with portal URLs

**Response:**
> Found 2 candidates matching "Jane":
>
> --- Result 1 ---
> **Name:** Jane Doe
> **Email:** jane.doe@example.com
> **Phone:** +421900000001
> **Portal URL:** https://app.opushr.pro/candidate/abc-123
>
> --- Result 2 ---
> **Name:** Jane Smith
> **Email:** jane.smith@example.com
> **Phone:** +421900000002
> **Portal URL:** https://app.opushr.pro/candidate/def-456
>
> Page 1 of 1 (2 total results)

**Example 2 — Search interviews by company and role:**

**User:** "Search for interviews about backend engineers at Acme Corp"

**Skill actions:**
1. Loads config, authenticates and resolves tenant via `references/auth.md`
2. Determines entity type: interviews (user mentioned "interviews" with a job title and company)
3. Parses query: identifies company term "Acme Corp" (after "at"), role term "backend engineer" (remaining text)
4. Executes paired interview search using `and`: companyName includes "Acme Corp" AND jobTitle includes "backend engineer"
5. Returns formatted results

**Response:**
> Found 1 interview matching "backend engineer" at "Acme Corp":
>
> --- Result 1 ---
> **Company:** Acme Corp
> **Position:** Backend Engineer
> **Created:** 2026-01-15T10:30:00Z
> **Portal URL:** https://app.opushr.pro/interview/xyz-789
>
> Page 1 of 1 (1 total result)

If there were no results with the paired search, fall back to a general OR search with just one of the terms. Explain to the user that the specific combination wasn't found and show broader matches.
