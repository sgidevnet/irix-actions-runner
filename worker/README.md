# Worker image

Runs one CI job inside an emulated SGI Indy and exits. This is the guest half
of the `/job` contract in `src/serve/exec.h`; `runner serve` starts one of
these per job. The built-in default is:

    ghcr.io/sgidevnet/irix-worker:latest

Use `--image` to pin a release or run a custom build.

## Building

The Dockerfile builds `iris` and `iris-ci` from `sgidevnet/iris`
`v0.1.0-sgidevnet.4` (`ad854babb947aa4bcdd108c1ddbcf188163b0f9b`),
which includes upstream through
`00124b267a99ff8c43e087df79f4d1999349ad42` (2026-12-01). It uses
`nightly-2026-12-02` and `--release --features lightning,rex-jit`. CHD support
is unconditional in this version; the old `chd` feature no longer exists.

These must sit beside the Dockerfile. None is in this repository:

| file | what it is |
|---|---|
| `nvram.bin` | PROM settings, carrying the MAC address and `console=d` |
| `indy.chd` | an IRIX 6.5 Indy disk image, supplied by the operator |
| `indy.chd.diff.chd` | the guest customisations below |
| `saves/` | `golden/` and `.cas/` from a snapshot taken at a logged-in root shell, matched to the disk and emulator build. An empty directory selects cold boot |

```
mkdir -p saves
docker build -t irix-worker:latest .
```

`--build-arg IRIS_REV=<commit>` selects another iris revision;
`--build-arg CARGO_BUILD_JOBS=8` changes build parallelism. The image records
the revision in its OCI labels and `/opt/iris/iris-build-manifest.txt`.
The source revision is pinned; upstream does not commit `Cargo.lock`, so
dependency resolution still happens at build time.

`runjob.sh` is installed inside the guest by hand and lives in the disk image.
The copy here is the source of truth for what that file should contain; the
build does not deploy it.

## Recapturing the snapshot

The old worker's schema 4 snapshot cannot load in current iris, which writes
schema 11. Recapture after an iris, build-feature or guest-disk change. A
failed restore stops the worker; it does not fall back to a cold boot.

Build a cold-boot image with an empty `saves/` directory, then start it with
the emulator as its entrypoint. These commands run from the build directory:

```sh
docker run -d --name irix-capture --shm-size=512m \
    --entrypoint /bin/sh irix-worker:latest \
    -c 'exec ./iris --config worker.toml > /tmp/iris.log 2>&1'
docker exec irix-capture ./iris-ci status --wait-ready 60
docker exec irix-capture ./iris-ci start
docker exec irix-capture ./iris-ci serial-wait --timeout 600 'console login:'
docker exec irix-capture ./iris-ci login root
docker exec irix-capture ./iris-ci save golden
docker cp irix-capture:/opt/iris/saves/. ./saves/
docker exec irix-capture ./iris-ci quit
docker wait irix-capture
docker rm irix-capture
docker build -t irix-worker:latest .
```

Keep the copied `.cas/` directory with `golden/`. The entrypoint sets the
guest clock and remounts `/job` after restore. Test the rebuilt image with
`runner serve --image irix-worker:latest` and a real workflow before publishing
it. Rebuilding this Dockerfile does not change the published GHCR image.

`runner serve` gives each worker 512 MiB of `/dev/shm`. Include
`--shm-size=512m` when running the image directly: iris backs the 256 MiB guest
RAM with POSIX shared memory, and Docker's 64 MiB default causes SIGBUS during
the PROM memory test.

## Preparing the guest

A stock IRIX 6.5 install needs four changes before it can run a job.

**A MAC address.** A fresh NVRAM leaves `eaddr` at `00:00:00:00:00:00`, and
IRIX refuses to configure `ec0` without one. Setting it from inside IRIX with
`nvram eaddr` silently does nothing: the variable is PROM-protected. It has to
be set from the command monitor and then persisted:

    >> setenv -f eaddr 08:00:69:12:34:56
    >> setenv -f console d
    $ iris-ci rtc-save

**git, bash, zip and unzip.** IRIX 6.5 ships none of them, and the runner
shells out to all four. They come from SGUG-RSE, whose binaries are `N32
MIPS-III`, which is what an Indy executes. Copying them plus their library
closure out of an existing SGUG install is 37 MB, against 607 MB for the SGUG
binary repository. Resolve symlink targets explicitly when you do:
`libgcc_s.so.1` and `libbz2.so.1` both point at differently-named files, and
IRIX `tar -h` does not dereference them.

**A CA bundle** at `/usr/local/runner/cert.pem`, beside the runner binary,
which adopts it on its own. Without one a verified request returns nothing
while `curl -k` returns 200, so the failure looks like a broken network rather
than a missing bundle.

**A second copy of the CA bundle** at `/usr/sgug/etc/pki/tls/certs/ca-bundle.crt`.
`git()` in `src/exec/handlers.c` neutralises the ambient environment, so no
variable reaches git and it falls back to that compiled-in path. A full SGUG
install has the file, the slim guest did not, and `actions/checkout` failed the
clone with a certificate error while the runner's own HTTPS worked.

**The runner and its job script**, at `/usr/local/runner/`.

MIPSPro is on the base image but unlicensed. `cc` prints `No such feature exists
(-5,116)` and then compiles anyway, exit 0, so a workflow that builds with it
succeeds with two dozen lines of licensing noise in the log.

## Why it restores instead of cold booting

Measured on one host, same image and same job message: cold boot 246.60 s
against 13.92 s mean over 12 restore trials, range 13.08 to 14.55. That is 17.7x,
or 233 s saved per job. `restore` itself is about 1 s; most of what remains is
the NFS mount.

The restore fixes first shipped in `sgidevnet/iris` v0.1.0-sgidevnet.2 and
have since landed upstream. Before the L1D fix, restoring a booted guest
panicked every time, 6 attempts out of 6 on the binaries in the published
`0.3.0-indy` image, with a page-cache panic:

```
PANIC: pcache_remove_pfdat couldn't find pfd 0x884198a0, pcache 0x92bbfdf0, ...
```

An earlier revision of this file gave that panic as `stack underflow/overflow`
and blamed the NFS mount. Both were wrong. The string does not appear at all,
and a snapshot taken with the mount live restores as cleanly as one taken
without. Also note the guest still answers `echo ALIVE` while it dumps core, so
liveness alone does not detect the failure; `/job` never becoming readable does.

The other symptom that revision described, a guest that goes mute on the serial
console, is real but is not the same bug. It is sequencing: restoring into a
machine whose CPU has never run wedges it permanently while the emulator keeps
burning a core. `entrypoint.sh` waits for the PROM banner before restoring.

If `saves/$SNAPSHOT` is absent from the image, the entrypoint falls back to a
cold boot, so an image built without a snapshot still works.
