# カーネルモジュール

カーネルモジュールは、カーネルの機能を `src/` の外で追加・差し替えするための Lua ファイルです。`/usr/lib/modules/` に置かれ、`module` 環境（"module" tier）で実行されます。

## 現在入っているモジュール

| パス | 名前 | 内容 |
| --- | --- | --- |
| `system/kernel/drivers/tty/tty.lua` | `tty` | 端末の入力層。キーボードの状態、キーリピート、行編集（canonical モード）、入力トークンの読み取り |
| `system/kernel/drivers/tty/vt.lua` | `vt` | 仮想端末。フレームバッファ上の描画、ANSI エスケープ、カーソル |
| `system/kernel/debug.lua` | `debug` | 開発ビルドだけ。画面右下の DEBUG 表示、vt の状態表示、tty のトレース |

`/etc/modules.lua` は読み込むパスの配列です。起動時に `module.autoload()` がこの順に読み込みます。

```lua
return {
    "/usr/lib/modules/system/kernel/drivers/tty/tty.lua",
    "/usr/lib/modules/system/kernel/drivers/tty/vt.lua",
    -- development builds only; release branches drop this line
    "/usr/lib/modules/system/kernel/debug.lua",
}
```

`tty` は初期化の時点で `vt` を `module.require("vt")` で取り出し、無ければ自分で `vt` を読み込みます。`debug.lua` は読み込み時に `vt` と `tty` を必要とします。

## モジュールの形

モジュールのファイルは、次の形のテーブルを `return` します。

```lua
---@type kernel_module
return {
    load = function()
        -- 登録処理（フック、カーネルスレッド、devfs ノードなど）
    end,
    unload = function()
        -- 登録した物を全部外す（devfs ノードは外せない。カーネルスレッドは停止フラグで自分から終わらせる）
    end,
    module = M,              -- 他のモジュールや読み込み元へ公開する表
    manifest = {
        name = "example",    -- 一意な名前（重複は読み込みに失敗する）
        desc = "Example module",
        version = "0.1.0-OC",
        version_n = 1,       -- 整数。version を変えたら増やす
    },
}
```

`module.load` は次を検査します。

- `load`、`unload` が関数であること
- `module` が表であること
- `manifest.name`（文字列）、`manifest.desc`（文字列）、`manifest.version_n`（数値）があること
- `load()` を呼ぶ（この後に次の検査を行う）
- 同じ `name` のモジュールが既にないこと（注意: この検査は `load()` の後に行われる。重複したモジュールの `load()` は実行され、フックやスレッドを登録したまま失敗する。読み込み前に同じ名前を確かめること）

検査に通ると `load()` を呼び、失敗すると登録しません。`module.unload(name)` は `unload()` を呼んでから登録を外します。

## モジュールから使える API

モジュールは "module" tier の環境で動きます。ユーザーランドより広く、次が使えます。

- `require("module")`: `load`、`unload`、`get`、`autoload` 以外。`module.require(name)` で他のモジュールの公開表を取る
- `require("system")`: 通常の関数に加えて `system.console` と `system.config`（ロック済み）。`createKernelThread` も使える
- `require("event")`: `addHook` と `removeHook` を含む
- `require("devfs")`: `create` でノードを作れる（`unregister` は使えない）
- `require("device")`: `init`、`handleEvent`、`register` は含まない（user tier と同じ）
- `require("component")` と `require("computer")`: `policy.lua` が "module" tier 向けに制限したもの。生の OC プロキシは返らない
- `require("filesystem")`: vfs の表（表そのものは書き換えられないが、ファイル操作は権限の範囲でできる）

モジュールの `require` キャッシュは、読み込み元の環境と分離されています。

## 実例: tty の入力フック

`tty.lua` の `load` は次のように入力を受けます。

```lua
load = function()
    hookId = event.addHook(tty.signal)   -- キーイベントをカーネル文脈で受ける
    system.createKernelThread(function()
        while true do
            tty.tick()                   -- キーリピートを進める
            coroutine.yield()
        end
    end, "tty_input", {})
end,
unload = function()
    if hookId then event.removeHook(hookId) end
end,
```

`unload` で必ずフックを外すこと。外し忘れると、解放後もイベントが配送され続けます。現状、tty の `unload` はスレッドを止めていない。

## 読み込みと解放（userland から）

`modctl` が使えます。

```sh
modctl list                # 読み込み済みのモジュール
modctl load <path>         # root だけ
modctl unload <name>       # root だけ
```

ユーザーのプログラムから `module.load` を呼べるのは root（euid 0）だけで、パスは `/usr/lib/modules/` の下に限られます。通常のユーザーは「Permission denied」になります。`modctl` はこの経路を使います。

## デバッグ用モジュール

`debug.lua` は開発ビルドだけのモジュールです。リリースブランチで外す対象は、debug-account を含めて [Development-Guide](Development-Guide) にまとめてあります。主な項目は次のとおりです。

- `src/kdebug.lua` と `properties.lua` の `kdebug.lua` の行
- `root/usr/lib/modules/system/kernel/debug.lua` と `root/etc/modules.lua` のその行
- `/boot/config.lua` の `debug`、`console_vt_debug`、`tty_debug`、`loop_stats`

`vt` と `tty` は debug モジュールが存在する場合だけフックを使い、無くても動くように書きます。
