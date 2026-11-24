# Nexus wiki

Nexus は、OpenComputers の上で動く Lua 製の Unix 系モノリシックカーネルです。この wiki は、ユーザーランド、カーネルモジュール、カーネル開発の 3 つをまとめて扱います。

## 読む順番

はじめての人は次の順で読むと全体が分かります。

1. [Architecture](Architecture): 全体の構成と、起動の流れ
2. [Build-and-Test](Build-and-Test): ビルド、テスト、OpenComputers での実行
3. [Kernel-Internals](Kernel-Internals): `src/` の各ファイルと主な API

## 役割別

| やりたいこと | 読むページ |
| --- | --- |
| コマンドやプログラムを書く | [Userland](Userland) |
| 起動時に動くサービスを足す | [OpenOC-and-Services](OpenOC-and-Services) |
| カーネルの機能をモジュールとして足す | [Kernel-Modules](Kernel-Modules) |
| ハードウェアのドライバを書く | [Drivers](Drivers) |
| ファイルシステム、イメージを扱う | [Filesystem-and-Images](Filesystem-and-Images) |
| 権限とセキュリティを理解する | [Security](Security) |
| カーネルの中身を変える | [Kernel-Internals](Kernel-Internals) |
| 規約、バージョン、リリースを確かめる | [Development-Guide](Development-Guide) |
| まだできていない課題を知る | [Known-Issues](Known-Issues) |

## 注意

- この wiki は現行のソースを基準にしています
- `build/kernel.lua` は生成物です。編集するのは `src/` です
- 規約の正本は作業フォルダ直下の `AGENTS.md` と `.agent/rules/lua-rules.md` です（nexus の git リポジトリの外）
