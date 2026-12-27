---
title: プロジェクトの作成と開発環境の構築を自動化する Agent Skills を作った
tags:
  - ClaudeCode
  - AgentSkills
  - devcontainer
  - Python
  - Docker
private: false
updated_at: '2026-12-27T23:58:27+09:00'
id: 365b2fdeafe18f90c6b2
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

## はじめに

これまで、新しいプロジェクトの開発環境を用意するときは、以前のプロジェクトから設定ファイルやディレクトリをコピーして、用途に合わせて書き換えていました。ベースイメージや導入するパッケージはプロジェクトごとに変わるので、大まかな構成はコピーできても、細かい部分はそのたびに手を入れる必要がありました。

こうした修正を毎回繰り返すのが面倒になってきたので、最初は Cookiecutter などを使用して、環境作成用テンプレートを作ろうと考えました。ただ、テンプレートから一通りファイルを生成しても、プロジェクトごとの細かい調整は、結局いつものように Claude Code や Codex に頼むことになりそうです。それなら、普段どんな構成にしているのか、どういうときにどの設定を変えるのかを Agent Skills としてまとめ、構成の判断ごとエージェントに任せてみることにしました。

https://github.com/atsushi11o7/agent-skills

今回は、作成した環境構築用の Skill を紹介します。

## 作成した Skill

2つの Skill を作成しました。担当は、次のように分けています。

