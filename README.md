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
- MizhiDR/android_kernel_G0335D_msm8996Pro: [#1](https://github.com/MizhiDR/android_kernel_G0335D_msm8996Pro/pull/1)

**In review**
- ggml-org/llama.cpp: [#31483](https://github.com/ggml-org/llama.cpp/pull/31483)
- termux/termux-app: [#5424](https://github.com/termux/termux-app/pull/5424), [#5500](https://github.com/termux/termux-app/pull/5500)
- termux/termux-api: [#932](https://github.com/termux/termux-api/pull/932)
- helix-editor/helix: [#16429](https://github.com/helix-editor/helix/pull/16429)
- heygen-com/hyperframes: [#9276](https://github.com/heygen-com/hyperframes/pull/9276)
- TheAlgorithms/Python: [#15582](https://github.com/TheAlgorithms/Python/pull/15582)
- PowerShell/PowerShell: [#28484](https://github.com/PowerShell/PowerShell/pull/28484)
- asdf-vm/asdf: [#2353](https://github.com/asdf-vm/asdf/pull/2353)
- boto/boto3: [#4881](https://github.com/boto/boto3/pull/4881)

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

Find me on X as [@termuxSolutions](https://x.com/termuxSolutions), on the [XDA forums](https://xdaforums.com/m/termuxsolutions.13482532/) and on [XDA Developers](https://www.xda-developers.com/profile/FK173617/).

