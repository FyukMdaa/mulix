# mulix Reference

## `mulix.lib`

flakeからは通常、次のようにlibを取得します。

```nix
m = mulix.lib { inherit lib inputs; };
```

主な引数:

- `lib` — nixpkgsのlib。必須。
- `inputs` — flake inputs。省略可能。
- `pkgs` — standalone `mkMulix` で使うpackage set。通常の `configurations` ではhost systemから自動解決されます。

## `mulib.module`

```nix
mulib.module {
  name = "foo";
  options = { ... };
  always = { ... };
  os = { ... };
  home = { ... };
  darwin = { ... };
  send = { ... };
}
```

必須:

- `name` — module名。空文字列不可。

任意:

- `options` — option definitionsのattrsetまたはfunction。
- `always` — targetごとの常時有効fragment。
- `os` — NixOS target fragment。
- `home` — Home Manager target fragment。
- `darwin` — nix-darwin target fragment。
- `send` — configNameへのcontribution。

`always` は `os`、`home`、`darwin`、`send` を持てます。

注意:

- 通常の `os` / `home` / `darwin` fragmentは `config = mkIf opt.enable <fragment>` として包まれます。そのため、これらの中で `imports` / `options` / `disabledModules` のようなmodule system本体のキーは使えません（`The option 'imports' does not exist` になります）。それらが必要な場合は、包まれずにそのまま渡される `always.<target>` で書き、必要なら `opt.enable` で `lib.mkIf` してください。
- `options.enable` の `default` などが読むconfigNameは、collection時の静的ビュー（`configGraph`）です。このビューには、無効化されたmoduleの `send` も含まれます。target fragmentが受け取るconfigNameは、無効なmoduleの（`always` でない）sendを除いた値です。

### sendと依存グラフ

- 同一moduleが同一configNameに `send` し、かつそのconfigNameを `options` / fragment引数で受信すること（自己フィード）は、send値がplain dataまたはリーフ関数（下記）のとき許可されます。静的なcontributionは解決済み値を読まないため再帰しません。
- send値がcontribution全体を関数にする形式（`send.c = { c, ... }: ...;`）で受信も行う場合は、書き込みpathが静的に未知のため循環として拒否されます（`depends on itself`）。

```nix
# derived contribution: リーフ関数は「自分のcontributionを除いた解決値」を引数に取る
mulib.module {
  name = "wofi";
  options = { wmconfig, ... }: {
    enable = lib.mkOption { type = lib.types.bool; default = wmconfig.launcher == "wofi"; };
  };
  send.wmconfig.launchercmd = { wmconfig, ... }: "${wmconfig.launcher} show drun";
}
```

- `send.<configName>.<path...> = fn` の関数リーフは書き込みpathをネストキーで宣言する「derived contribution」です。引数に渡されるconfigNameは自分のcontributionを除いたviewなので、自分が書くpathを読んでも循環しません。
- derived contributionはtarget評価時に解決されます。module collection時の静的グラフ（`configGraph`）では、関数send（全体関数・リーフ関数とも）は生の関数として現れます。そのpathをcollection時にデータとして読むと、Nixの型エラー（`cannot coerce a function to a string` など）が発生し、トレースは読み手を指します。
- registryのdefault（attrset型の場合）は、contributionが存在するときもマージのベースとして使われます（contributionがdefaultをpath単位で上書き）。したがって `enable = wmconfig.launcher == "wofi"` のように、default由来のpathをmodule collection時に読めます。
- 異なるmodule間で互いのderived contributionを読み合う構成は、依存グラフの循環検知で検出されます（`dependency cycle detected`）。リーフ関数の引数がreceiver引数として登録されるため、静的な段階でモジュール名付きのエラーになります。
- 循環エラーはhops行の下に、各エッジの**書き込みpath**を詳細ブロックで表示します。書き込みpathが静的に既知ならleaf pathの一覧、未知ならその理由（全体関数send / property wrapper / 宣言時評価不能）が表示されます。

```nix
# 例: a が send.c.x を送り c を読み、b が send.c.y を送り c を読む
# mulix: dependency cycle detected
# a --c--> b --c--> a
# write paths along the cycle:
#   a --c--> b: writes [.x]
#   b --c--> a: writes [.y]
# (declared dependency graph cycle detection)

# 書き込みpathが未知の場合（全体関数send + 受信 → 自己循環）:
# mulix: dependency cycle detected
# s --c--> s
# write paths along the cycle:
#   s --c--> s: writes unknown paths -- the contribution is a
#   whole-contribution function (send.<configName> = fn): its write paths
#   are only known once it is applied
# ... depends on itself: ... help: send plain data, or declare a derived
# contribution by nesting the function under an explicit path ...
```

## `mulib.host`

```nix
mulib.host {
  name = "host";
  system = "x86_64-linux";
  type = "laptop";
  feat = [ "gui" ];
  role = [ "workstation" ];
  os = { ... };
  home = { ... };
  darwin = { ... };
  send = { ... };
}
```

`features` は `feat` のalias、`roles` は `role` のaliasです。

注意:

- `is` は予約済みで手書きできません。
- `shared` はhost APIにありません。hostからの受け渡しも `send` を使います。
- `system` と `type` はsingle-value fieldです。同じhostのfragment間で値が異なるとエラーです。
- `feat` と `role` はlistとして結合され、重複は除去されます。

## `mulib.overlay`

```nix
mulib.overlay {
  name = "example";
  overlay = final: prev: {
    foo = ...;
  };
}
```

overlayは `paths` から自動収集できるほか、 `mkMulix.overlays` / `configurations.overlays` で追加できます。

