# playground

A playground repository for building various apps.

## Rules

### 1. Every app must live in its own directory

When creating a new app, **always create a dedicated directory first** and put all of the app's files inside it.

```
playground/
├── README.md
├── my-first-app/
│   ├── README.md
│   └── ...
└── another-app/
    ├── README.md
    └── ...
```

### 2. Do not use the repository root for app code

The root directory is reserved for repository-wide files only (e.g. this `README.md`, `.gitignore`).
Do **not** place source code, `package.json`, `requirements.txt`, build outputs, or any other app-specific files directly in the root.

### 3. Keep each app self-contained

- Each app manages its own dependencies, configuration, and build/run scripts inside its directory.
- Apps must not depend on files in another app's directory.

### 4. Naming

- Use lowercase kebab-case for directory names (e.g. `todo-app`, `chat-bot`).
- Choose a name that describes what the app does.

### 5. Add a README to each app

Each app directory should include a `README.md` describing what the app is and how to set it up and run it.
