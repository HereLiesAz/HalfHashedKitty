## Workflow outcomes and events

Before polling GitHub, read what the repo already records.

- **Where to look:** `.github/workflows/README.md` has a table with one outcome badge per workflow (Execution: Central or Local). Each badge URL on `workflows.hereliesaz.workers.dev` returns the latest outcome. Append `&view=run` for the run itself.
- **Logs:** per-run `outcome.json` and `logs.zip` live on the `workflow-outcomes` branch under `runs/<run-id>/<attempt>/`. Fetch the branch and read them before guessing why a run failed. Central hand-off runs are trackers, not execution.
- **Hooking in:** do not poll or sleep. Subscribe to the PR (`subscribe_pr_activity`). CI results, reviews and comments arrive as events. When nothing is left to do, end your turn. An event wakes you.
- **Bots:** summaries and "review unavailable" notices are information, not tasks. Act only on a finding you have verified.
- **Honesty:** if you could not run a check, say so. A pending check is not a passing one.

# Project Documentation Table of Contents

This file serves as a central index for the project's documentation. All detailed information has been moved to the `/docs` directory for better organization.

## Documentation Index

-   [**INDEX.md**](./docs/INDEX.md): Main index for the project documentation.
-   [**auth.md**](./docs/auth.md): Authentication-related information.
-   [**screens.md**](./docs/screens.md): Details about the application's screens and their functionality.
-   [**workflow.md**](./docs/workflow.md): Information about the development workflow.
-   [**UI_UX.md**](./docs/UI_UX.md): General UI and UX requirements.
-   [**performance.md**](./docs/performance.md): Performance-related guidelines and requirements.
-   [**data_layer.md**](./docs/data_layer.md): Requirements for the application's data layer and connectivity.
-   [**testing.md**](./docs/testing.md): Guidelines and requirements for testing.
-   [**task_flow.md**](./docs/task_flow.md): Information about task flow and management.
-   [**conduct.md**](./docs/conduct.md): Code of conduct for contributors.
-   [**fauxpas.md**](./docs/fauxpas.md): Common mistakes and how to avoid them.
-   [**misc.md**](./docs/misc.md): Miscellaneous documentation.