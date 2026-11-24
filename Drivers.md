# ドライバ

ドライバは、OpenComputers のコンポーネント（ハードウェア）を Nexus のデバイスノードとして見せるための Lua ファイルです。`/usr/lib/drivers/<name>.lua` に置きます。

## 現在入っているドライバ

| 名前 | 一致するコンポーネント | ノード | モード | グループ | 内容 |
| --- | --- | --- | ---: | --- | --- |
| `audio` | `audio` | `/dev/pcm0` | 666 | `audio` | 音声カード |
| `internet` | `internet` | `/dev/eth0` | 660 | `ethernet` | インターネットカード。`connect`、`request` などを公開 |
| `printer3d` | `printer3d` | `/dev/printer0` | 660 | `lp` | 3D プリンタ |

`internet` の `access` は操作ごとに権限を決めます（`connect = "rw"`、`isHttpEnabled = "r"` など）。`printer3d` は多くの操作を `w` か `r` で区切ります。

ノードの番号は 0 から始まり、同じ接頭辞の空き番号が使われます。現状では、audio は `access` も `ops` も持たないため `device.open` から何も操作できません。internet の `request` は未実装で、`Unimplemented` を返すだけです（ソースのバグの可能性）。

## ドライバファイルの形

```lua
local driver = {}

driver.info = {
    match = { "audio" },        -- 一致させるコンポーネント型
    class = "generic",          -- 分類（depmod が決まった語彙と照らす）
    desc = "Audio Card",
    node = "pcm",               -- /dev に作るノードの名前の接頭辞
    mode = 666,                 -- ノードのモード
    group = "audio",            -- ノードのグループ
    access = {},                -- 操作ごとの権限 "r" | "w" | "rw" | "root"
}

function driver.attach(dev)
    return { dev = dev, proxy = dev.proxy }   -- 割り当てたインスタンス
end

function driver.detach(inst)
    inst.proxy = nil
end

driver.ops = {}  -- 操作の実装（info.access に宣言したものだけが公開される）

return driver
```

- `info` は `tools/depmod.lua` がホストで読み取る。実機の devmgr は `drivers.idx` を見るので、ドライバのコードは試し実行されない
- `attach(dev)` は一致したコンポーネントに対して呼ばれる。返す値が `inst` になる
- `detach(inst)` は取り外し時に呼ばれる。ハンドルの無効化は devmgr が detach の前に行う
- `ops` は操作の実装表。`info.access` に宣言し、かつ `ops` に関数があるものだけが `device.open` のハンドルに載る（呼び出しは `(inst, ...)`）。どちらか片方だけでは公開されない

ドライバには `version` 欄がありません。ドライバの変更でバージョンは上げません（[Development-Guide](Development-Guide)）。

## drivers.idx（ビルド時に作る）

`tools/depmod.lua` は `root/usr/lib/drivers/*.lua` を順に評価し、次の形の索引を作ります。

```lua
return { version = 1, drivers = {
    { name = "audio", path = "/usr/lib/drivers/audio.lua", match = { "audio" },
      class = "generic", depends = { }, desc = "Audio Card", node = "pcm",
      mode = 666, group = "audio", access = { } },
    ...
} }
```

- 名前はファイル名（拡張子なし）
- 同じ型に複数のドライバが一致した場合は、ファイル名の順で最初のものが勝つ
- `CORE_TYPES`（`filesystem`、`gpu`、`screen`、`keyboard`、`eeprom`、`computer`）はカーネルが扱うため、ドライバは絶対に割り当てない
- `class` は `CLASSES` の語彙（`volume`、`processor`、`data`、`display`、`input`、`network`、`audio` など）を使う（語彙にない値は読み込み時に警告になる）
- `access` の値は `r`、`w`、`rw`、`root` のどれか

`lua build.lua` は必ず depmod を実行し、失敗するとビルドを止めます。ドライバを増やしたら索引が自動で更新されます。

## devmgr の動き（カーネル側）

`src/devmgr.lua` が担当します。

1. 起動時に `drivers.idx` を読む（`devmgr.init`）
2. `devmgr.coldplug()` で既に付いているコンポーネントを割り当てる
3. メインループで、OC の `component_added` / `component_removed` を `devmgr.handleEvent` が受けて、割り当てと解放を行う（ホットプラグ）
4. 割り当ての状態は `bound`、`failed`、`unbound` のどれか。`failed` のときは理由を `error` に持つ
5. ノードを作るときに `mode` と `group` を付ける。グループは作成済みでなければ作る。mode を省くと 600
6. ドライバのコードは専用の環境（`newDriverEnv`）で動き、通常の OC API には触れない

ユーザーは `devctl` で確認と操作ができます（`bind`、`unbind`、`rescan` には root が必要。アドレスは前方一致）。

```sh
devctl list                # コンポーネントと割り当ての状態
devctl drivers             # 索引にあるドライバ
devctl bind <addr> [driver]
devctl unbind <addr>
devctl rescan
```

`device.open(path, mode)` はノードを開くときに、パーミッションとグループ所属を確かめます。

## 新しいドライバを追加する手順

1. `root/usr/lib/drivers/<name>.lua` を作る（CRLF、MIT ヘッダを他と揃える）
2. `info.match` に OC の型名を書く。`access` は必要な操作だけを宣言する
3. `attach` と `detach` を書く。`attach` で重い処理をしない
4. `lua build.lua` を実行する。`drivers.idx` に載ったことを確かめる
5. `tests/devmgr.lua`、`tests/device_hotplug.lua`、`tests/depmod.lua` を実行する
