# MyTube — standard release feed

This repository is the update feed for **MyTube** (standard edition, `com.sroy.mytube`).
Every release here is built and signed by GitHub Actions from a tagged commit of the source
repository, published by `.github/workflows/release.yml`.

An installed MyTube reads the latest release of this repository and offers the matching APK as an
update. Download the `MyTube_<version>_<abi>.apk` that matches your device (or the `universal`
APK) and install it over the existing app: the signature matches, so Android keeps the account and
the app's data.

- This repository only carries release artifacts. Do not report issues here.
- `SHA256SUMS` lists every published file.
