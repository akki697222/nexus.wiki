# ファイルシステムとブートイメージ

## VFS

`src/vfs.lua` は vnode ベースの仮想ファイルシステムです。すべてのファイル操作はここを通り、ファイルシステムの実装（OC の filesystem コンポーネント、tmpfs、devfs、procfs、imgfs、パイプ）を 1 つの木にまとめます。

### マウント

起動時のマウントは次のとおりです（`main.lua`）。

| パス | 実装 |
| --- | --- |
| `/` | ブートディスク（OC の filesystem） |
| `/tmp` | tmpfs（権限は 1777） |
| `/dev` | devfs |
| `/proc` | procfs |
| `/usr` | イメージから起動した場合のみ、imgfs（読み取り専用） |

`vfs.mount(address または fs, path)` と `vfs.umount(path)` で追加・解除します。`vfs.mounts()` で一覧を取ります。`synapsed` は、接続されたストレージを `/mnt/<ラベル>` にマウントします。

### 権限とメタデータ

- 権限は owner、group、other の読み書き実行ビット、加えて setuid、setgid、sticky ビット（`permission.lua`）
- 権限と所有者は `vfs.chmod` と `vfs.chown` で変える。`vfs.can` で判定する
- OC のファイルシステムには権限の情報がないため、Nexus が別に保存する。変更されると `vfs._dirty` が立ち、1 秒ごとにカーネルスレッドが `vfs.saveMetadata` で保存する
- ディレクトリの権限を列挙時に確かめる処理は、まだ抜けている箇所がある（[Security](Security) の NX-06）

### fd とパイプ

`vfs.open` はファイルオブジェクトを返し、そのメソッド（`read`、`write`、`seek`、`close`）で操作する。fd 番号で操作するのは `vfs.read`、`vfs.write`、`vfs.seek`、`vfs.close` の方。`vfs.dup` と `vfs.dup2` で fd を複製する。`vfs.pipe()` は無名パイプを作る。`vfs.isatty` で端末かどうかを確かめる。

## devfs（/dev）

`src/devfs.lua` は OC のコンポーネントをデバイスノードとして見せます。

- `devfs.create(name, ops, block, perm)` でノードを作る（モジュールだけが使える）
- ドライバ（devmgr）がノードを作る（[Drivers](Drivers)）
- `devfs.unregister` でノードを消す

## procfs（/proc）

`src/procfs.lua` は、プロセスの情報を見せる仮想ファイルシステムです。`/proc/<pid>/fd` は、fd 番号の名前を持つシンボリックリンクの集まりで、指す先は開いているファイルや端末です。

## imgfs とブートイメージ（NXIMG）

インストール済みの Nexus は、`/boot/nexusos` という 1 つのファイル（NXIMG）から起動します。

| セクション | 中身の使われ方 |
| --- | --- |
| `kernel` | `/init.lua` が、ブロック単位で `load()` に流し込む |
| `usr` | カーネルが `/usr` に読み取り専用で mount する（imgfs） |
| `etc` | 初回起動時に `/etc` へコピーする。既存のファイルは残す |

ブロックは非圧縮で 16 KiB。圧縮イメージでは、各ブロックが独立した zlib ストリームになるため、データカードでそのまま展開できます。データカードがなければ `/init.lua` が Lua で展開します。

### NXIMG の形式（抜粋）

- ヘッダは 32 バイト。`NXIMG\0`、バージョン 1、圧縮方式（0 は非圧縮、1 は zlib）、ブロックサイズ、セクション数、ブロック数、データの開始位置、CRC32（セクション表と索引）、ヘッダの CRC32 を持つ
- セクション表は 1 セクション 24 バイト（種類、先頭ブロック、ブロック数、元のサイズ、CRC32）
- ブロック索引は `ブロック数 + 1` 個の u32
- `usr` と `etc` は NXFS（`NXFS` の署名付きの木）。各エントリはパス、種類（1 がファイル、2 がディレクトリ）、モード、uid、gid、オフセット、サイズを持つ

`tools/nximg.lua` は作成、検査、展開、配布用ディレクトリの作成を行います。

```sh
lua tools/nximg.lua build <out> [--kernel f] [--usr dir] [--etc dir] [--store]
lua tools/nximg.lua info <image> [usr|etc]
lua tools/nximg.lua verify <image>
lua tools/nximg.lua extract <image> <kernel|usr|etc> <dest>
lua tools/nximg.lua dist <dir> [build options]
```

`dist` は `<dir>/nexusos`、`<dir>/init.lua`（`bootstrap/init.lua`）、`<dir>/config.lua`（`root/boot/config.lua`）を揃えます。インストーラーはこの 3 つを使います（`installer/nexus-install.lua`、詳細は `installer/README.md`）。

etc は `/etc/.nexusos-seeded` があるかで初回かを判定します。新しいイメージの etc は、既に起動したシステムには反映されません。`nximg build` は `build/kernel.lua` が先にあることを前提にします。

### /usr のモードと所有者

イメージの `/usr` は、モードと所有者をイメージから読みます。ディスク上で変えても効きません。そのため `sudo` の setuid ビットも、イメージの中で決まったままになります。

## 関連ページ

- [Kernel-Internals](Kernel-Internals): vfs のAPI
- [Security](Security): 権限の判定の仕組み
- [Build-and-Test](Build-and-Test): イメージの作り方
