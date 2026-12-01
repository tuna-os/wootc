# Branding, releases, and offline-first distribution

Scope updated 2026-11-02: package source and design requirements. This scope
does not prove that a publisher released or qualified a native package.
The observed latest non-prerelease remains `v0.1.0-alpha.1` with Wails executables;
see the [start guide](getting-started.md).

The owner's original intent was to automate GitHub releases with an un-branded
**wootc** build and branded builds. Brands include **TunaOS**, the **Bluefin
family** (bluefin / dakota), **Aurora**, and **Bazzite**.
Each brand uses its own config and asset overrides.
Branded installers do not use the wootc name; wootc is only the generic project name.

Branded distributions pre-bundle or pre-download the bootc image **on Windows**.
The deployer stage must never rely on the internet.
Laptops on Wi-Fi have no network in the initramfs.
The E2E VM's virtio ethernet has hidden that limitation.

---

## 1. Automated releases

**Triggers and gates.** Main defines tagged and automatic release paths in
`release.yml`. Consult [release instructions](RELEASING.md) for the exact
stages selected for E2E, how they bind the SHA, and any documented emergency waiver.
A workflow's existence is not a passed run or a published release.

**Native assets on main.** The first native cutover plans to publish
setup packages for each eligible brand (see §2), plus the shared boot set:

| Asset | Source |
|---|---|
| `<Product>-Installer-Setup.exe` (e.g. `wootc-Installer-Setup.exe`, `TunaOS-Installer-Setup.exe`) | WinUI setup workflow, per-brand native package |
| `<exeName>.exe` (e.g. `TunaOS-Installer.exe`, `wootc.exe`) | the same setup under each brand's earlier download name, full releases only |
| `wootc-legacy.exe` | Wails build, in `v0.1.0-alpha.2` only |
| `deployer-vmlinuz`, `deployer-initramfs.img` | deployer image build (`payload/deployer/Containerfile`) |
| `shimx64.efi`, `grubx64.efi` | signed Fedora chain (same extraction the E2E uses) |
| `wubildr.efi` | wubildr build |
| `SHA256SUMS` | sha256sum over the boot and legacy assets |
| `native-SHA256SUMS` | sha256sum over the attached setup assets |

The setup package in source embeds the native shell, protected Go engine and
public key for artifact verification. The first native cutover will also retain a
single compatibility executable for Wails. Older `v0.1.0-alpha.1` instead provides
`wootc.exe`, branded `*-Installer.exe` files and `SHA256SUMS`, not this native
asset set. Download only an asset listed on the selected tag.

