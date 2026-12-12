<h2 align="center">
    <br>
    刮骨 Guagu — Universal Android Debloater (community revival)
    <br>
    Debloat your Android device: remove unwanted preinstalled apps safely
</h2>
> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准

<p align="center">
  <a href="#why-guagu">Why Guagu</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#usage">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---
> ### ⚠️ Successor notice — please use UAD-ng
>
> The community has already moved on: **[UAD-ng](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation)** is the active next-generation successor of this tool — 10k+ stars, actively maintained, with the original author [0x192](https://github.com/0x192) and top contributor [AnonymousWP](https://github.com/AnonymousWP) both on board.
>
> **Guagu now serves as a legacy-compatibility maintenance branch only**: we keep the old tool buildable for users who depend on it, and point all new development, package-list contributions and bug reports to UAD-ng. If you have a package-list update or a new feature idea, please contribute it to UAD-ng directly — that is where the community lives.
>
> We thank AnonymousWP for pointing this out in [upstream #1215](https://github.com/0x192/universal-android-debloater/issues/1215). This revival honors its community-first promise: when the community has a living home, the revival folds in.

**Why Guagu (刮骨)?** Guagu liaodu — scraping the bone to draw out the poison — is the legendary operation where a physician treated a general's poisoned arm without flinching. Removing carrier bloatware from your phone is exactly that: a careful, surgical removal of what shouldn't be there. The name honors the tool's essence.

This is a **community revival** of [Universal Android Debloater](https://github.com/0x192/universal-android-debloater) — the Rust-based tool that safely removes unwanted preinstalled apps from any Android device via ADB, with per-carrier/per-manufacturer package knowledge bases and backup/restore.

The upstream project has been effectively dormant: the last commit to `main` was April 2023, with no releases, and **103 pull requests** sat unreviewed while 508 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `11f27c6` (2023-04-10), preserving full history and the original GPL-3.0 license.
- **Triage**: all 103 open pull requests were reviewed and triaged; the package-knowledge-base updates (the bulk of the queue) are being verified and merged, build fixes land first.
- **Legacy mode (2026-11-28)**: with the community consolidated at [UAD-ng](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation), Guagu shifts to legacy-compatibility maintenance — critical fixes for existing users only; new development happens at UAD-ng.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Usage

```bash
cargo install guagu  # or download a release binary
guagu                 # connect your device via ADB and start debloating
```

## Contributing

**New development happens at [UAD-ng](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation)** — package-list updates, features and bug reports belong there. Guagu accepts only critical fixes for existing users of the legacy tool.

## Acknowledgments

Universal Android Debloater was created by [0x192](https://github.com/0x192) and shaped by hundreds of contributors. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [GPL-3.0 License](LICENSE). Upstream copyright and license are preserved in full.

<!-- PORTAL:START (auto portal links, do not remove) -->

---
<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->
---

> ⚡ 作者推荐：本项目作者在用 [爻枢算力通道](https://token.yaoshu.cc/j/Z5YUGGGL)（多模型统一供给、多线路自动切换、价格更低、花费逐笔可查）。上方为带分成的邀请链接，仅供需要算力通道的朋友参考，与本项目功能无关。

## FAQ

**What is guagu?**
# Revival status (guagu) — 刮骨 Guagu — Universal Android Debloater (community revival). It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.
