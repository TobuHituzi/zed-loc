# Zed 日本語版（個人用フォーク）

これは [TC999/zed-loc](https://github.com/TC999/zed-loc) の個人用フォークです。本家は Zed エディターの日本語化フォークです。

本フォークは本家 Zed の **v1.33.0** に追従し、日本語化に加えてファイルツリーの再読み込み強化と、このフォーク独自の自動更新を追加しています。

## 本家との違い

### ファイルツリーの再読み込み

rclone マウントのようにファイル変更イベントが届かない場所でも、ツリーを最新状態にできるようにしています。

- 再読み込みボタンを追加し、押すとワークツリーを本当に再スキャンします
- 再スキャンでは、追加だけでなく削除されたファイルもツリーから取り除きます
- 再スキャン要求が通常のリフレッシュに格下げされないよう、要求の合流処理を直しました
- スキャン実行中に届いた再スキャン要求も取りこぼさず、末尾でもう一度スキャンします
- 削除された `.gitignore` / `.git` の後始末も行います
- フォーカス時の自動再スキャン（10秒スロットル）も入れています

### 自動更新（Windows）

`TobuHituzi/zed-loc` の GitHub Releases から直接アップデートを取得します。

- バージョンは本家の 3 桁に 4 桁目のフォーク番号を足した `1.33.0.1` 形式です（ビルド時に `ZED_FORK_VERSION` として埋め込みます）
- 起動中は全チャンネル（Dev を含む）で更新を確認し、最新リリースのバージョンが現在のバージョンより新しいときだけ更新を提示します
- リリースから `ZedSetup-<version>.exe` と対になる `ZedSetup-<version>.exe.minisig` を取得します
- ダウンロードしたインストーラーは、インストーラーを実行する **前に** 埋め込み公開鍵で minisign 署名を検証します。検証に失敗した場合や署名が添付されていない場合は更新を中止し、インストーラーは実行しません
- 検証に使う公開鍵（minisign、フィンガープリント `C1EB309E5321E082`）:
  `RWSC4CFTnjDrwY24wUvcH4IN8D1S5BuVfki5eTh2/iWC46VgXJs9xtWU`
- 追加のアセット（`zed-windows.zip` など）は人による確認・手動配置用です。自動更新はインストーラーと署名のみを使います

### 初回インストールだけは手動で

自動更新は「すでにインストール済みのフォーク版」を更新するための仕組みです。初回だけは Releases から `ZedSetup-<version>.exe` をダウンロードして手動でインストールしてください。以降のバージョンはアプリ内の自動更新で更新できます（適用のため再起動が必要です）。

### 署名鍵

- 署名には minisign のパスワードなし Ed25519 鍵を使います
- GitHub Actions のリポジトリシークレット `MINISIGN_SECRET_KEY` に秘密鍵を登録すると、リリース作成時にインストーラーの `.minisig` が自動で添付されます
- `MINISIGN_SECRET_KEY` が未登録の間もリリース自体は作成されますが、署名は付かず、自動更新はそのリリースを拒否します（未署名リリースは安全のため受け入れません）

## ビルドとリリース

GitHub Actions の「日本語版」（`.github/workflows/build-jp.yml`）を `workflow_dispatch` で実行します。

1. 本家 Zed を `branch`（既定 `v1.33.0`）でチェックアウト
2. `patches/rescan-worktrees.patch`、`patches/single-instance-dev.patch`、`patches/auto-update-fork.patch` を順に適用
3. 日本語化（`replace.py ja/ja-JP.json`）とアイコン差し替え
4. `ZED_FORK_VERSION=<fork_version>` を指定してビルドし、Inno Setup で `ZedSetup-<fork_version>.exe` を作成
5. `release=true` のとき、タグ `v<fork_version>` でリリースを作成し、インストーラー、`zed-windows.zip`、`.sha256`、（秘密鍵があれば）`.minisig` を添付

## パッチ

- `patches/rescan-worktrees.patch` — 再読み込み・削除反映・再スキャン要求の修正（残課題の候補修正も採用済み）
- `patches/single-instance-dev.patch` — Dev チャンネルでも単一インスタンスを再利用
- `patches/auto-update-fork.patch` — GitHub Releases からの自動更新と minisign 検証

## 状態

- 本家 **v1.33.0** に追従済みです
- 残課題だった候補修正（スキャン中の再スキャン要求、削除された `.gitignore` / `.git` の後始末）を採用しました
- 自動更新対応（`v1.33.0.1`）はワークフロー実行・リリース発行待ちです。実機での確認もこれからです
- それ以前のビルド #20 では、実機で削除・追加・リネームの反映を確認済みです

## ライセンス

本家のライセンスに従います。リポジトリ内の `LICENSE` を参照してください。
