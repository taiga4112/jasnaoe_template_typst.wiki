このテンプレートは，2024年秋季以降の日本船舶海洋工学会の講演会論文作成を想定して，[Typst](https://typst.app)で作成しています．

もちろん♡非公式♡のテンプレートですので，ご使用の際は自己責任でお願いします．

このテンプレートを使ったPDFファイルの仕上がりは，[GitHub PagesのPDFファイル](https://taiga4112.github.io/jasnaoe_template_typst/main.pdf)をご確認ください．

> **注意**
>
> 2024年秋季講演会から[講演論文のテンプレートが大幅に変更]("https://www.jasnaoe.or.jp/lecture/2024aut/thesis.html?id=yoryo")されました．
>
> 具体的には，論文タイトル，著者情報，キーワード，要旨は講演論文投稿システムで別に作成し，本文のみを記載したファイルを講演論文投稿システムに投稿することで，システム側でマージして完成するようになりました．
>
> そのため，このテンプレートは，2024年秋季講演会から変更されたフォーマットに沿って，本文情報のみを記載することを想定しています。論文タイトル，著者情報，キーワード，要旨はこのテンプレートでは記載することを想定していません．


> [!TIP]
> 現時点で、用意しているフォーマットはTypstのバージョンが`0.13.1`以降のみに対応しています。
> 
> 以下のコマンドでTypstのバージョンを確認し、必要に応じて更新してください。
> ```bash
> typst --version
> ```

# 使用方法

## 0. 執筆のためのPC環境設定

執筆のための環境設定サンプルは[こちら](https://github.com/taiga4112/jasnaoe_template_typst/wiki/%E7%92%B0%E5%A2%83%E8%A8%AD%E5%AE%9A)。

## 1. ファイルを準備する

### GitHubアカウントを持っていない方

[トップページ](https://github.com/taiga4112/jasnaoe_template_typst)の `<>Code▼` から `Download ZIP` し，ZIPファイルを解凍して使用してください．

### GitHubアカウントを持っている方

[トップページ](https://github.com/taiga4112/jasnaoe_template_typst)から`use this template` で．自分用のレポジトリを生成してください

おそらく特別な理由がない限り、privateレポジトリを作成すると思います。

このテンプレートはデフォルトでGitHub ActionによってソースをコンパイルしPDFを作成してGitHub Pagesでローンチする設定になっています。
(テンプレートから生成した時点では追加の設定が必要なのでGitHub Actionは失敗します)

ただし、GitHub Pagesはpublicレポジトリまたは、privateレポジトリの場合はGitHub Proアカウント以上のライセンスが必要になります。

以下、2つのアクションを提案しますので、どちらかを選択してください。

#### GitHub Pagesで自動的にローンチする(publicレポジトリまたはProプラン以上はこちら推奨)

- SettingsからPagesを開き、GitHub PagesのBuild and deploymentのsourceをGitHub Actionsにしてください

#### GitHub Actionsを削除する(privateレポジトリかつFreeプランの場合はこちらのみ)

例えば、以下のコマンドでレポジトリをクローンします。(HTTPSやSSHなどやり方は様々あります)

```sh
gh repo clone <your-github-accout-name>/<your-repository-name>
```

その後、以下のコマンドでmainブランチからGitHub Actionを削除します

```sh
git rm .github/workflows/gh-pages.yml
git commit -m "remove gh-pages workflow"
git push origin main
```

## 2. README.mdを編集する

README.mdの情報を現時点でわかる範囲で書いておきます。
後からこのレポジトリはなんだっけ？とならないように、いつのものでタイトルは何で共著者は誰で...という情報を記載するのを強くオススメします。

GitHub上で自分のレポジトリを作成した場合には、pushも忘れずにしておきましょう

## 3. 必要に応じて共著者とレポジトリを共有する

## 4. 編集&コンパイルでpdfを作成する

編集するファイルはcontents.typです。
また、共著者間のやり取りでは、申し込みに必要な論文タイトルやAbstractなどの情報も必要だと思います。
info.yamlにそれらの情報を書き込んでおくと良いです。

> [!TIP]
> JASNAOEのテンプレートから逸脱してしまいますが、info.yamlの
> ```cover: false```
> を
> ```cover: true```
> にすると、コンパイル時に論文タイトルや著者の情報が含まれた表紙が付与されます。
> 共著者との共有に使用すると良いかもしれません。

### コンソールでコンパイルをする場合 (推奨)

以下のコマンドを実行することでファイルの変更時に自動でコンパイルを行ってpdfファイルを生成してくれます。コンパイルが失敗する場合はエラーメッセージが表示されるので、該当の場所を修正しましょう。

```sh
typst watch main.typ main.pdf
```

詳しくは、[公式サイト](https://github.com/typst/typst?tab=readme-ov-file#usage)を参照ください．

---

# 執筆で困ったら？

まずは[公式サイト](https://typst.app/docs/)で解決策を探してみましょう。

また、[Issues](https://github.com/taiga4112/jasnaoe_template_typst/issues?q=is%3Aissue)を見ると何か関連する問い合わせと解決策があるかもしれません。

自分で解決できなそうだったら、New Issueで困っていることを投稿してみましょう。