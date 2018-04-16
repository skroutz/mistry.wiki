*mistry* can cache contents between builds. Depending on the project, this may speed up jobs significantly. Additionally, the cache is the means to achieve incremental building.


How it works
------------------------------------------------------------------------------------------------------
Inside the container of each executed job, there is `/data`. This path is where all the magic happens, it contains (3) sub-directories:

1. `/data/artifacts/`: contains build results (aka. artifacts). These are the contents that are served when someone uses `mistry-cli`
2. `/data/cache/`: contains contents that are used for caching purposes, written from previous builds. Files that should be retained between builds and are _not_ part of the artifacts should be placed here.
3. `/data/params/`: contains the job parameters





Usage
-------------------------------------------------------------------------------------------------------
The cache is enabled on a per-job basis, simply by passing a value to the `group` option. The actual value can be anything, as long as it's the same between jobs.

Enabling the cache results in the *data* directory of the last completed job _of the same group_ being used as a starting point for the new job.

Example
---------------------------------------------------------------------------------------------------------
To illustrate this with an example, let's assume a project that just writes the string "bar" to a file named *foo.txt* and produces an additional file for cache purposes, named "bar.txt". We schedule a job of this project passing it a group so that the cache is enabled:

```shell
$ mistry-cli build --project projectx --group abc
```

After the build completes we can see in the host the data path of this job containing the following:

```shell
$ tree /var/lib/mistry/data/foo/ready/var/lib/mistry/data/projectx/ready
|-- 00f46193c660ccb36d355a7a1ba104b1e66da55c24bdca26e54c9843f79c18bd
|   |-- data # mounted as `/data` inside the container
|   |   |-- artifacts  # <-- build artifacts
|   |   |   |-- foo.txt
|   |   |-- cache      # <-- build cache contents
|   |   |   |-- bar.txt
|   |   `-- params     # <-- job parameters
|   |-- out.log
|   `-- result.json
```

Now let's assume that another job of the same project is scheduled:

```shell
$ mistry-cli build --project projectx --group abc -- --cachebust=$RANDOM
```

Note: the *cachebust* parameter is passed only for demonstration purposes, so that the job is not considered identical to the previous one (ie. bypass the result cache) - the name and value are both irrelevant.

When this new job is started, its `/data` path will initially contain all the contents of the previous job's results. So from inside the container, we would see this:

```shell
$ tree /data
|-- artifacts
|   |-- foo.txt # "bar"
|-- cache
|   |-- bar.txt
|-- params
|   |-- cachebust # eg. 312456
```




FAQ
-------------------------------------------------------------------------------------------------------------
**Q: Do I have to take care of cleaning up the artifacts path in case there are leftovers from previous artifacts?**

A: Yes.

**Q: Why are artifacts from previous builds are also retained?

A: Because it they may be used to achieve incremental building (many build tools do not re-build artifacts when they are already present).

