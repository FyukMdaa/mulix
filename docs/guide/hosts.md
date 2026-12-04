# ホスト

ホストは一台のマシンを表し、名前、システム、条件、固有の設定を持ちます。

```nix
{ mulib, ... }:
mulib.host {
  name = "laptop";
  system = "x86_64-linux";
  type = "laptop";
  feat = [ "gui" ];
  role = [ "workstation" ];

  os.system.stateVersion = "26.05";
  send.force.myconfig.tools.enable = true;
}
```

この `send.force.myconfig` を使うには、`configNames.nix` に `myconfig = { bind = "mulix.modules"; };` が必要です。tools モジュールの enable が上書きされます。

## 条件を登録する

```nix
# conditionNames.nix
{
  type = [ "laptop" "desktop" ];
  feat = [ "gui" ];
  role = [ "workstation" ];
}
```

モジュールから `host.type.laptop`、`host.feat.gui`、`host.role.workstation` を参照できます。`host.is.linux` や `host.is.darwin` は `system` から生成されるため、`conditionNames.is` は宣言しません。

## ファイルを分ける

同じ `name` の host descriptor は一つのホストへ合成されます。例えば `hosts/laptop/default.nix` に基本情報を置き、`hosts/laptop/hardware.nix` に同じ名前で `os` の追加設定を書けます。`system` と `type` は同じ値の重複は許されますが、異なる値は競合します。`feat` と `role` は結合されます。

`os`、`home`、`darwin` には各 module system 向けの設定を記述します。ホストからの共有データは `send` を使い、任意の `shared` フィールドは使いません。

詳細は [host リファレンス](../ja/reference.org) を参照してください。
