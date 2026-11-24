# ビルドとテスト

## 必要なもの

- Lua 5.3 以上（ホスト側ツール `build.lua`、`tools/depmod.lua`、`tools/nximg.lua`、テストで使う）
- OpenComputers（実行確認用。Minecraft 1.20.1 / 1.21.1 の環境で動かす）
- Windows の場合は `build.bat` を使う。ただし配置先の Minecraft セーブのパスは作者の環境に固定されているので、使う前に書き換える。`build.lua` は Windows 専用の命令（`rd`、`xcopy`、`mkdir`）を使うため、Linux ではそのままでは動かない（推定）

## カーネルのビルド

`nexus/` で次を実行します。

```sh
lua build.lua            # build/kernel.lua を作り、ocelot のブートディスクへ配置
lua build.lua noimage    # ブートイメージの生成を省略する
lua build.lua oc         # 上記に加えて、作者の Minecraft セーブへも配置する（パスは固定）
```

`build.lua` が行うこと:

1. `properties.lua` の `includes` に従って `src/*.lua` を連結し、`build/kernel.lua` を作る（`---` で始まる行はファイル中のどこでも除かれる）。`build/` は `build.lua` が作らないため、初回は `mkdir build` が必要
2. `tools/depmod.lua` を実行して `root/usr/lib/drivers/drivers.idx` を作り直す。失敗するとビルドを止める
3. `root/` を `../ocelot/boot/` へ `xcopy` する（Windows 専用の命令）
4. `build/kernel.lua` を `../ocelot/boot/boot/` へ置く
5. `../ocelot/nexusos-zlib` と `../ocelot/nexusos-store` のブートイメージも `build.lua` が書き出す（`noimage` で省略）

`build/` は git 管理外です。`build/kernel.lua` は生成物なので直接編集しません。編集するのは `src/` の方です。

`properties.lua` の主な項目:

| 項目 | 意味 |
| --- | --- |
| `buildVersion` | カーネルのバージョン（`0.0.7` など）。`root/boot/config.lua` 等と同期させる（[Development-Guide](Development-Guide)） |
| `includes` | 連結するファイルの順序。`kdebug.lua` は開発ビルドだけ |
| `overwrite` | `true` のとき `../ocelot/boot` を消してから作り直す |
| `minify` | `luamin` で圧縮する（Windows の `move` を使う）。既定では無効。`compress` の項目は現在の `properties.lua` にない（有効にすると `tools/pack_kernel.lua` が無いため失敗する） |

## テスト

テストは `nexus/tests/` にある 45 ファイルです。`nexus/` で 1 本ずつ実行します。

```sh
lua tests/fileops_basic.lua
lua tests/services.lua
```

- 変更をコミットする前に全部通す（[Development-Guide](Development-Guide)）
- テストは `root/` のソースを読み込んだり、模擬したファイルシステムで動かしたりする（各ファイルの冒頭を参照）
- CRLF の作業ツリーでは `tests/printk_level.lua` だけ失敗する。テストが LF 前提で文字列を置換するため。LF に揃えたコピーで確認する

## OpenComputers で動かす

1. `nexus/build.bat` でビルドし、ocelot のブートディスク（`../ocelot/boot`）を作る
2. `ocelot.bat` / `ocelot.sh` で Ocelot Desktop を起動する
3. 起動後、`/usr/sbin/init.lua` が runlevel（sysinit → boot → default）を順に起動する
4. 開発ビルドでは `debug` アカウントが使える（[Development-Guide](Development-Guide) の「デバッグ機能」）

## インストールイメージの作成

```sh
lua tools/nximg.lua dist build           # build/nexusos, build/init.lua, build/config.lua
lua tools/nximg.lua dist build --store   # 無圧縮（約 4 倍大きい）
lua tools/nximg.lua info build/nexusos [usr|etc]
lua tools/nximg.lua verify build/nexusos
```

詳細は [Filesystem-and-Images](Filesystem-and-Images) を参照してください。
