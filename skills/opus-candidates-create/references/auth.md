# Authentication and Tenant Resolution

Use this workflow to authenticate a user and resolve their tenant context for Opus HR GraphQL API calls.

## Authenticate

```bash
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  --data '{
    "query": "mutation($input: AuthenticateUserInput!) { authenticateUser(input: $input) { result } }",
    "variables": {
      "input": {
        "userEmail": "'"${user_email}"'",
        "userPassword": "'"${user_password}"'"
      }
    }
  }'
```

Parse `result` from the response — this is the JWT. The response looks like: `{"data":{"authenticateUser":{"result":"JWT_TOKEN"}}}`. If the response contains `errors` or `result` is null/empty, the credentials are invalid.

## Resolve tenant

Decode the JWT payload to check for a `tenant_id` claim:

```bash
echo "${jwt}" | cut -d. -f2 | base64 -d 2>/dev/null | python3 -m json.tool 2>/dev/null || \
echo "${jwt}" | cut -d. -f2 | base64 -d 2>/dev/null | python -m json.tool
```

### Case A: JWT has `tenant_id` → use it directly

### Case B: JWT has no `tenant_id` → multi-tenant user
List visible tenants, ask user to pick one, then switch:

```bash
# List visible tenants
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "{ tenants(first: 20) { totalCount nodes { rowId name isActive } } }"
  }'

# Parse the response, present names + rowIds to user, ask which to use
# Then switch to the selected tenant:
curl -s "${graphql_endpoint}" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${jwt}" \
  --data '{
    "query": "mutation($input: SwitchTenantInput!) { switchTenant(input: $input) { result } }",
    "variables": {
      "input": {
        "tenantId": "'"${tenant_id}"'"
      }
    }
  }'
```

Save the new JWT from the `switchTenant` result and use it for subsequent API calls. If the tenant list is empty, the user has no access to any active tenants.

### Case C: JWT has `tenant_id` but operations fail → fall back to case B

## Important

- Do not store the JWT — it expires. Re-authenticate each time the skill runs.
- The config file contains a plain-text password. Don't display it when reading the file. If the user needs to update credentials, tell them to edit `~/.opus/config.json` directly.
