# 验证示例扩展

[English](guide.en-US.md) · [日本語](guide.ja-JP.md) · [한국어](guide.ko-KR.md) · **简体中文** · [繁體中文](guide.zh-TW.md)

## 检查扩展包

1. 打开[清单](../extension/package.json)，确认示例 ID `dev.example.extension` 与 [source.json](../source.json) 的 `githubRepos` 条目一致。
2. 在 GitHub Actions 中手动运行 [Release extension](../.github/workflows/release-extension.yml)，即可在不发布的情况下验证发行文件。版本 `0.1.0` 应生成以下文件。

```text
dev.example.extension-0.1.0.alcomdextension
dev.example.extension-0.1.0.package.json
SHA256SUMS.txt
```

## 在 ALCOMD 中检查仓库

从本地安装 `.alcomdextension` 文件并启用 **Example Extension**。确认 VRChat 官方仓库地址与[资源目录](../extension/resources/catalog.json)中的 `official` 条目一致。

`https://vrchat.github.io/packages/index.json`

发布自己的扩展前，更新 ID、作者、各语言文案、资源地址和[许可证](../extension/LICENSE.md)。清单和[更新日志](../CHANGELOG.md)中的版本号要与发行标签对应，例如 `0.1.0` 对应 `v0.1.0`。

[Example Extension](README.zh-CN.md) · [开发指南](https://github.com/ALCOMD/Extension-Template-Docs/blob/main/zh-CN/README.md)
