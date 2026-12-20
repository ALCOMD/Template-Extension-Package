# Verify the example extension

**English** · [日本語](guide.ja-JP.md) · [한국어](guide.ko-KR.md) · [简体中文](guide.zh-CN.md) · [繁體中文](guide.zh-TW.md)

## Check the package

1. Open the [manifest](../extension/package.json). The example ID is `dev.example.extension`. It must match the entry in `githubRepos` in [source.json](../source.json).
2. In GitHub Actions, run [Release extension](../.github/workflows/release-extension.yml) manually to verify the release files without publishing. For version `0.1.0`, expect these files.

```text
dev.example.extension-0.1.0.alcomdextension
dev.example.extension-0.1.0.package.json
SHA256SUMS.txt
```

## Check the repository in ALCOMD

Install the `.alcomdextension` file locally and enable **Example Extension**. Check that the VRChat Official repository URL matches the `official` entry in the [resource catalog](../extension/resources/catalog.json).

`https://vrchat.github.io/packages/index.json`

Before publishing your own extension, update the ID, author, localized text, resource URL and [license](../extension/LICENSE.md). Match the version in the manifest and [changelog](../CHANGELOG.md) to the release tag, for example `0.1.0` and `v0.1.0`.

[Example Extension](../README.md) · [Developer guide](https://github.com/ALCOMD/Extension-Template-Docs/blob/main/en-US/README.md)
