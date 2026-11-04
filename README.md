# 習慣トラッカー(PWA版)

## 構成
- index.html … アプリ本体
- manifest.json … インストール用の設定
- sw.js … オフライン対応(Service Worker)
- icons/ … アイコン

## GitHub Pagesで公開する手順
1. GitHubで新しいリポジトリを作成する(Public)
2. このフォルダの中身をすべてアップロードする(index.html がリポジトリの一番上の階層に来るように)
3. Settings → Pages → Branch を main / (root) にして Save
4. 数分後に https://ユーザー名.github.io/リポジトリ名/ で開けるようになる

## Androidにインストールする
1. Chromeで上のURLを開く
2. メニュー(︙)→「アプリをインストール」または「ホーム画面に追加」
3. ホーム画面のアイコンから全画面で起動できる

## 補足
- PWAはHTTPS上でのみ動作します(ファイルを直接開く方法では動きません)。
- データは端末のブラウザ内(localStorage)に保存されます。端末間の同期はなく、ブラウザのサイトデータを消すと記録も消えます。
- 更新するときはファイルを差し替えます。反映されにくい場合は sw.js の CACHE 名(habit-v1)を habit-v2 のように変えてください。
