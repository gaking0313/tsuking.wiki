# サーバーアプリ

## 環境
* JDK1.8
* Maven
* Spring Boot
* Spring Social Twitter
        * org.springframework.social.twitter.api

## 機能一覧
1. 認可機能
2. フォロワー一覧取得機能
3. リツイートユーザー一覧取得機能
4. ダイレクトメッセージユーザー一覧取得機能

## 機能要件
### 1. 認可機能
* Twitterアカウントにアプリを認可させる

### 2. フォロワー一覧取得機能
* 認証アカウントのフォロワー一覧を取得する。
        * Twitter#FriendOperations()
        * FriendOperations#getFollowers()

### 3. リツイートユーザー一覧取得機能
* 認証アカウントのツイートをリツイートしているアカウントの一覧を取得する。
        * Twitter#TimelineOperations()
        * TimelineOperations#getRetweetsOfMe(int page, int pageSize)
        * Tweet#getFromUser() or Tweet#getUser()

### 4. ダイレクトメッセージユーザー一覧取得機能
*  認証アカウントのとDMのやり取りがあるアカウントの一覧を取得する

## 画面
1. トップ画面(各機能へのボタン？)


* 各画面表示時に未認可の場合/connect/twitterにリダイレクト？

## メモ
* 参考：https://spring.io/guides/gs/accessing-twitter/
* Twitterインターフェースから各機能を利用
* ConnectionRepositoryでTwitterアカウントへの接続を管理

# その他
1. 動作環境
* Heroku
* API keyなどは環境変数に設定

2. ソースコード管理
github

3. 処理結果の出力
csvでブラウザからダウンロードする