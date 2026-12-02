---
title: "Terraform入門 ─ 3つの状態からplanを理解する"
emoji: "🌐"
type: "tech"
topics: ["terraform", "iac", "インフラ", "ai"]
published: true
---

## Terraformとは何か

Terraformは、インフラのあるべき状態をコードに書き、その構成に合わせてリソースを管理するツールです。こうした管理方法を Infrastructure as Code（IaC）と呼びます。たとえば仮想マシンのサイズを構成ファイルに書くと、TerraformはProviderと呼ばれるプラグインを通じて、現在の設定を読み取り、必要な変更を適用できます。

基本の流れは、`terraform plan` で変更計画を確認し、`terraform apply` で適用することです。構成をGitで管理すると、AIエージェントは既存の定義と変更履歴を手掛かりに変更案を作れます。`plan` の実行結果も使えば、変更が既存のリソースにどう影響するかを調べられます。

障害対応中に実環境の設定を手動で書き換えたら、次の `plan` には何が出るのでしょうか。この記事では、ローカルファイルを使って、Terraformが何を参照して変更を計画するのかを確かめます。

### Terraformで管理できるサービス

どのサービスを管理するかに応じてProviderを選びます。たとえば、仮想マシンを管理するリソースはクラウドごとに異なります。

| クラウド | Provider | 仮想マシンのリソース例 |
| --- | --- | --- |
| AWS | `hashicorp/aws` | `aws_instance`（Amazon EC2） |
| Google Cloud | `hashicorp/google` | `google_compute_instance`（Compute Engine） |
| Microsoft Azure | `hashicorp/azurerm` | `azurerm_linux_virtual_machine`（Azure上のLinux仮想マシン） |

