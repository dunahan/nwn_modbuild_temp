# NWN Module Build Template

A GitHub template repository for building [Neverwinter Nights: Enhanced Edition](https://www.beamdog.com/games/neverwinter-nights-enhanced/) modules with [nasher](https://github.com/squattingmonk/nasher) in GitHub Actions.

On every push to `main` (or manually via *Run workflow*), the workflow:

1. **Builds** `nasher` itself from source (only nasher, not the full `neverwinter.nim` toolset) and packs the `zip` group from `nasher.cfg` (`nasher pack zip`: module, HAK and TLK), using nasher's default [`nwn_script_comp`](https://github.com/niv/neverwinter.nim) compiler — actively maintained alongside EE, unlike the older standalone `nwnsc`
2. **Zips** the packed `.mod`/`.hak`/`.tlk` files into a single archive
3. **Releases** that archive as a dated GitHub Release

---

## One-time setup

1. **Fill in `nasher.cfg`**
   Set `[package] name`, `description`, `version`, and the file names of the targets (`.mod`, `.hak`, `.tlk`). All of them belong to the group `zip`, which is what the workflow builds.

2. **Add your sources to `src/`**
   Commit your module resources (scripts and GFF resources as JSON) there. Push to `main` and the release is created automatically.

---

## File overview

| Path | Purpose |
|---|---|
| `src/` | nasher module source (compiled into the `.mod`/`.hak`/`.tlk`) |
| `nasher.cfg` | nasher packaging configuration |
| `.github/workflows/create-release.yaml` | CI: build → zip → GitHub Release |

---

## How the workflow builds nasher

Rather than using a pre-built third-party wrapper action, the `ci_build` job builds nasher itself, for full version control and transparency — and keeps that cheap:

- **NWN server data:** downloads the official NWN dedicated server package (pinned via `NWNSERVER_VERSION` in the workflow's `env:` block, cached) to provide `nwscript.nss` and the standard includes via `NWN_ROOT`/`NWN_HOME`, which the compiler needs
- **Versions:** resolves the newest `nasher` tag and the newest 2.x tag of `neverwinter.nim` on every run (`nasher.nimble` allows `neverwinter >= 2.3.0 & < 3.0.0`); both tags are part of the cache keys
- **nasher build:** nasher only imports `neverwinter.nim` as a library, but installing it as a regular dependency would compile all of its ~30 command-line tools, which takes most of the build time. So its source is checked out and registered via `nimble develop --add:` instead (the same approach as nasher's own `.github/actions/neverwinter-source`), and only nasher itself is compiled
- **Binary cache:** the compiled `nasher` is cached per nasher/neverwinter.nim tag pair. On a cache hit, Nim, nimble and the whole build step are skipped
- **Compiler:** `nwn_script_comp` (called by nasher as an external compiler) comes prebuilt from the `neverwinter-x86_64-linux-gnu.zip` release asset of the same tag, is cached, and is added to `PATH`

---

## Notes & limitations

- **Automatically following versions:** `nasher` and `neverwinter.nim` are not pinned — each run uses the newest nasher tag and the newest 2.x tag of `neverwinter.nim`. A new release can therefore change the build behaviour. To pin a version, replace the tag lookup in the "Resolve nasher and neverwinter.nim versions" step with a fixed tag.
- **Release timing:** the `neverwinter.nim` compiler is downloaded from the release of the newest tag. If you push right when a new tag appears but before its assets are uploaded, the download step fails with an error; simply re-run the workflow.
- **Pinned versions to revisit occasionally:** `NWNSERVER_VERSION` in the workflow's `env:` block (bump when you need newer game data), and the major versions of the third-party/GitHub Actions used (`actions/checkout`, `actions/cache`, `softprops/action-gh-release`, `jiro4989/setup-nim-action`) — check periodically for new majors.
