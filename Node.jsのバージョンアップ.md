```
hashimotonoriaki@MacBook-Pro-3 next-calender-project % npm run dev
npm does not support Node.js v15.4.0
You should probably upgrade to a newer version of node as we
can't make any promises that npm will work with this version.
You can find the latest version at https://nodejs.org/

> next-calender-project@0.1.0 dev
> next dev

You are using Node.js 15.4.0. For Next.js, Node.js version >= v18.17.0 is required.
```

# Node.jsのダウンロード
https://nodejs.org/en/download/package-manager

### 対処法
```
nvm use 22
```
22は最新版

```
node -v
```
インストールされているバージョン確認
```
nvm ls
```
#### 対処法 1.Node.jsのバージョンアップ手順
nvmのインストール
nvm (Node Version Manager)を使用して、簡単にNode.jsのバージョンを管理できます。まだnvmをインストールしていない場合は、以下のコマンドを実行してインストールします。
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
```
インストールが完了したら、以下のコマンドを実行してnvmを有効にします。
```
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
```
### 2.Node.jsの最新バージョンのインストール
nvmを使用して、Node.jsの最新のLTSバージョン（Long Term Support）をインストール。
```
nvm install --lts
```
### 3.使用するNode.jsのバージョンを設定
インストールした最新のLTSバージョンを使用するように設定します。
```
nvm use --lts
```
#### 4.Node.jsとnpmのバージョン確認
```
node -v
npm -v
```

#### Next.jsプロジェクトの再起動
```
npm install
```
サーバー起動
```
npm run dev
```

# 根本的な原因はこれ

```
(base) hashimotonoriaki@MacBook-Pro-3 nextjs-calendar-project % 
which -a node
/Users/hashimotonoriaki/.nodenv/shims/node
/Users/hashimotonoriaki/.volta/bin/node
/Users/hashimotonoriaki/.nodenv/shims/node
/Users/hashimotonoriaki/.nodenv/shims/node
/Users/hashimotonoriaki/.volta/bin/node
/Users/hashimotonoriaki/.nvm/versions/node/v20.15.0/bin/node
/Users/hashimotonoriaki/.nodenv/shims/node
#上が原因
(base) hashimotonoriaki@MacBook-Pro-3 nextjs-calendar-project % 
rm -rf ~/.nodenv
(base) hashimotonoriaki@MacBook-Pro-3 nextjs-calendar-project % 
rm -rf ~/.volta 
(base) hashimotonoriaki@MacBook-Pro-3 nextjs-calendar-project % 
source ~/.zshrc 
(base) hashimotonoriaki@MacBook-Pro-3 nextjs-calendar-project % 
rm -rf ~/.nodenv/shims
(base) hashimotonoriaki@MacBook-Pro-3 nextjs-calendar-project % 
which -a node
```


