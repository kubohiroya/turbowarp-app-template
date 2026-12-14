# TurboWarp App Template

[English](README.md) | 日本語

TurboWarpアプリの初期雛形です。用途固有の機能は未実装です。

## 現在の内容

turbowarp-app-templateから生成した初期雛形です。用途固有の機能は未実装です。

- 共通app-shellを利用したモード選択・案内・エラー表示。
- 展開済みSB3ソースと、緑の旗で状態変数を更新する起動確認スクリプト。
- SB3と配布ページのビルド、SHA-256の記録、CI。

配布ページはTurboWarpプレイヤーを内蔵せず、起動確認用SB3のダウンロードを提供します。開発サーバーでダウンロードする際は事前にbuild:sb3を実行してください。

## 実装予定

- 用途固有の操作と拡張接続を実装する。

## モード

- **起動確認**：SB3をダウンロードしてTurboWarpで開き、緑の旗で起動状態を確認します。

## 依存と責務

- テンプレートには用途固有の拡張依存を含めません。

実際の依存はpackage.jsonのturbowarp-app-shell 0.6.1のみです。上記の用途固有の接続は予定であり、未公開の初期拡張に依存しません。追加時には拡張のexact version、配布物hash、API manifest、評価順序を固定します。

## 構成と開発

Node.js >=24、pnpm 11.28.8。

```bash
npm install --global corepack@latest
corepack enable
pnpm install --frozen-lockfile
pnpm check
pnpm dev
```

- config/app.json：名前、モード、説明、実装予定。英語READMEの訳文はenに置きます。
- config/feature-flags.ts：起動時固定・既定OFFの実験機能フラグ。
- scripts/project.ts：起動確認用SB3の正本。
- apps/main/source：ビルド時に生成する展開済みSB3ソース（Git管理対象外）。
- src：共通シェルを利用する配布ページ。
- public/downloads：生成SB3とrelease.json。
- dist：配布ページとダウンロードのビルド結果。

pnpm buildがproject.tsからapps/main/sourceを生成し、sb3-toolchainでSB3にします。生成ソース・生成SB3・distはGit管理対象外です。

## 段階導入と受け入れ基準

1. 関連GitHub Issueで既存実装の抽出対象、依存、DoD、切戻しを確定する。
2. 用途固有の経路を既定OFFで追加し、既存側は委譲へ置き換える。
3. 機材による統合検証で誤差・遅延・停止と復旧を記録する。
4. 本体拡張のアルゴリズムをアプリに重複実装しない。

初期雛形のDoDはpnpm check成功、SB3で緑の旗による状態更新、配布ページで説明・モード選択・SB3ダウンロードが確認できることです。カメラを使う用途機能の実機検証は未実施です。

## ロールバックとタスク管理

新経路はconfig/feature-flags.tsのフラグOFFで止め、移行中は旧アプリ経路と互換読取りを保持します。初期フラグをONにしても用途固有の機能は実装されません。

GitHub Issuesを進捗の正本とし、start/done/blockedを記録します。npm配布と依存の整合は[family Issue #130](https://github.com/kubohiroya/turbowarp-plus-packages/issues/130)で管理します。

## 抽出元

紙芝居アプリとrealtime-motion-capture-appから抽出した共通構成を利用しています。詳しくは[抽出記録](docs/extraction.md)を参照してください。

## ライセンス

MPL-2.0。雛形生成元はnpm CLIとして配布し、生成したアプリはprivateを維持します。

## テンプレートからの作成

空リポジトリをcloneし、config/app.json形式の設定JSONを用意して実行します。既存.gitを保持し、他のファイルがある場合は拒否します。

```bash
pnpm template:init /absolute/path/turbowarp-example-app /absolute/path/app-config.json
```

生成先でpnpm install --frozen-lockfile、pnpm format:write、pnpm checkを実行します。アプリ固有のREADMEは英語のREADME.mdと日本語のREADME.ja.mdが相互リンク付きで生成され、テンプレートは変更されません。設定JSONのenを省略すると英語READMEにも日本語の本文が入ります。

## npm CLI

Node.js 24以上で空の出力先とconfig/app.json形式の設定JSONを用意して実行します。

```sh
npx @kubohiroya/turbowarp-app-template /absolute/path/turbowarp-example-app /absolute/path/app-config.json
```

既存の.gitは保持し、それ以外のファイルがある出力先は拒否します。node_modules内ではコンパイル済みJavaScriptを実行します。生成したアプリはprivate: trueを維持し、npm公開用の設定は引き継ぎません。従来のソースcheckoutからのtemplate:initも使えます。

## アプリ設定の形式

`template:init`に渡すJSON（生成後は`config/app.json`として残ります）は、コピーを始める前に検証され、不正なら停止します。

| キー                  | 必須   | 規則                                                                                                                                                                                              |
| --------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `slug`                | はい   | `turbowarp-<name>-app`（小文字・数字・`-`）の形式。例: `turbowarp-example-app`。package名`@kubohiroya/<slug>`とリポジトリURLになります。                                                          |
| `title`               | はい   | 空でない文字列。ページとREADMEの題名に使います。                                                                                                                                                  |
| `summary`             | はい   | 文字列。説明文に使います。                                                                                                                                                                        |
| `modes`               | はい   | `{id, label, description}`の空でない配列。`id`は重複しない空でない文字列。                                                                                                                        |
| `plannedFeatures`     | はい   | 文字列の配列。                                                                                                                                                                                    |
| `plannedDependencies` | はい   | 文字列の配列（空でも可）。                                                                                                                                                                        |
| `en`                  | いいえ | 英語READMEの文面。`summary`・`plannedFeatures`・`plannedDependencies`・`modes.<id>.{label,description}`。`modes`のキーは既存のmode IDでなければなりません。省略した項目は日本語の文面になります。 |

CLIのコマンド名は`create-turbowarp-app`です。生成されたプロジェクトは`private: true`のままで、`bin`・`files`・`publishConfig`とnpm公開用のscript・workflowは取り除かれます。
