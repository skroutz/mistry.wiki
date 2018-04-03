This page contains information about how build and projects data are laid out in the file system.

There are (2) directories that are key to mistry:

## Data directory

This is the directory where the build artifacts are placed.

Given a project named "foo", the data directory look like this:


```shell
/var/lib/mistry/data/
`-- foo # project name
    |-- pending # currently running jobs
        |-- 48f96a905fa3de9dc150d28973233bd6d83cb3349812946b4013e2d82fce9504
        |   |-- data
        |   |   |-- artifacts
        |   |   |-- cache
        |   |   `-- params
        |   |-- out.log
    `-- ready # completed jobs
        |-- 589e9563457ed1cec9b1d33549fe1565eab51b0c839bb0c2d53ad476afa6503c # job ID
        |   |-- data
        |   |   |-- artifacts # results of the build
        |   |   |-- cache     # data persisted across builds for incremental building
        |   |   `-- params    # job parameters (as files)
        |   |-- out.log     # the log of the build
        |   `-- result.json # metadata regarding the result of the build (exit code etc.)
        |-- 645d23ee67b17f091eeba36536898d3519dd89676077bfdb1f90b9be075ef665
        |   |-- data
        |   |   |-- artifacts
        |   |   |-- cache
        |   |   `-- params
        |   |-- out.log
        |   `-- result.json
`-- projectB
  # ...
```


Controlled by the setting `data_path`.
this is where the artifacts are to be placed




## Projects path

Denoted by the setting `projects_path`.