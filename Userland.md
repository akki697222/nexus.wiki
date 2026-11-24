# ユーザーランド

ユーザーランドは、Nexus の上で動くプログラム群です。コマンド、初期化処理、ライブラリで構成されます。すべて Lua で書かれています。

## ディレクトリの役割

| パス | 中身 | 別名 |
| --- | --- | --- |
| `/usr/ubin/` | 約 137 本の一般コマンド（`ls`、`cat`、`grep`、`awk`、`sed`、`sort` など。POSIX 系のユーティリティ） | `/ubin` |
| `/usr/bin/` | 基本コマンド（`sh`、`edit`、`sudo`、`clear`、`reboot`、`poweroff`、`rc-update`、`realpath`、`startupsound`、`print3d`） | `/bin` |
| `/usr/sbin/` | システム管理（`init`、`login`、`devctl`、`modctl`、`syslogd`、`synapsed`、`debug-account`） | `/sbin` |
| `/usr/lib/lib*.lua` | 共有ライブラリ（`libargparse`、`libcolors`、`libfileops`、`libtextio`） | |
| `/usr/lib/openoc/` | OpenOC の共有部分（サービス定義の読み取り） | |

`/bin`、`/sbin`、`/ubin` は起動時にカーネルが `/usr/...` へのリンクとして作ります（[Architecture](Architecture)）。

## ユーザーのプログラムが使える環境（"user" tier）

ユーザーのプログラムは `util.createEnv()` が作る環境で動きます（`src/env.lua`）。環境は次のように制限されています。

- 標準ライブラリは `string`、`table`、`math`、`os`、`io`、`coroutine`、`utf8` を使える。`debug` は `traceback` だけ
- グローバルの `component` と `computer` は無い。ハードウェアへは `require("component")` / `require("computer")` で、`policy.lua` が制限した形だけ触れる
- `require` で次の API を取れる: `filesystem`（vfs の表。表そのものは書き換えられないが、ファイル操作は権限の範囲でできる）、`component`、`computer`、`event`、`unicode`、`permission`、`module`（読み込み系は隠れる）、`process`、`devfs`（読み取りのみ）、`sha2`、`system`（`_syncMetadata`、`createKernelThread`、`setConsole` は隠れる）、`user`、`group`、`device`（`init`、`handleEvent`、`register` は隠れる）、`util`
- `require` のキャッシュは、プロセスごとに分かれている（別のアドレス空間と同じ扱い）
- `load`、`loadfile`、`dofile` は、指定がなければ自分の環境で読む

## 標準の入出力

`io.write`、`io.read` などは fd 0/1/2 を使います。ファイル操作は `require("filesystem")` で行います。`io.open` は `vfs.open` をそのまま呼ぶので、返るのは vfs のファイルオブジェクトです。

## プロセスの API（ユーザーから）

```lua
local process = require("process")

local pid, err = process.spawn("/usr/ubin/ls.lua", { "-l", "/etc" })
if pid == -1 then error(err) end
local waitErr, status = process.wait(pid)   -- 1 つ目はエラー（なければ nil）、2 つ目が終了ステータス
process.kill(pid, sig)
process.signal(sig, handler)     -- シグナルハンドラの登録
process.setpgid(pid, pgid)
```

`process.spawn(path, args, stdio)` は Lua の環境表と資格情報を指定できません。環境変数は親から引き継がれます。これは意図された制限です。資格情報を変える必要がある場合は `sudo` を使います。

## sudo と権限

- `/usr/bin/sudo.lua` は setuid root（04755）。ユーザーはこのプログラム経由でのみ root の権限を得る
- `/etc/sudoers` は root の 0440。一般ユーザーは書き換えられない
- ブートイメージから起動した場合、`/usr` の権限は NXIMG の情報をそのまま使うため、ディスク上で変えても効かない（[Filesystem-and-Images](Filesystem-and-Images)）

## 新しいコマンドを書く

`root/usr/ubin/<name>.lua` を作り、`argparse` でオプションを処理します。

```lua
local argparse = require("argparse")

local parser = argparse("hello", "Print a greeting")
parser:argument("name"):args("?")
local args = parser:parse({ ... })

print("hello " .. (args.name or "world"))
```

- 終了コードは `os.exit(n)`。エラーは `io.stderr:write` で出す
- 既存のコマンドと同じく CRLF で保存する
- テストは `tests/` に、ソースを読み込んで検査するか、模擬環境で動かす形で書く（既存の `tests/fileops_basic.lua` を参照）

## 規約（AGENTS.md より）

- Lua では `pcall` を使わず、性能を優先する。最低限の nil チェック以外は書かない。エラーが起きないはずの場所で `pcall` を使うと、かえってエラーが分かりにくくなるため、エラーはそのまま出させる（`.agent/rules/lua-rules.md`）
- テキストファイルは CRLF で保存する
- 他人の著作物（例: `root/usr/share/boot.dfpwm`）はコミットしない

## 関連ページ

- [OpenOC-and-Services](OpenOC-and-Services): 起動時に動くサービス
- [Security](Security): 権限の仕組み
- [Kernel-Internals](Kernel-Internals): process、event、vfs の詳細
