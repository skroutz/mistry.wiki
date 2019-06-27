File system adapters are those who tell *mistry* what commands to use in order to manage the filesystem where build artifacts are persisted to.

By default, mistry uses the `plain` file system adapter, which means it uses
plain old `cp` and `rm` builtins under the hood. While this is a portable and sane default
strategy, it is not the most efficient solution, especially for large builds.

For better performance and improved disk usage, we strongly recommend using the
`btrfs` adapter (assuming you're on a Linux system). This means mistry will
leverage [Btrfs](https://en.wikipedia.org/wiki/Btrfs) copy-on-write snapshots
and subvolumes to efficiently implement incremental builds and utilize far less disk
space.

To use the `btrfs` adapter, the `build_path` setting should point to a path located in a
Btrfs partition and the [btrfs](https://btrfs.wiki.kernel.org/index.php/Manpage/btrfs)
CLI should be installed in the system.

The `btrfs` adapter can be specified when booting the server:

```shell
$ mistryd --config config.json --filesystem btrfs
```
