# サンプル拡張機能の動作確認

[English](guide.en-US.md) · **日本語** · [한국어](guide.ko-KR.md) · [简体中文](guide.zh-CN.md) · [繁體中文](guide.zh-TW.md)

## パッケージを確認する

1. [マニフェスト](../extension/package.json)の ID は `dev.example.extension` です。[source.json](../source.json) の `githubRepos` にある ID と一致することを確認します。
2. GitHub Actions で [Release extension](../.github/workflows/release-extension.yml) を手動実行すると、公開せずに配布ファイルを検証できます。バージョン `0.1.0` のファイルは次のとおりです。

```text
dev.example.extension-0.1.0.alcomdextension
dev.example.extension-0.1.0.package.json
SHA256SUMS.txt
```

## ALCOMD でリポジトリを確認する

`.alcomdextension` ファイルをローカルからインストールし、**Example Extension** を有効にします。VRChat 公式リポジトリの URL が[リソース一覧](../extension/resources/catalog.json)の `official` と一致するか確認します。

`https://vrchat.github.io/packages/index.json`

自分の拡張機能を公開する前に ID、作者、各言語の説明、リソース URL、[ライセンス](../extension/LICENSE.md)を更新します。マニフェストと[変更履歴](../CHANGELOG.md)のバージョンをリリースタグに合わせます。例として `0.1.0` には `v0.1.0` を使います。

[Example Extension](README.ja-JP.md) · [開発ガイド](https://github.com/ALCOMD/Extension-Template-Docs/blob/main/ja-JP/README.md)
