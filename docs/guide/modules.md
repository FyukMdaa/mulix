# モジュール

モジュールは一つの機能について、オプションと各ターゲットの設定をまとめます。ディレクトリ中の `.nix` ファイルで `mulib.module` を返します。

```nix
{ mulib, ... }:
mulib.module {
  name = "tools";
  options.enable = mulib.bool.false;

  os = { pkgs, ... }: {
    environment.systemPackages = [ pkgs.git ];
  };

  home = { pkgs, ... }: {
    home.packages = [ pkgs.jq ];
  };
}
```

`name` はコレクション内で一意です。オプションは `config.mulix.modules.<name>` に置かれます。この例は既定で無効です。有効化の一例は [ホスト](hosts.md) を参照してください。

## ターゲットと有効化

`os` は NixOS、`home` は Home Manager、`darwin` は nix-darwin 向けです。通常のターゲット設定は `enable` が真のときに適用されます。オプションは `options` に宣言し、fragment 関数の `opt` から現在のモジュールの値を参照できます。

```nix
{ mulib, ... }:
mulib.module {
  name = "greeting";
  options = {
    enable = mulib.bool.true;
    text = mulib.str "Hello";
  };
  os = { opt, ... }: {
    networking.motd = opt.text;
  };
}
```

`options.enable` は条件リストにもできます。たとえば `[ host.feat.gui [ host.feat.niri host.feat.hyprland ] ]` は「gui かつ (niri または hyprland)」です。使う名前は `conditionNames.nix` に登録します。

`always.os`、`always.home`、`always.darwin` はモジュールの有効・無効にかかわらず渡されます。通常の `os` 等は `mkIf` で config として包まれるため、`imports` や Nix module の `options` を定義する必要がある場合は `always.<target>` を使います。自分で `opt.enable` を使い設定値を条件分岐することもできます。

`mulib.bool`、`mulib.str` などの型と default の詳細は [option shorthand](../ja/reference.org) を参照してください。モジュール間の値は [データの受け渡し](data-flow.md) で扱います。
