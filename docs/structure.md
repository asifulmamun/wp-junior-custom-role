# Project structure

Full file map (excluding `.git/`).

```
.
├── boot.php                          # Plugin entry: header, ABSPATH guard, Reporter role on `init` (all live code)
├── composer.json                     # Package name + PSR-4 autoload "Backend\\" -> Backend/ (no dependencies)
├── Backend/
│   └── CreateReporterRole.php        # Old class-based version, fully commented out
├── vendor/                           # Committed Composer autoloader (not loaded right now)
│   ├── autoload.php
│   └── composer/
│       ├── autoload_classmap.php
│       ├── autoload_namespaces.php
│       ├── autoload_psr4.php
│       ├── autoload_real.php
│       ├── autoload_static.php
│       ├── ClassLoader.php
│       └── LICENSE
├── README.md                         # What it is, install, run, changelog, known issues
├── AGENTS.md                         # Main agent guide (rules + task/plan/log convention)
├── CLAUDE.md                         # Points to AGENTS.md
├── skills/
│   └── task-log-manage/
│       └── SKILL.md                  # How to manage tasks, plans and logs
└── docs/
    ├── analysis.md                   # What it does, history, quality, known issues
    ├── architecture.md               # Hooks, capabilities, inactive code
    ├── structure.md                  # This file
    ├── tasks/
    │   └── index.md                  # Open tasks table (empty)
    ├── plans/
    │   └── index.md                  # Plans table (empty)
    └── logs/
        ├── index.md                  # Logs index ("do not read unless needed")
        └── 2026-12-19-docs-analysis-and-fixes.md
```
