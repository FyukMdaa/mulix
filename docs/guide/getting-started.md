# はじめに

Nix と flakes を有効にした環境を用意してください。まず空のディレクトリで、mulix に付属する NixOS + Home Manager のテンプレートを展開します。

```sh
mkdir my-config
cd my-config
nix flake init -t github:fyukmdaa/mulix#minimal
```

## ファイルの役割

- `flake.nix` は inputs と `m.configurations` を設定し、flake outputs を公開します。
- `hosts/` はホストの名前、system、固有の設定を定義します。
- `modules/` はホスト間で共有する機能を定義します。
- `overlays/` はパッケージの変更を定義します。
- `conditionNames.nix` はホスト条件の候補、`configNames.nix` はデータの受け渡し先を登録します。

`paths = [ ./hosts ./modules ./overlays ];` に含まれるディレクトリは再帰的に探索されます。Nix ファイルのうち `mulib.host`、`mulib.module`、`mulib.overlay` で作ったものが収集対象です。

## 自分の環境に合わせる

1. `flake.nix` の `homeManager.user` を実際のユーザー名に変更します。
2. `hosts/your_hostname/default.nix` の `name`、`system` と state version を環境に合わせます。ディレクトリ名も分かりやすく変更できます。名前を決めるのは `name` です。
3. ホストに必要なファイルシステム、ブートローダー、ユーザーなどの NixOS 設定を追加します。テンプレートだけで実機を起動するための全設定が揃うわけではありません。
4. 使う条件を `conditionNames.nix` に登録します。テンプレートの `send.force.myconfig.tools.enable = true;` は tools モジュールを有効にします。

Git 管理の flake では新しいファイルを `git add` してから評価してください。

```sh
nix flake show
nix eval .#nixosConfigurations.your_hostname.config.networking.hostName
```

`your_hostname` は指定した `name` に置き換えます。評価できたら、環境を確認したうえで通常の NixOS の手順でビルド・適用します。

次は [モジュール](modules.md) と [ホスト](hosts.md) を参照してください。

## Home Manager と overlay

テンプレートでは `homeManager.embed = true;` により、指定したユーザーの Home Manager 設定が NixOS に組み込まれます。Home Manager input がある場合、standalone の `homeConfigurations` も生成されます。

`overlays/` では `mulib.overlay { name = "example"; overlay = final: prev: { ... }; }` を使えます。収集した overlay は OS configuration の `nixpkgs.overlays` に追加されます。詳細は [API リファレンス](reference.md) を参照してください。
