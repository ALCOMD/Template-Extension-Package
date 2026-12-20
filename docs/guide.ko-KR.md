# 예제 확장 확인

[English](guide.en-US.md) · [日本語](guide.ja-JP.md) · **한국어** · [简体中文](guide.zh-CN.md) · [繁體中文](guide.zh-TW.md)

## 패키지 확인

1. [매니페스트](../extension/package.json)의 예제 ID는 `dev.example.extension`입니다. [source.json](../source.json)의 `githubRepos` 항목과 일치하는지 확인하세요.
2. GitHub Actions에서 [Release extension](../.github/workflows/release-extension.yml)을 수동으로 실행하면 게시하지 않고 배포 파일을 검증할 수 있습니다. 버전 `0.1.0`의 파일은 다음과 같습니다.

```text
dev.example.extension-0.1.0.alcomdextension
dev.example.extension-0.1.0.package.json
SHA256SUMS.txt
```

## ALCOMD에서 저장소 확인

`.alcomdextension` 파일을 로컬에서 설치하고 **Example Extension**을 활성화하세요. VRChat 공식 저장소 URL이 [리소스 목록](../extension/resources/catalog.json)의 `official` 항목과 일치하는지 확인하세요.

`https://vrchat.github.io/packages/index.json`

자신의 확장을 게시하기 전에 ID, 작성자, 번역문, 리소스 URL과 [라이선스](../extension/LICENSE.md)를 수정하세요. 매니페스트와 [변경 기록](../CHANGELOG.md)의 버전에 맞춰 릴리스 태그를 지정하세요. 예를 들어 `0.1.0`에는 `v0.1.0`을 사용합니다.

[Example Extension](README.ko-KR.md) · [개발자 가이드](https://github.com/ALCOMD/Extension-Template-Docs/blob/main/ko-KR/README.md)