Providerごとにリソースの種類や引数、認証方法が異なります。構成を書き、`plan` で確認して `apply` する流れは共通です。 [AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) · [Google Cloud Provider](https://registry.terraform.io/providers/hashicorp/google/latest/docs) · [AzureRM Provider](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)

ほかにも、Oracle Cloud Infrastructureの `oracle/oci` やDigitalOceanの `digitalocean/digitalocean` があります。クラウド以外では、`integrations/github` を使ってGitHubのリポジトリなども管理できます。 [OCI Provider](https://registry.terraform.io/providers/oracle/oci) · [DigitalOcean Provider](https://registry.terraform.io/providers/digitalocean/digitalocean) · [GitHub Provider](https://registry.terraform.io/providers/integrations/github)

アプリのバックエンドも管理できます。Supabaseは `supabase/supabase` でプロジェクトやブランチの作成、API設定の管理ができます。Firebaseの公式ガイドでは `hashicorp/google-beta` を使い、Google CloudプロジェクトでFirebaseを有効にしたり、Androidアプリを登録したりする例が紹介されています。Terraformで管理できる範囲は、Providerが対応しているリソースや設定によって異なります。 [SupabaseのTerraformガイド](https://supabase.com/docs/guides/deployment/terraform) · [FirebaseのTerraformガイド](https://firebase.google.com/docs/projects/terraform/get-started)

## HCLで構成を書き、.tfvarsで値を渡す

**`.tf` で管理するリソースを定義し、`.tfvars` でその構成が使う設定値を渡します。** たとえば、`.tf` に「ローカルファイルを管理する」と書き、`.tfvars` で「ファイルの内容は `before`」と指定します。

Terraformの `.tf` ファイルでは、HCL（HashiCorp Configuration Language）の構文を使います。ここでは、クラウドアカウントなしで試せる `hashicorp/local` を使い、`example.txt` を管理します。再現する場合は、空の作業ディレクトリに次の `main.tf` を作ってください。

```hcl:main.tf
# この構成で使うProviderとバージョンを指定する
terraform {
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "2.5.3"
    }
  }
}

# ファイルに書き込む文字列を外から受け取る
variable "file_content" {
  type = string
}

resource "local_file" "example" {
  filename = "${path.module}/example.txt"
  # .tfvars で渡した値をファイルの内容に使う
  content = var.file_content
}
```

`resource "local_file" "example"` の `resource` はブロックの種類、`local_file` はリソースの種類、`example` はTerraform内での名前です。この例では、リソースを `local_file.example` というアドレスで識別します。波括弧の中にある `filename` と `content` はリソースに渡す引数です。

`path.module` は、このコードが属するモジュールのディレクトリを表します。この例では `main.tf` と同じディレクトリに `example.txt` が作られます。`#` で始まる行はコメントです。

`variable` ブロックで文字列型の入力 `file_content` を宣言し、`content = var.file_content` で参照します。同じディレクトリに次のファイルを置くと、Terraformは `content` の値を `before` と評価します。

```hcl:terraform.tfvars
# 初回の適用で書き込む内容
file_content = "before"
```

```mermaid
graph TD
    C["main.tf<br/>変数を宣言・参照"]
    V["terraform.tfvars<br/>入力値は before"]
    D["評価後の構成<br/>example.txt の内容は before"]
    C --> D
    V --> D
    style C fill:#DBEAFE,stroke:#2563EB,color:#172554
    style V fill:#E0E7FF,stroke:#4F46E5,color:#1E1B4B
    style D fill:#DCFCE7,stroke:#15803D,color:#14532D
```

構成と値を分けておくと、たとえば開発環境と本番環境で仮想マシンのサイズを変えたいとき、共通の `.tf` を使いながら、値だけを `dev.tfvars` と `prod.tfvars` にまとめられます。構成の複製が減り、環境間でどの設定が違うかもレビューしやすくなります。

`terraform.tfvars` と `*.auto.tfvars` は自動で読み込まれます。任意の名前を付けたファイルは、たとえば `terraform plan -var-file=dev.tfvars` で指定できます。実際にどの環境を管理するかを確認するときは、入力値に加えてProviderの接続先と、使用するStateも確認します。 [入力変数と変数定義ファイル](https://developer.hashicorp.com/terraform/language/values/variables)

`.tfvars` にパスワードやAPIキーを直接書くと、その値はファイルに平文で残ります。機密値を含む `.tfvars` はGitへのコミットやAIチャットへの貼り付けを避けます。環境別ファイルで共有するのはインスタンスサイズなどの非機密の設定にし、機密値はCIのシークレットなどから `TF_VAR_` 環境変数で渡せます。この方法でも、その値を使うリソースによってはStateに記録されるため、Stateにもアクセス制限が必要です。 [入力変数と変数定義ファイル](https://developer.hashicorp.com/terraform/language/values/variables)

### HCL・JSON・YAMLの違い

| 比較項目 | HCL（Terraformの `.tf`） | JSON | YAML |
| --- | --- | --- | --- |
| 主な用途 | Terraformなどのツールの構成を人が記述する | APIやツール間でデータを受け渡す。構成の自動生成にも使える | CIやKubernetesなどの設定を人が記述する |
| 構造の表し方 | `resource` のようなブロックに種類や名前を付け、内部に引数を書く | オブジェクトと配列をネストして表す | マッピングとリストを組み合わせ、一般的な書き方ではインデントで階層を表す |
| キーと階層 | 引数は `名前 = 値`。ブロックの範囲は `{}` で示す | キーはダブルクォートで囲み、`{}`・`[]` とカンマで区切る | 多くのキーは引用符なしで書ける。インデントの位置で値の所属が変わる |
| 変数参照や式 | `var.file_content` や関数呼び出しなどの式を値に書ける | JSON自体には式の評価機能がなく、必要なら読み込むツールが解釈する | YAML自体には式の評価機能がなく、CIなどの式は読み込むツールが解釈する |
| コメント | `#`、`//`、`/* ... */` | 標準JSONでは使えない | `#` |
| Terraformの構成として使う場合 | `.tf` として読み込む | `.tf.json` として読み込む。式はTerraformのJSON構文に従って書く | 構成ファイルとしては直接読み込まない |

**TerraformのHCLでは、引数に変数参照や式を直接書けます。** 先ほどの `content = var.file_content` は入力変数を参照する式です。`filename = "${path.module}/example.txt"` は文字列補間の例で、`${...}` で式の評価結果を文字列に埋め込んでいます。

Terraformがこうした式を評価した結果が、次に見る「構成が求める状態」の一部になります。 [Terraformの構成構文](https://developer.hashicorp.com/terraform/language/syntax/configuration) · [TerraformのJSON構文](https://developer.hashicorp.com/terraform/language/syntax/json) · [JSON仕様](https://www.rfc-editor.org/rfc/rfc8259) · [YAML仕様](https://yaml.org/spec/1.2.2/)

## Stateはインフラ構成の台帳

先ほどの構成を適用して、Terraformが記録した内容を見てみます。初回の `init` ではLocal Providerを取得します。

```bash
terraform init
terraform apply
cat example.txt
terraform state show local_file.example
```

`cat` の結果は `before` です。Stateの表示から、対象のアドレスと属性を抜粋します。

```text
# local_file.example:
resource "local_file" "example" {
    content              = "before"
    filename             = "./example.txt"
}
```

**Stateは、構成に書いたリソースと、実環境の管理対象を結び付ける台帳です。** たとえばEC2のサイズを変えるとき、TerraformはAWS上のどのインスタンスを確認するのでしょうか。

Stateには、Terraform内のアドレス `aws_instance.web` と、AWSが作成時に割り当てたインスタンスIDの対応が残っています。通常の `plan` では、AWS ProviderがそのIDで対象のEC2を読み取ります。Terraformは読み取った設定を構成と照らし合わせ、変更を計画します。 [Terraform Stateの役割](https://developer.hashicorp.com/terraform/language/state/purpose)

仮にコードにインスタンスIDを書けば、その定義がある間は対象を特定できます。では、`aws_instance.web` の定義を消したらどうでしょうか。TerraformはStateに残った対応を使って、以前管理していたEC2を特定できます。そのEC2がまだ存在すれば、次の `plan` で削除を提案します。

Stateには、この対応に加えて、最後に保存したリソースの属性も記録されます。今回の実験では、ローカルバックエンドがその記録を `terraform.tfstate` に保存します。

`.tfvars` の `file_content` は構成を評価するための入力です。一方、`terraform state show` に出てきた `content` は、リソースに記録された属性です。この例では文字列が一致していますが、複数の変数を連結してリソース名に使えば、記録された名前から元の入力の組み合わせを一意に復元できないこともあります。

### Stateには機密情報が含まれることがある

この例ではファイルの中身である `before` がStateに記録されました。同じように、管理するリソースの属性によっては、データベースのパスワードなどがStateに残ることがあります。変数に `sensitive = true` を付けると通常のCLI出力で値が伏せられますが、その値をリソースの属性として使うと、Stateに保存される場合があります。 [Terraformの機密データ管理](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)

実環境の `terraform.tfstate` はアクセスを制限した場所に保管し、GitへのコミットやAIチャットへの貼り付けは避けます。AIに変更計画の読み取りを手伝ってもらうときは、機密情報を取り除いたうえで、確認に必要な差分だけを共有します。

### 3つの状態を区別する

試しに、Terraformを介さずにファイルを削除し、入力値を `after` に変えます。

```bash
rm example.txt
printf '%s\n' 'file_content = "after"' > terraform.tfvars
```

この時点で、3つの状態は次のように分かれます。Recorded Stateは、この記事で台帳の記録を指すために使う呼び方です。

| 状態 | 何を指すか | 今回の例 |
| --- | --- | --- |
| Desired State | 入力値を使って評価した構成が求める状態 | 内容が `after` のファイルがある |
| Recorded State | Stateに残っている記録 | 内容が `before` のファイルがある |
| Actual State | Providerが観測する実環境 | ファイルがない |

台帳に残る属性値は、Terraformが最後にStateを保存した時点のスナップショットです。ファイルを手動で消しても、その記録には `before` の内容が残ります。このように、Terraformの外で変更が起きて記録と実環境がずれることを、ドリフトと呼びます。

図の線は、それぞれの `plan` で何と何の差を見るかを示します。この時点では、実環境への変更もStateの更新も計画の段階です。

```mermaid
graph TD
    R["Recorded State<br/>台帳の記録"]
    A["Actual State<br/>実環境"]
    D["Desired State<br/>構成が求める状態"]
    A ---|"-refresh-only"| R
    A ---|"通常の plan"| D
    R ---|"-refresh=false"| D
    style R fill:#FEF3C7,stroke:#B45309,color:#451A03
    style A fill:#DBEAFE,stroke:#2563EB,color:#172554
    style D fill:#DCFCE7,stroke:#15803D,color:#14532D
```

## 3つのplanを比べる

同じディレクトリで、次のコマンドを順番に実行します。出力はTerraform v1.17.2とLocal Provider v2.5.3で検証した結果の抜粋です。`…` は省略した行を示します。

```bash
terraform plan
terraform plan -refresh=false
terraform plan -refresh-only
```

### 通常のplanは実環境を確認してから計画する

Terraformは台帳を手掛かりにProviderを通じて実環境を確認し、その結果をメモリ上のStateに反映します。この更新後のStateを基に、構成を満たすために必要な変更を計画します。ファイルが存在しないと分かったので、今回の計画は `after` を内容とするファイルの**作成**です。

```text
  # local_file.example will be created
  + resource "local_file" "example" {
      + content              = "after"
      …
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

### -refresh=falseは台帳の記録を基準にする

`-refresh=false` は通常モードのオプションで、管理対象の実環境を読み直す処理を省きます。台帳には `before` のファイルが残っているので、Local Providerは内容を `after` に変えるための**置換**を計画します。

```text
  # local_file.example must be replaced
-/+ resource "local_file" "example" {
      ~ content              = "before" -> "after" # forces replacement
      …
    }

Plan: 1 to add, 0 to change, 1 to destroy.
```

集計には作成と削除が1件ずつあります。対象の行に戻ると、`-/+` は同じアドレスのリソースを削除してから作り直すことを表し、`# forces replacement` はどの変更が置換を引き起こしたかを示しています。

### -refresh-onlyは台帳を実環境に合わせる計画を作る

`-refresh-only` は、Stateとルートモジュールの出力値をProviderの観測結果に合わせるモードです。今回は外部で削除されたファイルについて、台帳から登録を取り除く計画になります。

```text
Note: Objects have changed outside of Terraform

  # local_file.example has been deleted
```

この `has been deleted` は、すでに起きた削除の通知です。計画を適用したときに変わるのは台帳です。3つの `plan` の前後で `terraform.tfstate` を比較すると、いずれもファイルの内容は同一でした。

続けて `terraform apply -refresh-only` を実行すると、`terraform state list` から `local_file.example` が消えます。構成には引き続き `after` のファイルが必要だと書かれているので、次の通常の `plan` はファイルの作成を提案します。障害対応で行った手動変更を今後も維持したいなら、Stateに反映する操作とは別に、構成にもその意図を反映します。 [計画モードとオプション](https://developer.hashicorp.com/terraform/cli/commands/plan) · [Refresh-onlyのチュートリアル](https://developer.hashicorp.com/terraform/tutorials/state/refresh)

## AIエージェントの変更案をplanで確認する

Stateに `local_file.example` が登録されているとき、AIエージェントが構成上の名前を `example` から `message` に変えたとします。ファイル名や内容が同じでも、Terraformは台帳にある旧アドレスのリソースを削除し、新アドレスにリソースを作成する計画を立てることがあります。同じ実体を引き継ぐには、`resource` ブロックの改名とあわせて `moved` ブロックを書きます。 [Terraformのリファクタリング](https://developer.hashicorp.com/terraform/language/modules/develop/refactoring)

```hcl
# 同じ管理対象を新しいリソースアドレスに引き継ぐ
moved {
  from = local_file.example
  to   = local_file.message
}
```

実環境を変更できるAIエージェントに作業を任せると、意図の取り違えがそのまま適用まで進む可能性があります。適用の前に、人が計画を依頼内容と照らし合わせます。

- 使用した `.tfvars`、Providerの接続先、使用するStateは、意図した環境のものか。
- どのリソースが作成・更新・削除・置換されるか。その操作は依頼の範囲に収まっているか。
- ドリフトが見つかった場合、手動変更を維持したいのか、構成に合わせて戻したいのか。

レビューした計画を適用する場合は、計画を保存して内容を表示し、確認後にそのファイルを指定します。必要な `-var-file` は計画を作るときに指定します。 [Terraform applyの仕様](https://developer.hashicorp.com/terraform/cli/commands/apply)

```bash
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

保存した `tfplan` にも、画面上では伏せられていた機密値が含まれることがあります。ファイル自体はStateと同様にアクセスを制限して扱います。 [Terraform planの仕様](https://developer.hashicorp.com/terraform/cli/commands/plan)

### 参考：CIでplanとapplyを分ける

チームで運用するなら、たとえばGitHub Actionsで次のように構成できます。

```mermaid
graph TD
    P["PRで検証・レビュー"]
    M["マージ後に plan を保存"]
    R["担当者が plan を承認"]
    A["CIが承認済みの plan を適用"]
    P --> M --> R --> A
    style P fill:#DBEAFE,stroke:#2563EB,color:#172554
    style M fill:#DBEAFE,stroke:#2563EB,color:#172554
    style R fill:#FEF3C7,stroke:#B45309,color:#451A03
    style A fill:#DCFCE7,stroke:#15803D,color:#14532D
```

| 段階 | CIとレビュアーが行うこと |
| --- | --- |
| PR | CIで `terraform fmt -check` を実行し、初期化後に `terraform validate` で構成を検証する。クラウドへの認証が必要な `plan` は、信頼できる変更に対して実行する。 |
| マージ後 | マージ済みのコミットから `terraform plan -out=tfplan` を実行し、適用する計画を作る。 |
| 本番適用 | 担当者がマージ後の計画を確認・承認し、CIがその `tfplan` を使って適用する。Stateの更新などで計画が古くなった場合は、計画を作り直して再確認する。 |

CIの各実行から同じ台帳を参照できるよう、Stateはアクセス制限とロックに対応するリモートバックエンドに置き、開発と本番で分けます。保存した計画は閲覧できる人を絞り、公開のPRコメントには貼り付けません。AIにPRの作成を任せる場合も、本番への適用は承認後のCIジョブに限定できます。 [Terraformを自動化環境で実行する](https://developer.hashicorp.com/terraform/tutorials/automation/automate-terraform)

## まとめ

以前、AIに実装を任せるとき、正しく作業できる前提を整えることについて書きました。Terraformで変更案を任せるときも、対象環境と変更の意図を先に共有しておくと、適用前に `plan` をどの基準で確認するかが明確になります。手動変更を残すのか、構成に合わせて戻すのか。その判断には、構成、台帳、実環境のうち、どこに差があり、適用すると何が変わるのかを読み取ることが欠かせません。 [最近、コードを真面目に読まなくなった](https://zenn.dev/hiromoo/articles/reading-less-preparing-more)
