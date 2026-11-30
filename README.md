# docker-mirakc

## 概要

テレビ録画用の [mirakc](https://github.com/mirakc/mirakc) Docker イメージです。

| コンポーネント | 説明 |
|--------------|------|
| [mirakc](https://github.com/mirakc/mirakc) | Mirakurun 互換チューナーサーバー |
| [recisdb-rs](https://github.com/kazuki0824/recisdb-rs) | B-CAS カードリーダー / TS ストリームデコーダー |
| [miraview](https://github.com/maeda577/miraview) | mirakc 向け Web UI |

- コンテナ起動時に `pcscd`（PC/SC デーモン）を自動起動し、B-CAS カード読み取りに対応
- mirakc API エンドポイント（`/api/version`）によるヘルスチェック
- pcscd の polkit 認証を無効化済み

## イメージ

GHCR で `linux/amd64` と `linux/arm64` 向けに公開しています。

```sh
docker pull ghcr.io/longkey1/mirakc:latest
```

## 使い方

設定ファイルやデバイスファイルを必要に応じてマウントしてください。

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

## タグと更新

- `latest` は最新の公開イメージです。
- `<mirakc-version>-latest` はその mirakc 版向けの最新イメージです。
- `3.4.94-recisdb-1.3.2-miraview-0.1.2` のようなタグで、アプリと依存の組み合わせを指定できます。

週に1回程度、`3.4.86` 以降の mirakc 安定版を確認します。Docker Hub に Linux amd64 と arm64 の両方が揃った未公開の版を、その週に取得した recisdb-rs と miraview の最新安定版と組み合わせて補完します。最新の mirakc 版は、依存アプリだけが更新された場合も新しい組み合わせで公開します。

補完が済むと、アプリの版に変更がない場合もベースイメージを取り直し、Debian パッケージを更新して `latest` と現行版の `-latest` を公開します。公開済みの組み合わせタグは保持します。Actions タブから手動でも同じ処理を実行できます。

現在の版は[公開タグ](https://github.com/users/longkey1/packages/container/package/mirakc)、更新結果は[実行履歴](https://github.com/longkey1/docker-mirakc/actions/workflows/build_and_push_image.yml)で確認できます。


## 手動リリース

GitHub Release から公開するときは、リポジトリルートのファイルで指定したバージョンを使います。

| ファイル | 対象 |
|---------|------|
| `.mirakc-version` | mirakc ベースイメージのバージョン |
| `.recisdb-rs-version` | recisdb-rs のリリースバージョン |
| `.miraview-version` | miraview のリリースバージョン |

GitHub Release の公開をトリガーに、GitHub Actions で自動的にビルドして GHCR へ公開します。

タグのフォーマット例: `3.4.94-recisdb-1.3.2-miraview-0.1.2`（`<mirakc>-recisdb-<recisdb-rs>-miraview-<miraview>`、各バージョンの先頭の `v` を除去）

`make release` で生成されるタグを確認し、`make release dryrun=false` でタグのプッシュと GitHub Release の作成を実行します。
