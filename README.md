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

## Tests

[`tests/parity/`](tests/parity/README.md) holds the scenario tests: user flows with every request to SciCat, every
`scicat-cli` call, the files written and the settings they must produce, run against a fake SciCat on 127.0.0.1.
`ctest` in a build of `qml-ui` runs them; the GitHub workflow `.github/workflows/qml-ui.yml` does so on macOS and
AlmaLinux 9 for every pull request.

`cmake/SciCatCli.cmake` downloads and verifies a `scicat-cli` release for bundling it with a package.
