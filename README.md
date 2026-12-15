## 🌐 ミラー版TurboWarpを自分でホストする方法（日本語解説）

このリポジトリは、[TurboWarp/scratch-gui](https://github.com/TurboWarp/scratch-gui) を取得してビルドし、ミラーサイトとして公開するためのものです。公開先は **GitHub Pages** と **Cloudflare Pages** から選べます。どちらも毎週自動で最新版に更新されます。

---

### ✅ 必要なもの

| 公開先 | 必要なもの | 公開URL |
|---|---|---|
| GitHub Pages | GitHubアカウント | `https://あなたのユーザー名.github.io/TurboWarp/` |
| Cloudflare Pages | GitHubアカウント、Cloudflareアカウント | `https://プロジェクト名.pages.dev` |

---

### 🍴 共通の準備：このリポジトリを Fork（コピー）

1. 画面右上の **「Fork」** ボタンをクリックして、自分のGitHubアカウントにこのリポジトリをコピーします。
2. GitHub Pagesで公開する場合は、リポジトリ名（例: `TurboWarp`）がそのまま公開URLのパスになります。

Forkしたら、使いたい公開先の手順に進んでください。

---

## 🚀 方法A：GitHub Pages で公開する

### ① GitHub Pages の設定

1. 自分のリポジトリページで、上部メニューの **「Settings」** をクリック
2. 左メニューから **「Pages」** を選択
3. 「Source（ソース）」を **`GitHub Actions`** に設定します

### ② GitHub Actions を有効にして、最初の公開を実行する

1. 上部の **「Actions」** タブをクリック
2. **「Enable Actions（アクションを有効にする）」** を押す
3. 一覧から **「Deploy to GitHub Pages」** をクリック
4. **「Enable workflow」** をクリック
5. 右上の **「Run workflow」** を押し、ブランチ `main` を選んで実行

5の実行を省くと、次の自動更新（毎週火曜）まで公開されません。

### ③ 公開を確認する

- 実行の進み具合は「Actions」タブで確認できます
- 完了したのち **Settings > Pages** を開くと、**「Your site is live at...」** というリンクが表示されます
- クリックすると、自分のTurboWarp ミラーサイトが開きます

---

## ☁️ 方法B：Cloudflare Pages で公開する

ビルドと公開はCloudflare側で行います。毎週の自動更新は、GitHub ActionsがCloudflareの「デプロイフック」を呼び出して実現します。

### ① Pages プロジェクトを作る

1. [Cloudflareのダッシュボード](https://dash.cloudflare.com/) で **「Workers & Pages」** を開く
2. **「Create application」** → **「Pages」** タブ → **「Import an existing Git repository」** を選ぶ
3. GitHubアカウントを連携し、Forkしたリポジトリを選んで **「Begin setup」** をクリック
4. 「Set up builds and deployments」に、次のとおり入力します

| 項目 | 値 |
|---|---|
| Project name | 好きな名前（`プロジェクト名.pages.dev` の部分になります） |
| Production branch | `main` |
| Framework preset | 選択しない（None のまま） |
| Build command | `bash build.sh` |
| Build output directory | `scratch-gui/build` |
| Root directory | 空欄のまま |

5. **「Save and Deploy」** をクリックすると、最初のビルドが始まります
6. 完了すると、`https://プロジェクト名.pages.dev` でミラーサイトが開きます

ビルドについて、補足です。

- `build.sh` には実行権限が付いていないため、Build command は `./build.sh` ではなく `bash build.sh` と書きます
- Node.js のバージョンは、リポジトリの `.node-version`（22）が使われます
- `build.sh` の最後に実行される `patch.py` は、Pythonの標準機能だけで動きます。追加の設定は要りません

画面の表記は、Cloudflare側の更新で変わることがあります。

### ② 毎週の自動更新を設定する

Cloudflare Pagesは、`main` にコミットがあったときに自動でビルドします。コミットがなくても毎週更新するには、デプロイフックを使います。

**Cloudflare側：デプロイフックを作る**

1. 作成したPagesプロジェクトを開き、**「Settings」** > **「Builds」** で **「Add deploy hook」** をクリック
2. 名前（例: `weekly`）を入力し、**「Branch to build」** に `main` を選んで作成
3. 表示されたURLをコピーします

**GitHub側：URLをシークレットに登録する**

1. Forkしたリポジトリの **「Settings」** > **「Secrets and variables」** > **「Actions」** を開く
2. **「New repository secret」** をクリック
3. Name に `CF_DEPLOY_HOOK`、Secret にコピーしたURLを貼り付けて保存

**動作を確認する**

1. 「Actions」タブで **「Trigger Cloudflare Pages build」** を選ぶ（「Enable workflow」が表示されたら先にクリック）
2. 右上の **「Run workflow」** を押す
3. Cloudflareのプロジェクトの **「Deployments」** に、新しいデプロイが追加されれば成功です

---

## 🔄 更新について

- 2つのワークフローは、どちらも **毎週火曜 18:52（UTC）** に自動実行されます。日本時間では水曜 3:52 です。GitHubの混雑時は、開始が遅れることがあります
  - GitHub Pages：`Deploy to GitHub Pages` が、最新の TurboWarp を取得してビルドし、公開します。`main` へのpushでも実行されます
  - Cloudflare Pages：`Trigger Cloudflare Pages build` がデプロイフックを呼び出し、Cloudflareがビルドして公開します
- 手動で更新したい場合：

  1. 「Actions」タブに行く
  2. 更新したいワークフロー（`Deploy to GitHub Pages` または `Trigger Cloudflare Pages build`）を選ぶ
  3. 右上の「Run workflow」ボタンをクリック
  4. ブランチ `main` を選んで実行

---

## ⚠️ 注意

- **片方の公開先だけを使う場合は、使わない方のワークフローを無効にしてください。**
  - GitHub Pagesだけ使う場合：`Trigger Cloudflare Pages build` を無効にします。`CF_DEPLOY_HOOK` が未設定のままでは、毎週失敗します
  - Cloudflare Pagesだけ使う場合：`Deploy to GitHub Pages` を無効にします。GitHub Pagesの設定をしていないと、公開の段階で失敗します
  - 無効にするには、「Actions」タブで該当のワークフローを選び、右上の「…」から **「Disable workflow」** をクリックします
- GitHubは、公開リポジトリに60日間動きがないと、定期実行を自動で止めることがあります。止まった場合は、「Actions」タブで該当のワークフローを開き、**「Enable workflow」** をクリックしてください
- デプロイフックのURLを知っていれば、誰でもビルドを起動できます。READMEやコードに書かず、`CF_DEPLOY_HOOK` のシークレットだけに登録してください

---

### 📄 ライセンスについて

- ミラー用スクリプト：**MIT License**
- 生成されるウェブサイト：**GPL 3.0 License**

詳しくは `LICENSE` ファイルをご確認ください。

---

### 💡 補足

- このミラーを利用すれば、学校などでTurboWarp本体がブロックされている環境でも、自分のドメインでアクセスできるようになる場合があります。
- 生成されるサイトには `robots.txt`（全ページ拒否）と `noindex` が設定されるため、検索エンジンには表示されません。

---
