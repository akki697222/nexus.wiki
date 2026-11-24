# カーネル内部

`src/` の各ファイルの役割と、主な API です。すべて 1 つのチャンクに連結されるため、ファイル間は同じ名前空間で呼び合えます。

## ファイル一覧

| ファイル | 行数 | 役割 |
| --- | ---: | --- |
| `base.lua` | 86 | OC の生 API をローカルに捕まえる。`config`、`version`、`checkArg`、`toHex`、`fnv1a_hash` |
| `sha2.lua` | 214 | SHA-256 / SHA-512（RFC 6234 の実装） |
| `util.lua` | 72 | テーブル複製（`copyTable`）、テーブル直列化（`encodeTable`） |
| `klog.lua` | 65 | カーネルログのリングバッファ。`printk`、`system.log`、`dmesg` が使う。通し番号で新しい分だけ読める |
| `fbcon.lua` | 191 | フレームバッファのコンソール。`config.console_loglevel` で表示レベルを決める |
| `permission.lua` | 127 | パーミッションビットの判定（owner/group/other、setuid/setgid/sticky） |
| `user.lua` | 291 | ユーザーの管理と認証（passwd・shadow 相当の情報を持つ） |
| `group.lua` | 130 | グループ管理 |
| `vfs.lua` | 2011 | VFS 本体。vnode、マウント、fd、パイプ、メタデータ保存 |
| `devfs.lua` | 228 | `/dev`。ノードの作成・削除、OC コンポーネントの読み書き |
| `procfs.lua` | 296 | `/proc`。`/proc/<pid>/fd` は fd 番号ごとのシンボリックリンク |
| `imgfs.lua` | 365 | NXIMG イメージの section を読み取り専用のファイルシステムとして見せる |
| `package.lua` | 88 | `require` とパッケージ検索 |
| `process.lua` | 972 | プロセス表、スケジューラ、exec/spawn/wait、シグナル、プロセスグループ |
| `thread.lua` | 153 | スレッド（`thread.create`、`waitForAll`、`waitForAny`、`current`）。ハンドルは `resume`、`suspend`、`kill`、`status`、`attach`、`detach` を持つ |
| `module.lua` | 133 | カーネルモジュールの読み込みと解放（[Kernel-Modules](Kernel-Modules)） |
| `event.lua` | 333 | イベントの配送、待ち受け、フック（`addHook`） |
| `device.lua` | 203 | デバイス（OC コンポーネント）の一覧と管理 |
| `io.lua` | 113 | fd 0/1/2 に対する `io` 関数 |
| `os.lua` | 12 | `os.getenv`、`os.setenv`、`os.exit` |
| `system.lua` | 190 | `printk`、パニック、シャットダウン、カーネルスレッドの作成 |
| `policy.lua` | 265 | ユーザーとモジュールへ渡す `component`・`computer` の制限層（[Security](Security)） |
| `devmgr.lua` | 614 | ドライバの割り当て、ホットプラグ、`/dev` ノードの作成（[Drivers](Drivers)） |
| `env.lua` | 423 | ユーザーとモジュールのための Lua 環境（[Userland](Userland)） |
| `kdebug.lua` | 67 | 開発ビルドだけのデバッグ補助 |
| `main.lua` | 346 | エントリポイント、初期化、メインループ |

## 初期化の順序

`main.lua` の冒頭では、`fbcon.reset()`、`devfs.init()`、`device.init()` を呼んでから `main()` に入ります。`main()` の詳しい順序は [Architecture](Architecture) にあります。

## メインループ

メインループは 1 回の周回で次を行います。

1. `computer.pullSignal` で OC のシグナルを待つ（実行待ちプロセスがあれば待たない）
2. `device.handleEvent`、`devmgr.handleEvent`、`event.dispatch` の順にシグナルを配る
3. `process.dispatchWaiting` で待ちが解けたプロセスを準備する
4. `runProcessQueue` で準備できたプロセスをコルーチンとして resume する
5. カーネルスレッド（vt の再描画など）を resume する

カーネルスレッドは必ずプロセスの後に動くため、キー入力に応じてプロセスが書いた内容が、同じ周回で画面に出ます。

## プロセス

- プロセスは `process.current` と pid で識別される。init は pid 1
- 生成は `process.exec(path, args, nice, env, pid, uid, gid)` と `process.spawn(path, args, stdio)`
  - `spawn` は意図的に小さく作られている。Lua の環境表と資格情報は指定できない（環境変数は親から引き継がれる）
- `process.wait(pid)`、`process.exit(code)`、`process.kill(pid, sig)`、`process.killpg(pgid, sig)`、`process.signal(sig, handler)`
- `process.setpgid` / `getpgid` でプロセスグループを扱う
- `process.blockIO(channel)` と `process.wakeIO(channel)` で I/O 待ちを表す
- `process.list()` と `process.get(pid)` はプロセスの情報を返す

## イベント

- `event.push` でイベントを投げ、`event.pull` / `event.pullFiltered` で取り出す
- `event.register` と `event.listen` で待ち受けを登録する。`event.listenBackground` と `event.setForeground` で前景を切り替える
- `event.addHook(fn)` は全イベントを、キューを経由せずにカーネル文脈で受け取る（キーボード入力の tty など）
- `event.timer` で時間待ちを作る

## VFS

- `vfs.mount(address | fs, path)`、`vfs.umount`、`vfs.mounts()`
- ファイル操作: `vfs.open`、`read`、`write`、`seek`、`close`、`dup`、`dup2`、`pipe`
- ディレクトリ操作: `vfs.list`、`makeDirectory`、`remove`、`rename`、`copy`、`touch`
- 情報: `vfs.exists`、`isDirectory`、`size`、`lastModified`、`attributes`、`statfs`
- 権限: `vfs.chmod`、`vfs.chown`、`vfs.can`（権限の判定）
- リンク: `vfs.link`、`isLink`、`readlink`、`resolve`、`realPath`
- `vfs.saveMetadata` で権限・所有者の情報を保存する。`vfs._dirty` が立っていれば 1 秒ごとの同期カーネルスレッドが保存する

詳しくは [Filesystem-and-Images](Filesystem-and-Images) を参照してください。

## ログ（printk）

```lua
printk("message")              -- 既定レベル
printk("message", "err")       -- emerg alert crit err warning notice info debug
```

`config.console_loglevel`（`root/boot/config.lua` では `err`）と同じか、より重要なものがコンソールに出ます。起動が完了する前は、すべてのレベルが出ます。レベルを省くと `info` になります。すべてのログは `dmesg` で見られます。ユーザーランドからは `system.log(message, tag, level)` と `system.readLog(since)` を使えます。

## 新しいカーネルファイルを追加する手順

1. `src/` に `<name>.lua` を作る（CRLF で保存）
2. `properties.lua` の `includes` に、依存先より後で、`main.lua` より前の位置に追加する
3. `lua build.lua` で連結できることを確かめる
4. 既存の公開表（`process`、`system`、`event` など）に関数を足すと、何もしなくてもユーザーに公開される。隠すには `env.lua` の `functions()` の除外表に足す。新しい表は `newApis` に登録したときだけ見える
