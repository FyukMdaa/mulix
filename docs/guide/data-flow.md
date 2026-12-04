# データの受け渡し

configName はモジュール間で渡す値の名前です。最初に registry に型とマージ方法を定義します。

```nix
# configNames.nix
{ lib, ... }: {
  packageNames = {
    type = lib.types.listOf lib.types.str;
    merge = "ordered";
    default = [];
  };
}
```

送信側は `send.<configName>` に値を指定します。

```nix
{ mulib, ... }:
mulib.module {
  name = "tools";
  options.enable = mulib.bool.true;
  send.packageNames = [ "git" "curl" ];
}
```

受信側は登録した名前を関数引数として宣言します。

```nix
{ mulib, ... }:
mulib.module {
  name = "package-report";
  options.enable = mulib.bool.true;
  os = { packageNames, lib, ... }: {
    environment.etc."package-names".text =
      lib.concatStringsSep "\\n" packageNames;
  };
}
```

ターゲット評価時は通常、無効なモジュールの `send` は含まれません。`always.send` は有効・無効にかかわらず適用されます。一方、オプションの default などで使う収集時の静的な `configGraph` には無効なモジュールの send も含まれます。

## マージ方法

| merge | 用途 |
| --- | --- |
| `single` | attrset の leaf path を所有し、別モジュール間の重複や親子の重なりを拒否する |
| `namespaced` | attrset を再帰的にまとめ、同じ leaf の重複を拒否する |
| `ordered` | list を連結する。順序指定には `mkBefore` / `mkAfter` を使える |

attrset の default は contribution のベースになり、contribution が同じ path を上書きします。値がなく default もない configName は、参照された時点でエラーになります。

`send.force` は優先度の高い contribution です。ホストからモジュール設定を上書きする例は [ホスト](hosts.md) を参照してください。循環依存や derived contribution の詳細は [リファレンス](../ja/reference.org) にあります。
