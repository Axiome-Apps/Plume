# Plume — Roadmap

Themed backlog. **No version numbers and no ordering**: what ships in a given release is decided at
release time, not pre-committed here. Items are meant to be small enough to pick up individually.

The current version lives in `package.json` — the single source of truth, propagated by `pnpm bump`
(see [ADR-0006](./docs/adr/ADR-0006-versioning-release.md)). It is deliberately not repeated here.

---

## Compression profiles

- [ ] Named presets replacing light / balanced / aggressive (e.g. Web, Archive, Print)
- [ ] Profile-aware output naming (`photo_web.webp`, `photo_archive.png`)
- [ ] Persist the last used profile across sessions

## Input & output

- [ ] Loading feedback while images are being added — scanning a folder then enriching each image
      (metadata + estimation) takes a moment; show a loader/skeleton so the UI does not look idle
      between the click/drop and the rows appearing
- [ ] Output folder selection — choose where compressed files are written
- [ ] Collision-safe output naming (never overwrite an existing file → `photo (1).webp`). Scaffolding
      once existed (`generate_output_path` / `make_unique_filename`) but was never wired up and has
      been removed; revisit together with output folder selection. `resolve_output_path` in
      `domain/compression/naming.rs` is the single place that decides where a file lands. This is no
      longer only a comfort feature: see _Data loss_ under technical debt

## Formats

- [ ] AVIF support
- [ ] Evaluate JPEG XL

## Preferences & configuration

- [ ] Preferences/settings menu exposing the currently-hardcoded limits: folder-scan depth backstop
      and result cap (`MAX_SCAN_DEPTH` / `MAX_SCAN_RESULTS` in `domain/file/scan.rs`), and the
      compression concurrency (`CompressionLimiter`, half the cores). Persist across sessions.

## Distribution & updates

- [ ] In-app auto-update (Tauri updater) — decide **whether it fits the distribution model first**,
      then implement. Tension: a Homebrew **cask** is managed by `brew upgrade`; an app that updates
      itself out from under Homebrew drifts from what the cask believes is installed. The updater
      earns its keep for **direct** downloads (DMG installed outside a cask, Windows `.msi`, Linux
      AppImage), not for cask users. A workable shape is to gate the updater off for cask installs
      and on for the rest. Prerequisites once decided: a signing keypair (`TAURI_SIGNING_PRIVATE_KEY`
      secret + `pubkey` in `tauri.conf.json`), an `updater` config block with release endpoints, and
      the `latest.json` manifest the release job currently skips ("Signature not found for the
      updater JSON"). Until then, silencing that log is a one-liner (`includeUpdaterJson: false` on
      the `tauri-action` step) — cosmetic, not required.

---

## Technical debt

### Data loss

Reproduced on 2026-12-04 against `af00fea`, by calling the real validation and compression functions
on synthetic images (not through the app window).

- [ ] A pre-existing file named `{stem}_{level}.{ext}` is overwritten without warning, and **deleted**
      (`remove_file`, no trash) when the new output is not smaller than the input
      (`domain/compression/pipeline.rs`). ADR-0003 accepts the overwrite but does not mention the
      deletion. Write to a temporary file and only move it into place once it is worth keeping
- [ ] Inputs sharing a stem (`photo.jpg` + `photo.png` → WebP) resolve to the same output. At best one
      file survives although both report success; when the JPEG output is rejected as non-improving,
      it can remove the PNG's result and leave **no** output at all. Revisit ADR-0003 with the fix

### Image fidelity

Same reproduction conditions. HEIC files were produced with `sips`, not by a real iPhone.

- [ ] EXIF orientation is ignored on JPEG input: pixels are not rotated and the tag is dropped, so the
      output displays with the wrong orientation. HEIC input came out upright
- [ ] PNG with transparency → JPEG drops the alpha channel without compositing (`to_rgb8`): hidden
      colours reappear (including content "erased" through transparency) and a soft black shadow
      becomes a solid black rectangle. Composite onto a defined background
- [ ] ICC profiles are lost on JPEG, PNG and WebP input (`decode_image_with_icc` returns `None`), so
      Display P3 colours come out duller. Preserved for HEIC input and PNG → PNG
- [ ] Capture date and GPS position are absent from the outputs (checked on JPEG and HEIC portraits).
      Decide what to keep, strip or make configurable

### Correctness

Items below marked _(from reading)_ come from a code review and have not been reproduced.

- [ ] _(from reading)_ Size estimation misses real JPEG history: stats are recorded as `jpg` (file
      extension, and the JPEG output extension) while the frontend queries `jpeg`. Normalise at the
      boundary and handle the rows already stored
- [ ] _(from reading)_ `light` level in WebP sends quality 100, which switches the encoder to
      lossless: on JPEG input the result is often larger and rejected as "already optimised"
