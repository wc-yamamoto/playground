# CLAUDE.md

This repository is a playground for building various apps. Follow these rules strictly.

## Rules

- **Always create a dedicated directory for each new app** before writing any code, and put all of the app's files inside it.
- **Never put app code in the repository root.** The root is reserved for repository-wide files only (`README.md`, `CLAUDE.md`, `.gitignore`). Do not create `package.json`, `requirements.txt`, source files, build outputs, etc. at the root.
- **Keep each app self-contained.** Dependencies, configuration, and build/run scripts live inside the app's directory. Do not reference files in another app's directory.
- **Name directories in lowercase kebab-case** describing the app (e.g. `todo-app`, `chat-bot`).
- **Add a `README.md` to each app directory** explaining what the app is and how to set it up and run it.
- When running commands (installs, builds, dev servers), run them from inside the app's directory, not from the root.

See `README.md` for the full conventions.
