# 開発ガイド

このページは、Nexus の開発に参加する人が守るべき規約と、リリースの手順をまとめたものです。正本は作業フォルダ直下の `AGENTS.md` と `.agent/rules/lua-rules.md` で、どちらも nexus の git リポジトリの外にあります。

## 作業の基本

- 開発は作業ブランチ（現在は `drivers`）で行う（リリースは `release/0.0.z`、タグは `v0.0.z`）
- コミットの前に、すべてのテストを `lua tests/<名前>.lua` で通す
- テキストファイルは CRLF で保存する。既存ファイルを編集するときも改行コードを保つ
- `build/` は git 管理外。`build/kernel.lua` は生成物なので直接編集しない

### Linux から git を使うとき

`nexus/` の git は、Windows 側の `core.autocrlf=true` を前提にしています。Linux 側から使うときは毎回次の形にします。

```sh
git -c core.autocrlf=true -c core.filemode=false <コマンド>
```

これをしないと、CRLF のままコミットされ、ファイル全体が書き換わったように記録されます。

### コミットしないもの

- 他人の著作物（例: `root/usr/share/boot.dfpwm`）
- `nexus/security/poc/` の実証コード（rootfs に入れない）

## Lua の規約（AGENTS.md）

- `pcall` を使わず、性能を優先する。最低限の nil チェック以外は書かない
- エラーが起きないはずの場所では、エラーをそのまま出させる（`.agent/rules/lua-rules.md`）

## バージョン

バージョンは、カーネル本体（Nexus）と init（OpenOC）で別々に持ちます。どちらも正式リリースの前なので `0.0.z` です。

### 置く場所

| 対象 | 場所 |
| --- | --- |
| カーネル本体 | `properties.lua` の `buildVersion`、`root/boot/config.lua` の `kernel_version`、`src/base.lua` の `version` |
| init（OpenOC） | `root/usr/sbin/init.lua` の `_OPENOC_VERSION` |
| カーネルモジュール | 各モジュールの `manifest.version`（`X.Y.Z-OC`）と `manifest.version_n`（整数） |
| ファイル形式 | `tools/depmod.lua` の drivers.idx の `version`、`tools/nximg.lua` の `VERSION` |

`libargparse.lua` の `argparse.version` と `tools/lib/libdeflate.lua` は外部由来なので変えません。ドライバにはバージョン欄がありません。

### いつ上げるか

**カーネル本体と init（`0.0.z`）**は、開発の区切り（作業ブランチのマージ、またはリリース）ごとに判定し、前回から次のどれかがあれば z を 1 上げます。

- 新しい仕組み（カーネルなら NXIMG ブート、ドライバ基盤、Unix シグナル。init ならランレベル、サービス基盤、新しいデーモン）
- 互換性のない API・設定・ディスク上の形式の変更
- 機能がおおむね 5 つ以上、またはテストを除いてコードがおおむね 1,000 行以上

修正や性能改善だけでは上げません。リリースの版には `-dev` を付けません（カーネルは `0.0.z-oc`、init は `0.0.z`）。開発ブランチは、次の番号に `-dev` を付けて持ちます（例: カーネル `0.0.7-dev-oc`、init `0.0.6-dev`）。

**カーネルモジュール**は、直近のリリースタグ `v0.0.z` の時点の値と比べます。修正はパッチ（Z+1）、見える機能の追加や互換性のある変更はマイナー（Y+1、Z=0）です。`version` を変えたら `version_n` も 1 増やします。リリースからリリースまでに同じ段階は 1 回しか上げません。互換性のない変更も 1.0 未満なのでマイナーです。

**ファイル形式**は、古い読み手が新しいファイルを誤読する変更のときだけ 1 増やします。読み手（`src/devmgr.lua`、`bootstrap/init.lua`、`src/imgfs.lua`）も同時に対応させます。

### これまでの版

| 区切り | カーネル本体 | init（OpenOC） |
| --- | --- | --- |
| 初期（2026-04） | 0.0.1 初回取り込み、デバイスマネージャ、procfs | 0.0.1 初回取り込み（init・login） |
| 隔離強化（11-20） | 0.0.2 API の制限、プロセスごとの fd（互換性なし） | 0.0.2 ランレベル、rc-update、reboot/poweroff |
| OpenOC・NXIMG（11-23） | 0.0.3 NXIMG ブートイメージ、vfs の作り直し | 0.0.3 OpenOC のサービス基盤、init の書き直し |
| optimize（11-23） | 0.0.4 klog、行編集と ANSI、chmod のモード検証（互換性なし） | 0.0.4 syslogd・synapsed |
| drivers（11-24） | 0.0.5 devmgr のドライバ基盤、カーネル側の入力層、Unix シグナルとプロセスグループ | （据え置き） |
| リリース v0.0.6（11-24） | 0.0.6 `/proc` と `/dev` のリンク、全角と text_input、audio・internet ドライバ、起動画面ほか | 0.0.5 login の端末譲渡、startup-sound、debug-account |

## リリースの手順

1. 開発ブランチで全テストを通し、コミットを済ませる
2. `release/0.0.z` を切り、デバッグ用の機能を外す（下の「デバッグ機能」）
3. カーネルと init から `-dev` を外し、全テストを通してコミットし、カーネルの番号で `v0.0.z` タグを付ける（タグのメッセージに init の版も書く）
4. 開発ブランチに戻り、カーネルと init をそれぞれ次の番号の `-dev` にしてコミットする
5. push と GitHub Release の作成はユーザーが行う（エージェントは行わない）

## デバッグ機能

開発ビルドだけに入るデバッグ機能は、リリースで簡単に外せるように 3 か所に隔離されています。新しいデバッグ機能も、この 3 か所のどれかに置きます。

- `src/kdebug.lua` と `properties.lua` の `kdebug.lua` の行
- `root/usr/lib/modules/system/kernel/debug.lua` と `root/etc/modules.lua` のその行
- `root/usr/sbin/debug-account.lua`、`root/etc/init.d/debug-account`、`root/etc/runlevels/default/debug-account`
- `root/boot/config.lua` の `debug`、`console_vt_debug`、`tty_debug`、`loop_stats` と、その説明

本体には、`kdebug` があるかを確かめる呼び出しか、フックだけを残します（`main.lua` の `if kdebug then ... end` のように）。

## テスト

`nexus/tests/` に 45 本あります。`lua tests/<名前>.lua` で 1 本ずつ実行します（[Build-and-Test](Build-and-Test)）。CRLF の作業ツリーでは `printk_level.lua` だけが落ちるので、LF に揃えたコピーで確認します。

## 関連ページ

- [Architecture](Architecture)、[Kernel-Internals](Kernel-Internals)、[Userland](Userland)
