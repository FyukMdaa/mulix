# よくある問題

## ホストが見つからない

`paths` にホストのファイルまたはディレクトリが含まれ、ファイルが `mulib.host` を返すか確認します。flake の Git 管理下では新規ファイルを `git add` します。出力名はディレクトリ名ではなくホストの `name` です。

## 条件名が未登録

`host.feat.gui` などのユーザー定義条件は `conditionNames.nix` に登録し、ホストの `feat` / `role` / `type` の値と一致させます。`host.is` は `system` から生成されます。

## unknown configName / no value

`send` の名前が `configNames.nix` に登録されているか確認します。値がない場合は有効な送信元を用意するか、用途に合う型の `default` を登録します。[データの受け渡し](data-flow.md) も参照してください。

## ownership conflict

複数の送信元が同じ path、あるいは `single` で親子関係の path を書いていないか、エラーの writers と path を確認します。責務を分けるか、意図的な優先度が必要なら `send.force` / Nix の優先度指定を検討します。

## dependency cycle detected

表示されたモジュール間の矢印をたどり、同じ configName を読みながら互いに送る依存を解消します。自己参照する関数 send や derived contribution の制約は [リファレンス](../ja/reference.org) を参照してください。

## option `imports` does not exist

通常の `os` / `home` / `darwin` fragment に module-level の `imports` を置いていないか確認します。必要なら `always.<target>` に移します。詳細は [モジュール](modules.md) を参照してください。

## 調査を続ける

`nix flake show` と該当 output の `nix eval --show-trace` で問題を切り分けます。実例として [minimal テンプレート](../../templates/minimal/) と [nixos-config](https://github.com/FyukMdaa/nixos-config) も参照できます。
