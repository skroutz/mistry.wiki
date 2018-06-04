# Setup Instructions

1. Create the data directory used by the server to store the jobs

```sh
$ mkdir -p /tmp/mistry/data
```

2. Create a directory to hold the mistry projects

```sh
$ mkdir -p /tmp/mistry/projects
```

3. Copy the example projects to the projects directory

```sh
$ cp -r _examples/* /tmp/mistry/projects/
```

4. Update the configuration file

```sh
$ cp cmd/mistryd/config.sample.json config.json

# edit the config.json as appropriate...
$ cat config.json
{
  "projects_path": "/tmp/mistry/projects",
  "build_path": "/tmp/mistry/data"
}
```

5. Build the binaries

```sh
$ make build
```

6. Start the server

```sh
$ ./mistryd -c config.json --filesystem plain
# Listening on 0.0.0.0:8462...
# Visit localhost:8462... it works!
```