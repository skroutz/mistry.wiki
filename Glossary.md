This file contains common terms of mistry that are seen throughout the codebase or the documentation.

- **Job**: The core unit of work. Represents something that needs to be executed
  in order to produce the desired outcome (e.g., "run command X and put the
  result in X").
- **Params**: A Job may contain parameters that affect its execution.
- **Project**: Each job belongs to a specific project.
  The project contains all the information for preparing the environment in
  which its jobs are to be executed.
- **Worker**: Those that execute the jobs.
- **Artifacts**: The result of an executed job. Essentially the output of the workers.
- **Server**: The HTTP server is the entrypoint to the service. Users enqueue `Jobs` by issuing requests to the server.
