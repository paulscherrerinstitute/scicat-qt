# SciCat GUI

A desktop GUI for PSI's SciCat data catalogue: sign in with a SciCat token, choose a pgroup, archive files, request
archived datasets back from tape and copy them to disk.

The application is the Qt Quick GUI in [`qml-ui/`](qml-ui/README.md); its README says how to build, test and run it.
The Qt Widgets GUI that used to live in `PSIArchiver/` has been removed; it is in the git history.

## Running

On PSI clusters, it is available from the module system:

```
module load datacatalog
SciCat
```

The GUI relies on the [scicat-cli](https://github.com/paulscherrerinstitute/scicat-cli)
(v3.1.0 or newer). It looks for the executable next to the application, in `../libexec/scicat`, then in the `PATH`.
The release packages bundle it.

## Packages

`.github/workflows/release.yml` builds, for Enterprise Linux 8 and 9 (x86_64), an RPM and a relocatable `.tar.gz`
archive:

- The RPM `scicat` installs to `/opt/scicat` and links `/usr/bin/SciCat`. It carries its own Qt, so
  updates of the system's Qt neither break it nor are held back by it: on EL9 the Qt of EPEL it was built with, on
  EL8 (which has no Qt >= 6.8) the official Qt 6.8 binaries. The other libraries come from the system; on EL9 dnf
  may need EPEL for some of them. It also adds a "SciCat" entry with its icon to the application menu.
  Install it with `dnf` so the remaining dependencies are resolved: `sudo dnf install ./scicat-qt-*.rpm`.
- The archive carries its own Qt and needs no root: unpack it anywhere (e.g. a module prefix) and run
  `bin/SciCat`.

The workflow runs on pull requests, pushes to `main`/`master` and manual dispatches. Versions are resolved by
semantic-release from [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) since the latest
`vMAJOR.MINOR.PATCH` tag (`fix:`/`perf:` patch, `feat:` minor, `!` or `BREAKING CHANGE:` major). A push to
`main`/`master` with a release-worthy commit tags the version and publishes the packages as a GitHub release; pull
request runs and manual runs (unless `publish` is ticked, from `main`/`master`) never publish, and their RPM release
is `0.ci.<run-number>.el8`/`.el9`.

## Tests

[`tests/parity/`](tests/parity/README.md) holds the scenario tests: user flows with every request to SciCat, every
`scicat-cli` call, the files written and the settings they must produce, run against a fake SciCat on 127.0.0.1.
`ctest` in a build of `qml-ui` runs them; the GitHub workflow `.github/workflows/qml-ui.yml` does so on macOS and
AlmaLinux 9 for every pull request.

`cmake/SciCatCli.cmake` downloads and verifies a `scicat-cli` release for bundling it with a package.
