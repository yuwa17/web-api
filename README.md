# 実行手順

## 0. 事前準備
・ディレクトリの作成・カレントディレクトリに設定（今回は「web-api」というフォルダを作成）
```
$ mkdir web-api
$ cd web-api
```

・server.jsファイル作成<br>
VScodeでweb-apiフォルダを開き、server.jsファイルを作成（内容は割愛）

・package.jsonの作成
```
$ npm init -y
```

・Expressインストール
```
$ npm install express
```

## 1. サーバー起動
```
$ node server.js
```

## 2. テスト
```
$ curl http://localhost:3000/api/ping
```
以下応答
```
{"pong":true}
```

** サーバーを起動すると同じターミナルでコマンドの入力ができないので、新しいターミナルを開いてテストコマンドを実行する
