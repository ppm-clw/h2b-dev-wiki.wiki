## Webサーバ・APサーバ（Nginx+Gunicorn）
http://blog.shun-ichiro.com/howto/nginx-gunicorn-supervisor-flask/
https://qiita.com/teitei_tk/items/b223eeef1286a9fd7486

### 前提情報
* アプリディレクトリ：/var/www/apps/sample
* 80番ポートを開けること(8080は内部連携ポートのため開けなくてOK)

### 1. python、pyenv, flaskインストール

```sh
pip install Flask
```

### 2. Nginx　（Webサーバ）

#### Nginxをインストール
yumからインストールをする。  
/etc/nginxがHOMEディレクトリになる。    
```
yum install nginx
```

#### Nginx設定
* /etc/nginx/conf.d/sample.conf
```sh
# nginx-unicorn connection
upstream my_app_server{
 server unix:/tmp/gunicorn_my_app.sock fail_timeout=0;
}

# server setting
server {
  server_name localhost;
  listen 80;
  charset utf-8;
  client_max_body_size 75M;
  error_log /var/log/nginx/error.log;
  access_log /var/log/nginx/access.log;

  location / {
     try_files $uri @my_app;
     break;
        }

  location @my_app {
  proxy_set_header Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_redirect off;
  proxy_pass http://my_app_server;
         }
}
```
このままだと、conf.d/default.confにアクセスが入るため、default.confは簡易的に無効にする。  
```sh
cd /etc/nginx/conf.d
mv default.conf default.conf_
```

#### Nginxの起動
```
/etc/init.d/nginx restart
```
http://<IPアドレス>/にアクセスしてNginxページが表示されれば成功。

##### 参考：site-enabledを有効にする方法
お作法では、site-enabledディレクトリを作成してconfファイルを格納する。  
その場合は、nginx.confのincludeを追加する必要あり↓  
http://wat-aro.hatenablog.com/entry/2016/03/10/130542  
今回は、複数のアプリをサーバにのせない前提に、conf.dフォルダにconfファイルを格納していく。　　

### 3. Gunicorn　（APサーバ）

#### 起動したいFlaskコード
以下のFlaskファイルを起動することとする。  
* /var/www/apps/sample/app.py
```py
#!/usr/bin/env python
# -*- encoding:utf8 -*-

from flask import Flask
app = Flask(__name__)

@app.route("/")
def hello():
  return "Hello World!"

if __name__ == "__main__":
  app.run(host='0.0.0.0', debug=True, port=8000)
```
#### Gunicornのインストール
```
pip install gunicron
```
#### Gunicornの設定
以下のファイルをアプリディレクトリに作成する。
* /var/www/apps/sample/gunicron_conf.py
```py
import multiprocessing

# Server Socket
bind = 'unix:/tmp/gunicorn_my_app.sock'
backlog = 2048

# Worker Processes
workers = multiprocessing.cpu_count() * 2 + 1
worker_class = 'sync'
worker_connections = 1000
max_requests = 0
timeout = 30
keepalive = 2
debug = False
spew = False

# Logging
logfile = '/var/log/gunicorn/my_app.log'
loglevel = 'info'
logconfig = None

# Process Name
proc_name = 'gunicorn_my_app'
```

#### Gunicornの起動

```
gunicorn app:app -c /var/www/apps/sample/gunicorn_config.py
```

#### Nginx-Gunicron連携動作の確認
http://<IPアドレス>/にアクセスして、HelloWorldが表示されれば連携成功。

### 注意事項
Nginx→Gunicronの順番で起動すること。  
Nginxの設定変更時には、両方を順番に再起動する必要がある。  