## Set up your environment

You need the following things to start developing:
- [Go](https://go.dev/) installed
- [Rust](https://www.rust-lang.org/) installed
- [Make](https://www.gnu.org/software/make/) installed - optional, but highly recommended since we use `make` in the further instructions

The repository contains a [Makefile](https://github.com/ByteDream/docker4ssh/blob/main/Makefile) with a `develop` target. This target is especially made for developing. It builds the source code to `/tmp/docker4ssh` and writes the hashsum of the source code to extra files in there. You can re-run the target then and it will only recompile if the written hashsums does not match with the actual hashsums anymore.

It is recommended to change the target directory if you plan to develop over a longer amount of time, since the `/tmp` directory is cleared on every reboot. To change it, set the `RUNDIR` make macro (e.g. `make RUNDIR=~/.cache/docker4ssh develop`)