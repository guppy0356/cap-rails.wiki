## サーバー

### 環境
- Ubuntu 16.04
- ruby 2.4.1p111
- Rails 4.2.9

### サーバー側でやったこと
1. deployユーザー追加
```bash
$ adduser deploy
```
1. SSH設定変更
```bash
$ vi /etc/ssh/sshd_config
PermitRootLogin no # prevent root login
Port 22 -> 2123 # change port number
$ /etc/init.d/ssh restart
```
1. 接続確認（ローカル）
```bash
$ ssh -p 2123 deploy@awesome.server.ip.address
```
1. deployユーザーをsuderにする
```bash
$ visudo
deploy   ALL=NOPASSWD: ALL
```
1. apt-get update & apt-get upgrade
```
$ sudo apt-get update
$ sudo apt-get upgrade
```
1. cURL、git、Nginxインストール
```
sudo apt-get install curl git-core nginx -y
```

### クライアント側でやったこと
1. railsアプリ作成
```
$ rails new cap-rails
```
1. Gemfile変更 [a8abd44](https://github.com/guppy0356/cap-rails/commit/a8abd4461dd47a508478441251545b94a926044a)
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
1. capistrano設定 [8f6be53](https://github.com/guppy0356/cap-rails/commit/8f6be53129d54eaf7dd3cee12113fdc9d8de98b6),
  1. Capfile [5119ff3](https://github.com/guppy0356/cap-rails/commit/5119ff357717c3f64e9bad0aa888264fd7c668e7)
  ```ruby
  require 'capistrano/rails'
  require 'capistrano/bundler'
  require 'capistrano/rvm'
  require 'capistrano/puma'
  ```

### 参考にしたサイト
1. [Deploying a Rails App on Ubuntu 14.04 with Capistrano, Nginx, and Puma](https://www.digitalocean.com/community/tutorials/deploying-a-rails-app-on-ubuntu-14-04-with-capistrano-nginx-and-puma)
