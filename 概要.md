
## 全体像
ローカル環境でNode.jsでクライアントとホストのサーバーを立てる。ホスト側はデータベースと連携する。クライアントからデータを送信してCRUD操作を行う。クライアント画面は簡易的なtodoアプリみたいな感じ。

【イメージキャプチャ】

![メイン画面](https://github.com/t-shiratori/todoApp/wiki/images/mainpage.jpg)

![編集画面](https://github.com/t-shiratori/todoApp/wiki/images/editpage.jpg)


## 構成
### クライアント側
◼︎技術
* Node.js
* gulp（タスクランナー）
* AngularJS（フレームワーク）
* cssはBootstrapを少し使用

◼︎主な機能
* タスクの入力（タイトル、本文）
* タスク一覧表示
* 追加済みタスクの編集画面
* タスクの総数表示

### ホスト側
◼︎技術
* Node.js
* Expressフレームワーク
* MongoDB

◼︎主な機能
* REST
* CRUD

