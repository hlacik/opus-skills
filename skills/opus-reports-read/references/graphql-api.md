# GraphQL API Conventions

This skill calls the Opus HR GraphQL API. These conventions apply to every API request.

### Shell variable quoting

Variables embedded in JSON payloads follow this bash pattern — close the outer single-quoted JSON string, expand the variable in double quotes, then resume single-quoting:

```
"'"${variable_name}"'"
```

Example: `"email": "'"${email}"'"` becomes `"email": "jane@example.com"` in the actual request.

### Request body structure

All requests use PostGraphile's standard format:

```json
{
  "query": "mutation|query($var: Type!) { ... }",
  "variables": { ... }
}
```

### Response structure

Successful mutations return `"data": { "operationName": { "result": ... } }`. The exact path depends on the operation — each step in the skill shows the specific field to extract.

### Error handling

The API returns GraphQL errors inside HTTP 200 responses:

```json
{
  "errors": [{"message": "description", "extensions": {"code": "..."}}]
}
```

Always check for errors on every response. Common causes:
- Missing capability permission (check the skill's "Important notes")
- Invalid tenant context
- Invalid or expired JWT
- Business rule violations (duplicate entries, etc.)
