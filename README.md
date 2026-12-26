# flatpark/prebuilt

Prebuilt supporting libraries for [FlatPark](https://flatpark.org) app
manifests — the pieces the shared runtimes lack and several apps would
otherwise compile from source on every build.

Only redistributable open-source libraries are prebuilt here. App payloads are
never mirrored: FlatPark apps are extra-data packages that download the
vendor's own official release at install time.

## Provenance

Each release is built by the `release` workflow in this repository from the
manifest at the release tag. The manifest pins every source (URL + sha256, or
git tag + commit) and carries the patches verbatim, so a release can be
reproduced and audited from the tag alone. Release notes name the workflow run
and commit that produced the artifact.

`main` is linear: pull requests are squash-merged (the repository allows
nothing else), and releases are cut only from `main`, so every release tag
points at a commit of `main`.

Every stack is built with `no-debuginfo: true` **and** `strip: true`. The first
alone only suppresses the `.Debug` extension — it leaves the DWARF inside each
library, which then travels in the archive and, for a stack consumed as an
archive module, into the consuming app's OSTree commit. Symbols are recovered by
rebuilding from the manifest at the tag, not by shipping them to every user.

## Stacks

| Stack | Contents | Built against | Used by |
|---|---|---|---|
| `ayatana-stack` | libdbusmenu 16.04.0, ayatana-ido 0.10.4, libayatana-indicator 0.9.4, libayatana-appindicator 0.5.94 | `org.gnome.Sdk//51` | Tauri apps needing a tray icon |
| `mpv-stack` | libXpresent 1.0.2, libass 0.17.3, libplacebo v7.360.1, mpv v0.41.0 (`libmpv.so.2` **and** the `mpv` command-line player; Wayland, X11 and DRM output) | `org.gnome.Sdk//51` | Apps that play video with mpv — `dk.nikse.subtitleedit` (dlopens libmpv for the video preview), `site.harbor.Harbor.Beta` (embeds libmpv, and spawns `mpv` for thumbnails, clip encoding and multiview) |
| `libxdo` | libxdo from xdotool 3.20211022.1, shared library only (soname `libxdo.so.3`) — no headers, no `xdotool` CLI | `org.gnome.Sdk//51` | Apps that link libxdo for X11 input automation (the enigo crate), e.g. `io.github.thewh1teagle.vibe` |
| `opencv-imgproc` | OpenCV 4.13.0 (core + imgproc), dev-complete (libs + headers + CMake/pkg-config); no `share/opencv4` cascade data | `org.freedesktop.Sdk//26.08` | `wemeet-screenshare-hook` builds against it; `com.tencent.wemeet` ships it as **extra-data** because the hook `dlopen`s OpenCV by unversioned soname |
| `openssl-1.1-compat` | OpenSSL 1.1.1w shared libraries only (`libssl.so.1.1`, `libcrypto.so.1.1`) — no headers, runtime shim | `org.freedesktop.Sdk//26.08` | Legacy payloads whose bundled runtime predates OpenSSL 3 support (e.g. self-contained .NET 5) — **1.1.1 is EOL, see the manifest header** |
| `openssl-4` | OpenSSL 4.1.1 shared libraries only (`libssl.so.4`, `libcrypto.so.4`) — no headers, no CLI, no provider modules; uses the runtime's CA store in `/etc/pki/tls` but ships its own `etc/openssl.cnf` (consumers set `OPENSSL_CONF`; the runtime's loads an engine OpenSSL 4 lacks) | `org.freedesktop.Sdk//26.08` | Payloads linked on a host with OpenSSL 4, which the runtimes (OpenSSL 3) lack — `com.pocoguy.Muse`. **Consumed as extra-data**, see below |
| `wemeet-screenshare-hook` | libportal 0.9.1 + xuwd1/wemeet-wayland-screenshare `libhook.so` (built against `opencv-imgproc`; OpenCV not shipped but **dlopen'd at runtime**, so the app must also ship `opencv-imgproc`) | `org.freedesktop.Sdk//26.08` | `com.tencent.wemeet` (XWayland screen-share hook) |
| `krb5-gss` | MIT krb5 1.22.1, the load-time closure of `libgssapi_krb5.so.2` and nothing else (`libkrb5`, `libk5crypto`, `libcom_err`, `libkrb5support`) — no KDC/kadmin libraries, no plugin tree, no headers | `org.freedesktop.Sdk//26.08` | Payloads bundling a Qt built with the GSSAPI feature, whose `libQt6Network` then hard-links `libgssapi_krb5.so.2` — `com.interactivebrokers.ibkrdesktop`. **Consumed as extra-data**, see below |
| `ffmpeg-full` | FFmpeg n9.0, `ffmpeg` + `ffprobe` + `libav*`; libx264, libx265, libvpx-vp9, prores_ks, VAAPI and NVENC, aac/ac3/libmp3lame/libopus/libvorbis, `ass`/`subtitles`/`drawtext`/`rubberband`. **No QSV or AMF** — see the manifest header. Self-contained: ships the codec libraries the runtime lacks — x264 (`libx264.so.165`), x265 4.2 8-bit (`libx265.so.216`), LAME 3.100, Rubber Band v4.0.0, libass 0.17.4 | `org.gnome.Sdk//51` | Apps that drive ffmpeg as a tool because the runtime's own has no libass — `dk.nikse.subtitleedit`. An app also shipping `mpv-stack` puts this lib/ first on `LD_LIBRARY_PATH`, so one libass (0.17.4) is loaded |
| `leptonica` | Leptonica 1.85.0, `libleptonica.so.6`, dev-complete; no demo programs | `org.gnome.Sdk//51` | Image processing; `tesseract` builds against it and the consuming app ships both |
| `tesseract` | Tesseract 5.5.1, `libtesseract.so.5` + the `tesseract` CLI + `share/tessdata` presets. No leptonica, no language data, no training tools | `org.gnome.Sdk//51` | OCR — `dk.nikse.subtitleedit`. Stage `.traineddata` into its `share/tessdata` and point `TESSDATA_PREFIX` there |
| `uchardet` | uchardet 0.0.8, `libuchardet.so.0`, dev-complete; no CLI | `org.gnome.Sdk//51` | Guessing the encoding of text files an app did not write, e.g. subtitle files |
| `sevenzip` | 7-Zip 25.01 `7zr`, one dependency-free binary; .7z only | `org.gnome.Sdk//51` | Apps unpacking .7z downloads at run time |
| `sql-clients` | MariaDB Connector/C 3.4.9 (`libmariadb.so.3` + its authentication plugins), PostgreSQL 18.6 `libpq.so.5`, FreeTDS 1.5.9 `libsybdb.so.5`, sshpass 1.10; runtime-only — no headers, no CLIs beyond sshpass | `org.freedesktop.Sdk//26.08` | Database clients that reach their driver at run time rather than linking it — `com.heidisql.HeidiSQL`, which enumerates them by parsing `ldconfig -p`. The runtimes ship `libsqlite3` and nothing else. **Consumed as extra-data**, see below |
| `poppler-glib` | Poppler 26.10.0, `libpoppler-glib.so.8` + the `libpoppler.so` it links; runtime-only — no headers, no utilities, no Qt/C++ bindings; libcurl, gpgme and NSS backends off | `org.gnome.Sdk//51` | Payloads linking the Poppler GLib binding (Strata, its first consumer, no longer needs it). **Consumed as extra-data**, see below |
| `cups-client` | CUPS 2.4.20 `lp`, `lpstat`, `lpoptions` (libcups linked statically) behind a wrapper that points them at the CUPS socket Flatpak mounted; no scheduler, filters or headers | `org.freedesktop.Sdk//26.08` | Apps whose print dialog shells out to the System V tools, which the runtimes lack — `ai.storyteller.wordcraft`. Consumer needs `--socket=cups`, symlinks `bin/*` onto PATH. **Consumed as extra-data**, see below |
| `appimage-tools` | `appimage-offset` (prints the appended-SquashFS byte offset from the ELF header) + `unsquashfs` from squashfs-tools 4.6.1 (gzip + xz + lz4 + zstd; no LZO). Two binaries, nothing else | `org.freedesktop.Sdk//26.08` | Repackaging an AppImage-only upstream: `apply_extra` runs `unsquashfs -o $(appimage-offset FILE) -d DEST FILE` to unpack the AppDir with no libfuse and no `/dev/fuse`. Links only libz/lzma/lz4/zstd/pthread/m/c, so it runs under any freedesktop-based runtime. **Consumed as extra-data**, see below |
| `libvips` | libvips 8.17.3, `libvips.so.42` + `libvips-cpp.so.42` linked against the runtime's GLib; JPEG, PNG, WebP, TIFF, GIF load, EXIF and lcms2 only — no GIF save, SVG, HEIF or JPEG XL, no headers, no CLI. Held at 8.17: 8.18 broke the ABI old sharp bindings use | `org.freedesktop.Sdk//26.08` | Electron apps bundling sharp < 0.33, whose own libvips carries a second, exported GLib and aborts on `VIPS_IS_OBJECT` — `com.kingsoft.xiezuo`. Copy both libraries over sharp's `vendor/<ver>/<platform>/lib/`. **Consumed as extra-data**, see below |
| `noto-fonts` | Noto Sans CJK 2.004 Regular (`NotoSansCJK-Regular.ttc`) and Noto Sans Regular (`NotoSans-Regular.ttf`, monthly release 2026.05.01), byte-identical to upstream, flat in `share/fonts`, with their OFL texts. No code, so any runtime may pin it | any runtime, any arch: one `noarch` archive | Apps whose toolkit builds its own font database (GPUI / cosmic-text, Slint) and so never sees host CJK fonts — `dev.navop.Navop`, `com.fluxdown.app`, `com.longbridge.Longbridge` and others. Replaces per-app jsDelivr pins, which went 404 (flatpark/flatpark#1316). **Consumed as extra-data**, see below |
| `imagemagick` | ImageMagick 7.1.2-39 `magick` (+ `convert` link) and LibRaw 0.22.3 `raw-identify`, `simple_dcraw`, `dcraw_emu`; everything linked statically, zero-configuration, no modules, so no `LD_LIBRARY_PATH` is needed. Coders: RAW (LibRaw), PSD, HEIC/AVIF, JPEG XL, JPEG 2000, WebP, TIFF, SVG; no shared libraries, headers or Ghostscript | `org.freedesktop.Sdk//26.08` | Image previews that shell out for formats their own decoders lack — `io.github.lgse.Strata` |
| `ffmpegthumbnailer` | ffmpegthumbnailer 2.4.3, one binary with the library linked in statically, on the runtime's FFmpeg; no shared library, headers or GIO | `org.freedesktop.Sdk//26.08` | Video thumbnails — `io.github.lgse.Strata` |

## Archive module or extra-data

A stack can be consumed either way, and the choice decides where the bytes live:

- **`type: archive` build module** (`ayatana-stack`, `mpv-stack`, `libxdo`,
  `wemeet-screenshare-hook`) — the tree is copied into `/app` at build time, so
  it becomes part of the app's OSTree commit and is stored in FlatPark's own
  repository. Content-addressed storage means a stack shared by many apps is
  held once; `ayatana-stack` is one object set for fourteen apps.
- **`type: extra-data`** (`krb5-gss`, `openssl-1.1-compat`, `openssl-4`, `opencv-imgproc`, and the
  ffmpeg and OCR stacks: `ffmpeg-full`, `leptonica`, `tesseract`, `uchardet`, `sevenzip`, `sql-clients`,
  `appimage-tools`, `poppler-glib`, `cups-client`, `noto-fonts`, `libvips`,
  `imagemagick`, `ffmpegthumbnailer`) —
  the archive is downloaded from this repository's release at install time and
  unpacked by the app's `apply_extra`
  into `/app/extra/<stack>/`. FlatPark's repository holds nothing, and the
  bandwidth is GitHub's. The consuming wrapper must put `/app/extra/<stack>/lib`
  on `LD_LIBRARY_PATH`, since that path is not on the loader's default search
  path — which also means the stack shadows nothing else in the sandbox.
  `appimage-tools` is the exception that proves the rule for *why* extra-data:
  its two binaries have to be reachable from `apply_extra`, and a system-wide
  install runs that script in a sandbox binding only the runtime `/usr` and the
  app's `/app/extra` — never the built `/app` — so a build-module copy at
  `/app/bin` would pass a local `flatpak run` yet fail `check-apply-extra.sh`.

Prefer extra-data. FlatPark's repository is meant to hold app metadata, not
built bytes, and a stack with one or two consumers gives content-addressed
storage nothing to deduplicate anyway. The archive module remains the right
answer where many apps share one stack (`ayatana-stack`, fourteen consumers):
there the repository holds one object set, while extra-data would put a private
copy on every user's disk and re-download it per app.

## Cutting a release

Releases are cut from `main` only, and each manifest declares its own on a
`# release-tag: <name>-v<N>` line (e.g. `ayatana-v3`, `opencv-imgproc-v3`). The
`release` workflow does the rest:

- **On a pull request** it builds every stack the PR changes (its manifest or
  `patches/<stack>/`) whose release-tag is new, for every declared arch, and
  uploads the archives as workflow artifacts. Test the real archive from there
  before merging (`gh run download <run-id> -n <stack>@<arch>`). Nothing is
  released. A changed stack whose release-tag already exists gets a warning:
  merging it cuts no release, which is right only for a change that leaves the
  archive alone, such as a comment.
- **On a push to `main`** it releases every stack whose release-tag does not
  exist yet, and tags the commit of `main` it built. So a PR that changes a
  stack bumps its release-tag, and merging it is what cuts the release; the
  tag always lands on `main`, never on a PR branch that squash merging leaves
  behind. Running the workflow by hand on `main` does the same, to retry a
  release that failed.

A release nothing pins yet that turns out wrong is deleted with its tag; the
next push to `main` (or a manual run) cuts it again. A release no package or
stack pins any more is deleted with its tag.

Every manifest declares its arches on a `# release-arches:` line (default
`x86_64 aarch64`). A stack with no machine code (`noto-fonts`) declares
`noarch` instead: it is built once, as `<stack>-<tag>-noarch.tar.xz` with no
base or arch in the name, and is not re-cut on a runtime bump. One run builds all of them natively from the same commit and
creates the release only when every arch succeeded, with all archives at once.
The workflow refuses a tag that already exists: a release is never extended
with another arch later, because a later build would come from whatever the tag
points at and could name a different base than the archives already there. To
add an arch, add it to the line and bump `# release-tag:`. A stack that pins another
stack's archive can only list the arches that dependency is published for.
Rebuild whenever the target runtime major bumps or a stack component is updated; consuming manifests pin the
archive by sha256 and migrate explicitly. Every stack gets re-cut on a runtime
major bump, because the artifact name carries the base it was built against and a
consumer should never pin one that names a different base than it runs on. Measure
first anyway, because the measurement is what tells you how much work the re-cut
is: compare the stack's `DT_NEEDED` closure against the new runtime, and a stack
that lost a soname there may need a component version bump before it will build at
all. Going from the freedesktop 25.08 base to 26.08, `ayatana-stack` and `libxdo`
came out with the same sonames in and out, while `mpv-stack` lost the whole
`libav*` generation — and mpv v0.40.0 then failed to compile against the ffmpeg 8
in the new base — and `ffmpeg-full` lost `libvpx.so.11`.

Some stacks build against another stack's release (e.g. `wemeet-screenshare-hook`
consumes `opencv-imgproc` for OpenCV headers): cut the dependency's release
first, then pin its archive URL + sha256 in the dependent manifest in a PR of
its own. One PR cannot bump both, since the dependent builds before the
dependency's release exists.
