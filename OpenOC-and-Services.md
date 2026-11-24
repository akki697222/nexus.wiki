# OpenOC とサービス

OpenOC は Nexus の init システムです。`/usr/sbin/init.lua` が pid 1 として動き、サービスの起動と停止、runlevel の管理をします。

## runlevel

起動時は `sysinit`、`boot`、`default` の順に `startRunlevel` を呼びます。停止時は `shutdown` の内容を実行します。

| runlevel | 役割 |
| --- | --- |
| `sysinit` | 最初に実行する |
| `boot` | その次 |
| `default` | 通常の運用時のサービス |
| `shutdown` | 停止時に実行するフック（マーカーファイルで指定） |

runlevel の中身は `/etc/runlevels/<level>/<サービス名>` という通常ファイルです。ファイル名がそのままサービス名になります。

```
/etc/runlevels/default/
    syslogd
    synapsed
    debug-account          （開発ビルドのみ）
```

## サービス定義

サービスの定義は `/etc/init.d/<名前>` にあります。宣言的な形式で、`/usr/lib/openoc/service.lua` がデータとして読みます。旧形式の `<名前>.lua` は Lua ファイルとして読み込まれます（新しい定義では使わない）。未知のキーや重複したキーはエラーになります。

```
#!/sbin/openoc-run
description="System logger"
command=/usr/sbin/syslogd.lua
type=daemon
```

| キー | 意味 |
| --- | --- |
| `description` | 説明文 |
| `command` | 実行するプログラムの絶対パス（`/` で始まる必要がある） |
| `command_args` | 引数。`$` とバッククォートによる展開、シェルの制御構文は使えない。引用符は使える |
| `type` | `daemon`（常駐）か `oneshot`（1 回だけ実行）。既定は `daemon` |

名前は英数字、`_`、`-` だけを使えます（先頭は英数字か `_`）。

## 現在の定義

| 名前 | 種類 | 内容 |
| --- | --- | --- |
| `syslogd` | daemon | カーネルログ（klog）を読み、`/var/log/messages` に書く。サイズが大きくなると `messages.1` から `messages.N` へ回す |
| `synapsed` | daemon | デバイスイベントのデーモン（udev のような役割）。コンポーネントの接続・切断に応じて `/mnt/<ラベル>` へ mount・umount し、`/etc/synapse.rules` のアクションを実行する |
| `uname` | oneshot | システムの版を表示する |
| `startup-sound` | oneshot | `/usr/bin/startupsound.lua` に `/usr/share/boot.dfpwm` を渡して起動音を鳴らす。既定の runlevel には入っていない（`startup-sound.d` のような `.` を含む名前は init が無視する） |
| `debug-account` | oneshot（開発のみ） | デバッグ用アカウントを作る |

`synapse.rules` の書式はファイル冒頭のコメントに書かれています（`type=`、`label=`、`address=`、`driver=` の条件と、`mount=`、`nomount`、`run=` のアクション）。

## rc-update

サービスを runlevel に登録・解除します。

```sh
rc-update show                 # 全 runlevel の登録
rc-update show default         # 1 つの runlevel
rc-update add syslogd default  # 登録
rc-update del syslogd default  # 解除
```

`rc-update` は、名前が正しい形かを検査してから、`/etc/runlevels/<level>/` にファイルを作ったり消したりします。`add` は `/etc/init.d/` に定義があるかを確かめます。`add` と `del` には root が必要です。runlevel を省くと `default` になります。

## 停止とリブート

`/usr/bin/reboot.lua` と `/usr/bin/poweroff.lua` は、停止要求を出します。`init.lua` の停止の順序は、サービスの停止、残りのプロセスの停止、`shutdown` runlevel のフックの実行、もう一度のプロセスの停止、最後に `finishShutdown`（OC への停止またはリブートの依頼）です。

## 新しいサービスを追加する

1. プログラムを `root/usr/ubin/` か `root/usr/sbin/` に作る
2. `root/etc/init.d/<名前>` に定義を書く（`command` は絶対パス）
3. `root/etc/runlevels/default/<名前>` を置くか、`rc-update add <名前> default` で登録する
4. `tests/services.lua`、`tests/openoc_service.lua`、`tests/openoc_registration.lua` で検査する

init の機能（ランレベル、サービス基盤、新しいデーモン）が増えたときは init のバージョンを上げます（[Development-Guide](Development-Guide)）。