A release URL alone does not establish a plain online or offline install.
Boot artifacts, signed metadata, image inputs, Windows runtime and frontend
must match the tested build. See [native release gates](winui-shell.md#packaging-and-offline-proof).

**Branded downloads.** Each branded setup has its own layout expectation for
`deployerBaseURL`. All brands share the boot artifacts because the deployer is
brand-neutral. One artifact set serves all setup packages from the same release.
A native manifest covers that set.

## 2. Branding

**One binary per brand, chosen at build time.** The existing runtime overlay
(`C:\wootc\brand.json`, `GetBranding`/`mergeBranding`) stays for
enterprise re-skins; brand builds embed their config so the exe is branded
from the first pixel with no sidecar file.

**Layout** (`app/branding/` — inside the module so `go:embed` reaches it):

```
branding/
  wootc/brand.json          # generic (default; current strings)
  tunaos/brand.json
  bluefin/brand.json        # covers bluefin, dakota via catalog
  aurora/brand.json
  bazzite/brand.json
  <brand>/logo.svg          # the REAL mark (→ LogoDataURI); emoji only
                            #   where emoji IS the branding (generic TunaOS)
  <brand>/font.woff2        # the brand's typeface, embedded (→ FontDataURI);
                            #   never fetched at run time
  <brand>/theme.css         # deep restyle injected after style.css: tokens,
                            #   button treatment, radii (→ ThemeCSS)
```

**Deep branding, not a palette swap.** Assets are taken from each project's
own published branding (see `app/branding/README.md` for provenance):
Bazzite's gradient "B" mark + DM Sans + the bazzite.gg cobalt→violet button
gradient; Bluefin's indigo tile + Inter on the projectbluefin.io navy;
Aurora's gradient mark + Geist + getaurora.dev's zinc ground and pill
buttons. The injected theme wins over both light- and dark-mode token blocks,
so a branded build commits to its brand's look; the window pre-paint colour
follows the brand too (#173). Every brand's four-screen journey has mock
screenshots of the old Wails app in
[branded-walkthroughs.md](branded-walkthroughs.md).
`tests/gui/branded-walkthrough.spec.js` made them. #346 removed that test, so
the images do not change.

**brand.json** extends the existing `Branding` struct with distribution
fields:

```json
{
  "name": "Bazzite",
  "productName": "Bazzite Installer",
  "exeName": "Bazzite-Installer",
  "tagline": "Play on Linux — keep your Windows files.",
  "logoEmoji": "🎮",
  "accent": "#7b5cff", "accentText": "#ffffff",
  "installVerb": "Install",
  "catalog": ["bazzite", "bazzite-deck"],
  "defaultImage": "bazzite",
  "hideCustomImage": true,
  "preloadImage": true
}
```

- `catalog`: image ids from `app/data/images.json` this brand offers.
  Empty = full catalog (wootc generic). The Bluefin brand lists
  `["bluefin", "dakota"]`. Its default is `bluefin`. A brand with its own
  `app/branding/<brand>/images.json` can omit `catalog`. TunaOS does this:
  `catalog_sync.py` generates its list with only the proven images (see
  [architecture-boundary.md](architecture-boundary.md)).
- `defaultImage`: pre-selected card.
- `hideCustomImage`: branded builds hide the custom-OCI field regardless of
  support policy.
- `preloadImage`: brand wants the image fetched on Windows (§3) — on for
  every branded build, off only for generic wootc when the user opts out.
- `productName`/`exeName`: **no "wootc" in branded user-facing surfaces** —
  window title, screens, Add/Remove entry, shutdown message, docs links.
  Internal paths (`C:\wootc`, service names) stay: they are part of the
  on-disk contract shared by the deployer and migration payload, invisible
  in normal use, and renaming them per brand would fork the E2E surface.
  (Revisit if a partner requires path-level rebranding.)

**Build selection.** `app/branding_embed.go` embeds `branding/*/brand.json`
via `go:embed`; `-ldflags "-X main.brandID=bazzite"` picks one (default
`wootc`). `GetBranding()` resolution order: embedded brand → overlay
`C:\wootc\brand.json` → hardcoded defaults. The frontend already consumes
`GetBranding` + `installVerb()`; remaining hardcoded "TunaOS"/"wootc" strings
in screens move to `state.brand`.

**Upstream blessings.** A branded build wears somebody else's mark, so each
brand carries a recorded decision about whether that is allowed —
`app/branding/<brand>/blessing.json`, summarised in the table in
`app/branding/README.md` and asked for via
[upstream-blessings.md](upstream-blessings.md) (#227). Four separate
questions per project (mark, name, tagline, distributing a branded exe),
plus who owns the winget namespace the identifier would live in. The status
falls out of the answers: any `no` → `declined`, all four `yes` → `blessed`,
anything else → `pending`. A mark this project does not own cannot be marked
`blessed` without a link to the yes.

**Release matrix.** `packaging/brands.sh` decides which brands may build.
For native packages, the process maps each selected brand to its setup name and checksums.
Names of older Wails assets do not prove publication of native setup.

A **declined** project's build drops out of the matrix; an absent permission
record is an error, not an implicit yes. A project without a final decision
can still build but must retain unblessed/distributor identity.
`WOOTC_REQUIRE_BLESSING=1` also excludes brands without a final decision.
These source rules do not establish upstream
approval, namespace ownership, installation success or a published download.

## 3. Offline-first deploys

**Principle: Windows does all networking; the deployer does none.** A
laptop's Wi-Fi does not exist in the initramfs and never will (firmware,
supplicant, credentials). Every network dependency in the deploy stage is a
bug. Today's dependencies and their fates:

| Deployer network use | Fate |
|---|---|
| `bootc install` pulling the OCI image | **removed** — image comes from the Windows-staged bundle (below); fisherman already supports `--source-imgref oci:<path>` |
| backend/btrfs probes (`podman run $IMAGE`) | probe the **bundle's** image config (skopeo `oci:` transport, local) |
| ntfs-3g/qemu-ga dnf injection | **skipped offline** — the early-cpio closure fallback (now `@`-protected and exec-verified) is the offline answer |
| EPEL reach, registry mirror | not applicable offline |
| dracut `rd.neednet=1` + initqueue/**online** hook | see "starting without a network" below |

**The bundle: an OCI layout on NTFS.** `C:\wootc\bundle\oci\` — `index.json`
+ `blobs/sha256/*`. Chosen over a containers-storage store because it is
plain files (FAT/NTFS-safe: no xattrs, no whiteouts, no overlay driver
mismatch — exactly the #196 items 1-2 trap), digest-addressed (verification
is inherent), and already a fisherman-supported source.

Two ways it gets there:

1. **Pre-download on Windows (default for every brand with
   `preloadImage`).** A new pipeline step after "Downloading Linux":
   "Downloading your Linux system" — the app pulls the selected image to the
   bundle dir over the user's working Windows network, with real progress
   (bytes, not a stalled bar). Implementation: `containers/image` Go module
   (`docker://` → `oci:` copy) — runs fine on Windows, verifies digests as
   it writes.
2. **Pre-made bundle beside the exe** (`payload/bundle/make-release-bundle.sh`
   output, USB-stick / media distribution): the app stages `bundle/` found
   beside the executable into `C:\wootc\bundle` during "Setting things up"
   (closing #196 item 3).

`vault.json` gains `bundleRef` + `bundleDigest` so the deployer can verify
the staged bundle matches the user's selection (superseding tag-only
pinning, #196 item on `BundleInfo.Digest`).

**Deployer consumption.** Early in deploy.sh, after the NTFS mount: if
`/mnt/ntfs/wootc/bundle/oci/index.json` exists and its ref matches
`bundleRef`, set `WOOTC_BUNDLE=/mnt/ntfs/wootc/bundle/oci` and
- fisherman recipe uses `--source-imgref oci:$WOOTC_BUNDLE`;
- backend + btrfs probes read the image config from the layout (no podman
  pull, no network);
- the ntfs-3g injection is skipped with a `[WARN] offline: relying on the
  image's NTFS support / staged closure`;
- registry preflight becomes "Verifying your downloaded system..." on the
  splash.

**Starting without a network.** The deploy hook currently sits in
`initqueue/online`, so an offline machine never starts deploying. Change:
install the same guarded hook at `initqueue/settled` **as well**; the
settled instance mounts nothing itself — it starts deploy.sh, and deploy.sh
owns the decision: bundle found → proceed with zero network; no bundle →
wait (bounded, with a splash message naming the fix: "Waiting for a wired
network connection…") for the online path before pulling. The existing
run-once guard file keeps the two hook instances from double-starting.
Observed-mode E2E keeps virtio ethernet and today's timings; a future matrix
axis `offline=on` runs a cell with `-nic none` to prove the whole path.

**Not doing:** Wi-Fi in the initramfs (credential + firmware + supplicant
complexity, against the "one calm reboot" principle); per-brand deployer
images (the deployer stays brand-neutral).

## 4. Delivery phases

1. **Releases** — DELIVERED: `release.yml` carries both channels (tag `v*`
   E2E-gated; `workflow_run` after a green nightly GUI E2E → `auto-v*`
   pre-release from the proven SHA), builds one exe per `app/branding/*`
   via `-X main.brandID`, and ships the shared boot artifacts (deployer
   kernel/initramfs, signed shim+GRUB, wubildr) + SHA256SUMS.
2. **Branding** — DELIVERED: five brands with real assets (logo.svg,
   font.woff2, theme.css — see `app/branding/README.md`), embedded
   selection, de-hardcoded screens (distro name + product name from
   `state.brand`), brand catalogs with `defaultImage`/`hideCustomImage`,
   branded ARP entry and boot-menu title (vault `distro_name`).
3. **Offline core** — DELIVERED: Windows-side pre-download
   (`app/ocipull.go`, "Downloading your Linux system" step, fail-closed
   sha256 on every blob, resumable), deployer OCI-bundle ingest before
   anything network-shaped (`podman pull oci:` + tag — probes, injection
   check, and fisherman's containers-storage export all become local I/O),
   settled-hook start with a bounded, plain-language network wait, and the
   dnf injection skipped offline. Contracts: `tests/unit/offline-first.bats`.
   (Beside-the-exe bundle staging into `C:\wootc\bundle` remains the
   existing `store/` path; the OCI form joins it.)
4. **Offline proof** (follow-up): `offline=on` matrix axis with `-nic none`;
   promote `preloadImage` to default-on for generic wootc once proven.
