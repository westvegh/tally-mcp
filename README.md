# Tally Workout MCP server

[Tally Workout](https://tallyworkout.app) is a strength-training log with a mobile app.
This repository is the public home of its remote MCP server. Connect Claude,
ChatGPT, Codex or any MCP client, and your assistant can read your logged
workouts and plan your next sessions into the Tally Workout app. You log the sets in
the app at the gym.

- **Server URL:** `https://mcp.tallyworkout.app/api/mcp`
- **Transport:** Streamable HTTP (no separate SSE endpoint)
- **Auth:** OAuth 2.1, or an API key from the Tally Workout app
- **Tools:** 25 (12 read, 13 write)

## What you need

- The [Tally Workout mobile app](https://tallyworkout.app) and a Tally Workout account (email, Google or Apple sign-in)
- An AI assistant that can connect to a remote MCP server

After you connect, ask your assistant:

> Plan my next week of training and add it to Tally Workout.

Then open the Tally Workout app. The planned days are there, ready to log.

## Connect your assistant

Step-by-step guides for each assistant: [tallyworkout.app/connect](https://tallyworkout.app/connect)

### Claude (web, desktop and phone)

Open [Tally Workout in the Claude Directory](https://claude.ai/directory/tally-workout),
click **Connect**, and sign in with your Tally Workout account.

### Claude Code

```bash
claude mcp add --scope user --transport http tally https://mcp.tallyworkout.app/api/mcp
```

Then run `/mcp` and sign in. On a headless or remote machine, use an
[API key](#api-keys) instead:

```bash
claude mcp add --scope user --transport http tally https://mcp.tallyworkout.app/api/mcp \
  --header "Authorization: Bearer your-key"
```

### Codex

In the Tally Workout app, create an API key: **Settings → API keys → Create key →
Codex**. Add this block to `~/.codex/config.toml`, put your key in place of
`your-key`, and restart Codex:

```toml
[mcp_servers.tally]
url = "https://mcp.tallyworkout.app/api/mcp"
http_headers = { "Authorization" = "Bearer your-key" }
```

### ChatGPT

ChatGPT connects to custom MCP servers on some plans only. Pro can read your
training. Business, Enterprise and Edu, with developer mode on, can also plan.
Steps: [tallyworkout.app/connect/chatgpt](https://tallyworkout.app/connect/chatgpt)

### Other MCP clients

A client with OAuth support needs only the server URL. It registers itself and
opens Tally Workout's sign-in page.

```json
{
  "mcpServers": {
    "tally": {
      "type": "http",
      "url": "https://mcp.tallyworkout.app/api/mcp"
    }
  }
}
```

A client that takes a token instead (for example Hark or Perplexity) uses an
[API key](#api-keys). Send it on every request as
`Authorization: Bearer tally_ct_…`.

## API keys

Create a key in the Tally Workout app under **Settings → API keys**. Each key has one
access level:

| Access | What the assistant can do |
|---|---|
| Read only | Use the read tools |
| Read and plan | Everything except logging or changing finished workouts |
| Full access | Everything, including logging and changing finished workouts |

Keys do not expire. Revoke a key in the same screen. An OAuth connection can
use every tool.

## Tools

### Read

| Tool | What it returns |
|---|---|
| `get_training_context` | Planned days from today, the weight unit and, on request, recent workouts |
| `get_workout_history` | Logged workouts, newest first, set by set |
| `get_workout` | One finished workout by its id, set by set |
| `get_workout_versions` | The restorable versions of one finished workout, also a deleted one |
| `get_exercise_progress` | Progress for up to 10 exercises over the last 365 days, with top sets and estimated 1RM |
| `get_training_summary` | Weekly totals for 1 to 12 weeks: workouts, sets, volume, sets per muscle, and missed or skipped planned days |
| `get_planned_workout` | One planned day in full, with its version |
| `get_saved_workouts` | The user's saved and favorite workouts from the app |
| `search_exercises` | Matches for exercise names in the user's recent exercises and the Tally Workout library |
| `get_exercise` | One exercise in full: library details and instructions, or a custom exercise as last used |
| `get_programs` | The training programs on Tally Workout's shelf, with level, days a week and equipment |
| `get_program` | One program: its notes and its weeks |

### Write

| Tool | What it does |
|---|---|
| `plan_workout_day` | Creates or replaces one planned day |
| `plan_workout_range` | Creates or replaces up to 31 planned days in one call |
| `update_planned_workout` | Adds, removes or changes exercises in one planned day |
| `move_planned_workout` | Moves a planned day to an empty date |
| `skip_planned_workout` | Marks a planned day as skipped, or restores it |
| `delete_planned_workout` | Removes a planned day and returns it, so it can be put back |
| `update_reminders` | Turns training-day reminders on or off, or changes their time |
| `update_max` | Updates a lifter's max and recalculates weights for future planned sets that use it |
| `log_workout` | Logs a finished workout (Full access) |
| `update_workout` | Changes a finished workout; the earlier version stays restorable for 7 days (Full access) |
| `delete_workout` | Deletes a finished workout; restorable for 7 days (Full access) |
| `restore_workout` | Brings back an earlier version of a finished workout (Full access) |
| `send_feedback` | Sends a message from the user to the Tally Workout team, up to 5 a day |

The server also offers one prompt, `weekly-review`: review the last 7 days of
training, then plan next week. Claude Code lists it as a slash command.

## How the server protects your data

- **Days you made in the app are protected.** The plan, update, move and delete
  tools skip a day you built or edited in the app, unless you ask the
  assistant to change it.
- **Edits check the version.** If a day changed after the assistant read it,
  nothing is written and the assistant gets a conflict.
- **Finished workouts can be restored.** Only four tools change them, and each
  change can be undone for 7 days, also a delete.
- **Each connection reaches one account.** To end access, disconnect Tally Workout in
  your assistant or revoke the API key in the app.

Full rules for people who build MCP clients:
[tallyworkout.app/connect/mcp](https://tallyworkout.app/connect/mcp).
A plain-text brief for agents: [mcp.tallyworkout.app/llms.txt](https://mcp.tallyworkout.app/llms.txt).

Privacy policy: [mcp.tallyworkout.app/privacy](https://mcp.tallyworkout.app/privacy).
To report a security problem, see [SECURITY.md](SECURITY.md).

## About this repository

The server runs in Tally Workout's backend, which is closed source. This repository
holds the public docs. Report bugs or ask for a tool in [Issues](../../issues),
or email support@tallyworkout.app.

Built by Vegh Labs LLC. Tally Workout is not affiliated with Anthropic or OpenAI.
Claude is a trademark of Anthropic, PBC. ChatGPT and Codex are trademarks of
OpenAI.
