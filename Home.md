Welcome to the HApiSBot wiki!

*-------------------------
* Server side (heroku)
*-------------------------
・url
https://whispering-peak-3830.herokuapp.com/

・ディレクトリ名
~/HAPIS/HApiSAlert/heroku

・ファイル名
 app.py

・更新コマンド
git add .
git commit -m 'commit message'
git push heroku master

or

sh gitpush.sh (上記コマンドをまとめただけ．コミットメッセージが常に'revise')

・あれ？pushしたら反応しなくなったぞ？
heroku logsでログを見よう．多分pythonの構文エラー．

・その他
今のところapp.pyに全て記述しているが，あくまでパラメータの管理しかしていないのでファイルを増やす予定はないっす

*-------------------------
* Client side (raspberry pi)
*-------------------------
・ディレクトリ名
~/HAPIS/HApiSAlert/

・ファイル名
 client.py : mainファイル．suで実行.
 Futaba.py : サーボモータ
 PiCamera.py : カメラモジュールとopencvの連携．基本的なことしか書かない．
 Panorama.py : PiCamera.pyを使ってパノラマ画像撮影．

・実行
 sudo python client.py

・client.pyの構成
一定間隔でherokuにパラメータ要求POSTを送っているだけ．
パラメータに変化があれば，その変化に応じた処理をする．

(編集途中．．．)


