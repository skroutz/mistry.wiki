This file contains common terms of mistry that are seen throughout the codebase or the documentation.

- **Job**: The core unit of work. Represents something that needs to be executed
  in order to produce the desired outcome (e.g., "run command X and put the
  result in X"). A Job may contain params that affect
  its execution.
- **Project**: Each job belongs to a specific project.
  The project contains all the information for preparing the environment in
  which its jobs are to be executed.
- **Worker**: Those that execute the jobs.
- **Artifact**: The result of an executed job. Essentially the output of the workers.
- **HTTP Server**: This is how users interact with the service. Jobs are created
  and enqueued via an HTTP endpoint.