## `mulib.configurations`

```nix
cfgs = m.configurations {
  paths = [ ./hosts ./modules ./overlays ];
  conditionNames = import ./conditionNames.nix;
  configNames = import ./configNames.nix { inherit lib; };
};
```

主な引数:

### discovery / mulix

- `paths` — recursive discoveryするpathsのlist。
- `hostDefs` — `name -> descriptor | descriptor list` のattrset。
- `overlays` — extra overlay descriptors。
- `conditionNames` — host condition registry。
- `configNames` — configName registry。
- `force` — low-level override API。通常は `send.force` を使います。
- `specialArgs` — 各target systemへ追加で渡す引数。

### target-specific

- `extraNixosModules` — NixOS module追加。
- `extraDarwinModules` — nix-darwin module追加。
- `extraHomeModules` — Home Manager module追加。

### Home Manager

- `homeManager` — `false`、`true`、またはattrset。
- `homeManager.embed` — Home ManagerをNixOS / nix-darwinのOS buildに埋め込む（`nixosModules.home-manager` をimport）。旧 `homeManager.enable` はv5で `embed` に改名され、旧名はエラーになる。
- `homeManager.user` — integrated Home Manager user。
- `homeManager.useGlobalPkgs` — 既定値true。
- `homeManagerUser` — legacy user setting。`homeManager.user` が優先されます。

### wrappers

- `nixosSystem` — external wrapper。省略時は `inputs.nixpkgs.lib.nixosSystem`。
- `darwinSystem` — external wrapper。省略時は `inputs.nix-darwin.lib.darwinSystem`。
- `homeManagerConfiguration` — standalone Home Manager wrapper。
- `pkgsFor` — `system -> pkgs` または `system -> pkgs` のattrset。

戻り値:

```nix
{
  nixosConfigurations = { ... };
  darwinConfigurations = { ... };
  homeConfigurations = { ... };
  raw = { ... };
  hostNames = [ ... ];
}
```

## `mulib.mkMulix`

1 hostだけを評価したい場合に使います。

```nix
r = m.mkMulix {
  host = "laptop";
  paths = [ ./hosts ./modules ];
  conditionNames = ...;
  configNames = ...;
};
```

主な戻り値:

- `host` — selected host view。
- `hosts` — fleet全体のcomposed hosts。
- `modules` — normalized module records。
- `targetModuleList` — target module listを生成するhelper。
- `hostFragments` — host fragment情報。
- `configGraph` — configName graph。
- `dependencyGraph` — dependency graph。
- `overlays` / `overlayModule` — resolved overlays。

## `mulib.mulibApi`

module側へ渡す主なAPIです。

```nix
{
  module,
  host,
  overlay,
  mkMulix,
  runDiagnostics,
  graphLib,
  types,
  type,
  mkOption,
  mkEnableOption,
  mkIf,
  mkMerge,
  mkDefault,
  mkForce,
  mkOverride,
  mkOrder,
  mkBefore,
  mkAfter,
  bool,
  str,
  int,
  float,
  lines,
  enum,
  oneOf,
  attrs,
  attrsOf,
  path,
  package,
  listOf,
  nullOr,
  either,
  select,
}
```

## option shorthand

頻出型にはoption construction shorthandがあります。

```nix
options.enable = mulib.bool.true;
options.name = mulib.str "default-name";
options.port = mulib.int 8080;
options.path = mulib.path ./data;
options.packages = mulib.listOf mulib.type.package [];
```

デフォルトを持たせたくない場合、通常のshorthandでは `null` を渡します。

```nix
requiredName = mulib.str null;
requiredPath = mulib.path null;
```

これは「defaultなし」です。

nullableなoptionには `nullOr` を使います。

```nix
maybeName = mulib.nullOr mulib.type.str null;
```

ここでの `null` はliteral defaultです。

## `type` shorthand

```nix
mulib.type.bool
mulib.type.str
mulib.type.int
mulib.type.float
mulib.type.lines
mulib.type.path
mulib.type.package
mulib.type.attrs
mulib.type.enum [ "a" "b" ]
mulib.type.oneOf [ lib.types.str lib.types.int ]
mulib.type.attrsOf lib.types.str
mulib.type.listOf lib.types.package
mulib.type.nullOr lib.types.str
mulib.type.either lib.types.str lib.types.int
```

## `select`

文字列値でcaseを選ぶ小さなhelperです。

```nix
mulib.select variant {
  latest = { ... };
  zen = { ... };
  default = { ... };
}
```

指定値が存在し、かつstringであることを要求します。 `default` がない場合はunmatched valueを明示的なerrorにできます。

## configName registry

通常のentry:

```nix
foo = {
  type = lib.types.attrs;
  merge = "single";
  default = {};
};
```

supportされる `merge` は次の3つです。

- `single`
- `namespaced`
- `ordered`

`ordered` はlist-compatible typeが必要です。

`bind = "mulix.modules"` はmodule option全体をconfigNameとして公開します。このbindingでは `type` と `default` を指定しません。

## receiver

function module / fragmentが次のような引数を宣言すると、registryからconfigNameが注入されます。

```nix
{ packageList, host, mulib, ... }:
...
```

未知のreceiver名はcollection時にエラーになります。

## target fragment function

```nix
os = { config, options, pkgs, lib, opt, host, ... }: {
  ...
};
```

Nix module system由来の引数とmulix由来の引数の両方を利用できます。

## diagnostics / graph

`mulib.runDiagnostics` と `mulib.graphLib` は診断・依存関係の調査用APIです。設定本体を書くときは、まず `module`、`host`、`send`、`configNames` の基本APIだけで構成することを推奨します。
