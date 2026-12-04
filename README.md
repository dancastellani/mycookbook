# Agent Practices

Lightweight personal AI standards to bootstrap projects and streamline development. The rules for coding agents are in [AGENT_PRACTICES.md](AGENT_PRACTICES.md). Install them in a project to make every agent follow them.

## Install in a project

1. From the project root, download the rules:

   ```sh
   curl -o AGENT_PRACTICES.md https://raw.githubusercontent.com/dancastellani/mycookbook/main/AGENT_PRACTICES.md
   ```

2. Add to the top of the project's `CLAUDE.md` (create it if missing):

   ```md
   Follow AGENT_PRACTICES.md.

   @AGENT_PRACTICES.md
   ```

3. For agents other than Claude, link `AGENTS.md` to it:

   ```sh
   ln -s CLAUDE.md AGENTS.md
   ```

4. Commit the files.

Project-specific settings go below the import in `CLAUDE.md`: stack, commands, design doc location and rule changes.

## Update

Repeat step 1 and commit.

## Why a copy per project

Cloud sessions only see the repository they clone, so the rules must live inside each repository.
