Hi, I'm Alen.

I build offline-first Android apps and run local AI on phones. On XDA I go by termuxSolutions and answer questions about adb, fastboot, flashing, recoveries and getting Linux onto phones and tablets.

## My projects

| Project | What it is |
|---|---|
| [Meridian](https://kukirin-ui.github.io/meridian-site/) | A connected Android ecosystem of five apps (Core, Chat, Gaming, Parallel, NullCloud). Downloads in [meridian-releases](https://github.com/kukirin-ui/meridian-releases), a tour in [meridian-showcase](https://github.com/kukirin-ui/meridian-showcase) |
| [termuxSolutions](https://github.com/kukirin-ui/termuxSolutions) | My XDA answers in one place |
| [minicpm-android-fieldtest](https://github.com/kukirin-ui/minicpm-android-fieldtest) | A field test of MiniCPM5-15B-A2.5B, written and run entirely on a Galaxy S26 in Termux, with every answer checked automatically |
| [s26-llamacpp-tuning](https://github.com/kukirin-ui/s26-llamacpp-tuning) | llama.cpp builds, flags and settings measured on the Galaxy S26 (Exynos 2600) in Termux, with the scripts behind every number |
| [Nullcloud](https://github.com/kukirin-ui/Nullcloud) | Private AI in your browser, powered by your phone: llama.cpp in Termux, chat at 127.0.0.1 in any browser, offline |
| Meridian legacy *(private, archived)* | The first version: an Android command deck for Termux |

## Fixes for other projects

Bugs and docs I fixed in other people's projects. My copies of their repos (the forks on this profile) exist only to send these fixes.

**Merged**
- ggml-org/llama.cpp: [#32271](https://github.com/ggml-org/llama.cpp/pull/32271)
- navidrome/navidrome: [#6438](https://github.com/navidrome/navidrome/pull/6438)
- marktext/marktext: [#5778](https://github.com/marktext/marktext/pull/5778), [#5785](https://github.com/marktext/marktext/pull/5785)
- huginn/huginn: [#3793](https://github.com/huginn/huginn/pull/3793)
- tldr-pages/tldr: [#24723](https://github.com/tldr-pages/tldr/pull/24723), [#24727](https://github.com/tldr-pages/tldr/pull/24727), [#24728](https://github.com/tldr-pages/tldr/pull/24728), [#24735](https://github.com/tldr-pages/tldr/pull/24735)
- voidcosmos/npkill: [#275](https://github.com/voidcosmos/npkill/pull/275)
- LargeModGames/spotatui: [#860](https://github.com/LargeModGames/spotatui/pull/860), [#861](https://github.com/LargeModGames/spotatui/pull/861)
- m87techlabs/slmkit: [#17](https://github.com/m87techlabs/slmkit/pull/17)
- vault-genome/vaultgenome-core: [#74](https://github.com/vault-genome/vaultgenome-core/pull/74), [#80](https://github.com/vault-genome/vaultgenome-core/pull/80)
- kabirvashisht4-glitch/Widgeto: [#12](https://github.com/kabirvashisht4-glitch/Widgeto/pull/12)
- tangwenhai839-create/qingyu: [#12](https://github.com/tangwenhai839-create/qingyu/pull/12)
- Fireiscoolsolo/canvas-lms-mcp-server: [#4](https://github.com/Fireiscoolsolo/canvas-lms-mcp-server/pull/4)

**In review**
- ggml-org/llama.cpp: [#31483](https://github.com/ggml-org/llama.cpp/pull/31483)
- termux/termux-app: [#5424](https://github.com/termux/termux-app/pull/5424)
- termux/termux-api: [#932](https://github.com/termux/termux-api/pull/932)
- helix-editor/helix: [#16429](https://github.com/helix-editor/helix/pull/16429)
- heygen-com/hyperframes: [#5791](https://github.com/heygen-com/hyperframes/pull/5791)

### Spotlight: npkill Android platform

<table><tr><td>

**Repo:** [voidcosmos/npkill](https://github.com/voidcosmos/npkill)  
**Issue:** [#274](https://github.com/voidcosmos/npkill/issues/274)  
**My fix:** [#275](https://github.com/voidcosmos/npkill/pull/275)

</td></tr></table>

On Termux, Node reports `process.platform` as `android`, so the file service lookup returned undefined and npkill crashed at startup. Mapped android to the Unix file service.

✅ New test fakes `platform = 'android'` and checks the unix service  
✅ `npm test` and `tsc` passed  
✅ eslint clean on changed files  

Merged upstream by the npkill maintainer on 1 Nov 2026 ([#275](https://github.com/voidcosmos/npkill/pull/275)).

### Spotlight: OpenClaw gateway under Termux proot

<table><tr><td>

**Repo:** [openclaw/openclaw](https://github.com/openclaw/openclaw) (392k ⭐)  
**Issue:** [#171385 GatewayLockNamespaceError in Termux proot Ubuntu](https://github.com/openclaw/openclaw/issues/171385)  
**My comment:** [diagnosis](https://github.com/openclaw/openclaw/issues/171385#issuecomment-6158241377)

</td></tr></table>

From 2026.10.x the gateway refused to start inside proot-distro Ubuntu on Termux. I traced it to the new PID namespace check failing under proot, suggested pinning the last working version as a stopgap, and detecting proot as the long-term fix.

✅ The failure was in the PID namespace probe under proot  
✅ Fixed upstream in [#174974](https://github.com/openclaw/openclaw/pull/174974)

The maintainer found the real mechanism: proot fakes `/proc/self/ns/pid`, so `stat()` on it fails while `readlink()` works. The fix reads the namespace from `readlink()`.

<details>
<summary>Closed, not merged</summary>

### Spotlight: neovim `vim.pos` / `vim.range` docs

<table><tr><td>

**Repo:** [neovim/neovim](https://github.com/neovim/neovim) (103k ⭐)  
**Issue:** [#39868 docs: guidance for vim.pos, vim.range](https://github.com/neovim/neovim/issues/39868)  
**My fix:** [docs/pos-range-guidance](https://github.com/kukirin-ui/neovim/commit/85811a9dab18c61fa810d71c244790f99a43bf2a)

</td></tr></table>

I picked this one up on my own, without asking first. From `K` you couldn't tell whether a constructor wanted (1,0) or (0,0), so I put the indexing in every summary line:

| Constructor | Indexing |
|---|---|
| `cursor`, `mark` | (1,0) |
| `extmark` | (0,0) |
| `lsp` | 0-based line, offset in `position_encoding` |
| `offset` | 0-based byte offset |

I also fixed `vim.range.to_mark()`, which said it returned an extmark range. It returns a mark range.

✅ `make lintdoc` passed  
✅ `pos_spec` 7/7 and `range_spec` 15/15 passed  
✅ Only doc comments changed, no code

The PR was closed without merging, but the fix is still there if anyone wants it.

### Spotlight: Zig on old Android kernels (Termux)

<table><tr><td>

**Repo:** [termux/termux-packages](https://github.com/termux/termux-packages) (17k ⭐)  
**Issue:** [#20783 Running some zig commands gives "illegal instruction"](https://github.com/termux/termux-packages/issues/20783)  
**My fix:** [#32600](https://github.com/termux/termux-packages/pull/32600)

</td></tr></table>

On aarch64, Zig reads CPU ID registers with raw `mrs`. Kernels older than 4.11 don't emulate that for userspace, so some zig commands (like `zig run`) died with "Illegal instruction". I made it check `HWCAP_CPUID` first and fall back to the baseline CPU when it's missing.

✅ Patch applies to Zig 0.16.0, `zig ast-check` passed  
✅ Cross-compiled aarch64 test still detects `cortex_a53` under qemu  
✅ ncdu2 and zls build fine with the patched Zig  
✅ On a tester's real 4.9 device the "Illegal instruction" crash is gone

The same device then stopped on `statx`, a syscall that only exists from kernel 4.11. Zig dropped support for those kernels on purpose, and a maintainer preferred a full fix or none, so I closed the PR rather than carry a half fix.

### Spotlight: Bootstrap card docs

<table><tr><td>

**Repo:** [twbs/bootstrap](https://github.com/twbs/bootstrap) (175k ⭐)  
**Issue:** [#43094 Style rules for `.card-title` are missing](https://github.com/twbs/bootstrap/issues/43094)  
**My fix:** [#43100](https://github.com/twbs/bootstrap/pull/43100)

</td></tr></table>

In v6 `.card-title` and `.card-text` stopped adding styles on purpose, but the card page didn't say so, so it looked like CSS was missing. I tracked down the commit that removed them and updated the docs to say both classes are hooks only.

✅ `docs-mdx` and `docs-md` lint passed  
✅ Prettier check passed  
✅ `css-lint` passed  
✅ Docs only, no CSS or JS changed

A maintainer went with a shorter one-sentence version in [#43103](https://github.com/twbs/bootstrap/pull/43103), merged the same day, so mine was closed.

### Spotlight: navidrome empty nested playlist groups

<table><tr><td>

**Repo:** [navidrome/navidrome](https://github.com/navidrome/navidrome)  
**Issue:** [#6316](https://github.com/navidrome/navidrome/issues/6316)  
**My fix:** [#6349](https://github.com/navidrome/navidrome/pull/6349)

</td></tr></table>

Smart playlists with an empty nested group were accepted on save but later failed to load because `omitempty` dropped the empty slice. Fixed marshaling so empty groups stay as `[]`.

✅ New table-driven tests round-trip empty nested groups  
✅ `go test ./model/criteria/...` passed  
✅ Full suite and lint passed  

Closed after no maintainer response for two weeks. Fix remains in the branch.

### Spotlight: TheAlgorithms/Python call-non-callable

<table><tr><td>

**Repo:** [TheAlgorithms/Python](https://github.com/TheAlgorithms/Python)  
**Issue:** part of [#15187](https://github.com/TheAlgorithms/Python/issues/15187)  
**My fix:** [#15582](https://github.com/TheAlgorithms/Python/pull/15582)

</td></tr></table>

`call-non-callable` diagnostic left in a neural net layer because activation started as `None`. Resolved the default in `__init__` and annotated the parameter so the ignore could be removed.

✅ Tests and type checks passed  
✅ Only the one algorithm file + config changed  

Closed after no further review. The change is still available.

### Spotlight: Sway integer literal suffixes

<table><tr><td>

**Repo:** [FuelLabs/sway](https://github.com/FuelLabs/sway)  
**Issue:** [#2128](https://github.com/FuelLabs/sway/issues/2128)  
**My fix:** [#7751](https://github.com/FuelLabs/sway/pull/7751)

</td></tr></table>

Added a short section to the Sway book explaining integer literal type suffixes (`u8`, `u16`, etc., with or without underscore).

✅ Docs only, follows project standards  
✅ Linked to the issue  

Closed after no maintainer response. The docs change is still in the branch.

### Spotlight: velikiy-moguchiy Linux CLI release

<table><tr><td>

**Repo:** [zigansh1n/velikiy-moguchiy](https://github.com/zigansh1n/velikiy-moguchiy)  
**Issue:** [#39](https://github.com/zigansh1n/velikiy-moguchiy/issues/39)  
**My fix:** [#69](https://github.com/zigansh1n/velikiy-moguchiy/pull/69)

</td></tr></table>

Added a Linux x86_64 job to the release workflow: builds the CLI, packs it as tar.gz, attaches it with SHA256SUMS, and runs basic checks before upload.

✅ Test run in fork all green  
✅ Binary only needs glibc (libopus static, SQLite bundled)  

Closed after no response. The release job is still in the branch.

### Spotlight: Atoll Linux build

<table><tr><td>

**Repo:** [amadoubaui/atoll](https://github.com/amadoubaui/atoll)  
**Issue:** [#1](https://github.com/amadoubaui/atoll/issues/1)  
**My fix:** [#6](https://github.com/amadoubaui/atoll/pull/6)

</td></tr></table>

Added a Linux build script that packs the Electron app as tar.gz with desktop file, icon and notes. CI runs UI tests under xvfb and uploads the artifact.

✅ Local UI tests 19/19 under xvfb  
✅ Packaged app starts with correct fuses  

Closed after no maintainer response. The build script remains available.

</details>

Find me on X as [@termuxSolutions](https://x.com/termuxSolutions), on the [XDA forums](https://xdaforums.com/m/termuxsolutions.13482532/) and on [XDA Developers](https://www.xda-developers.com/profile/FK173617/).

