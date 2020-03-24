## サーバー

### 環境
- Ubuntu 16.04
- ruby 2.4.1p111
- Rails 4.2.9

### サーバー側でやったこと
- deployユーザー追加
```
$ adduser deploy
```
- SSH設定変更
```
$ vi /etc/ssh/sshd_config
PermitRootLogin no # prevent root login
Port 2123 # change port number
$ /etc/init.d/ssh restart # restart ssh daemon
```
- 接続確認（ローカル）
```
$ ssh -p 2123 deploy@awesome.server.ip.address
```
- deployユーザーをsuderにする
```
$ visudo
deploy   ALL=NOPASSWD: ALL
```
- apt-get update & apt-get upgrade
```
$ sudo apt-get update
$ sudo apt-get upgrade
```
- Nginxインストール
```
$ sudo apt-get install curl git-core nginx -y
$ /etc/init.d/nginx status # ckeck activation
$ sudo cp -p /etc/nginx/nginx.conf /etc/nginx/nginx.conf.cpy # copy config file
```
- Nginx設定（/etc/nginx/sites-available/default）
```
upstream puma {
  server unix:///var/www/rails/cap-rails/shared/tmp/sockets/cap-rails-puma.sock;
}

server {
  listen 80 default_server deferred;

  root /var/www/rails/cap-rails/current/public;

  access_log /var/www/rails/cap-rails/current/log/nginx.access.log;
  error_log /var/www/rails/cap-rails/current/log/nginx.error.log info;

  location ^~ /assets/ {
    gzip_static on;
    expires max;
    add_header Cache-Control public;
  }

  try_files $uri/index.html $uri @puma;
  location @puma {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $http_host;
    proxy_redirect off;

    proxy_pass http://puma;
  }

  error_page 500 502 503 504 /500.html;
  client_max_body_size 10M;
  keepalive_timeout 10;
}
```

- GPG鍵インストール
```
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
```
- RVMインストール＆必要パッケージインストール
```
$ curl -sSL https://get.rvm.io | bash -s stable # plz relogin afeter install for loading .bashrc
$ rvm requirements
```
- デプロイ先のディレクトリを追加
```
# /var/www
$ sudo mkdir rails
$ sudo chown deploy:deploy rails
```
- Bundlerインストール
```
$ rvm gemset create cap-rails
$ rvm gemset use cap-rails
$ gem install bundler
```
- Monitインストール
```
$ sudo apt-get install -y monit
```
- Monitの設定を追加
```
$ sudo vi /etc/monit/monitrc

set httpd port 2812 and
    use address localhost  # only accept connection from localhost
    allow localhost        # allow localhost to connect to the server and
    allow admin:monit      # require user 'admin' with password 'monit'
```

- Postgreslインストール
```
$ sudo apt-get install postgresql postgresql-contrib libpq-dev
```

- Postgresql設定（/etc/postgresql/9.5/main/pg_hba.conf）
```
local   all             postgres                                md5
```

- Postgresqlユーザーを追加
```
$ sudo su - postgres
$ psql
postgres=# create role AWESOME_USER with createdb login password 'AWESOME_PW';
postgres=# \q
$ psql -U AWESOME_USER -h localhost -d cap_rails_production # access test
```

- データベースを作成
```
$ sudo su - postgres
$ psql
postgres=# create database cap_rails_production owner AWESOME_USER;
```

### クライアント側でやったこと
- railsアプリ作成
```
$ rails new cap-rails
```
- Gemfile変更 [a8abd44](https://github.com/guppy0356/cap-rails/commit/a8abd4461dd47a508478441251545b94a926044a)
``` ruby
group :development do
  gem "capistrano", "~> 3.9", require: false
  gem 'capistrano-rvm', require: false
  gem 'capistrano-rails', require: false
  gem 'capistrano-bundler', require: false
  gem 'capistrano3-puma', require: false
end
gem 'puma'
```
- capistrano設定 [8f6be53](https://github.com/guppy0356/cap-rails/commit/8f6be53129d54eaf7dd3cee12113fdc9d8de98b6)
- Capfile [5119ff3](https://github.com/guppy0356/cap-rails/commit/5119ff357717c3f64e9bad0aa888264fd7c668e7), [3fc3fec](https://github.com/guppy0356/cap-rails/commit/3fc3fec)
- config/deploy.rb [347699c](https://github.com/guppy0356/cap-rails/commit/347699c), [fcbb8d6](https://github.com/guppy0356/cap-rails/commit/fcbb8d6), [753f3df](https://github.com/guppy0356/cap-rails/commit/753f3df), [7cde083](https://github.com/guppy0356/cap-rails/commit/7cde083)
- therubyracerをインストール [cf3a343](https://github.com/guppy0356/cap-rails/commit/cf3a343)
- secret_key_baseの設定（config/secrets.yml)

### 参考にしたサイト
- [Deploying a Rails App on Ubuntu 14.04 with Capistrano, Nginx, and Puma](https://www.digitalocean.com/community/tutorials/deploying-a-rails-app-on-ubuntu-14-04-with-capistrano-nginx-and-puma)
- [Capistrano 3.x で GitHub（プライベートリポジトリ）からソースコードを取得する3種類の方法について](http://qiita.com/ryshinoz/items/cc3a526c92bf79d3bfe3#http-authentication)
- [CapistranoがセットするCapfileやdeploy.rbで使える変数](http://blog.44uk.net/2012/04/06/capistrano-variables/)

https://github.com/capistrano/rails/blob/master/lib/capistrano/tasks/assets.rake#L21
http://capistranorb.com/documentation/getting-started/flow/