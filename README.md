# Opus Skills

Agent skills for the [Opus HR](https://opushr.pro) platform — candidate management, interviews, evaluation reports, and search.

## Installation

Install all skills with a single command:

```bash
npx skills add hlacik/opus-skills
```

### Common variations

| Command | Description |
|---|---|
| `npx skills add hlacik/opus-skills --list` | List available skills without installing |
| `npx skills add hlacik/opus-skills --skill opus-candidates-create` | Install a specific skill |
| `npx skills add hlacik/opus-skills --skill opus-candidates-create --skill opus-search` | Install multiple specific skills |
| `npx skills add hlacik/opus-skills --all` | Install all skills (non-interactive) |
| `npx skills add hlacik/opus-skills -a opencode` | Install to a specific agent only |
| `npx skills add hlacik/opus-skills -g` | Install globally (available across all projects) |

By default, skills are installed to your **project** (`./<agent>/skills/`). Use `-g` for a **global** install (`~/<agent>/skills/`).

## Available Skills

| Skill | Description |
|---|---|
| `opus-candidates-create` | Creates candidates with optional CV upload in the Opus HR platform |
| `opus-interviews-create` | Creates interviews / job postings in the Opus HR platform |
| `opus-reports-read` | Reads interview evaluation reports with candidate feedback |
| `opus-search` | Searches for candidates or interviews by name, email, phone, company, or job title |

## Usage

Once installed, your coding agent will automatically activate the relevant skill when the conversation matches its trigger phrases. For example:

- *"Add Jane Doe as a candidate"* → `opus-candidates-create`
- *"Schedule an interview for the backend role"* → `opus-interviews-create`
- *"Show me the evaluation for that interview"* → `opus-reports-read`
- *"Find candidates from Acme Corp"* → `opus-search`

## Configuration

Skills authenticate against the Opus HR GraphQL API using credentials stored at `~/.opus/config.json`:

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
- `graphql_endpoint` → `https://api.opushr.pro/graphql`
- `portal_url` → `https://app.opushr.pro`
- `agent_url` → `https://interview.opushr.pro`

### First-time setup

If `~/.opus/config.json` does not exist, the skill will prompt you for each required value. Press Enter to accept the defaults for `graphql_endpoint`, `portal_url`, and `agent_url`.

## Updating & Removing

```bash
# Update all installed skills
npx skills update

# Remove a specific skill
npx skills remove opus-search

# Remove interactively
npx skills remove
```

## Further Reading

- [Skills CLI documentation](https://github.com/vercel-labs/skills)
- [Agent Skills Specification](https://agentskills.io)
- [Discover more skills](https://skills.sh)
