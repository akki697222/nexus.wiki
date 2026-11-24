# アーキテクチャ

Nexus は OpenComputers（Minecraft の Mod）の上で動く、Lua で書かれたモノリシック型の Unix 系カーネルです。カーネル本体、カーネルモジュール、ドライバ、ユーザーランドの 4 層で構成されます。

## 全体図

```
┌──────────────────────────────────────────────────────────┐
│ ユーザーランド   /usr/ubin, /usr/bin, /usr/sbin          │  sh, ls, login, init ...
│                  （env "user" tier の Lua 環境で動く）   │
├──────────────────────────────────────────────────────────┤
│ OpenOC           /usr/sbin/init.lua, /etc/init.d         │  サービス管理（ユーザーランド側）
├──────────────────────────────────────────────────────────┤
│ カーネルモジュール /usr/lib/modules  (env "module" tier)  │  tty, vt, debug
│ ドライバ          /usr/lib/drivers   (audio 等)           │  audio, internet, printer3d
├──────────────────────────────────────────────────────────┤
│ カーネル本体      src/*.lua → build/kernel.lua            │  VFS, プロセス, イベント, devmgr ...
├──────────────────────────────────────────────────────────┤
│ OpenComputers    component / computer API                 │
└──────────────────────────────────────────────────────────┘
```

カーネル本体は OpenComputers の `component` と `computer` を直接触れる層です。ドライバは、自分が割り当てられたデバイスの生 proxy だけを受け取ります。ユーザーランドとカーネルモジュールには、`policy.lua` と `env.lua` で制限した薄いラッパーだけが渡されます（[Security](Security) を参照）。

## カーネル本体の作り

`src/` の Lua ファイルは `build.lua` が `properties.lua` の `includes` の順に連結し、1 つの `build/kernel.lua` にします。つまりカーネルは 1 つの大きなチャンクとして読み込まれ、`base.lua` で捕まえた `component` / `computer` のローカル変数を他のファイルが共有します。

- 連結順: `base.lua` を先頭に、`main.lua` を末尾に置く
- `kdebug.lua` は開発ビルドだけに含まれる（リリースブランチでは行を削除する）
- ビルドは Windows 前提の `os.execute("rd /s /q ...")` や `xcopy` を使う（[Build-and-Test](Build-and-Test) 参照）

## ブートの流れ

開発環境と配布環境で、カーネルを読み込む入口が違います。

| 場面 | 入口 | 読み込むもの | カーネルへの引数 |
| --- | --- | --- | --- |
| 開発（OpenComputers の boot ディスク） | `root/init.lua` | `boot/kernel.lua` をそのまま `load()` | `init=/usr/sbin/init.lua` |
| インストール済み | `bootstrap/init.lua` | `/boot/nexusos`（NXIMG）の kernel セクションをブロック単位で `load()` | `init=/usr/sbin/init.lua`, `image=/boot/nexusos` |

`main.lua` の `main()` が行うこと（順序どおり）:

1. tmpfs に作った一時ファイルの更新時刻から壁時計を求め、`getRealTime()` の基準にする
2. 起動メッセージ、CPU、メモリ、デバイス一覧を `printk` で出す
3. `/` をブートディスクのファイルシステムとして mount する。`/tmp` は tmpfs、`/dev` は devfs（mount 後に `devfs.postmount`）、`/proc` は procfs
4. イメージから起動する場合は、NXIMG の usr セクションを読み取り専用で `/usr` に mount し、etc セクションを初回だけ `/etc` にコピーする
5. `/sbin`、`/bin`、`/ubin` を `/usr/sbin`、`/usr/bin`、`/usr/ubin` へのリンクにする
6. イメージでない場合は `/usr/bin` と `/usr/ubin` の全プログラムを 0755 にする。`sudo` に setuid（04755）を付け、`/etc/sudoers` を root の 0440 にする（イメージから起動した場合、`/usr` のモードはイメージの値のまま）
7. メタデータを 1 秒ごとに保存するカーネルスレッドを作る
8. 残りの初期化: デバイスの登録、`module.autoload`（`/etc/modules.lua`）、tty の初期化、`user.init`、`group.init`、`devmgr.init` と `coldplug`
9. init（pid 1）を起動し、メインループを回す。init が消えたら panic する

## 主要な設計判断

- **OpenComputers の生 API を隠す:** `main.lua` はグローバルの `component` と `computer` を消す。ユーザーランドとモジュールは `policy.lua` 経由でのみ触れる。
- **ドライバの対応表はビルド時に作る:** `tools/depmod.lua` がホスト側でドライバを評価し、`drivers.idx` を作る。実機では、どのドライバを試すかを決めるのにドライバのコードを実行しない（[Drivers](Drivers)）。
- **イメージ起動:** 配布する OS は NXIMG 1 ファイルに kernel、usr、etc を入れる（[Filesystem-and-Images](Filesystem-and-Images)）。
- **協調的マルチタスク:** プロセスはコルーチンで動き、順番に resume される（[Kernel-Internals](Kernel-Internals)）。

## 関連ページ

- [Kernel-Internals](Kernel-Internals): `src/` の各ファイルの役割と主な API
- [Kernel-Modules](Kernel-Modules): カーネルモジュールの書き方
- [Drivers](Drivers): デバイスドライバの書き方
- [Userland](Userland): ユーザーランドと env の tier
- [OpenOC-and-Services](OpenOC-and-Services): init とサービス
