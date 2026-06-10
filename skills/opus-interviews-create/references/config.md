# Configuration

The skill stores configuration in `~/.opus/config.json`. Structure:

```json
{
  "user_email": "user@example.com",
  "user_password": "your-password",
  "graphql_endpoint": "https://api.opushr.pro/graphql",
  "agent_url": "https://interview.opushr.pro",
  "portal_url": "https://app.opushr.pro"
}
```

**Defaults:**
- `graphql_endpoint` -> `https://api.opushr.pro/graphql`
- `portal_url` -> `https://app.opushr.pro`
- `agent_url` -> `https://interview.opushr.pro`

### First-time setup

If `~/.opus/config.json` does not exist, ask the user for each required value before proceeding:

1. `user_email` — the email used to authenticate
2. `user_password` — the password
3. `graphql_endpoint` — press Enter to accept default (`https://api.opushr.pro/graphql`)
4. `agent_url` — press Enter to accept default (`https://interview.opushr.pro`)
5. `portal_url` — press Enter to accept default (`https://app.opushr.pro`)

After collecting all values, save them to `~/.opus/config.json` and confirm.

### Loading configuration

Read `~/.opus/config.json`. If any of `graphql_endpoint`, `user_email`, or `user_password` are missing, run the first-time setup above. If the file doesn't exist, run the first-time setup.
