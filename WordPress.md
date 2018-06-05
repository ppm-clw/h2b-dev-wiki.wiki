### 参考サイト
* [CentOS6.7にNginx+PHP5.6+MySQLの環境を作ってWordpressの引っ越しをする](http://breaktimes.hatenablog.com/entry/2016/03/24/112038)
* [CentOSにnginx, php-fpm, mysqlの環境を構築する１](https://qiita.com/puttyo_bubu/items/5bf554ef2790f6435c32)


### バージョン
### 1. PHPインストール&設定

### 2. MySQL設定
※インストールは割愛


### 3. Nginx設定
wordpress用のconfを作成する。    
* /etc/nginx/wp.conf
```Nginx
# server setting
server {
  listen 80;
  server_name 127.0.0.1;
  index index.php
  root /var/www/wordpress;

  location / {
    root /var/www/wordpress ;
    index index.html index.htm index.php;
  }

  location ~ \.php$ {
    root /var/www/wordpress ;
    fastcgi_pass   127.0.0.1:9000;
    fastcgi_index  index.php;
    fastcgi_split_path_info ^(.+\.php)(.*)$;
    fastcgi_param  SCRIPT_FILENAME /var/www/wordpress$fastcgi_script_name;
    include        fastcgi_params;
    fastcgi_read_timeout 180;
    charset utf-8;
    access_log /var/log/nginx/wp_access.log;
    error_log /var/log/nginx/wp_error.log;
  }
  charset utf-8;
  client_max_body_size 75M;
  error_log /var/log/nginx/error.log;
        access_log /var/log/nginx/access.log;
}
```
### トラブルシューティング

#### Not File Found
index.phpアクセス時に表示される場合、nginxアクセスログを確認する。    
nginx設定ファイルの「fastfgi_param」の指定が良くない可能性がある。  
```
fastcgi_param  SCRIPT_FILENAME /var/www/wordpress$fastcgi_script_name;
```

#### お使いのサーバーの PHP では WordPress に必要な MySQL 拡張を利用できないようです。
index.phpアクセス時に表示される場合は、php-mysqlモジュールが足らない可能性がある。  
以下のコマンドのモジュールがインストールされているかを確認する。  
```
yum install --enablerepo=remi --enablerepo=remi-php56 php php-opcache php-devel php-mbstring php-mcrypt php-mysqlnd php-phpunit-PHPUnit php-pecl-xdebug php-pecl-xhprof
```
https://blog.kujira-station.com/201501261644

#### 表示されたインストール画面に静的ファイル（CSS/JS)が適応されていない
nginxのrootパスの問題でwordpressの静的ファイルが読み込めていない可能性あり。  
location /　配下のブロックに「root /var/www/wordpress;」を追加する。  