- [ ] _(from reading)_ mozjpeg runs with the default C error handler: a fatal libjpeg error (e.g.
      out-of-range dimensions) would terminate the whole app
- [ ] _(from reading)_ Previews build `asset://localhost/${path}` by hand instead of using
      `convertFileSrc`: likely broken thumbnails on Windows or for names containing `#` or `?`
- [ ] _(from reading)_ `validate_safe_path` rejects any path containing `..`, including a legitimate
      `vacation..jpg`. Check path components instead
- [ ] _(from reading)_ No handling of animated WebP / animated PNG was found: the animation is
      probably lost
- [ ] Recalibrate progress timing edge cases — JPEG compression and very small PNGs are
      mis-estimated; revise the static fallback timings against real measurements
- [ ] Reconcile the two fallback estimates: `size-prediction/service.ts` keys off format pairs,
      `commands/stats.rs` off file size. Two answers to the same question

### CI duration

Release is slow. Audited on 2026-12-01, nothing changed yet — measure again before acting.

- [ ] Shorten the release pipeline. Measured durations:

      | Run                                    | Total    | Breakdown                                                   |
      | -------------------------------------- | -------- | ----------------------------------------------------------- |
      | v0.7.0 release (2026-07-26)            | 32 min   | `gate` 19 min, then the `build` matrix 13 min, `homebrew` 6 s |
      | `build` matrix of that release         | 13 min   | Windows 13 min, Linux 8 min, each macOS 6 min               |
      | `rust.yml` on `af00fea` (2026-12-01)   | 11.5 min | `apt-get` 6 min 16, Clippy 4 min 44 (single sample)         |

      Suspected cause, **not verified** (release logs expired): GitHub scopes caches by ref, so a
      tag run cannot reuse another tag's cache, and the release jobs do not share the cache key of
      `main`. Leads, in order: (1) let `gate` reuse the `main` cache (`shared-key`), partial since
      tests compile more than Clippy; (2) warm a cache for the 4 platforms on `main` when Rust
      dependencies change; (3) cache the Linux system packages if the 6 min recur. Keep `gate`
      before `build` ([ADR-0006](./docs/adr/ADR-0006-versioning-release.md)): running them in
      parallel could publish binaries while a test fails.

### Testing

- [ ] End-to-end engine tests on reference images: rotated JPEG, Display P3 sources, transparent PNG
      → JPEG, same-stem inputs, pre-existing output file. Current engine tests mostly cover helpers
- [ ] `cargo test` only runs in the release gate (`rust.yml` stops at Clippy): decide whether Rust
      tests should also run on `main` and pull requests, weighed against CI duration
- [ ] Cover the `startCompression` **batch loop** over several images — the single-image run is now
      tested through `runImageCompression` (via the `compressImage` tests, fake timers + a resolved
      IPC mock), but the loop that iterates every pending image and flips the batch to `completed` is
      still not exercised with more than one image
- [ ] Cover `size-prediction/service.ts` — its fallback table is the second answer to the question
      `commands/stats.rs` also answers, so a test would pin down what it is supposed to return

### Maintainability

- [ ] Review `store/imageStore.ts` (~500 lines): it mixes state, orchestration and progress animation
- [ ] Set up a way to follow upstream security fixes for the HEIC libraries carried in
      `src-tauri/patches/libheif-sys`

### Documentation

- [ ] README claims ICC profiles are preserved across all format conversions, which is false today
      (see _Image fidelity_)
- [ ] README describes Rust folders that do not exist (`domain/image`, `domain/shared`) and asks for
      Node 18+ while `package.json` requires >= 22
- [ ] Confirm the "options considered" in ADR-0001, 0003 and 0004 — these were reconstructed from
      the code, so the rationale and the rejected alternatives still need the original author's
      confirmation. ADR-0002 and ADR-0005 are already confirmed.

### Dependencies (major bumps — each its own tested commit, not folded into other work)

Rust crates a major behind. `philosophy §11` makes "latest stable" the default (a security posture,
not comfort), but a major carries breaking changes, so each is a deliberate, tested upgrade — never a
blind bump.

- [ ] `thiserror 1.0 → 2.x` — **low cost**. Plume uses only basic `#[error("…")]`; 2.0's breaking
      changes are mostly MSRV + attribute edge cases. The safest of the three to take first.
- [ ] `dirs 5.0 → 6.x` — **investigate before touching**. `dirs` resolves the app-data directory
      where the SQLite stats DB lives; 6.0 changed some per-platform path behaviour. A changed path
      would **orphan existing users' stats** — verify the resolved DB location is unchanged (or add a
      migration) before bumping.
- [ ] `rusqlite 0.30 → 0.32+` — **medium cost**. Bundled SQLite version bump plus a few signature
      changes; gains upstream SQLite patches.
