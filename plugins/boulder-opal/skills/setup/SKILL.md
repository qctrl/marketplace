---
name: setup
description: Sign in to the Q-CTRL MCP server and check the user's Q-CTRL organization, its Boulder Opal access and its compute status. Use when the user wants to set up Boulder Opal or sign in to Q-CTRL.
---

# Boulder Opal setup

Get the user from zero to a working Boulder Opal connection.

The plugin runs Boulder Opal through the Q-CTRL MCP server (`qctrl`). Nothing is installed locally, and no API keys are kept on the user's computer. Boulder Opal runs on Q-CTRL's cloud, so it needs no hardware-provider credentials.

1. **Sign in.** Call `qctrl_whoami`.

   - If the `qctrl` tools are not available, or the call fails because the user is not signed in, tell the user to run `/mcp`, select `plugin:boulder-opal:qctrl` and sign in with their Q-CTRL account in the browser. Then call `qctrl_whoami` again.
   - Report the user's name and the organization they work in. If they belong to several organizations, list them and say that Boulder Opal tools ask which one to use, or take `organization`.

2. **Check Boulder Opal access.** Call `qctrl_boulder_opal_get_compute_status`, with `organization` when the user has several. It uses no compute time.

   - If it fails because the organization has no Boulder Opal access, say so and point the user to <https://q-ctrl.com/contact>.
   - Otherwise report the compute time left, the machines online or starting, and the jobs queued and running.

3. Report a short checklist: signed in, organization with Boulder Opal access, compute time left.

4. When everything is ready, suggest `/boulder-opal:simulate` or `/boulder-opal:optimize` as the next step.
