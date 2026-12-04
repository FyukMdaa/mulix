# mulix ガイド

mulix は NixOS、Home Manager、nix-darwin の設定を、ホストと再利用可能なモジュールに分けて組み立てるライブラリです。

初めて使う場合は、[はじめに](getting-started.md)から順に読み進めてください。

- [はじめに](getting-started.md) — テンプレートを使い、設定を評価する
- [モジュール](modules.md) — オプション、有効化、ターゲット別設定
- [ホスト](hosts.md) — ホストの分割と条件
- [データの受け渡し](data-flow.md) — configName、send、merge
- [よくある問題](troubleshooting.md) — 評価エラーの調べ方

- [概念](concepts.md) — 評価の流れと設計
- [API リファレンス](reference.md) — 公開 API と詳しい挙動
- [mulix について](about.md) — 設計方針
- [denix との関係](denix.md) — 共通点と移行の考え方

詳しい API は [リファレンス](reference.md)、設計上の考え方は [Concepts](concepts.md) を参照してください。[denix との関係](denix.md)も説明しています。

このガイドの構成は [denix のドキュメント](https://github.com/yunfachi/denix/tree/master/docs/src)を参考にしています。
