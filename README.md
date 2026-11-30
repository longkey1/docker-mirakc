# docker-mirakc

テレビ録画用の [mirakc](https://github.com/mirakc/mirakc) Docker イメージです。

## 含まれるコンポーネント

| コンポーネント | 手動リリース時の固定バージョン | 説明 |
|--------------|----------|------|
| [mirakc](https://github.com/mirakc/mirakc) | 3.4.94 | Mirakurun 互換チューナーサーバー |
| [recisdb-rs](https://github.com/kazuki0824/recisdb-rs) | 1.3.2 | B-CAS カードリーダー / TS ストリームデコーダー |
| [miraview](https://github.com/maeda577/miraview) | v0.1.2 | mirakc 向け Web UI |

## イメージ

GitHub Container Registry で公開しています:

```
ghcr.io/longkey1/mirakc:latest
ghcr.io/longkey1/mirakc:<mirakc-version>-latest
ghcr.io/longkey1/mirakc:<tag>
```

`<tag>` は3つのコンポーネントのバージョンを並べたリリースタグ（例: `3.4.94-recisdb-1.3.2-miraview-0.1.2`）です。各バージョンの先頭の `v` は除去します。

対応プラットフォーム: `linux/amd64`, `linux/arm64`

## 特徴

- コンテナ起動時に `pcscd`（PC/SC デーモン）を自動起動し、B-CAS カード読み取りに対応
- mirakc API エンドポイント（`/api/version`）によるヘルスチェック
- pcscd の polkit 認証を無効化済み

## バージョン管理

毎週日曜 00:00 JST に、`3.4.86` 以降の mirakc 安定版を確認します。Docker Hub に Linux amd64 と arm64 の両方が揃った未公開の版を、その週に取得した recisdb-rs と miraview の最新安定版と組み合わせて補完します。最新の mirakc 版は、依存アプリだけが更新された場合も新しい組み合わせで公開します。

すべての補完が成功すると全体の `latest` を更新します。Actions タブから手動でも同じ処理を実行できます。

GitHub Release から公開するときは、リポジトリルートのファイルで指定したバージョンを使います。

| ファイル | 対象 |
|---------|------|
| `.mirakc-version` | mirakc ベースイメージのバージョン |
| `.recisdb-rs-version` | recisdb-rs のリリースバージョン |
| `.miraview-version` | miraview のリリースバージョン |

## 使い方

設定ファイルやデバイスファイルを必要に応じてマウントしてください:

```yaml
services:
  mirakc:
    image: ghcr.io/longkey1/mirakc:latest
    devices:
      - /dev/bus/usb:/dev/bus/usb
    volumes:
      - ./config.yml:/etc/mirakc/config.yml
    ports:
      - "40772:40772"
```

## ビルド

GitHub Release の公開をトリガーに、GitHub Actions で自動的にビルドして GHCR へ公開します。

タグのフォーマット例: `3.4.94-recisdb-1.3.2-miraview-0.1.2`（`<mirakc>-recisdb-<recisdb-rs>-miraview-<miraview>`、各バージョンの先頭の `v` を除去）

`make release` で生成されるタグを確認し、`make release dryrun=false` でタグのプッシュと GitHub Release の作成を実行します。
