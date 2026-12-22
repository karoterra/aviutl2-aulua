# CI

## GitHub Actions (mise)

GitHub Actions で aulua を利用する場合、 [mise](https://mise.jdx.dev/) を利用する方法があります。

以下のように `mise.toml` のツールに aulua が含まれている場合、

```toml:mise.toml
[tools]
"github:karoterra/aviutl2-aulua" = "latest"
```

ワークフローで `jdx/mise-action` を使えばワークフロー内で aulua を利用可能になります。

```yaml:.github/workflows/ci.yaml
name: CI

on:
  push:
    branches:
      - main
  pull_request:
  workflow_dispatch:

jobs:
  check:
    runs-on: windows-latest
    defaults:
      run:
        shell: bash

    steps:
      - name: Checkout source code
        uses: actions/checkout@v6

      - name: Setup mise
        uses: jdx/mise-action@v5
        with:
          install: true

      - name: You can use aulua
        run: aulua --version
```

詳細は [mise のドキュメント](https://mise.jdx.dev/continuous-integration.html)をご確認ください。


## GitHub Actions (マニュアルセットアップ)

GitHub Actions で aulua を利用する場合、ワークフロー内でバイナリを配置することもできます。

```yaml:.github/workflows/ci.yaml
name: CI

on:
  push:
    branches:
      - main
  pull_request:
  workflow_dispatch:

jobs:
  check:
    runs-on: windows-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v6

      - name: Setup aulua
        shell: pwsh
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          $tag = gh api repos/karoterra/aviutl2-aulua/releases/latest --jq '.tag_name'
          if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
          $archive = "aulua-${tag}-windows-x64.zip"
          $dir = Join-Path $env:RUNNER_TEMP "aulua"
          gh release download -R karoterra/aviutl2-aulua $tag -p $archive -D $dir
          if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }
          Expand-Archive -LiteralPath (Join-Path $dir $archive) -DestinationPath $dir
          $dir >> $env:GITHUB_PATH

      - name: You can use aulua
        run: aulua --version
```

Windows ランナーで Bash を使用する場合は、ZIP ファイルの展開に `7z` コマンドなどを利用することもできます。

```bash
7z x archive.zip -oaulua
```

なお、ランナーにプリインストールされているコマンドは、ランナーイメージの更新によって変更される可能性があります。
