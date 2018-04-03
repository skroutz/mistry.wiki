This page contains information about how build and projects data are laid out in the file system.

There are (2) directories that are key to mistry: the "data" and the "projects" directory.

## Data directory

This directory contains:

- the build artifacts
- build logs
- build result metadata (exit code, status etc.)

Given a project named "foo" and the `data_path` set to `/var/lib/mistry/data`,
an example data directory look like this:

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




## Projects directory

This is where the job execution environments exist, in the form of Docker images. For an example, take a look at the [project directory used in the tests](https://github.com/skroutz/mistry/tree/master/testdata/projects).

It is set via the `projects_path` setting.