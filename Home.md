# まずはDcokerをインストール
下記サイトにアクセスしてDockerをインストール

https://hub.docker.com/editions/community/docker-ce-desktop-mac

インストーラーの指示通りに進めば良い
インズトールが終了したら下記コマンドを実行
'''
docker version
'''
バージョンが表示されれば成功

# git cloneする

自分がプロジェクトを開始したいディレクトリに移動して下記コマンドを実行
'''
git clone https://github.com/1n2a3o4y5a/team_dev
'''
プロジェクトのディテクトリが展開されていれば成功

# DockerコンテナをBuildする
下記コマンドを実行する
'''
docker-compose run --build
docker-compose up -d
'''

# vueプロジェクトをブラウザで表示する
frontendディレクトリに移動して下記コマンドを実装する
'''
npm run serve
'''
下記のように表示されれば成功
表示されているURLにアクセス
'''
 DONE  Compiled successfully in 157ms                                                                                       


  App running at:
  - Local:   http://localhost:8080/ 
  - Network: http://192.168.2.101:8080/
'''

# Djangoをブラウザで表示

バックエンドの方はコンテナを開始したらrunserverされるように設定されているので下記URLにアクセスして表示されれば成功
http://localhost:8000/ 
