# fricas-docker

FriCAS for Bill Page's machines: a Docker image on STRIX with FriCAS built from the
[fricas/fricas](https://github.com/fricas/fricas) git repository on an SBCL built from
source, with the [Aldor](https://github.com/aldorlang/aldor) compiler and FriCAS's Aldor
interface, dev builds of [billpage/fricas-dev](https://github.com/billpage/fricas-dev), and
`run_fricas`, a local MCP tool that lets Claude desktop-app chats on STRIX and ASUS run
FriCAS in the container. Claude's instructions for using it are the `fricas` skill in
`billpage/claude-plugins` (`research:fricas`).

```
Dockerfile, Makefile     the image and container (FriCAS 1.4.0, SBCL 2.6.10, GMP, Aldor)
scripts/                 copied into the image: fricas (variant wrapper), fricas-variant, fricas-dev-build
tool/                    run_fricas: MCP server, runners, installer (installed into ~/maple-connector)
```

| Path on STRIX | In container | What |
|---|---|---|
| (image) | `/usr/local/bin/sbcl` | SBCL `$(SBCL_TAG)`, default heap 8 GiB (`--dynamic-space-size=8Gb` at build) |
| (image) | `/opt/fricas/<ref>`, `/opt/fricas/release` | release FriCAS; `make-check.log` / `.status` from the build |
| (image) | `/opt/aldor`, `/usr/local/bin/aldor` | Aldor compiler and libraries, commit `$(ALDOR_REF)` |
| (image) | `/usr/local/src/fricas` | its source (tag `<ref>`) |
| `~/fricas-work` | `/home/fricas/work` | runs: `runs/<stem>/` (container side), `host-runs/` (tool side) |
| `~/fricas-dev` | `/home/fricas/dev` | `src/fricas` (git clone, on the host), `build/<name>`, `install/<name>`, `install/current`, `variant` |

The container user `fricas` has wspage's UID/GID, so everything written to the mounts
belongs to wspage.

## Build and start (on STRIX, in this clone)

```bash
make build          # SBCL + FriCAS + FriCAS's test suite; log in build-<ref>-<sbcl>.log
make run            # container "fricas", restart unless-stopped, no ports
make check          # versions, heap, factor(2^64-1), Gaussian integral, Aldor, test-suite status
make check-log      # tail of the test-suite log
```

Variables (override on the make command line): `SBCL_TAG`, `SBCL_OPTS`, `FRICAS_REF`,
`ALDOR_REF`, `JOBS` (12), `RUN_CHECK` (1). If the parallel build fails, retry with `JOBS=1`. A new
version (`make build SBCL_TAG=sbcl-2.6.11`) gets a new image tag; a rebuild with the same
tag keeps the replaced image as `<tag>-prev`. Switch with `make restart` (or
`make restart IMAGE=<tag>` to go back). Dev builds live on the host and survive both.

Interactive use: `make fricas` (FriCAS, release or the chosen variant), `make sbcl`,
`make shell`. In the container, `fricas` is a wrapper that picks the build:
`$FRICAS_VARIANT`, else the word in `~/dev/variant` (set by `fricas-variant`), else
`release`.

## Aldor

`)compile foo.as` in FriCAS compiles Aldor code and loads it; the file starts with
`#include "fricas"`. The interface (`libfricas.al`, Aldor's view of the FriCAS library) is
built with the release, and FriCAS's test suite then includes its three Aldor tests.
`aldor` also works on its own in the container (`aldor -grun -laldor hello.as`).

- **Versions are pinned as a tested pair** (`ALDOR_REF`, `FRICAS_REF`). FriCAS's
  `axextend.as` was adapted to Aldor's new coroutines in c414020e
  ([PR #224](https://github.com/fricas/fricas/pull/224), in 1.4.0), after a build with
  Aldor `def608d0` failed there (fricas-devel, August 2026). The Aldor pinned here compiles
  both the old and the new file, so it is not tied to that change. After changing either
  version, run `make check`.
- Aldor code sees the built-in library only, not Spad code compiled in the same session:
  a Spad constructor named in Aldor code has "No meaning". The other direction works:
  Spad code can use an Aldor domain compiled before it. To go from Spad to Aldor, see
  the bridge below.
- FriCAS reports an Aldor compile error but does not treat it as an error: a script goes
  on. `run_fricas` does stop there.
- **The Spad-to-Aldor bridge.** Aldor learns about FriCAS constructors from `.ap` files
  that FriCAS writes itself (`makeAxExportForm` in `ax.boot`, the function that builds
  the interface). After `)compile foo.spad`, the same function describes the new
  constructors, `aldor` compiles that description to `spadlib.ao`, and Aldor code that
  says `#library SpadLib "spadlib.ao"` and `import from SpadLib;` can use them. FriCAS
  loads an Aldor file only together with the initializer of every unit the file imports;
  `spadlib` gets the no-op initializer that FriCAS gives its own unit `fricas`
  (`createInitializers` in `daase.lisp`). Without it, the load fails with
  `Aldor file "spadlib" is missing!`. `run_fricas(..., aldor_uses_spad=True)` does all
  of this. Tested with Spad packages, a parameterized domain and a category (an Aldor
  package taking a parameter of a Spad category), in the release and in a dev build.
- The interface build needs the usual 8 MB stack (`ulimit -s`); with 4 MB, Aldor crashes
  at LODOF2 (fricas-devel, 2026-03-05).

## Dev builds

Git happens on the host (`~/fricas-dev/src/fricas`, origin
`git@github.com:billpage/fricas-dev.git` over ssh, upstream fricas/fricas); builds happen
in the container:

```bash
docker exec -d fricas fricas-dev-build master --activate   # in the background; log below
tail -f ~/fricas-dev/build/master/build.log                # ends with "=== … build 'master' ok"
docker exec fricas fricas-variant                          # show the default and the builds
```

Options: `--clean` (reconfigure from scratch), `--aldor` (also build the Aldor interface;
needed for `)compile foo.as` in that build, and slow), `-- <configure args>` (first run or with
`--clean`), `JOBS=n`. A later run of the same name is incremental. New Spad files need no
dev build: `)compile` them in the release FriCAS.

## The run_fricas tool (`tool/`)

The Claude desktop app starts `fricas_mcp.py` as a local stdio MCP server (in the
`~/maple-connector` venv, next to the maple and sage servers). Its tool
`run_fricas(code, name, timeout, variant, output, spad, aldor, aldor_uses_spad)` saves the script under
`~/fricas-work/host-runs/<stamp>-<name>/` and runs it with `FRICAS_RUNNER`:
`run_fricas_container.sh` on STRIX (local `docker exec`), `run_fricas_ssh.sh` on other
LAN machines (ssh to STRIX, which runs the container runner). Both take
`DIR/STEM.input [timeout]`, send `DIR/STEM.as` and `DIR/STEM.spad` along if present
(compiled in that order before the script), honour
`FRICAS_VARIANT`, `FRICAS_OUTPUT` and `FRICAS_ALDOR_USES_SPAD`, write `STEM.out` and `STEM.log`, and exit 0 (ok),
1 (FriCAS error), 124 (timeout), 2 (usage) or 3 (container/variant/ssh).

How a run behaves:
- `)set breakmode quit`: the first error of any kind (interpreter, library, Lisp, parse,
  Spad or Aldor compile, missing file, stack exhaustion) ends the run with exit status 1.
- The script is run with `)read`, so input lines are echoed; prompts and banner are
  removed (the banner is cut at a marker printed from Lisp).
- `output=1d` (default): results in `Format1D` one-line form via
  `setFormat!(Format1D)$JFriCASSupport`. `)compile` and `)lib` reset that setting in
  FriCAS 1.4.0, so the runner re-applies it after every system-command line (tagged
  `-- @@1D@@`, removed from the output). `output=2d`: classic 2-D display.
- `aldor_uses_spad=True` (`FRICAS_ALDOR_USES_SPAD=1`) reverses the compile order and
  adds the bridge between the two compiles. The constructors described to Aldor are the
  names in the Spad file's `)abbrev domain|package|category` lines. If `aldor` cannot
  compile their description, the run stops with
  `Spad-to-Aldor bridge failed`.

Install or update on both machines, from ASUS (STRIX first, because the ASUS
installer's test run goes through STRIX):

```bash
ssh wspage@192.168.4.73 'cd ~/fricas-docker && git pull && tool/install.sh strix'
cd ~/fricas-docker && git pull && tool/install.sh asus      # a clone on ASUS too
```

`install.sh` copies the files into `~/maple-connector`, adds `mcpServers.fricas` to
`~/.config/Claude/claude_desktop_config.json` (backup `.bak-fricas`) and runs a test.
Then restart the desktop app (`killall -9 claude-desktop`, reopen) so it loads the server.

## History

Set up on 2026-11-24 in Claude's Compute project, where the plan and its test record are
kept (`claude/strix-fricas-container-plan.md`). The first image was built before two
Dockerfile fixes; it was rebuilt from this repository the same afternoon (FriCAS step
145 s with `JOBS=12`), and that build reports SBCL `2.6.10` and `make check: ok` (the
test suite now runs as user `fricas`; as root, `files.input`'s `chmod 400` test fails).
The tool was rechecked against it for the release and the `master` dev build.

2026-12-16: Aldor added (compiler, interface, `aldor` parameter of `run_fricas`,
`--aldor` for dev builds). Tested before STRIX by building this Dockerfile in Claude's
workspace: `make check: ok` including FriCAS's Aldor tests, and a `--aldor` dev build of
fricas/fricas master 33e2f421.

2026-12-18: the Spad-to-Aldor bridge (`aldor_uses_spad`). First worked by hand in a
`variant="dev"` run on STRIX (`20261218-120957-aldor-full-G3-spad-bridge`); the runner
version was tested in Claude's workspace through the MCP server: the release and a dev
build, 1-D and 2-D output, an Aldor error, missing `#library`/`import`, missing
`spad`, a `.spad` with no `)abbrev`, and the old order unchanged.

## Rules

Claude pushes `claude/<topic>` branches only; Bill reviews and merges.
