# mulix ガイド

mulix は NixOS、Home Manager、nix-darwin の設定を、ホストと再利用可能なモジュールに分けて組み立てるライブラリです。

初めて使う場合は、[はじめに](getting-started.md)から順に読み進めてください。

- [はじめに](getting-started.md) — テンプレートを使い、設定を評価する
- [モジュール](modules.md) — オプション、有効化、ターゲット別設定
- [ホスト](hosts.md) — ホストの分割と条件
- [データの受け渡し](data-flow.md) — configName、send、merge
- [よくある問題](troubleshooting.md) — 評価エラーの調べ方

詳しい API は [リファレンス](../ja/reference.org)、設計上の考え方は [Concepts](../ja/concepts.org) を参照してください。[denix との関係](../ja/denix.org)も説明しています。

このガイドの構成は [denix のドキュメント](https://github.com/yunfachi/denix/tree/master/docs/src)を参考にしています。
