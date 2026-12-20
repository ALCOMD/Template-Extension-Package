# 驗證範例擴充功能

[English](guide.en-US.md) · [日本語](guide.ja-JP.md) · [한국어](guide.ko-KR.md) · [简体中文](guide.zh-CN.md) · **繁體中文**

## 檢查擴充套件

1. 開啟[資訊清單](../extension/package.json)，確認範例 ID `dev.example.extension` 與 [source.json](../source.json) 的 `githubRepos` 項目一致。
2. 在 GitHub Actions 中手動執行 [Release extension](../.github/workflows/release-extension.yml)，即可在不發布的情況下驗證發行檔案。版本 `0.1.0` 應產生以下檔案。

```text
dev.example.extension-0.1.0.alcomdextension
dev.example.extension-0.1.0.package.json
SHA256SUMS.txt
```

## 在 ALCOMD 中檢查套件庫

從本機安裝 `.alcomdextension` 檔案並啟用 **Example Extension**。確認 VRChat 官方套件庫網址與[資源目錄](../extension/resources/catalog.json)中的 `official` 項目一致。

`https://vrchat.github.io/packages/index.json`

發布自己的擴充功能前，更新 ID、作者、各語言文字、資源網址和[授權條款](../extension/LICENSE.md)。資訊清單及[變更紀錄](../CHANGELOG.md)中的版本號碼須與發行標籤對應，例如 `0.1.0` 對應 `v0.1.0`。

[Example Extension](README.zh-TW.md) · [開發指南](https://github.com/ALCOMD/Extension-Template-Docs/blob/main/zh-TW/README.md)