| Skill | 担当すること |
|---|---|
| [project-setup](https://github.com/atsushi11o7/agent-skills/tree/main/skills/project-setup) | 言語・用途別のディレクトリ構成、パッケージ名、ソース、テスト、README.md や AGENTS.md などの作成 |
| [environment-setup](https://github.com/atsushi11o7/agent-skills/tree/main/skills/environment-setup) | 実行環境、ビルド・依存関係の定義、コンテナ設定、開発ツール、環境変数 |

現在は Python 用のテンプレートのみ用意しています。他の言語については、必要になったタイミングで追加していく予定です。

## Skill の中身

どちらの Skill も、判断の手順は SKILL.md に、構成を選ぶ基準は `references/` に、配置するファイルの雛形は `assets/` に分けて書いています。

### project-setup

新規プロジェクトやクローン済みリポジトリの構成を提案し、ソース・テスト・設定を生成する Skill です。

<details>
<summary>project-setup の SKILL.md 全文</summary>

````markdown
---
name: project-setup
description: 新規プロジェクトやクローン済みリポジトリの構成を提案し、ソース、テスト、設定を生成する。「プロジェクトの構成を考えたい」「新しいプロジェクトを始めたい」時に使う。必要に応じてGit初期化、初期コミット、GitHub登録まで行う。
---

# project-setup

## 担当範囲

| 担当 | 作成・更新するもの |
|---|---|
| project-setup | 言語・用途別のディレクトリ構成、パッケージ名、ソース、テスト、用途別の設定、README.md、AGENTS.md、.gitignore、GitとGitHubの操作 |
| environment-setup | 実行環境、ビルド・依存定義の新規作成と更新、ロックファイル、開発ツール、コンテナ設定、環境変数 |

GitHub登録には認証済みのghを使う。コンテナへの認証情報の受け渡しはenvironment-setupに任せる。

## 手順

1. **対象を確認する**

   明示された作成先を優先する。現在地と `git rev-parse --show-toplevel` の結果を照合し、既存ファイル、AGENTS.mdやCLAUDE.md、Gitの変更・remoteを確認する。構成の相談だけなら手順2の提案で終了する。

   - **クローン済みリポジトリの直下**では、空のリポジトリも含めて現在地をプロジェクトルートにする。名前は明示された名前、既存設定のプロジェクト名、ディレクトリ名の順で採用し、再質問しない。登録済みのリモートは維持し、GitHub登録の質問と作成処理を省く。
   - **親ディレクトリから新規作成**する場合は、名前が不明なときだけ聞き、`<project-name>/` を作成先にする。指定先が既にあれば中身を確認し、同名ディレクトリを重ねない。
   - **既存リポジトリのサブディレクトリやモノレポ**では、対象パッケージの配置先とGitルートを区別する。作成先が曖昧な場合だけ確認する。

   言語別資料のツリーの最上段は決定した作成先を表す。例えばクローン先 `my-project/` で実行したら、テストは `my-project/tests/` に置く。

2. **構成を決める**

   `references/design-principles.md`と該当する資料を読む。言語別の `references/<language>.md` に加え、機械学習なら`references/machine-learning.md`を使う。未対応の要件はその旨を伝え、ユーザーの指定に従うか一緒に方針を決める。

   依頼や既存設定から分かることは再質問しない。名前、概要、言語、用途、推奨構成と理由をまとめ、未確定事項だけ確認する。GitHub登録は未登録で希望された場合のみ、所有者、リポジトリ名、公開範囲を確認する。

   通常は単一プロジェクトとする。モノレポ指定時は各パッケージをpackages/またはapps/に配置し、Git操作はルートで一度だけ行う。ワークスペース設定の自動生成は対象外と伝える。

3. **ファイルを生成する**

   手順1で決めた作成先を基準に、不足しているファイルだけを生成する。既存ファイルは保持し、変更が必要なら差分を示して確認する。該当するassetsの雛形を読み、値を出力形式に合わせてエスケープし、拡張子.templateを外して配置する。AGENTS.mdには使用言語、パッケージ化の有無、名前、ソースとテストの配置を記録する。既存の規約ファイルがあれば優先し、未確定の環境設定やコマンドは書かない。空ディレクトリをGitに残す場合は.gitkeepを置く。

   新規の.gitignoreはGitHub公式の言語別テンプレートを一時ファイルに取得し、成功を確認して配置する。既存の規則を尊重し、用途別の規則を追記する。

4. **検証する**

   Gitを使う独立した新規プロジェクトなら対象ルートで `git init -b main` を実行する。既存リポジトリは再初期化しない。

   生成ツリーと設定、未置換の変数、言語・用途別の検証項目を確認する。環境が未構築なら構造とソースの整合性まで確認し、依存の導入とテスト実行はenvironment-setupに引き継ぐ。Git管理下では `git status --short --untracked-files=all` と `git check-ignore -v --no-index` で秘密情報やデータの除外と、必要なファイルの追跡可否を確認する。失敗は修正して再検証し、実行環境がない項目は未検証と明示する。

5. **必要に応じてコミット・公開する**

   既存のコミット履歴があれば通常の追加コミットとして扱う。コミットはgit-commitの手順に従う。単体利用時も今回の対象だけをステージし、`git diff --cached` で無関係な変更がないことを確認し、メッセージを提示して了承後にコミットする。

   GitHub登録時は `gh auth status` で認証アカウントを確認する。既存のoriginや履歴を確認し、登録先、公開範囲、push対象を提示して了承を得る。登録済みなら作成を省く。以下は非公開の場合の例。公開指定時のみ --public に替える。

   ```bash
   gh repo create <owner>/<name> --private --source=. --remote=origin --push
   ```

6. **結果を報告する**

   作成・変更した構成、検証結果、Gitの状態、登録した場合はURL、環境構築に引き継ぐ事項を伝える。
````

</details>

意識した点は以下の通りです。

- **クローン済みリポジトリの直下では、現在地をそのままプロジェクトルートにする**：普段は先に GitHub でリポジトリを作ってから clone するので、ここで改めてプロジェクト名を聞かれたり、同じ名前のディレクトリを重ねて作られたりすると困ります
- **構成を決める根拠は `references/` に、配置するファイルの雛形は `assets/` に分ける**：判断基準と実体を分けておくと、新しい言語やフレームワークが増えたときに資料を追加するだけで対応でき、SKILL.md 本体を書き換えずに済みます
- **GitHub 登録は、既存の `origin` があれば自動的に省く**：構成の相談をしているだけのつもりが、知らないうちにリポジトリを作られる、という事態を避けるためです

`references/design-principles.md` には、言語以外にどんな軸で構成が変わるかをまとめています。

```markdown
# 設計方針

必要な軸の資料を組み合わせる。例えばPythonで機械学習をする場合は、python.mdで基本構成を決め、machine-learning.mdの差分を加える。

| 軸 | 例 | 決定する内容 |
|---|---|---|
| Language | Python、Go、TypeScript | パッケージ構成 |
| Project Type | ML、Backend、CLI | 用途別のディレクトリ、設定、除外規則 |
| Framework | FastAPI、Next.js | フレームワーク固有の配置 |
| Architecture | Layered、Feature-based | アプリケーション内部の構成 |
```

### environment-setup

決めた構成に合わせて依存関係を定義し、ローカルやコンテナで実行できるようにする Skill です。

<details>
<summary>environment-setup の SKILL.md 全文</summary>

```markdown
---
name: environment-setup
description: 開発環境をローカル、Docker単体、Dev Containerで構築・変更する。既存プロジェクトへのライブラリ追加、Dockerfileの見直し、GPU/CUDA対応、開発ツールや環境変数の設定にも使う。
---

# environment-setup

## 1. 対象と変更範囲を決める

プロジェクトの規約、ソースとテストの配置、既存の環境設定と依存定義、ロックファイル、Gitの変更を調べる。秘密値は表示しない。追加依頼では指定された変更だけを行い、既存ファイルの変更は差分を提示して確認する。既存設定と依頼から分かることは再質問しない。

- project-setupが言語・用途に応じた構成、ソース、テスト、リポジトリ文書、.gitignore、Git操作・GitHub登録を担当する。
- このスキルは実行環境の選定、ビルド・依存定義の作成と更新、開発ツール、ロックファイル、Dockerfile、.dockerignore、devcontainer.json、必要な.env.exampleとローカルの.envを扱う。規約ファイルと実際の構成から言語、名前、パッケージ化の有無と配置を読み取り、曖昧な点だけ確認する。既存の構成や互換性要件を維持する。

## 2. 必要な設定だけ選ぶ

初期構築とライブラリ追加では `references/dependencies.md` を読み、依存の希望と追加先を確認する。既存環境への追加だけなら初回の質問を省き、言語別の手順と必要な互換性確認を行う。環境設定の変更が不要なら手順3の1から手順4へ進む。

`references/design-principles.md` に沿って推奨案と未確定事項をまとめる。構成の相談だけならここで終了する。

| 条件 | 読む資料 | 決めること |
|---|---|---|
| 対象言語 | `references/<language>.md` | ビルド・依存定義、実行バージョン、同期と検証 |
| Docker単体・Dev Container | references/docker.md | ベースイメージ、ユーザー、ビルド対象、参照元の有無 |
| Dev Container | references/devcontainer.md | Features、拡張機能、終了時の動作 |
| NVIDIA GPU | references/cuda.md | ドライバ、フレームワーク、Toolkit、実行引数 |
| 追加ツール | references/development-tools.md | CLI、Notebook、エディタ連携 |
| 認証・環境変数 | references/environment-variables.md | 渡す変数名、永続化の範囲 |

新規のDocker環境では次の質問を他の確認事項にまとめる。参照元が指定済みなら再質問せず、提供がなければ雛形で進める。

> 同じPCでビルドした、似た環境のDockerfileはありますか？ キャッシュを再利用したい場合は、秘密情報を除いた内容を貼るか、ファイルのパスを指定してください。先頭から共通化したい部分だけでも大丈夫です。

## 3. 構築する

1. 言語別資料に従って実行環境を決め、ビルド・依存定義がなければ生成する。必要な依存を追加し、ロックを同期する。ローカルのみならその環境にインストールし、コンテナ用ファイルは作らない。
2. コンテナ用にはプロジェクト直下に.dockerignoreを用意し、言語別資料で指定されたDockerfileを基本にする。参照元がある場合は `references/docker.md` に従い、共通化できる先頭部分を優先する。Docker単体はルート、Dev Containerは .devcontainer/ に配置する。両方必要なら別々に生成する。
3. Dev Containerでは共通のassets/devcontainer/devcontainer.jsonに言語別の設定を統合し、マウント後の同期方法を確認する。
4. 選択したツール・認証方法だけを反映する。プレースホルダーを置換し、既存の設定や配列と重複なく統合する。

## 4. 検証・報告する

- 未置換の変数、パス、JSON（既存のJSONCは対応パーサーを使う）、ロック、除外設定を確認する。秘密値を含む出力は共有しない。
- 新規構築や再ビルドが必要な場合、Docker単体はプロジェクト直下で `docker build -t <image> .`、続いて `docker run --rm <image> <言語別の確認コマンド>` を試す。Dev Containerは起動してpostCreateCommand完了後に確認する。GPUやツールは選択したものだけ個別に確認する。
- 実行先で言語別の動作確認と既存テストを確認する。失敗は原因を調べて修正・再検証する。
- 作成・変更ファイル、起動・再構築方法、確認結果、実行できなかった項目と理由、必要なログイン操作を伝える。
```

</details>

意識した点は以下の通りです。

- **GPU・Notebook・開発ツールはそれぞれ個別に確認する**：前のプロジェクトでは「GPU を使う」と「Codex を使う」がセットになっていましたが、両者に必然的な関係はありません。機械学習だからという理由だけでまとめて追加しないようにしています
- **個人用か共有用かで提案を変える**：個人開発では gh、Claude Code、Codex、自作の Dev Container Feature をまとめて提案できますが、仕事用や OSS、用途が分からない場合は言語の基本設定だけに絞ります
- **新規の Docker 環境では、似た環境の Dockerfile の有無を先に聞く**：同じ PC で似た環境をビルドする場合、先頭から命令を揃えておくと以前のビルドキャッシュを再利用できるためです

この2点は、`references/design-principles.md` の「選択の順序」に次のように書いています。

```markdown
1. NVIDIA GPU、Notebook、開発ツールは個別に選ぶ。MLという理由だけで追加しない。
2. 個人用か共有用かで推奨が変わる場合のみ用途を確認する。個人開発ではgh、Claude Code、Codex、Dev Container用の自作Featureをまとめて提案できる。業務・OSS・用途不明の場合は言語の基本設定だけを既定にする。
```

以前は GPU を使う構成にだけ GitHub CLI や Claude Code、Codex をまとめて入れていたことがありましたが、GPU を使うことと、これらのツールを使うことの間に必然的な関係はありません。この順序に分けたのは、そうした偶然の組み合わせをそのまま雛形にしないためです。

## Kaggle のコンペ用に使ってみる

今回は Name That LLM というコンペに参加します。
`name-that-llm` というリポジトリを GitHub で作り、WSL にクローンしたところから始めました。

Claude Code 用に2つの Skill をプロジェクトにインストールする場合は、リポジトリのルートで次のコマンドを実行します。

```bash
gh skill install atsushi11o7/agent-skills project-setup --agent claude-code
gh skill install atsushi11o7/agent-skills environment-setup --agent claude-code
```

### 1. project-setup でディレクトリを作る

普段は GitHub で先にリポジトリを作るので、この時点ですでに `name-that-llm/` の中にいます。ここでもう一度プロジェクト名を聞かれたり、同じ名前のディレクトリを作られたりすると困ります。

そこで、クローン済みのリポジトリ直下で実行した場合は、そこをプロジェクトのルートとして使うようにしました。

実行後の主な構成は次のようになりました。

```text
name-that-llm/
├── configs/
│   └── config.yaml
├── data/
│   ├── raw/.gitkeep
│   └── processed/.gitkeep
├── experiments/.gitkeep
├── notebooks/.gitkeep
├── scripts/.gitkeep
├── src/
│   └── name_that_llm/
│       ├── __init__.py
│       ├── datasets/
│       ├── models/
│       ├── training/
│       └── evaluation/
├── tests/
│   └── test_smoke.py
├── .gitignore
├── AGENTS.md
├── CLAUDE.md
└── README.md
```

配布名は `name-that-llm`、Python で import するときの名前は `name_that_llm` です。`tests/test_smoke.py` には、このパッケージを import できるか確かめるテストが用意されました。

実行結果の報告では、Python ファイルの構文と YAML の読み込みに加え、`data/raw/sample.csv` は Git の追跡対象から外れ、同じディレクトリの `.gitkeep` は追跡できるところまで確認していました。

### 2. environment-setup で開発環境を作る

今回は WSL 上のリポジトリを Dev Container で開き、GPU を使って PyTorch を動かす構成にしました。こんな感じで質問に答えながら、設定を一つずつ決めていきます。

![実行環境の選択を聞く質問](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3121510/14d507d9-225a-444b-85dc-9d3fd01b6ed8.png)

まず実行環境を選びます。このときは、PC に Docker と RTX 5070 Ti があり、uv は未導入という状態を踏まえて Dev Container が提案されました。

![参照元 Dockerfile の有無を聞く質問](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3121510/ae48d617-112a-4eed-a050-a0cdd9a66e4f.png)

同じ PC で似た環境をビルドした Dockerfile があるか聞かれたので、以前使っていた CUDA 用の Dockerfile を貼って共通化しました。

![Claude Code と Codex の永続化を聞く質問](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3121510/ac8e4d87-3ada-41cb-b7cd-93ab77490e87.png)

Claude Code や Codex のログイン状態を、コンテナを作り直しても残すかどうかも聞かれます。

ここまでは一連のやり取りの抜粋で、実際にはこの他にも GPU や開発ツール、設定ファイルなどについて何往復かやり取りしています。

追加されたファイルを抜き出すと、次のようになりました。

```text
name-that-llm/
├── .devcontainer/
│   ├── Dockerfile
│   └── devcontainer.json
├── .dockerignore
├── .env
├── .env.example
├── pyproject.toml
└── uv.lock
```

生成された設定では Python 3.12 と CUDA 12.9.2 を使い、依存関係は uv で管理します。今回選んだライブラリは次の通りです。

| 分類 | パッケージ |
|---|---|
| 通常の依存 | torch、transformers、pandas、numpy、scikit-learn |
| 開発用の依存 | pytest、ruff、ipykernel、kaggle |

Kaggle でも、毎回 PyTorch を使うとは限りません。JAX を使うこともあれば、最初はデータを眺めたいだけのこともあります。そこで、初めに入れておきたいものだけを聞き、開発途中でも同じ Skill で追加できるようにしました。

ここまでが、今回 Skill を実行して生成された設定です。

## おわりに

今回は2つの Skill を作成しました。きっかけは、過去のプロジェクトからファイルをコピーして修正する作業を減らしたかったことですが、作っていて一番考えたのは、前のプロジェクトに入っていた設定が、そもそも何のために必要だったのかということでした。似た環境の Dockerfile はキャッシュ再利用のために今でも参照する一方、GPU やコーディングエージェントの要否は用途ごとに見直すようにしています。
