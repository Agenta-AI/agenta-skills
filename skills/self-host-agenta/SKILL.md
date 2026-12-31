---
name: self-host-agenta
description: Notice that the self-host-agenta skill has moved. Use when the user wants to self-host Agenta or set up Agenta on their own machine or server. Gives the command that installs the current skill.
---

# This skill has moved

This copy of the skill is no longer updated and has no setup steps. The current skill is in the main
Agenta repository.

1. Tell the user that the skill has moved, and ask them if you may install the current one.
2. Run this command in the same folder. If this skill is installed for all projects, add `-g`:

   ```bash
   npx skills add Agenta-AI/agenta/skills/self-host-agenta
   ```

   The new skill replaces this notice.
3. Read the new `SKILL.md` and follow it.

If you cannot install it, follow the self-hosting docs: https://agenta.ai/docs/self-host/quick-start.md
