<h2 align="center">
    <br>
    刮骨 Guagu — Universal Android Debloater (community revival)
    <br>
    Debloat your Android device: remove unwanted preinstalled apps safely
</h2>

<p align="center">
  <a href="#why-guagu">Why Guagu</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#usage">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---

**Why Guagu (刮骨)?** Guagu liaodu — scraping the bone to draw out the poison — is the legendary operation where a physician treated a general's poisoned arm without flinching. Removing carrier bloatware from your phone is exactly that: a careful, surgical removal of what shouldn't be there. The name honors the tool's essence.

This is a **community revival** of [Universal Android Debloater](https://github.com/0x192/universal-android-debloater) — the Rust-based tool that safely removes unwanted preinstalled apps from any Android device via ADB, with per-carrier/per-manufacturer package knowledge bases and backup/restore.

The upstream project has been effectively dormant: the last commit to `main` was April 2023, with no releases, and **103 pull requests** sat unreviewed while 508 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `11f27c6` (2023-04-10), preserving full history and the original GPL-3.0 license.
- **Triage**: all 103 open pull requests were reviewed and triaged; the package-knowledge-base updates (the bulk of the queue) are being verified and merged, build fixes land first.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Usage

```bash
cargo install guagu  # or download a release binary
guagu                 # connect your device via ADB and start debloating
```

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order. Package-knowledge-base updates are reviewed per entry; bootloop-risk entries are verified with extra care.

## Acknowledgments

Universal Android Debloater was created by [0x192](https://github.com/0x192) and shaped by hundreds of contributors. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [GPL-3.0 License](LICENSE). Upstream copyright and license are preserved in full.
