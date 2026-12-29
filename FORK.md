# Fork notes (cooldroid/jidu6j11-openwrt)

This fork of [SahilB69/jidu6j11-openwrt](https://github.com/SahilB69/jidu6j11-openwrt)
carries a small, deliberately layered delta. Upstream remains mergeable:

    git fetch upstream
    git merge upstream/main

## Fork deltas

| Delta | File | Reason |
|---|---|---|
| FT fix | `patches/openwrt/0002-hostapd-carry-FT-deferred-PTK-installation-quilt-patch.patch` | Carries openwrt PR #26652 (FT deferred PTK installation, still unmerged upstream) as a quilt patch at slot 9999 in the hostapd package. Baked into every image — no apk feed companion needed. **Delete this file once PR #26652 merges into openwrt/main** (the build will fail loudly at quilt time; that is the signal). |
| openNDS fix | `patches/packages/0001-opennds-dedupe-dhcp-nds-list-entries.patch` | Carries the live-tested `nft_set()` dedup fix (del_list before each add_list of `dhcp.nds_*` names/domains) as quilt patch slot 900 in `net/opennds`. Applied by `prepare.sh` to `feeds/packages`. **Delete once openNDS dedupes upstream.** |
| Package set | `config/extra-packages.txt` | Mirrors the installed packages of my main router (audited 2026-12-29). This file is the designated per-fork customization point upstream. |
| Device scope | `config/base.diffconfig` | Only `jiorouter_ax6000-jidu6811` is enabled (the only SKU I flash). `KEEP bdf/` untouched — extra board files are harmless and keep the diff minimal. |
| Manual builds only | `.github/workflows/build.yml` | The `schedule:` trigger is removed; builds run only via manual `workflow_dispatch`. `SKUS`/`EXPECTED_DEVICES` are scoped to 6811 to match `base.diffconfig`. The preconfigured `KMODS_URL` is derived from `${{ github.repository_owner }}`/`${{ github.event.repository.name }}` so images point at *this* fork's gh-pages kmods feed, not upstream's. |

### Not changed on purpose

- `standard` + `minimal` build matrix kept: `minimal` (base + LuCI, no
  extra packages) is what gets TFTP'd for a first flash.
- Kernel/EDMA/ath11k patches, BDFs, `files/`, and `scripts/` are taken as-is
  from upstream.
